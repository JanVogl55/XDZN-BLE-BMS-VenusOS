# Místní změny ovladače XDZN BLE

Tento soubor popisuje rozdíly zjištěné porovnáním lokálního souboru `bms/xdzn_ble.py` se zálohou `xdzn_ble.py.pred_zmenou` z 28. 11. 2026.

Nejde o nový ovladač. Základem je ovladač dodaný projektem [dbus-serialbattery](https://github.com/mr-manuel/venus-os_dbus-serialbattery).

## Zjištěné čtyři rozdíly

| Část | Původní hodnota | Lokální změna |
|---|---|---|
| Konstruktor, `self.capacity` | `314.0` | `300.0` |
| `_async_test_connection`, výchozí `design_capacity` | `314.0` | `300.0` |
| `_async_get_settings`, výchozí `design_capacity` | `314.0` | `300.0` |
| `_async_refresh_data` | `self.remaining_capacity = analog["remaining_capacity"]` | `self.capacity_remain = analog["remaining_capacity"]` |

## Vysvětlení

### Výchozí kapacita 300 Ah

První tři změny upravují záložní hodnotu z 314 Ah na 300 Ah, což odpovídá nominální kapacitě použité baterie Humsienk. Jde o výchozí hodnotu pro případ, že BMS neposkytne `design_capacity`. Neznamená to, že skutečná naměřená kapacita musí být vždy 300 Ah.

Ovladač dále načítá kapacitní údaje z dat BMS. V jednom živém vzorku z 7. 12. 2026 byla instalovaná kapacita hlášena jako 300 Ah, zatímco hodnota `/Capacity` byla 310,6 Ah.

### Atribut zbývající kapacity

Čtvrtá změna přiřazuje hodnotu do `self.capacity_remain`, což je atribut používaný společnou třídou baterie v projektu `dbus-serialbattery`.

V ověřené společné implementaci metoda `get_capacity_remain()` vrací `capacity_remain`, pokud není aktivní výpočet SOC a hodnota je dostupná. Výchozí nastavení `SOC_CALCULATION` bylo v testované konfiguraci vypnuté. Změna tedy sjednocuje přiřazení s očekávaným rozhraním společného kódu; není to popis nového algoritmu výpočtu kapacity.

## Rozsah ověření

- Čtyři rozdíly byly zjištěny přímým porovnáním lokálního souboru se zálohou před úpravami.
- Běh služby a živá data BMS byly následně ověřeny na konkrétní sestavě uvedené v README.
- Tento dokument neobsahuje kopii celého ovladače. Pro aktuální zdrojový kód a licenční podmínky navštivte upstream repozitář.
- Při přebírání nebo distribuci upraveného zdrojového kódu je nutné dodržet licenci upstream projektu (GNU AGPLv3).

## Původ a poděkování

Ovladač XDZN/WattCycle BLE je součástí upstream projektu `dbus-serialbattery`. Hlavička lokálního souboru odkazuje na `@qume` jako autora reverse engineeringu BLE protokolu. Původní hlavička uvádí jako testované zařízení WattCycle Mini Smart BMS 314 Ah. Zde popsaná sestava používá Humsienk 300 Ah.


## Verze V4 – obnova BLE komunikace (nasazena 16. 12. 2026)

V4 rozšířila lokální úpravy o odolnější obnovu BLE spojení. Kontrola instalovaného souboru dne 28. 12. 2026 potvrdila:

- počítadlo neúspěšných pokusů `_reconnect_failures`,
- plánování opakovaného připojení pomocí `_schedule_reconnect()`,
- vyvolání obnovy spojení při chybách komunikace,
- vynulování počítadla po úspěšné komunikaci,
- zacházení s opakovanými chybami při čtení dat BMS.

### Dosavadní provozní výsledek

Od nasazení V4 dne 16. 12. 2026 uživatel nepozoroval výpadek dostupnosti živých dat ve Venus OS. Dne 28. 12. byl proces ovladače spuštěný a živá data byla dostupná.

Log zaznamenal 19. 12. krátké chyby BLE (Broken pipe a timeout DP140), po kterých následovalo `Battery reconnected`. Komunikace se v tomto zaznamenaném případě obnovila; nelze ale tvrdit, že od nasazení nenastala žádná přechodná chyba. Log se naposledy změnil 19. 12., takže z něj nelze vyhodnotit případná pozdější varování. Jde o průběžné pozorování, nikoli dlouhodobý test stability.
