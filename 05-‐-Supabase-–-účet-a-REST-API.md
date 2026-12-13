# FastBuddy – Supabase: účet a REST API

Server aplikace běží na **Supabase**. Je to hostovaná databáze **PostgreSQL**, ke které jsou přidané přihlašování (Auth), automatické **REST API** a živé změny (Realtime). Na této stránce si ukážeme, jak je server nastavený a jak s ním aplikace komunikuje.

### Stručný úvod

- **Proč Supabase?** Je to obdoba Firebase/Firestore, jen nad klasickou SQL databází. Tabulky, pravidla přístupu i funkce se píšou v SQL a ukládají se do repozitáře jako **migrace**.
- **REST API a JSON:** Každá tabulka má automaticky adresu `https://<projekt>.supabase.co/rest/v1/<tabulka>` (služba **PostgREST**). Aplikace posílá HTTP požadavky (`GET`, `POST`, `PATCH`) a dostává odpovědi ve formátu **JSON**.
- **Bezpečnost = RLS:** V aplikaci je jen veřejný (publishable) klíč. Kdo co smí číst a zapisovat, hlídají pravidla **Row Level Security** přímo v databázi, ne aplikace.

---

## 1. Projekt a připojení (`App/Services/Account/SupabaseConfig.cs`, `MauiProgram.cs`)

Adresa projektu a veřejný klíč jsou v `SupabaseConfig.cs`. Klient se vytváří jednou pro celou aplikaci:

```csharp
s.AddSingleton(sp => new Supabase.Client(SupabaseConfig.Url, SupabaseConfig.PublishableKey, new Supabase.SupabaseOptions
{
    AutoRefreshToken = true,        // přihlášení se samo obnovuje
    AutoConnectRealtime = false,    // živé spojení otevíráme sami (jen když je aplikace v popředí)
    SessionHandler = sp.GetRequiredService<SecureSessionStore>(),  // přihlášení v zabezpečeném úložišti
}));
```

#### Proč nevadí, že je klíč v aplikaci?
*Publishable* klíč je určený k tomu, aby byl v aplikaci. Sám o sobě nedovolí nic víc než anonymní přístup, a ten má v našem schématu odebraná všechna práva. Data uživatele jdou číst až s jeho přihlašovacím tokenem (JWT) a jen podle pravidel RLS. Tajný `service_role` klíč v aplikaci ani v repozitáři **není**.

`SecureSessionStore` ukládá přihlášení do `SecureStorage`. Na iPhonu je to Keychain, na Androidu šifrované úložiště (Android Keystore).

---

## 2. Schéma databáze (`supabase/migrations/…_init_schema.sql`)

| Tabulka | Co obsahuje | Kdo vidí |
|---|---|---|
| `profiles` | zobrazované jméno (výchozí = část e-mailu před @) | já a moji přátelé |
| `fasts` | kopie mých půstů z telefonu | jen já |
| `statuses` | veřejný stav: držím půst, od kdy, cíl, série | já a moji přátelé |
| `friendships` | dvojice přátel (A→B i B→A) | jen moje řádky |
| `invite_codes` | kódy pozvánek | jen moje |
| `cheers` | povzbuzení (emoji) | odesílatel a příjemce |

Tabulka půstů na serveru odpovídá tabulce v telefonu (viz [03 ‐ Místní databáze SQLite (CRUD)](03-‐-Místní-databáze-SQLite-(CRUD))):

```sql
create table public.fasts (
    id                uuid primary key,
    owner_id          uuid not null default auth.uid() references auth.users (id) on delete cascade,
    plan_type         smallint not null,
    target_minutes    integer not null check (target_minutes between 60 and 10080),
    started_at        timestamptz not null,
    ended_at          timestamptz,
    note              text check (char_length(note) <= 2000),
    created_at        timestamptz not null,
    updated_at        timestamptz not null,                 -- čas změny na klientovi (vyhrává novější)
    is_deleted        boolean not null default false,       -- tombstone
    server_updated_at timestamptz not null default now()    -- čas zápisu na serveru (pro stahování změn)
);
```

#### Co dělá `default auth.uid()`?
`auth.uid()` je id právě přihlášeného uživatele, které Supabase přečte z tokenu. Server tak sám doplní vlastníka a nikdo nemůže zapsat půst „za někoho jiného“.

---

## 3. Pravidla přístupu – Row Level Security

```sql
alter table public.fasts enable row level security;

-- fasts: jen vlastník
create policy "fasts: owner all" on public.fasts
    for all to authenticated
    using (owner_id = (select auth.uid())) with check (owner_id = (select auth.uid()));

-- statuses: číst svůj a přátel, zapisovat svůj
create policy "statuses: read own and friends" on public.statuses
    for select to authenticated
    using (user_id = (select auth.uid()) or public.is_friend(user_id));
```

### Kde a jak přesně se hlídá, co přítel uvidí?
1. **`using (…)`** – podmínka, které řádky smím **číst** (nebo měnit/mazat).
2. **`with check (…)`** – podmínka, jaké řádky smím **zapsat**.
3. Přítel nemá k tabulce `fasts` žádné pravidlo, takže **nikdy** neuvidí moje poznámky ani historii. Vidí jen tabulku `statuses` (a jen pokud jsme přátelé – funkce `is_friend`).
4. Nepřihlášený (`anon`) nemá k žádné tabulce oprávnění: `revoke all … from anon`.

> **Přirovnání:** RLS je vrátný přímo u skříně s daty. I kdyby aplikace omylem poslala dotaz „dej mi všechny půsty“, vrátný vydá jen ty, které patří tomu, kdo se ptá.

---

## 4. Přihlášení e-mailem a kódem (`App/Services/Account/AccountService.cs`)

Účet nemá heslo. Uživatel zadá e-mail, přijde mu 6místný kód a ten zadá do aplikace (**OTP**, one-time password).

```csharp
public async Task SendCodeAsync(string email)
{
    try
    {
        // POST /auth/v1/otp – Supabase pošle e-mail s kódem (účet založí, pokud ještě není)
        await _client.Auth.SignInWithOtp(new SignInWithPasswordlessEmailOptions(email.Trim()) { ShouldCreateUser = true });
    }
    catch (Exception ex) { throw Translate(ex); }
}

public async Task VerifyCodeAsync(string email, string code)
{
    Session? session;
    try { session = await _client.Auth.VerifyOTP(email.Trim(), code.Trim(), EmailOtpType.Email); }
    catch (GotrueException first) when (first.StatusCode is 401 or 403 || first.ErrorCode == "otp_expired")
    {
        // Při úplně prvním přihlášení Supabase účet zakládá a kód je typu „signup“.
        try { session = await _client.Auth.VerifyOTP(email.Trim(), code.Trim(), EmailOtpType.Signup); }
        catch (Exception) { throw Translate(first); }
    }
    catch (Exception ex) { throw Translate(ex); }
    if (session?.User?.Id is null)
        throw new SignInException(AppResources.SignIn_ErrorCode);
    await ApplyUserAsync(session.User.Id);   // převezme místní půsty na účet
}
```

Nastavení přihlašování je v `supabase/config.toml` (délka kódu 6 znaků, platnost 1 hodina) a vzhled e-mailu v `supabase/templates/otp.html`.

#### Co dělá `Translate(ex)`?
Převede technickou chybu (např. HTTP 429 *Too Many Requests*, výpadek sítě, neplatný kód) na srozumitelnou hlášku v jazyce uživatele (`SignIn_ErrorTooMany`, `SignIn_ErrorNetwork`, `SignIn_ErrorCode` …).

---

## 5. Jak vypadá komunikace přes REST API

Knihovna `Supabase` (část **Postgrest**) za nás skládá HTTP požadavky a převádí JSON na třídy v C#. Řádek tabulky popisuje třída s atributy (`App/Services/Sync/SupabaseRows.cs`):

```csharp
[Table("fasts")]
public sealed class FastRemoteRow : BaseModel
{
    [PrimaryKey("id", true)] public Guid Id { get; set; }
    [Column("owner_id")] public Guid OwnerId { get; set; }
    [Column("target_minutes")] public int TargetMinutes { get; set; }
    [Column("started_at")] public DateTimeOffset StartedAt { get; set; }
    [Column("ended_at", JsonIgnoreCondition.Never)] public DateTimeOffset? EndedAt { get; set; }
    // Nastavuje server (trigger) – klient ho nikdy neposílá.
    [Column("server_updated_at", JsonIgnoreCondition.Never, true, true)] public DateTimeOffset ServerUpdatedAt { get; set; }
    // …
}
```

### Nahrání půstů (upsert)
V kódu (`SupabaseFastStore.UpsertAsync`):

```csharp
await client.From<FastRemoteRow>().Upsert(rows,
    new QueryOptions { OnConflict = "id", Returning = QueryOptions.ReturnType.Minimal }, ct);
```

Ve skutečnosti se odešle tento HTTP požadavek:

```http
POST https://<projekt>.supabase.co/rest/v1/fasts?on_conflict=id
apikey: <publishable klíč>
Authorization: Bearer <přihlašovací token uživatele>
Content-Type: application/json
Prefer: resolution=merge-duplicates,return=minimal

[
  {
    "id": "6f1c2a7e-3b0d-4c55-9a1e-2f7d8b9c0e11",
    "owner_id": "…",
    "plan_type": 0,
    "target_minutes": 960,
    "started_at": "2026-11-14T18:30:00+00:00",
    "ended_at": "2026-11-15T10:45:00+00:00",
    "note": "Bez snídaně",
    "created_at": "2026-11-14T18:30:05+00:00",
    "updated_at": "2026-11-15T10:45:02+00:00",
    "is_deleted": false
  }
]
```

### Stažení změn
V kódu (`SupabaseFastStore.PullAsync`):

```csharp
var query = client.From<FastRemoteRow>().Order("server_updated_at", Ordering.Ascending).Limit(PageSize);
if (cursor is { } c)
    query = query.Filter("server_updated_at", Operator.GreaterThan, /* čas jako text */);
var page = (await query.Get(ct)).Models;
```

HTTP požadavek:

```http
GET https://<projekt>.supabase.co/rest/v1/fasts?select=*&server_updated_at=gt.2026-11-14T10:00:00.000000Z&order=server_updated_at.asc&limit=500
```

Odpověď je pole JSON objektů (`[ {…}, {…} ]`), které knihovna převede na seznam `FastRemoteRow`.

### Volání funkce na serveru (RPC)
Přidání přítele kódem je funkce v databázi. Volá se jako `POST` na `/rest/v1/rpc/<název>`:

```csharp
var friendId = await _client.Rpc<Guid>("accept_invite_code",
    new Dictionary<string, object> { ["p_code"] = InviteCode.Normalize(code) });
```

```http
POST https://<projekt>.supabase.co/rest/v1/rpc/accept_invite_code
Content-Type: application/json

{ "p_code": "AB3K7X" }
```

---

## 6. Obnovení tokenu a chyby sítě

Přihlašovací token (JWT) platí omezenou dobu. Před každým požadavkem se zkontroluje a případně obnoví:

```csharp
private async Task EnsureFreshSessionAsync()
{
    var token = client.Auth.CurrentSession?.AccessToken;
    if (token is not null && TokenExpiry(token) is { } exp && exp <= DateTimeOffset.UtcNow.AddMinutes(1))
        await client.Auth.RefreshSession();
}
```

Chyby sítě se zachytávají blokem `try / catch` ve službě synchronizace (viz [06 ‐ Synchronizace offline-first](06-‐-Synchronizace-offline-first)). Když není internet, nic se neztratí: neodeslané záznamy zůstanou v telefonu se stavem `Pending` a odejdou příště.

---

## 7. Nasazení změn na server

Schéma se nemění klikáním ve webové konzoli, ale migracemi v repozitáři:

```bash
supabase db push        # nahraje nové migrace ze složky supabase/migrations
supabase config push    # nahraje nastavení přihlašování a šablonu e-mailu
```

Výhoda: celé schéma je v gitu a dá se kdykoli vytvořit znovu.

---

> ### Jak se to dělá v praxi?
> V Androidu se REST API nejčastěji volá knihovnou **Retrofit** s převodníkem **Gson/Moshi**: rozhraní s `@GET`/`@POST` a `data class` pro JSON. Klient Supabase dělá totéž za nás. Třída `FastRemoteRow` je obdoba `data class` a metody `From<…>().Get()` / `Upsert()` / `Rpc()` nahrazují ručně psané `@GET`/`@POST`. Pro Firebase by místo RLS existovala **Firestore Security Rules**. Princip je stejný: pravidla přístupu se vynucují na serveru, ne v aplikaci.
