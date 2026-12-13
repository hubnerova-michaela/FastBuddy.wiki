# FastBuddy – Místní databáze SQLite (CRUD)

Všechny půsty se ukládají do místní databáze **SQLite** v telefonu. Ukážeme si, jak vypadá tabulka, jak se databáze otevírá a jak jsou udělané operace **CRUD** (Create, Read, Update, Delete).

### Stručný úvod

- **SQLite** je malá relační databáze uložená v jednom souboru (`fastbuddy.db3`) ve složce aplikace. Používá ji i Android (Room) nebo iOS.
- **Knihovna `sqlite-net-pcl`:** podobně jako Room v Androidu převádí třídy v C# na tabulky (ORM). Jednoduché dotazy se píšou přes LINQ, složitější přímo v SQL.
- **Proč je databáze „zdroj pravdy“?** Obrazovky čtou data vždy z SQLite, nikdy přímo ze serveru. Aplikace tak funguje i bez internetu a nic nečeká na síť.

---

## 1. Přidání knihovny (`FastBuddy.Data.csproj`)

```xml
<ItemGroup>
    <PackageReference Include="sqlite-net-pcl" Version="1.11.285" />
</ItemGroup>
```

*(Projekt `FastBuddy.Data` je obyčejná knihovna .NET. Nezávisí na MAUI, takže ho můžou používat i testy.)*

---

## 2. Tabulka `fasts` (`Data/FastRow.cs`)

Řádek tabulky popisuje třída s atributy. Je to obdoba `@Entity` v Roomu.

```csharp
[Table("fasts")]
internal sealed class FastRow
{
    [PrimaryKey] public Guid Id { get; set; }
    [Indexed, NotNull] public string OwnerId { get; set; } = "";
    public int PlanType { get; set; }
    public int TargetMinutes { get; set; }
    [Indexed] public long StartedAtUtc { get; set; }   // čas jako UTC ticks
    public long? EndedAtUtc { get; set; }
    [MaxLength(2000)] public string? Note { get; set; }
    public long CreatedAtUtc { get; set; }
    [Indexed] public long UpdatedAtUtc { get; set; }
    public bool IsDeleted { get; set; }
    [Indexed] public int SyncState { get; set; }
    public bool IsOnServer { get; set; }

    public static FastRow From(Fast f) => new() { Id = f.Id, OwnerId = f.OwnerId, /* … */ };
    public Fast ToModel() => new() { Id = Id, OwnerId = OwnerId, /* … */ };
}
```

#### Proč je řádek jiná třída než model `Fast`?
* **Model `Fast`** (Core) neví nic o databázi a nemá žádné databázové atributy.
* **`FastRow`** (Data) je přizpůsobený databázi: časy ukládá jako čísla `long` (UTC ticks), aby nevznikaly problémy s časovými pásmy.
* Mezi nimi se převádí metodami `From` a `ToModel`.

Druhá tabulka `meta` ukládá drobnosti jako dvojice klíč–hodnota (id zařízení, čas poslední synchronizace):

```csharp
[Table("meta")]
internal sealed class MetaRow
{
    [PrimaryKey] public string Key { get; set; } = "";
    public string? Value { get; set; }
}
```

---

## 3. Otevření databáze a migrace (`Data/AppDatabase.cs`)

```csharp
public sealed class AppDatabase : IAsyncDisposable, IKeyValueStore
{
    public const int SchemaVersion = 2;

    public AppDatabase(string databasePath)
    {
        _db = new SQLiteAsyncConnection(databasePath,
            SQLiteOpenFlags.ReadWrite | SQLiteOpenFlags.Create | SQLiteOpenFlags.SharedCache | SQLiteOpenFlags.FullMutex);
        _init = new Lazy<Task>(InitializeAsync);   // inicializace až při prvním použití
    }

    private async Task InitializeAsync()
    {
        await _db.EnableWriteAheadLoggingAsync();
        await _db.CreateTablesAsync(CreateFlags.None, typeof(FastRow), typeof(MetaRow));

        var version = await _db.ExecuteScalarAsync<int>("PRAGMA user_version");
        if (version < 2)
        {
            // Nový sloupec IsOnServer – u starých řádků ho dopočítáme.
            await _db.ExecuteAsync(
                "UPDATE fasts SET IsOnServer = CASE WHEN SyncState = 1 OR OwnerId NOT LIKE 'local:%' THEN 1 ELSE 0 END");
        }
        if (version != SchemaVersion)
            await _db.ExecuteAsync($"PRAGMA user_version = {SchemaVersion}");
    }
}
```

### Kde a jak přesně probíhá migrace?
1. `CreateTablesAsync` vytvoří tabulky. Pokud už existují, **přidá chybějící sloupce** (nové sloupce mají u starých řádků hodnotu `NULL`).
2. `PRAGMA user_version` je číslo uložené přímo v souboru databáze. Podle něj poznáme, ve které verzi schématu databáze je.
3. Pokud je verze starší, doplníme data SQL příkazem a verzi zvýšíme. Další změna schématu přidá větev `if (version < 3) { … }`.

Databáze se v aplikaci vytváří v `MauiProgram.cs`. Soubor leží ve složce dat aplikace (`FileSystem.AppDataDirectory`):

```csharp
s.AddSingleton(_ => new AppDatabase(Path.Combine(FileSystem.AppDataDirectory, "fastbuddy.db3")));
```

---

## 4. CRUD (`Data/SqliteFastRepository.cs`)

| Operace | V aplikaci | Metoda | SQL |
|---|---|---|---|
| **Create** | zahájení půstu (i zpětně) | `InsertAsync` | `INSERT` |
| **Read** | časovač, historie, statistiky, úprava | `GetActiveAsync`, `GetHistoryAsync`, `GetAsync` | `SELECT` |
| **Update** | ukončení, úprava plánu, časů a poznámky | `UpdateAsync` | `UPDATE` |
| **Delete** | smazání z historie (potažením doleva) nebo z úpravy | `PurgeAsync`, `PurgeSyncedTombstonesAsync` | `DELETE` |

### Create
```csharp
public async Task InsertAsync(Fast fast)
{
    var db = await database.GetAsync();
    await db.InsertAsync(FastRow.From(fast));
}
```

### Read – běžící půst a historie (LINQ se přeloží na `SELECT … WHERE … ORDER BY`)
```csharp
public async Task<Fast?> GetActiveAsync(string ownerId)
{
    var db = await database.GetAsync();
    var row = await db.Table<FastRow>()
        .Where(r => r.OwnerId == ownerId && r.EndedAtUtc == null && !r.IsDeleted)
        .OrderByDescending(r => r.StartedAtUtc)
        .FirstOrDefaultAsync();
    return row?.ToModel();
}

public async Task<IReadOnlyList<Fast>> GetHistoryAsync(string ownerId, int? limit = null)
{
    var db = await database.GetAsync();
    var query = db.Table<FastRow>()
        .Where(r => r.OwnerId == ownerId && r.EndedAtUtc != null && !r.IsDeleted)
        .OrderByDescending(r => r.StartedAtUtc);
    if (limit is { } l)
        query = query.Take(l);
    var rows = await query.ToListAsync();
    return rows.Select(r => r.ToModel()).ToList();
}
```

### Update
```csharp
public async Task UpdateAsync(Fast fast)
{
    var db = await database.GetAsync();
    var n = await db.UpdateAsync(FastRow.From(fast));   // UPDATE fasts SET … WHERE Id = ?
    if (n == 0)
        throw new InvalidOperationException($"Půst {fast.Id} v databázi neexistuje.");
}
```

### Delete
```csharp
public async Task PurgeAsync(Guid id)
{
    var db = await database.GetAsync();
    await db.ExecuteAsync("DELETE FROM fasts WHERE Id = ?", id);
}

public async Task<int> PurgeSyncedTombstonesAsync(string ownerId)
{
    var db = await database.GetAsync();
    // Jen smazané a zároveň synchronizované – server o smazání už ví.
    return await db.ExecuteAsync(
        "DELETE FROM fasts WHERE OwnerId = ? AND IsDeleted = 1 AND SyncState = ?",
        ownerId, (int)SyncState.Synced);
}
```

#### Proč je u SQL otazník `?`
Hodnoty se do SQL **nikdy nepřilepují jako text**, ale předávají se jako parametry. Knihovna je bezpečně doplní na místo `?`. Tak se předchází chybám i útoku **SQL injection**.

---

## 5. Kdy se půst smaže hned a kdy až po synchronizaci

Smazání řeší `FastService.DeleteAsync`:

```csharp
public async Task DeleteAsync(Guid id)
{
    var fast = await LoadOwnedAsync(id);
    if (!user.IsAuthenticated && !fast.IsOnServer)
    {
        await repo.PurgeAsync(fast.Id);   // DELETE hned – server o půstu nikdy nevěděl
        OnChanged();
        return;
    }

    fast.IsDeleted = true;                // jinak jen označit („tombstone“)
    Touch(fast, clock.UtcNow);
    await repo.UpdateAsync(fast);
    OnChanged();
}
```

1. **Bez účtu** (a půst nikdy nebyl na serveru): řádek se smaže příkazem `DELETE` okamžitě.
2. **S účtem:** řádek se jen označí `IsDeleted = 1`. Kdybychom ho smazali hned, server by o smazání nevěděl a při další synchronizaci by půst vrátil zpět.
3. Synchronizace smazání nahraje na server. Pak `PurgeSyncedTombstonesAsync` řádek z telefonu odstraní příkazem `DELETE`.

> **Přirovnání:** Tombstone je jako přeškrtnutý řádek v sešitě, který ještě musíš ukázat spolužákovi, aby si ho přeškrtl taky. Teprve pak stránku vytrhneš.

---

## 6. Identita bez účtu (`Data/LocalUser.cs`)

Každý půst má vlastníka (`OwnerId`). Bez účtu je to náhodné id zařízení uložené v tabulce `meta`:

```csharp
public static async Task<LocalUser> LoadOrCreateAsync(AppDatabase db)
{
    var id = await db.GetMetaAsync(Key);
    if (string.IsNullOrEmpty(id))
    {
        id = "local:" + Guid.NewGuid().ToString("N");
        await db.SetMetaAsync(Key, id);
    }
    return new LocalUser(id);
}
```

Po přihlášení se místní půsty převedou na účet jedním `UPDATE`:

```csharp
public async Task<int> AdoptAsync(string fromOwnerId, string toOwnerId)
{
    var db = await database.GetAsync();
    return await db.ExecuteAsync(
        "UPDATE fasts SET OwnerId = ?, SyncState = ? WHERE OwnerId = ?",
        toOwnerId, (int)SyncState.Pending, fromOwnerId);
}
```

---

> ### Jak se to dělá v praxi?
> V Androidu v Kotlinu by stejnou roli hrála knihovna **Room**: `FastRow` ≈ `@Entity`, `SqliteFastRepository` ≈ `@Dao` (+ `Repository`), `AppDatabase` ≈ `@Database` s migracemi (`Migration(1, 2)`). Princip je stejný: tabulka popsaná třídou, dotazy v metodách a verze schématu kvůli aktualizacím aplikace u uživatelů, kteří už v telefonu data mají.
