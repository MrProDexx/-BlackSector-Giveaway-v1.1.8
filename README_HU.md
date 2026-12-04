# BlackSector Giveaway – v1.1.8 — RELEASE

## 1. Telepítés

A resource vörös-fekete adminfelületet, háttér nélküli játékosoldali kijelzést, automatikus jutalomátadást, SQL-előzményeket és külön Discord-naplózást biztosít.

1. Szükséges: FiveM, ESX Legacy vagy QBCore, oxmysql, MySQL/MariaDB és a keretrendszerhez illeszkedő inventory. ox_lib és target nem szükséges.
2. A `blacksector_giveaway` mappát másold a resources könyvtárba.
3. Az `install/install.sql` fájlt futtasd le a szerver meglévő adatbázisában.
4. A szerver.cfg-ben az oxmysql, a framework és az inventory után add hozzá: `ensure blacksector_giveaway`. Nincs új ACE vagy licenszlista szükség.
5. A `config.lua` fájlban állítsd be a nyelvet (`hu` / `en`), a frameworköt (`auto` / `esx` / `qb`), parancsokat, limiteket, HUD helyzetét, eredménymegjelenítés idejét és értesítőt. Az auto ESX-et választ, ha mindkét framework fut.
6. A `config.lua` fájlban (kizárólag szerveroldali) állítható be a két Discord webhook, a pénzszámlák, inventory és az adminrangok. A webhook URL-eket ne oszd meg. Üres URL esetén az adott naplózás kikapcsolt.
7. Indítsd újra a resource-t. A szerver konzoljában megjelenik a készenléti üzenet, ha az SQL és a framework elérhető.

### Példa indítási sorrendre (server.cfg)

ESX:
```cfg
ensure oxmysql
ensure es_extended
# Itt indítsd a külön inventory resource-t, ha van.
ensure blacksector_giveaway
```

QBCore:
```cfg
ensure oxmysql
ensure qb-core
ensure qb-inventory
ensure blacksector_giveaway
```

A saját inventory resource-odat és meglévő adatbázis-kapcsolatodat használd. Nem kell mindkét frameworköt elindítani. Az SQL-t indítás előtt importáld; új inventory item nem szükséges.

### Alapbeállítások

```lua
Config.Framework = 'auto'
Config.Locale = 'hu'
Config.AdminCommand = 'giveaway'
Config.JoinCommand = 'nyeremeny'
Config.ClaimCommand = 'giveawayclaim'
Config.ResultDisplaySeconds = 5
```

Ezek a kiadási alapértékek. Angol nyelvhez a `Config.Locale` értékét állítsd `en`-re; a jelentkezési parancs külön módosítható. Más resource parancsával ne ütközzön. A config módosítása után indítsd újra a resource-t.

## 2. Használat
- `/giveaway`: admin NUI. ESX admin/superadmin, QB admin/god, illetve opcionálisan már létező ACE jogosultság. A szerver minden adminműveletet ellenőriz. Egyéni rangok a szerveroldali config.lua fájlban állíthatók, nem kell játékosazonosítókat megadni.
- Válassz időt (1/2/5 perc vagy perc + másodperc), nyertesek számát, jelentkezési parancsot (perjel nélkül), és egy vagy több nyereményt. Válassz elosztási módot: teljes nyeremény mindenkinek vagy egyenlő elosztás. Utóbbi esetben a pénz és a tárgyak teljes mennyisége a tényleges nyertesek között oszlik meg. Minden nyereménysor mennyisége legalább a beállított nyertesszám legyen; a maradék egységek sorsolási sorrendben járnak.
- A tárgylista a szerver inventory/framework itemlistájából érkezik; keress névre vagy azonosítóra.
- Az alapértelmezett `/nyeremeny` vagy az admin által kiválasztott parancs segítségével lehet jelentkezni. Egy Rockstar licensz egyszer jelentkezhet; sorsoláskor ugyanazzal a karakterrel online kell lennie. A rendszer legfeljebb a ténylegesen jogosult résztvevők számának megfelelő nyertest választ. Egyidejűleg egy játék futhat.
- Egyedi jelentkezési parancs nem írhat felül más resource parancsát. A használt parancsok a resource újraindításáig regisztrálva maradnak, inaktív állapotban nem lehet velük jelentkezni. Alapértelmezésben legfeljebb 32 különböző jelentkezési parancs regisztrálható egy session alatt.
- A nyertesek megjelennek a bal oldali, háttér nélküli HUD-on, amely a beállított idő után elhalványul. A kijelzett név a FiveM játékosnév (gyakran Steam név); a Discord megjelenítési név lekérése nincs beépítve. Discord ID esetén a webhook valódi említést használ.
- Az adminpanel ESC-pel zárható, a korábbi sorsolások az Előzmények fülön találhatók. Frissítés gombbal kérhető új adat. A törlés csak rendezett, lezárt rekordokra vonatkozik. A függő és kézi ellenőrzést igénylő jutalmakat nem törli.

## Piszkos pénz és inventory
ESX: money, bank, black_money számlák. QBCore: cash, bank, és ha létezik, black_money számla; egyébként alapértelmezésben `markedbills` item, egy darab, `worth` metadata értékkel. QBCore szerveren ellenőrizd a meglévő pénzmosó/inventory resource formátumát. Stackelhető dirty-money itemhez állítsd a `QBDirtyItemWorthMetadata` értékét false-ra és add meg az item nevét. Ha nincs megfelelő számla vagy item, az opció nem jelenik meg. Az `auto` inventory ox_inventory-t, majd QB inventory-t, különben framework API-t választ. Más inventory API-k alapból nem támogatottak; az Escrow-kiadás szerveroldali működési kódja védett.

## Értesítések
`Config.Notify = 'auto'` alapból ESX ShowNotification vagy QBCore Notify. `custom` esetén a `notify/client.lua` CustomNotify függvényét töltsd ki, és sikeres hívásnál térj vissza true-val. Sikertelen vagy hiányzó integráció esetén a saját NUI értesítő jelenik meg. Nyelvi szövegek: `locales/hu.lua` és `locales/en.lua`.

## Mentés, jutalom, hibahelyzet
A sorsolás metaadatai SQL-be kerülnek indításkor; eredménykor a nyertesek és minden nyereménysor egy tranzakcióban mentődik. A jelentkezések csak memóriában élnek: resource/szerver restart esetén a félbeszakadt játék lezárul (cancelled), nem folytatódik. A már kisorsolt, át nem adott nyeremények megmaradnak. Tele inventory vagy lecsatlakozás esetén a nyertes a `/giveawayclaim` paranccsal próbálhatja újra ugyanazon a karakteren. Az átadás előtti `delivering` státusz megakadályozza a párhuzamos vagy bizonytalan automatikus ismétlést. Ha a framework átadás közben hibázik vagy a szerver leáll, a rekord `delivering` maradhat; az adminnak ellenőriznie kell a tényleges átadást. Csak ellenőrzés után állítsa SQL-ben a rekordot `delivered`-re (megkapta) vagy `pending`-re (biztosan nem kapta meg). A framework és az SQL közötti teljesen atomi pénz/item átadás általános API-val nem garantálható.

## Discord naplózás

A kívánt Discord-csatornák beállításaiban az Integrációk → Webhookok résznél hozz létre webhookot, majd a `config.lua` meglévő blokkjába illeszd a címeket:

```lua
ServerConfig.Webhooks = {
    admin = '',   -- adminnapló webhook URL-je
    winners = ''  -- nyertesi napló webhook URL-je
}
ServerConfig.PingWinners = true
ServerConfig.ShowInitiator = true
ServerConfig.DateOffsetMinutes = nil
```

A nyilvános csomag szándékosan üres webhook címeket tartalmaz. Mindkét napló formázott Discord Components V2 kártyát használ, külön pingüzenet nélkül. Ha ugyanazt az URL-t adod meg, mindkét napló ugyanabba a csatornába érkezik.

`ServerConfig.Webhooks.admin`: indítás, megszakítás, előzménytörlés, bizonytalan átadás. `ServerConfig.Webhooks.winners`: sorsolás eredménye, nyeremények, jelentkezési idő, nyertesek, dátum és opcionálisan indító. A nyertesek említése a napló szövegén belül történik; nincs külön pingüzenet. A PingWinners beállítás szabályozza, kapnak-e értesítést. Az indító említése nem küld külön értesítést; @everyone és @here tiltva van. A napló időzónája alapból a szerver helyi ideje; fix UTC-eltolás opcionális. A Discord API hibákat a konzol jelzi; 429 esetén egy korlátozott újrapróbálkozás történik. A webhook nem garantált kézbesítésű, az SQL a mérvadó.

## Optimalizálás
Nincs állandó Lua tick, kliensoldali polling, vagy másodpercenkénti szerver broadcast. Egy szerver SetTimeout sorsolásonként, eseményvezérelt csatlakozás, helyi JS időzítő, csak a számláló szövege változik másodpercenként. A nyertesek felirata külön DOM elem. SQL-lekérdezés adminműveletkor és a sorsolás/jutalom életciklusában. Inaktív HUD-nál nincs visszaszámláló. Élő FiveM resmon mérést a saját tesztszerveren végezz.

## Asset Escrow
Az alábbi fájlok szerkeszthetők maradnak:

| Útvonal | Funkció |
| --- | --- |
| `config.lua` | Minden beállítás és a privát webhook URL-ek |
| `locales/*.lua` | Magyar, angol és közös nyelvi segédfájl |
| `notify/client.lua` | Saját értesítőrendszer integrációja |
| `html/*` | NUI felépítése, CSS és JavaScript |
| `install/install.sql` | Adatbázis telepítése |
| `README_EN.md`, `README_HU.md` | Dokumentáció |

A `client/main.lua` és `server/main.lua` védelemre kijelölt fájlok. A ZIP előkészített, a tényleges titkosítást a Cfx Portal végzi. A NUI HTML/CSS/JS fájlokat az Asset Escrow nem támogatja titkosításra, így azok szerkeszthetők. Hivatalos leírás: https://docs.fivem.net/docs/server-manual/asset-escrow/.

## Hibaelhárítás

- **Nem nyílik meg az adminpanel:** ellenőrizd a frameworkben meglévő adminrangot vagy ACE-jogosultságot, a `Config.AdminCommand` értékét és a karakter betöltését.
- **Adatbázishiba:** ellenőrizd az oxmysql indítását, az adatbázis-kapcsolatot és az `install/install.sql` mindkét tábláját. Nézd meg a szerverkonzolt.
- **Nem érkezik Discord-log:** ellenőrizd az adott webhook URL-t a szerveroldali configban és a konzolon megjelenő HTTP státuszt. 401/403/404 esetén hibás vagy törölt webhook is lehet az ok; 429 esetén korlátozza a Discord a küldést. A tokent ne küldd el hibajelentésben.
- **Nincs Discord-említés:** a FiveM-nek elérhető Discord-azonosítóra van szüksége, különben játékosnév jelenik meg. A nyertesi értesítést a `PingWinners` szabályozza.
- **Nem érkezett meg a jutalom:** szabadíts fel inventoryhelyet, majd ugyanazon a karakteren használd a jutalomátvételi parancsot. `delivering` állapotú SQL-rekord esetén előbb a fenti mentési fejezet szerint ellenőrizz.
- **Nem látszik a módosítás:** indítsd újra a resource-t, és ellenőrizd, hogy a szerver a megfelelő mappát használja.

## Meglévő telepítés frissítése
A resource fájljait cseréld le, a saját config.lua beállításaidat őrizd meg. Nem kell SQL-migráció: az elosztási mód a meglévő nyeremény JSON mezőben, a tényleges összegek a meglévő jutalomrekordokban szerepelnek. A régi sorsolások teljes nyereményként jelennek meg. A frissítés előtt zárd le az aktív nyereményjátékot.

Frissítés 1.1.4-ről: a teljes resource mappát cseréld, az új config.lua fájlba másold a régi beállításokat, ha szükséges. A webhookok a kizárólag szerveroldalon betöltött config.lua fájlban vannak. A discordapp.com címeket automatikusan discord.com-ra normalizálja. A két naplóhoz külön URL adható meg; üres URL kikapcsolja az adott naplót. Nem kell SQL-migráció.

Frissítés 1.1.7-re: állítsd le a resource-t, töröld a régi mappáját, majd másold be az új resource-t. Nem kell SQL-migráció.

A tesztelt privát v1.1.8 → nyilvános v1.1.8 kiadásnál állítsd le a resource-t, cseréld a teljes mappát, majd a saját beállításaidat másold át az új configba. SQL-módosítás nem szükséges. A nyilvános ZIP-ben szándékosan üres a két webhook URL.
