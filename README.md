# XDZN-BLE-BMS-VenusOS

**Practical integration guide and documented experience with Humsienk XDZN BLE BMS and Victron Venus OS.**

> Tento repozitář dokumentuje praktickou zkušenost s integrací BMS Humsienk XDZN BLE do Victron Venus OS pomocí existujícího projektu `dbus-serialbattery`. Nejde o nový samostatný ovladač BMS.

## Stav projektu

- Praktické ověření na konkrétní sestavě je popsáno níže.
- Dokumentace rozlišuje ověřené skutečnosti od neověřených předpokladů.
- Původní ovladač je součástí projektu `dbus-serialbattery`; tento repozitář dokumentuje jeho použití a místní úpravy.
- Česká dokumentace je v tomto souboru; anglická verze je v [README.en.md](README.en.md).
- Původní dokumentační text tohoto repozitáře je licencován pod [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE), s výjimkami uvedenými v licenčním souboru.

## Použitý hardware a software

| Položka | Použitá sestava |
|---|---|
| Baterie | Humsienk LiFePO4, 12 V, 300 Ah, přibližně 3850 Wh |
| BMS | XDZN BLE |
| Firmware BMS | `HS_12_20004SW10_L141` (v některých výpisech `HS12_20004SW10_L141`) |
| Řídicí jednotka | Raspberry Pi 4 Model B Rev 1.5 |
| Victron Venus OS | 3.86, build `20261202091740` |
| Bluetooth | BlueZ 5.72 |
| Integrace | `dbus-serialbattery` v2.1.20260729dev |
| Ovladač | `bms/xdzn_ble.py` |

Verze a výsledky uvedené v tomto dokumentu se vztahují ke konkrétní testované sestavě. Nejde o obecnou záruku kompatibility všech verzí Venus OS, BMS nebo firmwaru.

## Navazující projekty a původ

- Integrace `dbus-serialbattery`: https://github.com/mr-manuel/venus-os_dbus-serialbattery
- Zpětné prozkoumání BLE protokolu: https://github.com/qume/wattcycle_ble

Lokální soubor ovladače obsahuje označení XDZN/WattCycle a odkazuje na práci autora `@qume` při reverse engineeringu protokolu. Původní hlavička uvádí jako testovaný hardware WattCycle Mini Smart BMS 314 Ah. Zde popsaná praktická sestava používá baterii Humsienk 300 Ah; jde tedy o zkušenost s dalším zařízením používajícím kompatibilní XDZN BLE komunikaci.

Tento repozitář si nepřisvojuje autorství původního ovladače ani reverse engineeringu protokolu. Poděkování patří autorům a přispěvatelům navazujících projektů.

## Instalace – obecný postup

Instalaci provádějte podle aktuálního návodu upstream projektu. Oficiální instalační skript se získá a spustí příkazy:

```sh
wget -O /tmp/install.sh https://raw.githubusercontent.com/mr-manuel/venus-os_dbus-serialbattery/master/dbus-serialbattery/install.sh
bash /tmp/install.sh
```

Instalační nabídka umožňuje vybrat dostupnou variantu/verzi. **Přesná volba použitá při původní instalaci této testované sestavy nebyla zpětně doložena**, proto ji zde neurčujeme.

Po instalaci nastavte v `/data/apps/dbus-serialbattery/config.ini` příslušné parametry. Příklad s anonymizovanou adresou:

```ini
[DEFAULT]
BLUETOOTH_BMS = Xdzn_Ble <YOUR_BMS_MAC>
BLUETOOTH_USE_USB = False
SERIAL_STARTER_ENABLED = True
GUI_INSTALL_CUSTOMIZATIONS = True
BMS_CAPTURE_RAW_DATA = False
```

- `BLUETOOTH_BMS`: typ BMS a její Bluetooth adresa; dosaďte vlastní adresu.
- `BLUETOOTH_USE_USB = False`: použití vestavěného Bluetooth Raspberry Pi.
- `SERIAL_STARTER_ENABLED = True`: povolení příslušné funkce v konfiguraci.
- `GUI_INSTALL_CUSTOMIZATIONS = True`: instalace úprav uživatelského rozhraní.
- `BMS_CAPTURE_RAW_DATA = False`: záznam surových dat byl v testované konfiguraci vypnutý.

Po změně parametrů Bluetooth postupujte podle aktuální dokumentace upstream projektu; ta pro změny Bluetooth konfigurace uvádí vytvoření služby pomocí:

```sh
/data/apps/dbus-serialbattery/enable.sh
```

Dokumentace upstream projektu také uvádí, že po změně některých parametrů, včetně `BLUETOOTH_BMS` a `BLUETOOTH_USE_USB`, je potřeba restart systému. Řiďte se vždy aktuálním upstream návodem: https://github.com/mr-manuel/venus-os_dbus-serialbattery

**Poznámka:** Výše uvedené příkazy popisují obecný instalační postup. Nejsou tvrzením, že přesně tento postup a konkrétní volba instalační verze byly použity při původním zprovoznění popsané sestavy.

## Ověřený běh služby

Na testované sestavě byla potvrzena existence služby `dbus-blebattery.0` a běžícího procesu:

```text
supervise dbus-blebattery.0
multilog ... /var/log/dbus-blebattery.0
python /data/apps/dbus-serialbattery/dbus-serialbattery.py Xdzn_Ble <REDACTED>
```

Bluetooth adresa je záměrně vynechána.

## Příklad živých dat

Následující hodnoty byly odečteny z D-Bus služby dne **7. 12. 2026**. Jde o jeden okamžitý vzorek, nikoli o trvalé parametry baterie.

| Údaj | Naměřená hodnota |
|---|---:|
| Připojení BMS | Connected |
| SOC | 100 % |
| Napětí baterie | 13,48 V |
| Proud | přibližně 1,8–1,9 A |
| Výkon | 24,26 W |
| Teplota | 12,1 °C |
| Kapacita instalovaná | 300 Ah |
| Kapacita hlášená BMS | 310,6 Ah |
| Počet článků | 4 |
| Nejvyšší napětí článku | 3,373 V |
| Nejnižší napětí článku | 3,368 V |
| Rozdíl článků | 0,005 V |
| Balancování | vypnuto |

Hodnota kapacity hlášená BMS může být odlišná od nominální/instalované kapacity. V uvedeném vzorku byla instalovaná kapacita 300 Ah a hodnota `/Capacity` 310,6 Ah.

## Místní úpravy ovladače

Při porovnání aktuálního souboru `xdzn_ble.py` se zálohou před úpravami byly zjištěny čtyři rozdíly:

1. Výchozí hodnota `self.capacity` změněna z 314,0 na 300,0 Ah.
2. Výchozí hodnota `design_capacity` v `_async_test_connection` změněna z 314,0 na 300,0 Ah.
3. Výchozí hodnota `design_capacity` v `_async_get_settings` změněna z 314,0 na 300,0 Ah.
4. V metodě `_async_refresh_data` byla hodnota zbývající kapacity přiřazena do `self.capacity_remain` místo `self.remaining_capacity`.

První tři změny upravují záložní výchozí hodnotu pro sestavu 300 Ah, pokud BMS neposkytne `design_capacity`. Skutečná kapacita se dále může načítat z dat BMS. Čtvrtá změna sjednocuje název atributu s rozhraním používaným společnou třídou baterie v `dbus-serialbattery`.

Podrobnosti jsou v [CHANGES.md](CHANGES.md).

## Stabilita po nasazení V4

Dne 16. 12. 2026 byla nasazena lokální verze V4 ovladače. Kontrola aktuálního souboru `bms/xdzn_ble.py` dne 28. 12. potvrdila počítadlo neúspěšných připojení, plánování opakovaného připojení, obnovu po chybách komunikace a reset počítadla po úspěšné komunikaci. Potvrzeno bylo také přiřazení zbývající kapacity do `capacity_remain` a výchozí kapacita 300 Ah.

Od nasazení V4 uživatel nepozoroval výpadek dostupnosti živých dat BMS ve Venus OS. Dne 28. 12. 2026 byl proces ovladače spuštěný a živé hodnoty baterie byly ve Venus OS dostupné.

Log služby obsahoval 19. 12. krátké komunikační chyby (Broken pipe a timeout při čtení DP140), po kterých následovala zpráva `Battery reconnected`. Nelze tedy tvrdit, že se nevyskytují žádné přechodné chyby. Log se naposledy změnil 19. 12.; z něj proto nelze vyhodnotit případná pozdější varování. Dosavadní výsledek je příznivý, nejde však o dlouhodobý statistický test stability.

Podrobnosti: [CHANGES.md](CHANGES.md) a [BLUETOOTH_DIAGNOSTICS.md](BLUETOOTH_DIAGNOSTICS.md).

## Bluetooth a CRC diagnostika

V průběhu provozu byly zaznamenány opakované chyby CRC při parsování analogových dat a hlášení `failed to parse analog data`. V jednom zaznamenaném průběhu se ovladač po delší době ukončil hlášením o neobnovení baterie a následně došlo k opětovnému připojení a obnovení živých dat.

Kontrola historických zachycených rámců DP140 a DP141 potvrdila správnost CRC pro tyto konkrétní záznamy. Neurčila však příčinu pozdějších CRC chyb v provozu. Příčina přerušovaných chyb proto zůstává **neobjasněná**.

Další informace: [BLUETOOTH_DIAGNOSTICS.md](BLUETOOTH_DIAGNOSTICS.md).

## Grafické rozhraní

V testované instalaci Venus OS 3.86 byly nalezeny soubory a registrace pluginu GUIv2 pro `dbus-serialbattery`, včetně stránek baterie, napětí článků a nastavení. Je potvrzena přítomnost registračního souboru a zdrojových QML souborů; není tím automaticky prokázáno, že každá stránka byla v konkrétním běhu uživatelského rozhraní skutečně načtena.

## Zálohování a obnova

Podrobný postup kontrol, diagnostiky a cílené obnovy je v [RECOVERY_GUIDE.md](RECOVERY_GUIDE.md). Dne 28. 12. 2026 byla vytvořena a kontrolními součty ověřena doplňková záloha konfigurace po V4. Archiv i rozbalená kopie jsou uloženy na soukromém NASu a Kingston USB. Záloha obsahuje také soukromý `config.ini`, proto není zveřejněna v tomto repozitáři. Podrobnosti a přesné relativní umístění jsou uvedeny v recovery návodu.

Tento repozitář neobsahuje obrazy systému, osobní záložní cesty, síťové adresy, Bluetooth MAC adresu, sériová čísla ani jiné přístupové údaje.

## Známá omezení a neověřené body

- Příčina přerušovaných CRC chyb nebyla určena.
- Přesná volba instalační varianty při původní instalaci nebyla doložena.
- Praktické ověření se vztahuje ke konkrétní sestavě uvedené výše.
- Přítomnost GUIv2 souborů a registrace neprokazuje načtení všech stránek v každém běhu.
- Hodnoty z živého D-Bus vzorku jsou proměnlivé.
- Tento projekt nenahrazuje oficiální dokumentaci Victron ani upstream projektu `dbus-serialbattery`.

## Licence a autorská práva

Původní dokumentační text tohoto repozitáře, pro který má správce repozitáře právo licenci udělit, je dostupný pod licencí [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Tato licence dovoluje sdílení a úpravy, včetně komerčního použití, při uvedení odpovídajícího autorství, odkazu na licenci a označení provedených změn.

**CC BY 4.0 se nevztahuje** na cizí zdrojový kód, upstream projekt `dbus-serialbattery`, jeho ovladač ani na další materiály třetích stran. Ty zůstávají pod vlastními licencemi a podmínkami. Viz [LICENSE](LICENSE).

Původní projekt `dbus-serialbattery` je šířen pod GNU AGPLv3. Při přebírání nebo distribuci jeho zdrojového kódu je nutné dodržet jeho vlastní licenci. Tento repozitář primárně poskytuje dokumentaci a odkazy na upstream zdroje; neobsahuje kopii upstream ovladače.
