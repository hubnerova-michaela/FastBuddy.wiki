# FastBuddy – Architektura a struktura projektu

FastBuddy je mobilní aplikace pro přerušovaný půst s kamarádem. Je napsaná v **.NET MAUI** (C#), takže jeden zdrojový kód běží na **Androidu i iPhonu**. Na této stránce si projdeme, z jakých částí se projekt skládá a proč je rozdělený právě takhle.

### Stručný úvod

- **Offline-first:** Všechno se ukládá do místní databáze **SQLite** v telefonu. Ta je jediný zdroj dat pro obrazovky. Server (**Supabase**) slouží jen jako záloha a jako most k přátelům.
- **Účet je nepovinný:** Bez účtu funguje všechno kromě přátel. Po přihlášení se půsty nahrají na server.
- **Proč víc projektů?** Pravidla aplikace (co je platný půst, jak se počítá série dní, jak probíhá synchronizace) nezávisí na tom, jak aplikace vypadá. Proto jsou oddělená od obrazovek a dají se testovat bez telefonu a bez emulátoru.

---

## 1. Projekty v řešení (`FastBuddy.slnx`)

Řešení (solution) obsahuje čtyři projekty:

| Projekt | Co obsahuje | Závisí na |
|---|---|---|
| `src/FastBuddy.Core` | modely, pravidla, výpočty, synchronizace, rozhraní | nic (čistý C#) |
| `src/FastBuddy.Data` | místní databáze SQLite | Core |
| `src/FastBuddy.App` | obrazovky, notifikace, Supabase, nastavení telefonu | Core, Data |
| `tests/FastBuddy.Tests` | automatické testy (xUnit) | Core, Data |

```
                ┌──────────────────────────────────────┐
                │  FastBuddy.App   (MAUI)              │
                │  obrazovky, ViewModely, notifikace,  │
                │  Supabase (účet, sync, přátelé)      │
                └──────────┬──────────────┬────────────┘
                           │ používá      │ používá
                           ▼              ▼
   ┌──────────────────────────────┐   ┌──────────────────────────┐
   │  FastBuddy.Core              │◄──│  FastBuddy.Data          │
   │  pravidla a výpočty, modely, │   │  SQLite: ukládání půstů  │
   │  rozhraní; žádné MAUI/SQLite │   │  (implementuje rozhraní  │
   └──────────────────────────────┘   │   z Core)                │
                  ▲                    └──────────────────────────┘
                  │ testuje                     ▲
   ┌──────────────┴─────────────────────────────┴┐
   │  tests/FastBuddy.Tests (xUnit)              │
   └─────────────────────────────────────────────┘
```

> **Přirovnání:** Core je „kuchařka s recepty“ – ví, jak se co dělá, ale nemá vlastní kuchyň. Data je „spíž“ (kam se věci ukládají) a App je „kuchyň s okénkem pro hosty“ (to, co uživatel vidí). Recepty můžeme vyzkoušet i bez kuchyně – to jsou testy.

---

## 2. Rozhraní – jak spolu projekty mluví (`Core/Abstractions`)

Core si nadefinuje, **co** potřebuje, ale ne **jak** se to udělá. Například ukládání půstů:

```csharp
// src/FastBuddy.Core/Abstractions/IFastRepository.cs (zkráceno)
public interface IFastRepository
{
    Task<Fast?> GetAsync(Guid id);
    Task<Fast?> GetActiveAsync(string ownerId);
    Task<IReadOnlyList<Fast>> GetHistoryAsync(string ownerId, int? limit = null);
    Task InsertAsync(Fast fast);
    Task UpdateAsync(Fast fast);
    Task PurgeAsync(Guid id);
    // … metody pro synchronizaci
}
```

Konkrétní implementaci dodá někdo jiný:

| Rozhraní (Core) | V aplikaci | V testech |
|---|---|---|
| `IFastRepository` | `SqliteFastRepository` (Data) | stejná SQLite v dočasném souboru |
| `ICurrentUser` | `AppUser` (App) | `FakeUser` |
| `IClock` | `SystemClock` (skutečný čas) | `FakeClock` (čas jde posunout) |
| `ISyncService` | `SupabaseSyncService` (App) | `CountingSync` |
| `IRemoteFastStore` | `SupabaseFastStore` (App) | `FakeRemote` (server v paměti) |

#### Proč `IClock` místo `DateTime.Now`?
Kdyby kód četl čas přímo, test „půst trvající 16 hodin“ by musel 16 hodin čekat. Falešné hodiny v testu stačí posunout: `t.Clock.Advance(TimeSpan.FromHours(16))`.

---

## 3. Kdo komu co dodá (`App/MauiProgram.cs`)

Všechny služby se registrují na jednom místě (**dependency injection**). Když nějaká třída v konstruktoru chce `IFastRepository`, MAUI jí automaticky předá `SqliteFastRepository`.

```csharp
// src/FastBuddy.App/MauiProgram.cs (zkráceno)
var s = builder.Services;

// --- data (lokální SQLite = zdroj pravdy) ---
s.AddSingleton(_ => new AppDatabase(Path.Combine(FileSystem.AppDataDirectory, "fastbuddy.db3")));
s.AddSingleton<IFastRepository, SqliteFastRepository>();
s.AddSingleton<IClock, SystemClock>();

// --- účet a synchronizace se Supabase ---
s.AddSingleton<IAccountService, AccountService>();
s.AddSingleton<ICurrentUser, AppUser>();
s.AddSingleton<SyncEngine>();
s.AddSingleton<ISyncService, SupabaseSyncService>();
s.AddSingleton<IFriendsService, SupabaseFriendsService>();

// --- doména ---
s.AddSingleton<FastService>();

// --- ViewModely a stránky ---
s.AddSingleton<TimerViewModel>();
s.AddTransient<TimerPage>();
// …
```

#### Co znamená `AddSingleton` a `AddTransient`?
* **`AddSingleton`** – v celé aplikaci existuje jen jedna instance (databáze, služby, ViewModely záložek).
* **`AddTransient`** – při každém požadavku vznikne nová instance. Stránky jsou transient, protože po změně jazyka se celá navigace (`AppShell`) vytvoří znovu a stránky se musí načíst s novými texty.

---

## 4. Složky projektu `FastBuddy.Core`

| Složka | Co v ní je |
|---|---|
| `Models/` | `Fast` (jeden půst), `FastPlan` (16:8, 18:6, 24 h, vlastní), `FastStage` + `FastStages` (8 fází půstu), `FastStats`, `SyncState` |
| `Abstractions/` | rozhraní `IFastRepository`, `ICurrentUser`, `IClock` |
| `Services/` | `FastService` (všechny změny půstů), `StatsCalculator` (statistiky a série) |
| `Sync/` | `SyncEngine` (synchronizace se serverem), `ISyncService`, `IRemoteFastStore` |
| `Notifications/` | `NotificationPlanner` (spočítá, kdy co upozornit) |
| `Friends/` | modely přátel a povzbuzení, `InviteCode`, `IFriendsService` |
| `Localization/` | `AppLanguage`, `LanguageResolver` (podle telefonu cs/sk → čeština, jinak angličtina) |
| `Resources/` | `CoreStrings.resx` (anglicky) a `CoreStrings.cs.resx` (česky) |

## 5. Složky projektu `FastBuddy.Data`

| Soubor | Co dělá |
|---|---|
| `AppDatabase.cs` | otevře `fastbuddy.db3`, vytvoří tabulky, migrace schématu, tabulka `meta` (klíč–hodnota) |
| `FastRow.cs` | jak vypadá řádek tabulky `fasts` a převod na model `Fast` |
| `SqliteFastRepository.cs` | CRUD nad tabulkou `fasts` (viz [03 ‐ Místní databáze SQLite (CRUD)](03-‐-Místní-databáze-SQLite-(CRUD))) |
| `LocalUser.cs` | identita bez účtu: `local:<guid>`, vytvoří se jednou a uloží do `meta` |

## 6. Složky projektu `FastBuddy.App`

| Složka / soubor | Co v ní je |
|---|---|
| `MauiProgram.cs` | registrace služeb (viz kapitola 3) |
| `App.xaml(.cs)` | sdílené styly, rozhodnutí „uvítací obrazovka, nebo aplikace“, start / uspání / návrat aplikace |
| `AppShell.xaml` | spodní lišta s pěti záložkami a trasy podstránek |
| `Views/` | vzhled obrazovek (`XxxPage.xaml`) |
| `ViewModels/` | stav a příkazy obrazovek (`XxxViewModel.cs`) |
| `Services/` | dialogy, navigace, jazyk, vzhled, notifikace |
| `Services/Account/` | přihlášení e-mailem a kódem, odhlášení se zálohou |
| `Services/Sync/` | spouštění synchronizace, komunikace se Supabase |
| `Services/Friends/` | přátelé, povzbuzení, živé změny (Realtime) |
| `Helpers/` | formátování časů, převodníky pro XAML, ladicí log |
| `Controls/ProgressRing.cs` | vlastní kreslený kruh průběhu půstu |
| `Resources/` | barvy, styly, texty (`AppResources.resx`), ikony, písma |
| `Platforms/` | kód a nastavení jen pro Android (`AndroidManifest.xml`) nebo iOS (`Info.plist`) |

## 7. Ostatní soubory v kořeni

| Soubor / složka | K čemu je |
|---|---|
| `Directory.Build.props` | společné nastavení všech projektů; výstupy buildu přesouvá do `~/Library/Caches/FastBuddy/` (iCloud v `~/Documents` jinak rozbije podpis iOS aplikace) |
| `global.json` | připnutá verze .NET a MAUI workloadu (musí sedět k verzi Xcode) |
| `supabase/` | schéma serverové databáze, nastavení přihlášení, šablona e-mailu |
| `scripts/build-android-apk.sh` | sestavení podepsaného APK |
| `.github/workflows/ci.yml` | automatické testy a build na GitHubu |

---

> ### Jak se to dělá v praxi?
> Rozdělení na „doménu“ (Core), „data“ a „UI“ se v praxi říká **čistá (vrstvená) architektura**. V Androidu v Kotlinu by tomu odpovídal modul s doménou, `Repository` nad Room databází a `ViewModel` + `Activity`/`Fragment`. Výhoda je stejná: logiku jde testovat bez telefonu a UI se dá přepsat, aniž by se musela měnit pravidla aplikace.
