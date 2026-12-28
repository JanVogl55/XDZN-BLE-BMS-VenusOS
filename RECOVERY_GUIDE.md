# Návod obnovy Venus OS a integrace Humsienk XDZN BLE BMS

**Raspberry Pi 4 • Victron Venus OS 3.86 • dbus-serialbattery • ovladač V4**  
Aktualizováno: 28. 12. 2026

Tento návod vychází z původního interního dokumentu „Venus OS – obnova BMS a kontrolní seznam“ ze 6. 12. 2026 a z následného ověření verze V4 dne 28. 12. 2026.

## 1. Důležité zásady

- Po aktualizaci nebo poruše nejprve diagnostikujte. Nic automaticky nepřeinstalovávejte, nemažte ani nepřepisujte.
- Obnovujte pouze tu část, u které je prokázáno poškození nebo chybějící soubory.
- Před každým přepsáním vytvořte kopii aktuálního stavu.
- Nikdy nerozbalujte celý starý archiv přes novější instalaci Venus OS.
- Nikdy neobnovujte adresáře `merged` ani `work` overlay-fs.
- Staré QML soubory a šablony overlay-fs nejprve porovnejte s aktuální verzí Venus OS.
- Kompletní obraz microSD přepisuje celý cílový disk. Před zápisem ověřte cílové zařízení.
- Tento postup obnovy nebyl jako celek prakticky otestován. Je to dokumentovaný plán, ne záruka obnovitelnosti.

Veřejná dokumentace záměrně neobsahuje Bluetooth MAC adresu, sériová čísla, interní IP adresy ani přihlašovací údaje. Soukromé kopie konfigurace uchovávejte pouze na zabezpečeném úložišti.

## 2. Testovaná sestava

| Položka | Stav |
|---|---|
| Řídicí jednotka | Raspberry Pi 4 Model B Rev 1.5 |
| Systém | Victron Venus OS 3.86 |
| BMS | Humsienk XDZN BLE |
| Firmware BMS | `HS_12_20004SW10_L141` |
| Integrace | `dbus-serialbattery` v2.1.20260729dev |
| Ovladač | `bms/xdzn_ble.py`, lokální verze V4 |
| Bluetooth | BlueZ 5.72 |
| Aplikace | `/data/apps/dbus-serialbattery` |
| Overlay | `/data/apps/overlay-fs` |

## 3. Co bylo ověřeno po nasazení V4

V4 byla nasazena 16. 12. 2026. Dne 28. 12. 2026 bylo ověřeno:

- proces `dbus-serialbattery` běží,
- instalovaný soubor obsahuje plánované opakované připojování a logiku obnovy po chybách komunikace,
- živá data BMS jsou ve Venus OS dostupná,
- uživatel od nasazení V4 nepozoroval výpadek dostupnosti živých dat.

Log služby obsahoval 19. 12. krátké chyby Broken pipe a timeout při čtení DP140, po kterých následovala zpráva `Battery reconnected`. Log se naposledy změnil 19. 12.; proto z něj nelze hodnotit pozdější četnost chyb. Příčina přechodných BLE/CRC chyb zůstává neobjasněná.

## 4. Inventář dříve zaznamenaných záloh

Následující položky byly uvedeny v interním kontrolním dokumentu ze 6. 12. 2026. Jejich současnou dostupnost ani obsah po nasazení V4 jsme tímto dokumentem znovu neověřili.

| Umístění | Zaznamenaná záloha | Poznámka |
|---|---|---|
| NAS na Orange Pi | `VenusOS-BMS-doplnkova-zaloha-2026-12-04.tar.gz`, přibližně 60 MB | Archiv byl 6. 12. ověřen příkazem `tar -tzf`; obsahoval startovací soubory, overlay-fs, vlastní QML a dbus-serialbattery |
| NAS – obrazy systému | `VenusOS-final.img`, přibližně 29 GB | Obraz odpovídal stavu z 27. 11. 2026, tedy době před V4 |
| NAS – další obrazy | `VenusOS-po-oprave.img` a `VenusOS-pred-opravou.img` | Starší obrazy z opravy microSD |
| NAS – záloha ovladače | dvě kopie `xdzn_ble.py` z 6. 12. 2026 | Před nasazením V4; nelze je považovat za zálohu V4 |
| Kingston USB | dvě kopie `xdzn_ble.py` z 6. 12. 2026 | Podle tehdejšího dokumentu byly na USB uloženy; aktuální dostupnost neověřena |
| Raspberry Pi 4 | aktuální `/data/apps/dbus-serialbattery/bms/xdzn_ble.py` | Dne 28. 12. ověřen obsah odpovídající V4 |

**Důležité:** zálohy ovladače z 6. 12. a doplňkový archiv z 4. 12. předcházejí nasazení V4 dne 16. 12. 2026. Jsou užitečné jako starší záchytný bod, ale nejsou náhradou aktuální zálohy V4. Obraz `VenusOS-final.img` je ještě starší a při obnově vrací celý systém do stavu z 27. 11. 2026.

## 5. Kontrola po aktualizaci nebo restartu

Před kontrolou nic nepřepisujte.

### A. Ověřit verzi systému

```sh
cat /etc/os-release
```

Zaznamenejte také verzi Venus OS z jeho uživatelského rozhraní.

### B. Ověřit overlay-fs

```sh
cat /data/apps/overlay-fs/startup.log
mount | grep -E 'OL_|overlay|service-templates|/gui '
cat /data/apps/overlay-fs/overlay-fs.conf
```

Zkontrolujte také časný start:

```sh
cat /data/rcS.local
```

Očekává se, že `/data/rcS.local` spouští `/data/apps/overlay-fs/enable.sh`. Porovnejte skutečný obsah se zálohou; nepřidávejte ani nemažte řádky naslepo.

### C. Ověřit start dbus-serialbattery

```sh
cat /data/rc.local
tail -n 40 /data/apps/dbus-serialbattery/startup.log
ps | grep -E 'dbus-blebattery|dbus-serialbattery|bluetoothd'
```

V původní konfiguraci byl v `/data/rc.local` použit startovací příkaz:

```sh
bash /data/apps/dbus-serialbattery/enable.sh --boot > /data/apps/dbus-serialbattery/startup.log 2>&1 &
```

Skutečný soubor `/data/rc.local` může obsahovat i další příkazy. Zachovejte je.

Poznámka z kontroly 28. 12. 2026: příkaz `sv` v daném shellu nebyl dostupný. Proces se ověřil přes `ps`; proto se nespoléhejte na příkaz `sv status`.

### D. Ověřit BLE log

```sh
tail -n 40 /var/log/dbus-blebattery.0/current
```

Pro stručný výpis posledních varování:

```sh
grep -E 'WARNING|ERROR|reconnect|reconnected' /var/log/dbus-blebattery.0/current | tail -n 20
```

Zkontrolujte také čas poslední změny logu:

```sh
stat -c '%y %s' /var/log/dbus-blebattery.0/current
```

Starý čas změny logu sám o sobě neprokazuje výpadek. Při kontrole 28. 12. log končil záznamem z 19. 12., ale živá data byla ve Venus OS dostupná.

### E. Ověřit živá data

Ve Venus OS otevřete seznam zařízení a stránku baterie. Ověřte:

- zda jsou hodnoty napětí, proudu a SOC dostupné,
- zda jsou dostupná napětí všech čtyř článků,
- zda se hodnoty v čase mění podle skutečného stavu baterie.

Samotná existence procesu nestačí. Rozhodující je dostupnost a aktualizace živých dat.

## 6. Postup obnovy podle typu závady

Obnovujte jen po diagnostice a před každým zásahem uložte aktuální soubory stranou.

### A. Overlay-fs není aktivní

1. Ověřte existenci `/data/apps/overlay-fs/enable.sh`, `overlay-fs.conf`, adresářů `upper` a `/data/rcS.local`.
2. Prohlédněte `startup.log` a aktivní mounty.
3. Porovnejte soubory se zálohou.
4. Nespouštějte `enable.sh` opakovaně bez vyhodnocení logu a mountů.

### B. Chybí nebo je poškozen dbus-serialbattery

1. Ověřte adresář `/data/apps/dbus-serialbattery`, `config.ini`, soubory ovladače a `startup.log`.
2. Před obnovou uložte současný adresář bokem.
3. Porovnejte obsah s doplňkovým archivem a samostatnou zálohou.
4. Obnovte pouze chybějící nebo poškozené soubory.
5. Soukromou konfiguraci `config.ini` obnovujte opatrně; musí obsahovat správný typ BMS a lokální Bluetooth adresu. Nikdy ji nezveřejňujte.
6. Po opravě ověřte start procesu a živá data.

**Pozor na verzi ovladače:** kopie z 6. 12. 2026 jsou starší než V4. Pro návrat na V4 použijte až novou zálohu vytvořenou z ověřeného aktuálního souboru po 16. 12. 2026. Nepřepisujte V4 starší kopií jen proto, že má v názvu „funkcni“.

### C. Chybí vlastní změny overlay-fs

Z archivu obnovujte cíleně jen odpovídající soubory pod:

- `data/apps/overlay-fs/data/gui/upper`
- `data/apps/overlay-fs/data/service-templates/upper`

Neobnovujte `merged` ani `work`. Staré QML soubory nejprve porovnejte s verzí Venus OS, kterou právě používáte.

### D. Změnilo se startování

Porovnejte `/data/rcS.local` a `/data/rc.local` se zálohou. Před úpravou uložte aktuální kopie a zachovejte další příkazy, které mohla přidat novější verze systému nebo uživatel.

### E. Systém je vážně poškozen

Jako krajní možnost lze zvážit obnovení kompletního obrazu microSD. Obraz `VenusOS-final.img` zaznamenaný v inventáři pochází z 27. 11. 2026 a neobsahuje pozdější V4. Jeho zápis přepíše celý cílový disk a vrátí systém do staršího stavu.

Obraz zapisujte pouze na správně identifikovanou microSD, mimo běžící Raspberry Pi. Po obnovení bude nutné znovu provést aktualizace a obnovit novější integraci podle ověřených záloh.

## 7. Doplňková záloha V4 – 28. 12. 2026

Po nasazení a provozním ověření V4 byla dne 28. 12. 2026 vytvořena doplňková záloha aktuální konfigurace Raspberry Pi 4. Záloha obsahuje zejména:

- aktivní ovladač `dbus-serialbattery/bms/xdzn_ble.py` (V4),
- soukromý `dbus-serialbattery/config.ini`,
- startovací soubory `rcS.local` a `rc.local`,
- soubory konfigurace a startu `dbus-serialbattery`,
- konfiguraci a vlastní změny `overlay-fs`, včetně relevantních souborů `upper`,
- adresář `SetupHelper`.

Pracovní adresáře overlay-fs `merged` a `work` do zálohy zahrnuty nejsou.

### Umístění kopií

Záloha je uložena na dvou soukromých úložištích:

1. **Kingston USB** – v adresáři `Zaloha-VenusOS/V4-doplnkova-zaloha-2026-12-28/`.
2. **NAS na Orange Pi** – v adresáři `Zaloha-VenusOS/V4-doplnkova-zaloha-2026-12-28/`.

Na obou úložištích je také archiv `V4-doplnkova-zaloha-2026-12-28.tar.gz`. Na NASu je archiv navíc rozbalen do stejnojmenného adresáře.

### Ověření integrity

- Archiv na Kingston USB a archiv na NAS mají shodný SHA-256:
  `936c1176f5cad11a11f5181493af408ea9c1fbfbfbaf36041a02e9b14ffb1508`.
- Archiv byl otestován příkazem `tar -tzf` a byl čitelný.
- Po rozbalení na NAS byly všechny soubory ověřeny příkazem `sha256sum -c SHA256SUMS.txt`; všechny kontroly skončily výsledkem `OK`.

Soubor `config.ini` obsahuje soukromé nastavení a je uložen pouze na těchto privátních úložištích. **Není součástí veřejného repozitáře.** Veřejná dokumentace neuvádí interní síťové adresy, Bluetooth MAC adresu ani přístupové údaje.

Tato sada představuje ověřenou doplňkovou zálohu konfigurace po V4. Nejde o nový kompletní obraz microSD a úplná obnova systému z této sady nebyla prakticky otestována.

## 8. Záznam obnovy

Při každé aktualizaci nebo obnově zaznamenejte datum, verzi Venus OS, verzi ovladače, provedené kroky a výsledek ověření živých dat.

---

**Stav dokumentu:** aktualizováno 28. 12. 2026. V4 je provozně ověřena kontrolou běžícího procesu a živých dat. Úplná obnova systému ani obnova z jednotlivých záloh nebyla prakticky otestována.
