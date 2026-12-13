# FastBuddy – Testy, CI a distribuce

Na poslední technické stránce si ukážeme, jak se aplikace testuje, jak GitHub při každém nahrání kódu sám ověří, že všechno funguje, a jak se aplikace dostane do telefonu **bez Google Play a App Store**.

### Stručný úvod

- **Automatické testy (xUnit):** 80 testů ověřuje pravidla, statistiky, fáze, upozornění, databázi a synchronizaci. Běží za zlomek sekundy a nepotřebují telefon ani emulátor.
- **CI (Continuous Integration):** GitHub Actions při každém `push` spustí testy a sestaví Android aplikaci. Chyba se pozná hned, ne až u uživatele.
- **Distribuce bez obchodu:** Android dostane podepsaný soubor **APK**, který se nainstaluje ručně. iPhone se nahraje přes Xcode s bezplatným Apple ID.

---

## 1. Testovací projekt (`tests/FastBuddy.Tests`)

| Testovací třída | Co hlídá |
|---|---|
| `FastServiceTests` | zahájení, ukončení, úprava, validace, mazání (s účtem i bez), oddělení uživatelů |
| `StatsCalculatorTests` | série dní, průměr, úspěšnost, vlastní plán |
| `FastStagesTests` | fáze na sebe navazují, průběh a čas do další fáze, texty v obou jazycích |
| `NotificationPlannerTests` | co a kdy se má oznámit, připomínka, unikátní id |
| `SyncEngineTests` | nahrání, stažení, last-write-wins, checkpoint, stav pro přátele, mazání přes zařízení |
| `RepositorySyncTests` | SQLite: last-write-wins, `MarkSynced`, upgrade schématu, stabilní místní id |
| `FriendsTests` | průběh půstu přítele, kódy pozvánek |
| `LanguageResolverTests` | volba jazyka podle telefonu |
| `LocalizationTests` | každý text má český překlad |

### Pomocníci pro testy (`TestInfra.cs`)

```csharp
/// Čerstvá SQLite DB v dočasném souboru pro každý test.
internal sealed class TestDb : IAsyncDisposable
{
    private readonly string _path = Path.Combine(Path.GetTempPath(), $"fastbuddy-test-{Guid.NewGuid():N}.db3");

    public TestDb()
    {
        Database = new AppDatabase(_path);
        Repo = new SqliteFastRepository(Database);
    }

    public FakeClock Clock { get; } = new(new DateTimeOffset(2026, 11, 9, 8, 0, 0, TimeSpan.Zero));
    public CountingSync Sync { get; } = new();

    public FastService Service(string user = "user-1") => new(Repo, Clock, new FakeUser(user), Sync);

    public async ValueTask DisposeAsync() { /* zavře DB a smaže dočasné soubory */ }
}
```

Testuje se se **skutečnou SQLite** (v dočasném souboru), ne s napodobeninou. Ověří se tak i SQL dotazy.

### Příklad testu (vzor Arrange – Act – Assert)

```csharp
[Fact]
public async Task Delete_without_account_removes_the_row_from_the_database()
{
    // Arrange – připravíme ukončený půst
    await using var t = new TestDb();
    var svc = t.Service();
    var fast = await svc.StartAsync(FastPlan.SixteenEight);
    t.Clock.Advance(TimeSpan.FromHours(1));          // „uběhne“ hodina
    await svc.EndAsync(fast.Id);

    // Act – smažeme ho
    await svc.DeleteAsync(fast.Id);

    // Assert – v databázi už není
    Assert.Empty(await svc.GetHistoryAsync());
    Assert.Null(await t.Repo.GetAsync(fast.Id));
    Assert.Empty(await t.Repo.GetPendingSyncAsync());
}
```

### Spuštění testů

```bash
dotnet test tests/FastBuddy.Tests                                            # všechny
dotnet test tests/FastBuddy.Tests --filter "FullyQualifiedName~SyncEngineTests"   # jedna třída
```

---

## 2. GitHub Actions (`.github/workflows/ci.yml`)

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:          # ruční spuštění (např. iOS build)

jobs:
  test:
    name: Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          global-json-file: global.json
      - name: Test (Core + Data)
        run: dotnet test tests/FastBuddy.Tests --logger "console;verbosity=normal"

  android:
    name: Android build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
      - uses: actions/setup-java@v4
        with:
          distribution: microsoft
          java-version: "17"
      - name: Install MAUI Android workload
        run: dotnet workload install maui-android
      - name: Build
        run: dotnet build src/FastBuddy.App -f net10.0-android -c Release …
```

### Kde a jak přesně CI běží?
1. Po každém `git push` do větve `main` spustí GitHub na svém serveru (Linux) dvě úlohy: **testy** a **build Androidu**.
2. Výsledek je vidět na GitHubu u commitu (zelená fajfka / červený křížek) a na záložce **Actions**.
3. **iOS build** se spouští jen ručně (*Actions → CI → Run workflow*). Potřebuje macOS a ten je u soukromých repozitářů na GitHubu výrazně dražší.

#### K čemu je `global.json`?
Připíná verzi .NET SDK a MAUI workloadu:

```json
{
  "sdk": {
    "version": "10.0.403",
    "rollForward": "latestFeature",
    "workloadVersion": "10.0.402"
  }
}
```

Verze iOS části MAUI musí sedět k nainstalovanému Xcode. Bez připnutí by aktualizace workloadu mohla build pro iPhone rozbít.

---

## 3. Verze aplikace (`src/FastBuddy.App/FastBuddy.App.csproj`)

```xml
<ApplicationId>cz.fastbuddy.app</ApplicationId>
<ApplicationDisplayVersion>0.1</ApplicationDisplayVersion>   <!-- verze pro uživatele -->
<ApplicationVersion>1</ApplicationVersion>                   <!-- interní číslo, musí růst -->
```

| MAUI | Android | Význam |
|---|---|---|
| `ApplicationId` | `applicationId` / package name | jednoznačné id aplikace |
| `ApplicationDisplayVersion` | `versionName` | verze, kterou vidí uživatel („0.1“) |
| `ApplicationVersion` | `versionCode` | celé číslo; nová verze musí mít vyšší, jinak ji Android nenainstaluje přes starou |
| `SupportedOSPlatformVersion` (23.0) | `minSdk` | nejstarší podporovaný Android (6.0) |

---

## 4. Podepsané APK pro Android (`scripts/build-android-apk.sh`)

Android nainstaluje jen **podepsanou** aplikaci. Podpis dělá klíč v souboru **keystore**.

```bash
KEY_DIR="${FASTBUDDY_KEY_DIR:-$HOME/.fastbuddy}"
KEYSTORE="$KEY_DIR/android-release.keystore"
PASS_FILE="$KEY_DIR/android-keystore-pass"

# Heslo se předává přes proměnnou prostředí (nezobrazí se ve výpisu ani v příkazové řádce).
export FASTBUDDY_KEYSTORE_PASS="$(cat "$PASS_FILE")"

dotnet publish "$ROOT/src/FastBuddy.App" \
    -f net10.0-android -c Release \
    -p:AndroidPackageFormat=apk \
    -p:AndroidKeyStore=true \
    -p:AndroidSigningKeyStore="$KEYSTORE" \
    -p:AndroidSigningKeyAlias=fastbuddy \
    -p:AndroidSigningStorePass=env:FASTBUDDY_KEYSTORE_PASS \
    -p:AndroidSigningKeyPass=env:FASTBUDDY_KEYSTORE_PASS \
    -o "$OUT"

# Kontrola podpisu – nepodepsaný soubor by telefon odmítl.
java -jar "$APKSIGNER" verify "$APK"
```

Výsledek: `artifacts/FastBuddy-<verze>.apk`.

### Kde a jak přesně se řeší bezpečnost klíče?
1. Keystore i heslo jsou **mimo repozitář** (`~/.fastbuddy/`), nikdy v gitu.
2. Heslo se předává přes proměnnou prostředí (`env:…`), takže se neobjeví ve výpisu buildu.
3. Klíč je potřeba **zálohovat**. Aktualizace musí být podepsaná stejným klíčem, jinak ji Android přes starou verzi nenainstaluje (musela by se odinstalovat a data by se ztratila).

#### APK, nebo AAB?
* **APK** – hotový instalační soubor, dá se poslat a nainstalovat přímo (to používáme my).
* **AAB** (Android App Bundle) – formát pro Google Play. Obchod si z něj vytvoří APK na míru konkrétnímu telefonu. Ručně se instalovat nedá.

### Instalace v telefonu (Android)
1. Poslat soubor `FastBuddy-0.1.apk` do telefonu (zpráva, e-mail, kabel).
2. Otevřít soubor → povolit **instalaci z neznámého zdroje**.
3. U hlášky Play Protect zvolit **Přesto nainstalovat**.

---

## 5. iPhone bez placeného účtu

1. Připojit iPhone k Macu, v iPhonu zapnout **Režim vývojáře**.
2. V Xcode se přihlásit vlastním Apple ID (zdarma) a nechat podepsat aplikaci s id `cz.fastbuddy.app`.
3. Sestavit a nahrát aplikaci do telefonu.

S bezplatným účtem aplikace **po 7 dnech vyprší** a je potřeba ji nahrát znovu. Nástroj AltStore umí obnovování automatizovat. Placený Apple Developer účet (99 $ ročně) by umožnil i TestFlight a push notifikace, ale pro dva uživatele zatím není potřeba.

---

## 6. Ladění

* **Emulátor / simulátor:** Android emulátor (`emulator -avd Pixel_8`) a iOS simulátor na Macu.
* **Logování:** `ILogger` (výpis do konzole IDE a do Logcatu na Androidu) a v ladicí verzi `Helpers/DebugLog.Write`, který zapisuje události synchronizace, přihlášení a přátel do souboru `debug.log` ve složce aplikace.

```csharp
DebugLog.Write("sync", result.Skipped ? "skipped (signed out)" : $"pushed {result.Pushed}, pulled {result.Pulled}");
```

---

> ### Jak se to dělá v praxi?
> Ve firmách se aplikace distribuují přes **Google Play** (AAB, interní/uzavřené testování) a **App Store / TestFlight**. Podepisování a nahrávání obvykle dělá CI pipeline (např. GitHub Actions s tajnými proměnnými – *secrets*) nebo nástroj **fastlane**. Pro malou aplikaci pro dva lidi stačí podepsané APK a bezplatné Apple ID, jako tady.
