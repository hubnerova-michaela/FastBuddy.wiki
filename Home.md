# FastBuddy – přerušovaný půst s kamarádem

**FastBuddy** je mobilní aplikace pro **Android a iPhone** na přerušovaný půst. Je napsaná v **.NET MAUI** (C#). Funguje i bez internetu a bez účtu. S účtem se půsty zálohují na server a dá se propojit s kamarádem: oba vidí, jak se tomu druhému daří, a můžou si poslat povzbuzení.

| Časovač | Historie | Statistiky |
|---|---|---|
| <img src="images/01-casovac.png" width="240" alt="Časovač"> | <img src="images/02-historie.png" width="240" alt="Historie"> | <img src="images/03-statistiky.png" width="240" alt="Statistiky"> |

---

## Co aplikace umí

- **Půst:** plány 16:8, 18:6, 24 h a vlastní délka (1 h – 7 dní). Začátek i se zpětným časem, ukončení, úprava, smazání, poznámka. Časovač s kruhem průběhu a aktuální **fází půstu** (8 fází s popisem a tipy).
- **Historie a statistiky:** aktuální a nejdelší série dní, průměrný a nejdelší půst, úspěšnost, celkový čas, graf posledních 7 dní.
- **Upozornění:** dosažení cíle, změna fáze, volitelná denní připomínka.
- **Účet (nepovinný):** e-mail + 6místný kód, bez hesla. Zálohuje půsty a zpřístupní přátele.
- **Přátelé:** propojení jednorázovým kódem, živý stav přítele (drží půst, kolik z cíle, série dní), povzbuzení emoji 💪 🔥 👏 ❤️ 🎉.
- **Nastavení:** jazyk (podle telefonu / čeština / angličtina), vzhled (podle telefonu / světlý / tmavý), upozornění.

## Použité technologie

| Oblast | Technologie |
|---|---|
| aplikace | .NET 10, .NET MAUI (Android + iOS), C# |
| MVVM | CommunityToolkit.Mvvm (`[ObservableProperty]`, `[RelayCommand]`) |
| místní databáze | SQLite (`sqlite-net-pcl`) |
| server | Supabase – PostgreSQL, Auth (e-mail + kód), REST API (PostgREST), Realtime |
| upozornění | Plugin.LocalNotification |
| testy | xUnit (80 testů) |
| CI | GitHub Actions |

---

## Obsah wiki

| Stránka | O čem je |
|---|---|
| [01 ‐ Architektura a struktura projektu](01-‐-Architektura-a-struktura-projektu) | projekty Core / Data / App, složky, rozhraní, dependency injection |
| [02 ‐ Model půstu a pravidla](02-‐-Model-půstu-a-pravidla) | `Fast`, plány, fáze, `FastService`, statistiky |
| [03 ‐ Místní databáze SQLite (CRUD)](03-‐-Místní-databáze-SQLite-(CRUD)) | tabulky, migrace, `INSERT` / `SELECT` / `UPDATE` / `DELETE` |
| [04 ‐ Obrazovky a MVVM](04-‐-Obrazovky-a-MVVM) | Shell se záložkami, View + ViewModel, seznam, navigace, dialogy |
| [05 ‐ Supabase – účet a REST API](05-‐-Supabase-–-účet-a-REST-API) | schéma na serveru, RLS, přihlášení kódem, HTTP požadavky a JSON |
| [06 ‐ Synchronizace offline-first](06-‐-Synchronizace-offline-first) | push / pull / úklid / stav, konflikty, kdy se spouští |
| [07 ‐ Přátelé a povzbuzení](07-‐-Přátelé-a-povzbuzení) | kód pozvánky, Realtime, povzbuzení |
| [08 ‐ Upozornění, jazyky a vzhled](08-‐-Upozornění,-jazyky-a-vzhled) | místní upozornění, `.resx` lokalizace, světlý / tmavý režim |
| [09 ‐ Testy, CI a distribuce](09-‐-Testy,-CI-a-distribuce) | xUnit, GitHub Actions, podepsané APK, iPhone |
| [10 ‐ Vazba na témata PMA](10-‐-Vazba-na-témata-PMA) | probraná témata (Android/Kotlin) a jak je řeší FastBuddy |

---

## Jak aplikaci spustit

```bash
dotnet test tests/FastBuddy.Tests                          # testy (bez telefonu)
dotnet build src/FastBuddy.App -t:Run -f net10.0-android   # Android emulátor
dotnet build src/FastBuddy.App -t:Run -f net10.0-ios       # iOS simulátor (jen na Macu)
scripts/build-android-apk.sh                               # podepsané APK → artifacts/
```

Nastavení prostředí (Xcode, Android SDK, JDK) je popsané v `README.md` v repozitáři.

## Jak aplikaci nainstalovat

- **Android:** otevřít soubor `FastBuddy-<verze>.apk` → povolit instalaci z neznámého zdroje → u Play Protect *Přesto nainstalovat*.
- **iPhone:** z Xcode s bezplatným Apple ID (aplikace po 7 dnech vyprší, pak ji stačí nahrát znovu).

---

> ### Jak to celé funguje v jedné větě?
> Obrazovka (**View**) zobrazuje stav z **ViewModelu**. ViewModel volá **FastService**, ten zkontroluje pravidla a uloží změnu do **SQLite**. Pak dá vědět obrazovkám a upozorněním a požádá o **synchronizaci**, která změnu na pozadí pošle do **Supabase**. Odtud ji uvidí i přítel.
