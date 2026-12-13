# FastBuddy – Vazba na témata PMA

Předmět PMA probíral vývoj pro Android v Kotlinu (Android Studio, XML layouty, Room, Firestore, Retrofit…). FastBuddy je napsaný v **.NET MAUI** (C#), ale na Androidu běží jako normální Android aplikace a řeší stejné problémy. Tato stránka prochází probraná témata a ke každému ukazuje, **jak je to ve FastBuddy** a **jak by to vypadalo v Kotlinu**.

### Stručný úvod

- **MAUI na Androidu:** Aplikace má jednu Android aktivitu `MainActivity` (dědí z `MauiAppCompatActivity`). Obrazovky MAUI se uvnitř ní vykreslují nativními Android prvky (`Button` → `android.widget.Button` atd.).
- **Jeden kód, dvě platformy:** Co je společné, je v C#. Co je jen pro Android, je ve složce `Platforms/Android` (`AndroidManifest.xml`, `MainActivity.cs`, `colors.xml`).

---

## 1. Základy projektu a architektura

| Téma (Android/Kotlin) | FastBuddy (MAUI) | Kde |
|---|---|---|
| `AndroidManifest.xml` | stejný soubor, MAUI ho při buildu doplní | `Platforms/Android/AndroidManifest.xml` |
| `build.gradle.kts` (závislosti, `minSdk`, `targetSdk`) | `FastBuddy.App.csproj` (`PackageReference`, `SupportedOSPlatformVersion` = 23) | `src/FastBuddy.App/FastBuddy.App.csproj` |
| `java/kotlin` + `res/` | `.cs` soubory + `Resources/` (obrázky, písma, styly, texty) | `src/FastBuddy.App/` |
| `strings.xml` (+ `values-cs`) | `AppResources.resx` (+ `.cs.resx`) | `Resources/Localization/` |
| `colors.xml`, `themes.xml` | `Colors.xaml`, `Styles.xaml`, styly v `App.xaml` | `Resources/Styles/` |
| `dp` / `sp` | jednotky nezávislé na zařízení (na Androidu odpovídají `dp`) | všechny `.xaml` |

### Životní cyklus

| Activity (Kotlin) | MAUI aplikace / stránka | Co tam FastBuddy dělá |
|---|---|---|
| `onCreate()` | `App` konstruktor, `CreateWindow()` | nastaví jazyk a vzhled, rozhodne „uvítání, nebo záložky“ |
| `onStart()` | `App.OnStart()` | obnoví přihlášení, synchronizace, otevře živé spojení s přáteli, přeplánuje upozornění |
| `onResume()` | `App.OnResume()`, `Page.OnAppearing()` | synchronizace, živé spojení, upozornění; Časovač spustí sekundový časovač |
| `onPause()` / `onStop()` | `App.OnSleep()`, `Page.OnDisappearing()` | zavře živé spojení; Časovač zastaví časovač |
| `onDestroy()` | – | nic se neukládá, všechna data jsou už v SQLite |

```csharp
// App.xaml.cs
protected override void OnSleep() => _ = _friends.StopLiveAsync();

protected override void OnResume()
{
    _sync.RequestSync();
    _ = _friends.StartLiveAsync();
    _ = _notifications.RescheduleAsync();
}
```

---

## 2. Uživatelské rozhraní a layouty

| Android (XML) | MAUI (XAML) | Příklad ve FastBuddy |
|---|---|---|
| `LinearLayout` (vertical) | `VerticalStackLayout` | obsah Časovače |
| `LinearLayout` (horizontal) | `HorizontalStackLayout` | tlačítka povzbuzení u přítele, úprava půstu |
| `ConstraintLayout` / `GridLayout` | `Grid` (řádky a sloupce) | kruh s časem, karta fáze |
| `FrameLayout` (vrstvení) | `Grid` s prvky v jedné buňce | `ProgressRing` a text přes sebe |
| `ScrollView` | `ScrollView` | každá stránka |
| `CardView` | `Border` se stylem `Card` | karty všude |
| `TextView`, `EditText`, `Button` | `Label`, `Entry`, `Button` | – |
| `ProgressBar` | `ProgressBar`, vlastní `ProgressRing` | průběh fáze, kruh půstu |
| `CheckBox` / `Switch` | `Switch` | „Půst už začal dřív“, nastavení upozornění |
| `Spinner` | `Picker`, `DatePicker`, `TimePicker` | plán při úpravě půstu, datum a čas začátku |
| `RadioGroup` | seznam s výběrem klepnutím (`BindableLayout`) | výběr plánu na Časovači, jazyka a vzhledu v Nastavení |
| `padding` / `layout_margin` | `Padding` / `Margin` | `Padding="20,12,20,32"` |
| `gravity` / `layout_gravity` | `HorizontalOptions` / `VerticalOptions`, `HorizontalTextAlignment` | `HorizontalOptions="Center"` |
| `VISIBLE` / `GONE` | `IsVisible="True/False"` (navázané na ViewModel) | `IsVisible="{Binding HasActiveFast}"` |
| `fitsSystemWindows` | `Shell` / `SafeArea` řeší systémové lišty sám | – |

### ViewBinding vs. data binding
V Kotlinu se přes **ViewBinding** získá typově bezpečný odkaz na prvek (`binding.tvSetup.text = …`) a hodnoty se nastavují ručně. Ve FastBuddy se používá **data binding**: prvek se v XAML naváže na vlastnost ViewModelu (`Text="{Binding ElapsedText}"`) a překreslí se sám. `x:DataType` zajistí kontrolu při překladu, podobně jako je ViewBinding typově bezpečný.

---

## 3. Navigace, intenty a dialogy

| Android | FastBuddy | Kde |
|---|---|---|
| explicitní `Intent` + `putExtra` | navigace Shell s parametrem: `GoToAsync("edit", { ["id"] = fastId })` | `Services/NavigationService.cs` |
| `getStringExtra` v cílové aktivitě | `IQueryAttributable.ApplyQueryAttributes` | `ViewModels/EditFastViewModel.cs` |
| implicitní `Intent.ACTION_SEND` + Chooser | `Share.Default.RequestAsync(...)` – sdílení kódu pozvánky (na Androidu je to právě `ACTION_SEND`) | `ViewModels/FriendsViewModel.cs` |
| fragmenty ve spodní navigaci | záložky `TabBar` v `AppShell.xaml` (každá záložka = `ContentPage`) | `AppShell.xaml` |
| `AlertDialog` (Positive/Negative) | `DisplayAlertAsync(title, message, accept, cancel)` | `Services/DialogService.cs` |
| `AlertDialog` se seznamem | `DisplayActionSheetAsync` (Zkusit znovu / Odhlásit / Zrušit) | odhlášení v Nastavení |
| `Toast` / `Snackbar` | hláška v kartě nebo dialog; místní upozornění | Přátelé, Časovač |

---

## 4. Seznamy (RecyclerView)

| RecyclerView | CollectionView (FastBuddy) |
|---|---|
| `Adapter` | `ItemsSource="{Binding Items}"` (kolekce ve ViewModelu) |
| `ViewHolder` + `item_xxx.xml` | `CollectionView.ItemTemplate` / `DataTemplate` |
| `LayoutManager` | `CollectionView.ItemsLayout` (`LinearItemsLayout`) |
| recyklace položek | ano, `CollectionView` vykresluje jen viditelné položky |
| `ItemTouchHelper` (swipe) | `SwipeView` – smazání potažením |
| `SwipeRefreshLayout` | `RefreshView` |

Příklad: seznam půstů v `Views/HistoryPage.xaml` (viz [04 ‐ Obrazovky a MVVM](04-‐-Obrazovky-a-MVVM)).

---

## 5. Ukládání dat

| Android | FastBuddy | Co se ukládá |
|---|---|---|
| `SharedPreferences` / `DataStore` | `Preferences` (na Androidu je pod ním přímo `SharedPreferences`) | jazyk, vzhled, nastavení upozornění, „uvítání hotové“ |
| šifrované úložiště | `SecureStorage` | přihlášení (token) |
| **Room**: `@Entity` | `FastRow` s `[Table("fasts")]` | tabulka půstů |
| **Room**: `@Dao` | `SqliteFastRepository` | `INSERT`, `SELECT`, `UPDATE`, `DELETE` |
| **Room**: `@Database` + migrace | `AppDatabase` + `PRAGMA user_version` | verze schématu |
| **Firestore** | **Supabase** (PostgreSQL + REST API) | záloha, přátelé, povzbuzení |
| Firestore Security Rules | Row Level Security (SQL) | kdo co smí číst |

Podrobně: [03 ‐ Místní databáze SQLite (CRUD)](03-‐-Místní-databáze-SQLite-(CRUD)) a [05 ‐ Supabase – účet a REST API](05-‐-Supabase-–-účet-a-REST-API).

---

## 6. Vlákna a asynchronní kód

| Kotlin | C# / FastBuddy |
|---|---|
| hlavní (UI) vlákno | hlavní vlákno; změny UI přes `MainThread.InvokeOnMainThreadAsync(...)` |
| `suspend fun` | `async Task` metoda |
| `lifecycleScope.launch { … }` | `await` v příkazu (`[RelayCommand] async Task …`) nebo v `OnAppearing` |
| `withContext(Dispatchers.IO)` | asynchronní I/O (`await db.InsertAsync(...)`, `await client.From<…>().Get()`), případně `Task.Run(...)` |
| `Dispatchers.Main` | `MainThread`, `Dispatcher` |
| `NetworkOnMainThreadException`, ANR | síť i databáze se vždy volají přes `await` – UI vlákno nečeká |

```csharp
// Služby notifikací a dialogů: práce může běžet na pozadí,
// ale zobrazení musí proběhnout na hlavním vlákně.
await MainThread.InvokeOnMainThreadAsync(async () =>
{
    var center = LocalNotificationCenter.Current;
    // …
});
```

---

## 7. Síť a REST API

| Téma | FastBuddy |
|---|---|
| `android.permission.INTERNET` | je v `AndroidManifest.xml` (+ `ACCESS_NETWORK_STATE` pro zjištění připojení) |
| HTTPS | veškerá komunikace se Supabase je přes `https://` |
| REST + JSON (`GET`, `POST`) | PostgREST: `GET /rest/v1/fasts?…`, `POST /rest/v1/fasts`, `POST /rest/v1/rpc/…` |
| `URL().readText()` + `JSONObject` | – (aplikace používá knihovnu) |
| **Retrofit** + **Gson** | klient **Supabase/Postgrest** + **System.Text.Json**; `FastRemoteRow` ≈ `data class` |
| `try / catch / finally` | `SupabaseSyncService.SyncNowAsync` – offline / chyba / `finally` uvolní zámek |

Ukázky HTTP požadavků a JSON jsou na stránce [05 ‐ Supabase – účet a REST API](05-‐-Supabase-–-účet-a-REST-API).

---

## 8. Testování a publikace

| Téma | FastBuddy |
|---|---|
| `Logcat` (`Log.d`, `Log.e`) | `ILogger` (`LogInformation`, `LogError`) – na Androidu se objeví v Logcatu; `DebugLog.Write` do souboru |
| emulátor vs. fyzické zařízení | Android emulátor Pixel 8, iOS simulátor; reálný Samsung a iPhone |
| **APK** vs. **AAB** | podepsané **APK** pro přímou instalaci (`AndroidPackageFormat=apk`) |
| **Keystore** | `~/.fastbuddy/android-release.keystore`, mimo repozitář |
| `versionCode` / `versionName` | `ApplicationVersion` / `ApplicationDisplayVersion` v `.csproj` |
| automatické testy | 80 testů xUnit + GitHub Actions |

Podrobně: [09 ‐ Testy, CI a distribuce](09-‐-Testy,-CI-a-distribuce).

---

> ### Jak se to dělá v praxi?
> Multiplatformní frameworky (.NET MAUI, Flutter, React Native, Kotlin Multiplatform) se používají, když má aplikace běžet na Androidu i iPhonu a tým nechce psát všechno dvakrát. Pod povrchem ale pořád běží Android: aktivita, manifest, oprávnění, `SharedPreferences`, podepisování a APK/AAB fungují stejně jako v aplikaci napsané v Kotlinu.
