# FastBuddy – Model půstu a pravidla

Na této stránce si ukážeme, jak aplikace „rozumí“ půstu: jak vypadá jeden záznam, jaké jsou plány a fáze a kde se hlídají pravidla (např. že nemůžou běžet dva půsty najednou).

### Stručný úvod

- **Model** = třída, která popisuje data (jeden půst). Neobsahuje nic o obrazovkách ani o databázi.
- **Proč GUID jako id?** Půst se dá založit i offline. Kdyby id přiděloval server (1, 2, 3…), dva telefony by mohly vytvořit stejné číslo. GUID vygeneruje telefon sám a je prakticky jedinečný.
- **Proč UTC?** Všechny časy se ukládají v UTC. Na místní čas se převádí až při zobrazení, takže nevadí změna časového pásma ani letní čas.

---

## 1. Jeden půst (`Core/Models/Fast.cs`)

```csharp
public sealed class Fast
{
    public required Guid Id { get; init; }            // generuje telefon
    public required string OwnerId { get; set; }      // lokální id, po přihlášení id účtu

    public required FastPlanType PlanType { get; set; }
    public required int TargetMinutes { get; set; }   // cíl v minutách (16:8 = 960)

    public required DateTimeOffset StartedAt { get; set; }
    public DateTimeOffset? EndedAt { get; set; }      // null = půst právě běží

    public string? Note { get; set; }

    // --- metadata pro synchronizaci ---
    public DateTimeOffset CreatedAt { get; set; }
    public DateTimeOffset UpdatedAt { get; set; }     // čas poslední změny (vyhrává novější)
    public bool IsDeleted { get; set; }               // měkké smazání („tombstone“)
    public SyncState SyncState { get; set; } = SyncState.Pending;
    public bool IsOnServer { get; set; }              // už aspoň jednou byl na serveru

    // --- odvozené hodnoty ---
    public bool IsActive => EndedAt is null && !IsDeleted;
    public TimeSpan Elapsed(DateTimeOffset now) => (EndedAt ?? now) - StartedAt;
    public bool IsCompleted => EndedAt is { } end && end - StartedAt >= Target;
}
```

#### Co znamená `required` a `DateTimeOffset?`
* **`required`** – při vytváření objektu se hodnota musí vyplnit, jinak kód nejde přeložit.
* **`?`** za typem – hodnota smí být `null`. U `EndedAt` to znamená „půst ještě neskončil“.

---

## 2. Plány půstu (`Core/Models/FastPlan.cs`)

```csharp
public sealed record FastPlan(FastPlanType Type, string Name, int TargetMinutes)
{
    public static readonly FastPlan SixteenEight = new(FastPlanType.SixteenEight, "16:8", 16 * 60);
    public static readonly FastPlan EighteenSix  = new(FastPlanType.EighteenSix,  "18:6", 18 * 60);
    public static readonly FastPlan TwentyFour   = new(FastPlanType.TwentyFour,   "24 h", 24 * 60);

    public const int MinCustomMinutes = 60;           // vlastní plán: 1 h …
    public const int MaxCustomMinutes = 7 * 24 * 60;  // … až 7 dní

    public static FastPlan Custom(int targetMinutes)
    {
        if (targetMinutes is < MinCustomMinutes or > MaxCustomMinutes)
            throw new ArgumentOutOfRangeException(nameof(targetMinutes), CoreStrings.Plan_CustomOutOfRange);
        return new(FastPlanType.Custom, FormatHours(targetMinutes), targetMinutes);
    }
}
```

`record` je třída, která se porovnává podle hodnot. Dva plány „16:8“ jsou si tedy rovny, i když jde o dva různé objekty.

---

## 3. Fáze půstu (`Core/Models/FastStage.cs`)

Aplikace zná 8 orientačních fází. Každá má klíč, emoji a časový rozsah v hodinách:

```csharp
public static IReadOnlyList<FastStage> All { get; } =
[
    new(0, "Digestion",   "🍽️",  0,  4),
    new(1, "SugarDrop",   "📉",  4,  8),
    new(2, "Transition",  "🔄",  8, 12),
    new(3, "FatBurning",  "🔥", 12, 18),
    new(4, "Ketosis",     "⚡", 18, 24),
    new(5, "Autophagy",   "🧹", 24, 48),
    new(6, "DeepKetosis", "💪", 48, 72),
    new(7, "Extended",    "🩺", 72, null),   // poslední fáze nemá konec
];

/// Fáze, ve které je půst po uplynulé době.
public static FastStage Current(TimeSpan elapsed)
{
    for (var i = All.Count - 1; i >= 0; i--)
        if (elapsed >= All[i].Start)
            return All[i];
    return All[0];
}
```

<img src="images/04-faze.png" width="300" alt="Přehled fází půstu">

*Přehled fází (stránka `StagesPage`, tmavý režim). Aktuální fáze je zvýrazněná a má ukazatel průběhu.*

#### Kde jsou názvy a popisy fází?
V kódu je jen klíč (např. `FatBurning`). Texty jsou v `CoreStrings.resx` / `CoreStrings.cs.resx` pod klíči `Stage_FatBurning_Name`, `Stage_FatBurning_Description` a `Stage_FatBurning_Tip`. Díky tomu se fáze zobrazí v jazyce, který má uživatel nastavený.

---

## 4. Pravidla a jediné místo pro změny (`Core/Services/FastService.cs`)

Obrazovky **nikdy nezapisují do databáze přímo**. Každá změna půstu jde přes `FastService`. Tak se pravidla hlídají na jednom místě.

```csharp
public async Task<Fast> StartAsync(FastPlan plan, DateTimeOffset? startedAt = null, string? note = null)
{
    // Pravidlo 1: nemůžou běžet dva půsty najednou
    if (await repo.GetActiveAsync(user.UserId) is not null)
        throw new FastValidationException(CoreStrings.Validation_AlreadyRunning);

    // Pravidlo 2: začátek nesmí být v budoucnu (minuta tolerance)
    var now = clock.UtcNow;
    var start = (startedAt ?? now).ToUniversalTime();
    if (start > now.AddMinutes(1))
        throw new FastValidationException(CoreStrings.Validation_StartInFuture);

    var fast = new Fast
    {
        Id = Guid.NewGuid(),
        OwnerId = user.UserId,
        PlanType = plan.Type,
        TargetMinutes = plan.TargetMinutes,
        StartedAt = start,
        Note = Normalize(note),
        CreatedAt = now,
    };
    Touch(fast, now);              // UpdatedAt = teď, SyncState = Pending
    await repo.InsertAsync(fast);  // INSERT do SQLite
    OnChanged();                   // obrazovky + notifikace + synchronizace
    return fast;
}
```

### Kde a jak přesně se změna „rozešle“ dál?
Na konci každé změny se volá `OnChanged()`:

```csharp
private void OnChanged()
{
    Changed?.Invoke(this, EventArgs.Empty);  // 1. událost pro obrazovky a notifikace
    sync.RequestSync();                       // 2. požádá o synchronizaci se serverem
}
```

1. Na událost `Changed` jsou přihlášené ViewModely (Časovač, Historie, Statistiky) a služba notifikací. Obrazovky se znovu načtou a upozornění se přeplánují.
2. `RequestSync()` naplánuje nahrání na server. Bez účtu nebo bez internetu se nic nestane a data zůstanou v telefonu.

### Přehled pravidel

| Pravidlo | Kde | Chybová hláška (klíč) |
|---|---|---|
| nemůžou běžet dva půsty | `StartAsync` | `Validation_AlreadyRunning` |
| začátek ani konec nesmí být v budoucnu | `StartAsync`, `Validate` | `Validation_StartInFuture`, `Validation_EndInFuture` |
| konec musí být po začátku | `Validate` | `Validation_EndBeforeStart` |
| ukončený půst nejde ukončit znovu | `EndAsync` | `Validation_AlreadyEnded` |
| znovu otevřít půst jde, jen když žádný jiný neběží | `UpdateAsync` | `Validation_CannotReopen` |
| upravit/smazat jde jen vlastní a nesmazaný půst | `LoadOwnedAsync` | `Validation_NotFound` |

Chyba se vyhodí jako `FastValidationException` a ViewModel ji zobrazí uživateli v dialogu.

---

## 5. Statistiky (`Core/Services/StatsCalculator.cs`)

`StatsCalculator.Calculate(...)` dostane historii a vrátí `FastStats`: počet půstů, počet splněných, aktuální a nejdelší sérii dní, průměrnou a nejdelší délku a celkový čas.

**Série** je počet po sobě jdoucích dnů (v místním čase), ve kterých skončil aspoň jeden splněný půst. Dnešek sérii nepřeruší, dokud neskončí:

```csharp
private static int CurrentStreak(List<DateOnly> sortedDays, DateOnly today)
{
    var set = sortedDays.ToHashSet();
    // Pokud dnes ještě splněný půst není, počítáme od včerejška.
    var day = set.Contains(today) ? today : today.AddDays(-1);
    var streak = 0;
    while (set.Contains(day))
    {
        streak++;
        day = day.AddDays(-1);
    }
    return streak;
}
```

---

> ### Jak se to dělá v praxi?
> Třídě jako `FastService` se říká **doménová služba** (v Androidu často „use case“ nebo logika v `Repository`/`ViewModel`). Hlavní zásada: jedna cesta pro zápis dat. Když všechny obrazovky volají stejnou metodu, nestane se, že by jedna obrazovka zapomněla nastavit čas změny nebo požádat o synchronizaci.
