# FastBuddy – Upozornění, jazyky a vzhled

Tato stránka popisuje tři věci, které vidí uživatel v **Nastavení**: místní upozornění (dosažení cíle, změna fáze, připomínka), přepínání jazyka (čeština / angličtina) a světlý / tmavý vzhled.

### Stručný úvod

- **Místní upozornění** naplánuje přímo telefon. Nepotřebují server ani internet a přijdou, i když je aplikace zavřená.
- **Výpočet vs. plánování:** *Co* a *kdy* oznámit počítá čistá funkce v Core (`NotificationPlanner`), takže jde otestovat. Samotné naplánování v systému dělá App (`FastNotifications`).
- **Lokalizace:** Všechny texty jsou v souborech `.resx`. Soubor bez přípony je anglicky (výchozí jazyk), `.cs.resx` česky.
- **Vzhled:** Barvy jsou pojmenované podle významu (pozadí, karta, hlavní barva…). Každá má světlou a tmavou variantu.

| Nastavení | Tmavý režim |
|---|---|
| <img src="images/06-nastaveni.png" width="280" alt="Nastavení"> | <img src="images/07-casovac-tmavy.png" width="280" alt="Časovač v tmavém režimu"> |

---

## 1. Co a kdy oznámit (`Core/Notifications/NotificationPlanner.cs`)

```csharp
public static IReadOnlyList<PlannedNotification> Plan(
    Fast? active, NotificationPreferences prefs, DateTimeOffset now, TimeZoneInfo zone)
{
    var result = new List<PlannedNotification>();

    if (active is { IsActive: true })
    {
        // 1) Dosažení cíle
        var goalAt = active.StartedAt + active.Target;
        var goalPlanned = prefs.GoalReached && goalAt > now;
        if (goalPlanned)
            result.Add(new(GoalId, NotificationKind.GoalReached, goalAt,
                CoreStrings.Notif_GoalTitle, Format(CoreStrings.Notif_GoalBody, Hours(active.Target))));

        // 2) Začátky dalších fází půstu
        if (prefs.StageChanges)
        {
            foreach (var stage in FastStages.All.Where(s => s.Index > 0))
            {
                var at = active.StartedAt + stage.Start;
                if (at <= now) continue;
                // Fáze, která začíná do 10 minut od cíle, se neoznamuje zvlášť.
                if (goalPlanned && (at - goalAt).Duration() < MergeWindow) continue;
                result.Add(new(StageIdBase + stage.Index, NotificationKind.StageStarted, at,
                    Format(CoreStrings.Notif_StageTitle, stage.Emoji, stage.Name), stage.Description));
            }
        }
    }
    else if (prefs.StartReminder)
    {
        // 3) Připomínka „začni půst“ – jen když žádný neběží, na 7 dní dopředu
        // …
    }
    return result.OrderBy(n => n.At).ToList();
}
```

Každé upozornění má pevné **id** podle druhu. Díky tomu jde starý plán zrušit a nahradit novým:

| Druh | Id |
|---|---|
| dosažení cíle | 1000 |
| fáze půstu | 1100 + číslo fáze |
| denní připomínka | 1200 – 1206 |
| povzbuzení od přítele | 1300 – 1349 |

#### Proč připomínka na 7 dní dopředu?
Upozornění se přeplánují při každém otevření aplikace. Kdyby se plánovalo jen na zítřek a uživatel aplikaci dva dny neotevřel, druhý den by připomínka nepřišla.

---

## 2. Naplánování v telefonu (`App/Services/FastNotifications.cs`)

Používáme knihovnu **Plugin.LocalNotification**. Při každé změně se **všechna** naše upozornění zruší a naplánují znovu podle aktuálního stavu:

```csharp
public async Task RescheduleAsync()
{
    await _gate.WaitAsync();
    try
    {
        var plan = NotificationPlanner.Plan(await _fasts.GetActiveAsync(), Preferences, _clock.UtcNow, _clock.LocalZone);
        await MainThread.InvokeOnMainThreadAsync(async () =>
        {
            var center = LocalNotificationCenter.Current;
            center.Cancel(NotificationPlanner.AllIds.ToArray());   // zrušit starý plán
            if (plan.Count == 0) return;

            // O povolení žádáme až ve chvíli, kdy je opravdu co oznamovat.
            if (!await center.AreNotificationsEnabled() && !await center.RequestNotificationPermission())
                return;

            foreach (var n in plan)
                await center.Show(ToRequest(n));                   // naplánovat nový
        });
    }
    catch (Exception ex)
    {
        // Notifikace nesmí shodit aplikaci – v nejhorším se jen nedoručí.
        _log.LogError(ex, "Rescheduling notifications failed");
    }
    finally { _gate.Release(); }
}
```

### Kdy se upozornění přeplánují?
1. po každé změně půstu (`FastService.Changed`),
2. po změně jazyka (texty v novém jazyce),
3. po změně nastavení upozornění,
4. při startu a návratu aplikace do popředí, po přihlášení a odhlášení.

### Oprávnění na Androidu (`Platforms/Android/AndroidManifest.xml`)

```xml
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
<!-- Lokální notifikace (cíl, fáze, připomínka); po restartu telefonu se naplánují znovu. -->
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
<!-- Přesný čas notifikací tam, kde to systém/uživatel povolí; jinak nepřesně (ne-povinné). -->
<uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />
```

`INTERNET` a `ACCESS_NETWORK_STATE` jsou běžná (normal) oprávnění a systém je udělí sám. `POST_NOTIFICATIONS` je od Androidu 13 oprávnění, na které se aplikace musí uživatele zeptat. Proto `RequestNotificationPermission()`.

Nastavení upozornění se ukládá do `Preferences` (klíč–hodnota):

```csharp
_store.Set(GoalKey, preferences.GoalReached);              // "notif_goal"
_store.Set(ReminderTimeKey, preferences.EffectiveReminderTime.Ticks);
```

---

## 3. Jazyky (`Resources/Localization/AppResources.resx`, `.cs.resx`)

Každý text má **klíč** a hodnotu v obou jazycích:

```xml
<!-- AppResources.resx (angličtina = výchozí) -->
<data name="Timer_StartFast" xml:space="preserve">
  <value>Start fast</value>
</data>

<!-- AppResources.cs.resx (čeština) -->
<data name="Timer_StartFast" xml:space="preserve">
  <value>Začít půst</value>
</data>
```

Při buildu se z `.resx` vygeneruje třída `AppResources` s vlastností pro každý klíč. Použití:

```xml
<Button Text="{x:Static res:AppResources.Timer_StartFast}" />
```
```csharp
string.Format(AppResources.Timer_Streak, Format.Days(stats.CurrentStreakDays))
```

Překlep v klíči je **chyba kompilace**, ne prázdný text za běhu.

#### Tvary slov podle počtu (1 den / 2 dny / 5 dní)
```csharp
// Helpers/Format.cs
private static string Plural(int n, string one, string few, string many)
{
    var pattern = n == 1 ? one : n is >= 2 and <= 4 ? few : many;
    return string.Format(CultureInfo.CurrentCulture, pattern, n);
}
```
V češtině jsou to tři texty (`{0} den`, `{0} dny`, `{0} dní`). V angličtině mají tvary „few“ a „many“ stejný text.

### Volba jazyka (`Core/Localization/AppLanguage.cs`, `App/Services/LocalizationService.cs`)

```csharp
public static CultureInfo Resolve(AppLanguage preference, CultureInfo device) => preference switch
{
    AppLanguage.Czech => Czech,
    AppLanguage.English => EnglishFor(device),
    _ => device.TwoLetterISOLanguageName is "cs" or "sk" ? Czech : EnglishFor(device),  // podle telefonu
};
```

Po změně jazyka v Nastavení se volba uloží do `Preferences`, nastaví se `CultureInfo.CurrentUICulture` a celý `AppShell` se vytvoří znovu. Všechny stránky se tak načtou s texty v novém jazyce (proto jsou registrované jako *transient*).

Test `LocalizationTests.Resx_files_have_matching_czech_translations` ohlídá, že každý klíč má český překlad se stejnými zástupnými znaky (`{0}`).

---

## 4. Barvy a světlý / tmavý režim (`Resources/Styles/Colors.xaml`, `App.xaml`)

Barevná identita „Půlnoc a korál“ (indigo + korálová). Každá barva má variantu `…Light` a `…Dark`:

```xml
<!-- Hlavní barva (tlačítka, kruh, zvýraznění) -->
<Color x:Key="PrimaryLight">#3D4FC4</Color>
<Color x:Key="PrimaryDark">#8C9BFF</Color>

<!-- Doplňková barva (překročený cíl, fáze půstu) -->
<Color x:Key="AccentLight">#FF7A59</Color>
<Color x:Key="AccentDark">#FF9478</Color>
```

Ve stylech se použije ta správná podle režimu telefonu:

```xml
<!-- App.xaml – styl karty, kterou používají všechny obrazovky -->
<Style x:Key="Card" TargetType="Border">
    <Setter Property="BackgroundColor" Value="{AppThemeBinding Light={StaticResource SurfaceLight}, Dark={StaticResource SurfaceDark}}" />
    <Setter Property="StrokeShape" Value="RoundRectangle 18" />
    <Setter Property="Padding" Value="16" />
</Style>
```

Volba v Nastavení (podle telefonu / světlý / tmavý) se uloží a použije v `ThemeService`:

```csharp
public void Apply()
{
    if (Application.Current is not { } app) return;
    app.UserAppTheme = Choice switch
    {
        ThemeChoice.Light => AppTheme.Light,
        ThemeChoice.Dark => AppTheme.Dark,
        _ => AppTheme.Unspecified,      // podle telefonu
    };
}
```

> **Přirovnání:** Pojmenované barvy jsou jako šuplíky s nápisem „pozadí“ nebo „hlavní barva“. Když chceme změnit paletu, vyměníme obsah šuplíků v jednom souboru (`Colors.xaml`) a obrazovky se nemusí měnit vůbec.

---

> ### Jak se to dělá v praxi?
> V Androidu odpovídá `.resx` souborům `res/values/strings.xml` a `res/values-cs/strings.xml`, tvary podle počtu řeší `<plurals>`. Barvy jsou v `colors.xml`, tmavý režim ve složce `values-night` a styly v `themes.xml`. Místní upozornění se plánují přes `AlarmManager` / `WorkManager` a `NotificationManager`. Plugin v MAUI dělá totéž, jen jedním kódem pro Android i iOS.
