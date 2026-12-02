# AutoSzervizApp

ASP.NET Core MVC-alapú, SQLite-adatbázist használó autószerviz-kezelő webalkalmazás.

## Mire használható?

- Ügyfelek és járművek adatainak nyilvántartása.
- Munkalapok létrehozása, megtekintése és szerkesztése.
- Munkalapok keresése és szűrése rendszám, ügyfél, járműtípus, leírás vagy státusz alapján.
- Munkalap-státusz frissítése és nyomtatható adatlap megnyitása.
- Szerviztípusok és az alkalmazottak által beküldött új szerviztípus-javaslatok kezelése.
- Admin és Employee szerepkörök, szerepköralapú hozzáférés-vezérléssel.
- Főoldali műszerfal: aktív munkalapok, befejezett munkák összköltsége, ügyfelek és járművek száma.

## Technológiák

- .NET 10 és C#
- ASP.NET Core MVC és Razor
- Entity Framework Core
- SQLite
- ASP.NET Core Identity
- Bootstrap

## A projekt futtatása

A projekt gyökérmappájából (`AutoSzervizApp`) futtasd:

```powershell
dotnet restore
dotnet run --project src/AutoSzervizApp/AutoSzervizApp.csproj
```

A konzol kiírja a helyi webcímet. Nyisd meg ezt a címet böngészőben.

### Adatbázis-beállítás

<<<<<<< HEAD
A `src/AutoSzervizApp/appsettings.json` fájl a projektben lévő `src/AutoSzervizApp/AutoSzervizApp.db` adatbázist használja. Ha áthelyezed a projektet, az `AlapAdatbazisKapcsolat` elérési útját is igazítsd az új helyhez. Környezeti változóval is megadható:

```powershell
$env:ConnectionStrings__AlapAdatbazisKapcsolat = 'Data Source=D:/3_Felev/uzleti_alkalmazasok/PROJEKT_AUTOSZERVIZAPP/AutoSzervizApp/src/AutoSzervizApp/AutoSzervizApp.db'
=======
A kapcsolatot az `src/AutoSzervizApp/appsettings.json` fájl `ConnectionStrings:AlapAdatbazisKapcsolat` beállítása adja meg. A jelenlegi érték egy korábbi, másik mappára mutat, ezért indítás előtt állítsd be a saját adatbázisfájlod elérési útjára. Beállítható környezeti változóval is:

```powershell
$env:ConnectionStrings__AlapAdatbazisKapcsolat = 'Data Source=C:/utvonal/AutoSzervizApp.db'
>>>>>>> 1bc7c899a9a13ec40c56d684d20bce6edb249de1
dotnet run --project src/AutoSzervizApp/AutoSzervizApp.csproj
```

A migrációk és az induláskori inicializálás a program indulásakor futnak le.

## Kód felépítése

- `src/AutoSzervizApp/Models`: ügyfél-, jármű-, munkalap-, szolgáltatás- és javaslatmodellek.
- `src/AutoSzervizApp/Controllers`: a kéréseket feldolgozó vezérlők és üzleti műveletek.
- `src/AutoSzervizApp/Views`: a Razor-alapú felhasználói felületek.
- `src/AutoSzervizApp/Data`: az Entity Framework adatbázis-kapcsolata és inicializáló kódja.
- `src/AutoSzervizApp/Migrations`: az adatbázis-szerkezet változásai.
- `src/AutoSzervizApp/Areas/Identity`: bejelentkezési felületek.

## Jogosultságok röviden

Az Employee és Admin szerepkörű felhasználók munkalapokat kezelhetnek, munkalap-státuszt frissíthetnek és szerviztípus-javaslatot küldhetnek be. Az Admin ezen felül felhasználókat és szerepköröket, járműadatokat és szerviztípusokat kezelhet, valamint elbírálhatja a javaslatokat. Az ügyfelek módosítása és törlése, illetve a munkalapok törlése szintén adminisztrátori művelet.

## Jelenlegi korlátok és következő lépések

- A munkalap rendszámot és járműtípust tárol, de nincs közvetlen kapcsolatban a külön nyilvántartott járműrekorddal.
- A munkatételek modellje és megjelenítése létezik, de a felületen jelenleg nincs tétellétrehozás és -szerkesztés; a munkalap költsége külön mező.
- A munkalapoknál csak az utolsó módosítás ideje és felhasználója tárolódik, teljes változástörténet nem.
- Az induláskori inicializálás minden indításkor hozzáadja a példa szerviztípusokat, így ismételt indításkor duplikáció keletkezhet. Érdemes az inicializálást ellenőrzéssel/idempotens módon megírni.
- A fejlesztői adminfiók létrehozásához használt hitelesítő adatokat nem szabad éles környezetben a forráskódban tárolni; konfigurációból vagy titokkezelőből kell betölteni.
- További fejlesztés lehet az ügyféloldali időpontfoglalás, e-mailes értesítés, automatikus összegszámítás és automatizált tesztelés.
