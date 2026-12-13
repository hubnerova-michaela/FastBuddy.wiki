# FastBuddy – Synchronizace (offline-first)

Půsty se ukládají v telefonu, a když je uživatel přihlášený a online, synchronizují se se serverem. Tahle stránka vysvětluje, jak synchronizace funguje, kdy se spouští a jak se řeší, když se stejný půst změní na dvou místech.

### Stručný úvod

- **Offline-first:** Aplikace nejdřív zapíše změnu do SQLite a teprve potom ji zkusí poslat na server. Uživatel tak nikdy nečeká na síť a bez internetu nic nepřijde.
- **Stav záznamu:** Každý půst má `SyncState`. `Pending` čeká na odeslání, `Synced` je už na serveru.
- **Last-write-wins:** Když se stejný půst změní na dvou zařízeních, vyhraje verze s novějším časem změny (`UpdatedAt`).
- **Checkpoint:** Telefon si pamatuje, kdy naposledy stahoval. Příště stáhne jen to, co se od té doby změnilo, ne celou historii.

---

## 1. Čtyři kroky synchronizace (`Core/Sync/SyncEngine.cs`)

`SyncEngine` je v projektu Core. Nezná Supabase ani MAUI, pracuje jen s rozhraními, a proto má vlastní testy (`SyncEngineTests`).

```csharp
public async Task<SyncResult> SyncAsync(CancellationToken ct = default)
{
    if (!user.IsAuthenticated)
        return new SyncResult(true, 0, 0);          // bez účtu se nesynchronizuje

    var me = user.UserId;

    // 1) Push – odeslat čekající změny
    var pending = (await repo.GetPendingSyncAsync()).Where(f => f.OwnerId == me).ToList();
    if (pending.Count > 0)
    {
        await remote.UpsertAsync(pending, ct);
        foreach (var f in pending)
            await repo.MarkSyncedAsync(f.Id, f.UpdatedAt); // jen pokud se mezitím lokálně nezměnil
    }

    // 2) Pull – stáhnout změny od posledního checkpointu
    var key = CheckpointKey(me);                    // "sync_checkpoint:<userId>"
    var checkpointText = await store.GetAsync(key);
    DateTimeOffset? checkpoint = checkpointText is null
        ? null
        : DateTimeOffset.Parse(checkpointText, CultureInfo.InvariantCulture);
    var pulled = await remote.PullAsync(checkpoint, ct);
    var applied = 0;
    foreach (var r in pulled)
    {
        if (r.Fast.OwnerId != me) continue;
        if (await repo.UpsertFromRemoteAsync(r.Fast)) applied++;
    }
    if (pulled.Count > 0)
    {
        var newest = pulled.Max(r => r.ServerUpdatedAt);
        await store.SetAsync(key, newest.ToString("O", CultureInfo.InvariantCulture));
    }
    if (applied > 0)
        fasts.NotifyChangedExternally();            // UI se obnoví, další synchronizace se nevyvolá

    // 3) Úklid – smazané půsty, o kterých už server ví, odstranit z telefonu
    await repo.PurgeSyncedTombstonesAsync(me);

    // 4) Veřejný stav pro přátele
    await remote.UpsertStatusAsync(await BuildStatusAsync(me), ct);

    return new SyncResult(false, pending.Count, applied);
}
```

### Kde a jak přesně se řeší konflikty?

**a) Změna během nahrávání.** Uživatel může půst upravit ve chvíli, kdy se právě nahrává. Proto `MarkSyncedAsync` označí záznam jako `Synced` jen tehdy, když se jeho `UpdatedAt` nezměnil:

```sql
UPDATE fasts
SET IsOnServer = 1,
    SyncState = CASE WHEN UpdatedAtUtc = ? THEN 1 ELSE SyncState END
WHERE Id = ?
```

Novější změna tak zůstane `Pending` a odejde při další synchronizaci.

**b) Stažená verze vs. místní verze.** `UpsertFromRemoteAsync` (v `SqliteFastRepository`) přepíše místní řádek jen tehdy, když je verze ze serveru novější:

```csharp
var local = conn.Find<FastRow>(remote.Id);
if (local is not null && local.UpdatedAtUtc >= remote.UpdatedAt.UtcTicks)
    return;                         // místní verze je stejná nebo novější → necháme ji

var row = FastRow.From(remote);
row.SyncState = (int)SyncState.Synced;
row.IsOnServer = true;
conn.InsertOrReplace(row);
```

**c) Na serveru.** Stejné pravidlo hlídá i databázový trigger, takže starší verze nepřepíše novější ani na serveru:

```sql
create or replace function public.fasts_before_write() returns trigger … as $$
begin
    if tg_op = 'UPDATE' then
        if new.updated_at < old.updated_at then
            return old;                  -- ponecháme novější verzi
        end if;
        new.owner_id := old.owner_id;    -- vlastníka nejde změnit
    end if;
    new.server_updated_at := now();      -- čas zápisu na serveru (pro checkpoint)
    return new;
end;
$$;
```

#### Proč dva časy: `updated_at` a `server_updated_at`?
* **`updated_at`** nastavuje telefon při změně. Podle něj se rozhoduje, která verze je novější.
* **`server_updated_at`** nastavuje server při zápisu. Podle něj telefon pozná, co se od posledního stažení změnilo. Hodiny v telefonech nemusí jít přesně, hodiny serveru jsou pro všechny stejné.

---

## 2. Kdy se synchronizace spouští (`App/Services/Sync/SupabaseSyncService.cs`)

| Událost | Kde |
|---|---|
| změna půstu (s odložením 1,5 s) | `FastService.OnChanged()` → `RequestSync()` |
| přihlášení / odhlášení | `App.xaml.cs` – `account.SignedInChanged` |
| start aplikace | `App.OnStart()` |
| návrat aplikace do popředí | `App.OnResume()` |
| obnovení připojení k internetu | `Connectivity.ConnectivityChanged` |
| odhlášení (záloha) | `SignOutBackup.TryAsync()` → `SyncNowAsync()` |

```csharp
public void RequestSync()
{
    CancellationTokenSource cts;
    lock (_lock)
    {
        _pending?.Cancel();                       // zrušit předchozí čekání
        _pending = cts = new CancellationTokenSource();
    }
    _ = RunLaterAsync(cts.Token);
}

private async Task RunLaterAsync(CancellationToken token)
{
    try { await Task.Delay(Debounce, token); }    // počkat 1,5 s
    catch (OperationCanceledException) { return; }
    await SyncNowAsync();
}
```

#### Co je „debounce“?
Když uživatel rychle za sebou udělá víc změn (např. upraví začátek, konec a poznámku), nechceme posílat tři požadavky. Každá nová změna zruší čekání předchozí a synchronizace proběhne až 1,5 s po poslední změně. Všechno odejde najednou.

### Ošetření chyb

```csharp
public async Task SyncNowAsync(CancellationToken ct = default)
{
    if (Connectivity.Current.NetworkAccess != NetworkAccess.Internet)
    {
        SetStatus(SyncStatus.Offline);            // bez internetu nic nezkoušíme
        return;
    }

    await _gate.WaitAsync(ct);                    // nikdy dvě synchronizace najednou
    try
    {
        SetStatus(SyncStatus.Syncing);
        var result = await _services.GetRequiredService<SyncEngine>().SyncAsync(ct);
        SetStatus(result.Skipped ? SyncStatus.Disabled : SyncStatus.Idle);
    }
    catch (Exception ex) when (ex is HttpRequestException || ex.InnerException is HttpRequestException)
    {
        SetStatus(SyncStatus.Offline);            // síť spadla během synchronizace
    }
    catch (Exception ex)
    {
        SetStatus(SyncStatus.Error);              // Pending záznamy zůstanou a zkusí se příště
    }
    finally { _gate.Release(); }                  // provede se vždy
}
```

#### Proč `_services.GetRequiredService<SyncEngine>()` a ne parametr v konstruktoru?
`SyncEngine` potřebuje `FastService`, `FastService` potřebuje `ISyncService` a to je tahle třída. Kdyby si ji vyžádala v konstruktoru, vznikl by kruh (A potřebuje B, B potřebuje A) a aplikace by nešla spustit. Proto si engine vezme až při první synchronizaci.

---

## 3. Přihlášení a odhlášení

**Přihlášení:** Místní půsty (vlastník `local:<guid>`) se převedou na účet a označí jako `Pending`. Při první synchronizaci se nahrají a stáhne se historie z jiných zařízení.

**Odhlášení** (`SettingsViewModel.SignOutAsync`):

```csharp
if (active is not null)
    await _fasts.EndAsync(active.Id);           // 1. běžící půst ukončit (po potvrzení)

while (!await _backup.TryAsync())               // 2. všechno nahrát
{
    var choice = await _dialogs.ActionSheetAsync(AppResources.SignOut_BackupFailed,
        AppResources.SignOut_Anyway, AppResources.SignOut_Retry);
    if (choice == AppResources.SignOut_Retry) continue;   // Zkusit znovu
    if (choice == AppResources.SignOut_Anyway) break;     // Odhlásit a přijít o neuložené změny
    return;                                               // Zrušit
}

await _account.SignOutAsync();                  // 3. smazat data účtu z telefonu a odhlásit
```

Po odhlášení zůstanou data jen na serveru a telefon je připravený pro jiný účet. Po dalším přihlášení se historie stáhne zpět.

---

## 4. Ověření testy (`tests/FastBuddy.Tests/SyncEngineTests.cs`)

Server se v testech nahrazuje třídou `FakeRemote`. Ta se chová jako tabulka `fasts` v Supabase, ale běží v paměti a umí simulovat výpadek sítě (`Offline = true`). Příklad testu na last-write-wins:

```csharp
[Fact]
public async Task Newer_local_edit_wins_over_older_remote_version()
{
    await using var t = new TestDb();
    var (engine, svc, remote) = Create(t);
    var fast = await svc.StartAsync(FastPlan.SixteenEight, note: "původní");
    await engine.SyncAsync();

    // Jiné zařízení zapíše starší verzi, místně mezitím vznikla novější úprava.
    remote.Put(FakeRemote.Clone(fast, note: "starší z jiného zařízení", updatedAt: fast.UpdatedAt.AddMinutes(1)));
    t.Clock.Advance(TimeSpan.FromMinutes(5));
    await svc.UpdateAsync(fast.Id, FastPlan.SixteenEight, fast.StartedAt, null, "novější místní");

    await engine.SyncAsync();

    Assert.Equal("novější místní", (await t.Repo.GetAsync(fast.Id))!.Note);
    Assert.Equal("novější místní", remote.Rows.Single().Fast.Note);
}
```

Další testy ověřují: nahrání a označení jako `Synced`, stažení z jiného zařízení a posun checkpointu, ignorování cizích záznamů, zveřejnění stavu pro přátele, smazání přes zařízení a chování bez internetu.

---

> ### Jak se to dělá v praxi?
> V Androidu se offline-first dělá podobně: **Room** jako zdroj pravdy pro UI, **WorkManager** pro synchronizaci na pozadí (spustí se, až je internet) a sloupec se stavem synchronizace. Firestore má offline režim vestavěný, ale u vlastního serveru (REST API) je potřeba logiku push/pull, checkpoint a řešení konfliktů napsat sám, jako tady.
