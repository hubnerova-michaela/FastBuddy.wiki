# FastBuddy – Přátelé a povzbuzení

Půst se lépe drží ve dvou. Na záložce **Přátelé** se dva lidé propojí kódem pozvánky. Pak vidí, jestli ten druhý právě drží půst a jak daleko je od cíle, a můžou si poslat povzbuzení (emoji). Tato stránka ukazuje, jak to funguje.

### Stručný úvod

- **Jen s účtem:** Přátelé jsou jediná funkce, která potřebuje přihlášení (bez serveru by se telefony nenašly).
- **Soukromí:** Přítel vidí jen **veřejný stav** (drží půst ano/ne, od kdy, cíl, série dní) a jméno. Nikdy poznámky ani historii. Hlídá to databáze pravidly RLS (viz [05 ‐ Supabase – účet a REST API](05-‐-Supabase-–-účet-a-REST-API)).
- **Realtime:** Dokud je aplikace otevřená, server sám pošle zprávu, když přítel začne nebo ukončí půst nebo pošle povzbuzení. Aplikace se nemusí každých pár sekund ptát.

<img src="images/05-pratele-odhlaseno.png" width="300" alt="Záložka Přátelé bez přihlášení">

*Záložka Přátelé bez přihlášení – nabídne přihlášení. Ostatní záložky fungují i bez účtu.*

---

## 1. Kód pozvánky (`Core/Friends/Friends.cs`, funkce `create_invite_code`)

Kód má 6 znaků **bez snadno zaměnitelných** (0/O, 1/I), platí 7 dní a dá se použít jen jednou. Vytváří ho funkce v databázi:

```sql
create or replace function public.create_invite_code() returns text
language plpgsql security definer set search_path = '' as $$
declare
    alphabet constant text := 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789'; -- bez 0/O, 1/I
    me uuid := auth.uid();
    new_code text;
begin
    if me is null then
        raise exception 'not_authenticated';
    end if;

    -- nový kód nahradí můj starý; zároveň uklidíme prošlé kódy
    delete from public.invite_codes where owner_id = me or expires_at < now();

    loop
        new_code := '';
        for i in 1..6 loop
            new_code := new_code || substr(alphabet, 1 + floor(random() * length(alphabet))::int, 1);
        end loop;
        begin
            insert into public.invite_codes (code, owner_id) values (new_code, me);
            return new_code;
        exception when unique_violation then
            -- vzácná kolize, zkusíme jiný kód
        end;
    end loop;
end;
$$;
```

#### Co znamená `security definer`?
Funkce běží s právy svého autora, ne uživatele. Uživatel tak nemůže do tabulek `invite_codes` a `friendships` zapisovat přímo. Smí jen zavolat tuhle funkci, která pravidla dodrží.

V aplikaci se kód před odesláním „učeše“ (`InviteCode.Normalize`): velká písmena, bez mezer a pomlček. Navíc se převedou číslice napsané na české klávesnici bez Shiftu (`ř` → `5`):

```csharp
public static string Normalize(string? input) =>
    new((input ?? "")
        .Where(c => !char.IsWhiteSpace(c) && c != '-')
        .Select(char.ToUpperInvariant)
        .Select(c => CzechNumberRow.IndexOf(c) is >= 0 and var i ? CzechNumberRowDigits[i] : c)
        .ToArray());
```

Kód se dá kamarádovi poslat tlačítkem **Sdílet**. Otevře se systémová nabídka (zpráva, WhatsApp, e-mail…):

```csharp
[RelayCommand]
private async Task ShareCodeAsync()
{
    if (InviteCode is not { } code) return;
    await Share.Default.RequestAsync(new ShareTextRequest
    {
        Title = AppResources.Friends_InviteTitle,
        Text = string.Format(AppResources.Friends_ShareMessage, code),
    });
}
```

---

## 2. Přijetí kódu (`accept_invite_code`)

```sql
create or replace function public.accept_invite_code(p_code text) returns uuid … as $$
declare
    me uuid := auth.uid();
    inviter uuid;
begin
    select owner_id into inviter
    from public.invite_codes
    where code = upper(trim(p_code)) and expires_at > now();

    if inviter is null then raise exception 'invalid_code'; end if;
    if inviter = me    then raise exception 'own_code';     end if;

    -- přátelství je symetrické: dva řádky A→B a B→A
    insert into public.friendships (user_id, friend_id) values (me, inviter), (inviter, me)
    on conflict do nothing;

    delete from public.invite_codes where code = upper(trim(p_code)); -- jednorázový
    return inviter;
end;
$$;
```

V aplikaci (`SupabaseFriendsService`):

```csharp
public Task<Friend> AcceptInviteCodeAsync(string code, CancellationToken ct = default) => Run(async () =>
{
    if (!InviteCode.IsValid(code)) throw new FriendsException(FriendsError.InvalidCode);
    var friendId = await _client.Rpc<Guid>("accept_invite_code",
        new Dictionary<string, object> { ["p_code"] = InviteCode.Normalize(code) });
    Changed?.Invoke(this, EventArgs.Empty);
    // … načte přítele i s jménem a stavem
});
```

Chyby z databáze (`invalid_code`, `own_code`) se převedou na `FriendsError`. Obrazovka pak ukáže srozumitelnou hlášku, například „Tenhle kód nefunguje. Možná vypršel nebo už byl použitý.“ (`Friends_ErrorInvalidCode`) nebo „Tohle je tvůj vlastní kód. Pošli ho někomu dalšímu.“ (`Friends_ErrorOwnCode`).

---

## 3. Stav přítele (`statuses`)

Každá synchronizace (viz [06 ‐ Synchronizace offline-first](06-‐-Synchronizace-offline-first)) zapíše do tabulky `statuses` můj veřejný stav. Přítel z něj spočítá, jak daleko jsem:

```csharp
// Core/Friends/Friends.cs
public sealed record FriendStatus(
    bool IsFasting,
    DateTimeOffset? FastStartedAt,
    int? TargetMinutes,
    int CurrentStreakDays,
    DateTimeOffset UpdatedAt)
{
    public TimeSpan? Elapsed(DateTimeOffset now) =>
        IsFasting && FastStartedAt is { } start ? (now - start < TimeSpan.Zero ? TimeSpan.Zero : now - start) : null;

    /// Podíl splnění 0..1 (pro ukazatel), 0 když nedrží půst.
    public double Progress(DateTimeOffset now) =>
        Elapsed(now) is { } e && TargetMinutes is > 0 and var t ? Math.Min(1, e.TotalMinutes / t) : 0;
}
```

Přenáší se jen čas začátku a cíl. Uplynulý čas a průběh si každý telefon dopočítá sám, takže se ukazatel u přítele hýbe i bez dalších zpráv ze serveru.

---

## 4. Živé změny – Realtime (`SupabaseFriendsService.StartLiveAsync`)

```csharp
public async Task StartLiveAsync()
{
    if (!_account.IsSignedIn) return;
    // …
    if (_client.Auth.CurrentSession?.AccessToken is { } token)
        _client.Realtime.SetAuth(token);   // změny se doručují podle RLS přihlášeného uživatele
    await _client.Realtime.ConnectAsync();
    _statusChannel ??= await _client.From<StatusRemoteRow>()
        .On(PostgresChangesOptions.ListenType.All, OnStatusChange);        // stav přátel
    _cheerChannel ??= await _client.From<CheerRemoteRow>()
        .On(PostgresChangesOptions.ListenType.Inserts, OnCheerInsert);     // nová povzbuzení
}
```

### Kde a jak přesně se spojení otevírá a zavírá?
Podle životního cyklu aplikace v `App.xaml.cs`:

```csharp
private async Task StartAsync()            // OnStart
{
    await _account.InitializeAsync();
    _sync.RequestSync();
    await _friends.StartLiveAsync();       // otevřít živé spojení
}

protected override void OnSleep() => _ = _friends.StopLiveAsync();   // aplikace jde do pozadí

protected override void OnResume()         // návrat do popředí
{
    _sync.RequestSync();
    _ = _friends.StartLiveAsync();
    _ = _notifications.RescheduleAsync();
}
```

V pozadí by systém spojení stejně ukončil, proto ho zavíráme sami a po návratu otevřeme znovu.

Na serveru musí být tabulky zařazené do publikace Realtime:

```sql
alter publication supabase_realtime add table public.statuses, public.cheers;
```

---

## 5. Povzbuzení (`cheers`, `CheerAlerts`, `Helpers/CheerText.cs`)

Povzbuzení je jen řádek v tabulce `cheers` s emoji. Poslat ho jde jen příteli:

```sql
create policy "cheers: send to friends" on public.cheers
    for insert to authenticated
    with check (from_user = (select auth.uid()) and public.is_friend(to_user));
```

Ukládá se **jen emoji**, ne text. Text si doplní telefon příjemce v jeho jazyce:

```csharp
public static string Phrase(string emoji) => emoji switch
{
    "💪" => AppResources.Cheer_Strong,
    "🔥" => AppResources.Cheer_Fire,
    "👏" => AppResources.Cheer_Clap,
    "❤️" => AppResources.Cheer_Heart,
    "🎉" => AppResources.Cheer_Party,
    _ => "",
};
```

Když povzbuzení přijde přes Realtime, `CheerAlerts` ho hned ukáže jako místní upozornění:

```csharp
var request = new NotificationRequest
{
    NotificationId = FirstId + Interlocked.Increment(ref _next) % IdCount,   // 1300–1349
    Title = string.Format(AppResources.Cheer_NotificationTitle, name),
    Description = CheerText.Full(cheer.Emoji),                               // „💪 Vydrž!“
    Apple = new AppleOptions { PresentAsBanner = true },
};
```

Nepřečtená povzbuzení (`seen_at is null`) se navíc zobrazí jako karta na záložce Přátelé. Zmizí po klepnutí na **Díky!**, které je označí jako přečtená.

#### Proč ne push notifikace, když je aplikace zavřená?
Push notifikace na iPhonu vyžadují placený Apple Developer účet. Proto povzbuzení přijde jako upozornění jen při otevřené aplikaci. Jinak počká jako karta na záložce Přátelé.

---

> ### Jak se to dělá v praxi?
> V Androidu s Firebase by živé změny zajistil `addSnapshotListener` na kolekci ve Firestore a pravidla přístupu by byla ve **Firestore Security Rules**. Upozornění při zavřené aplikaci by se posílala přes **Firebase Cloud Messaging (FCM)**. Supabase Realtime je obdoba snapshot listeneru: server pošle změnu, jakmile se v tabulce něco stane.
