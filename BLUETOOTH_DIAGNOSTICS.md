# Bluetooth a CRC diagnostika

Tento dokument shrnuje pozorování z provozu Humsienk XDZN BLE BMS na Raspberry Pi 4 s Victron Venus OS. Popisuje pouze zjištěné skutečnosti; příčina přerušovaných chyb CRC nebyla určena.

## Testované prostředí

- BMS: Humsienk XDZN BLE
- Firmware BMS: `HS_12_20004SW10_L141`
- Řídicí jednotka: Raspberry Pi 4 Model B Rev 1.5
- Venus OS: 3.86
- BlueZ: 5.72
- `dbus-serialbattery`: 2.1.20260729dev
- Bluetooth: vestavěný adaptér Raspberry Pi

## Pozorované potíže

V provozních záznamech byly zaznamenány opakované chyby CRC při parsování analogových dat a hlášení:

```text
failed to parse analog data
```

V jednom zaznamenaném průběhu se ovladač po delší době nepodařilo obnovit; log obsahoval hlášení:

```text
Battery did not recover in 1800 s. Exit driver...
```

Následně došlo k opětovnému připojení a živá data BMS byla znovu dostupná.

## Kontrola historických zachycených rámců

U historických zachycených rámců DP140 a DP141 byla provedena dávková kontrola CRC:

| Typ rámce | Správné CRC | Chybné CRC |
|---|---:|---:|
| DP140 | 5 423 | 0 |
| DP141 | 5 418 | 0 |

Výsledek potvrzuje správnost kontroly CRC pro tyto konkrétní historické záznamy. **Nevysvětluje příčinu pozdějších CRC chyb** v provozu a nelze jej zobecnit na všechny rámce nebo všechny podmínky komunikace.

## Stav při pozdější kontrole

Dne 7. 12. 2026 byl v aktuálním logu nalezen větší počet hlášení CRC mismatch. Po posledním zaznamenaném výskytu se komunikace obnovila a ovladač znovu poskytoval živá data. V následující části kontrolovaného logu již další chyby CRC nebyly.

Při následném odečtu D-Bus byla služba připojena a poskytovala mimo jiné napětí, proud, SOC a napětí jednotlivých článků.

## Stav po nasazení V4 (16.–28. 12. 2026)

V4 byla nasazena 16. 12. 2026. Při kontrole 28. 12. bylo potvrzeno, že proces `dbus-serialbattery` běží, instalovaný soubor obsahuje plánování opakovaného připojení a související logiku obnovy a uživatel má ve Venus OS dostupná živá data. Od nasazení V4 uživatel nepozoroval výpadek jejich dostupnosti.

Log služby se naposledy změnil 19. 12. a obsahoval krátké chyby `Broken pipe` a timeout při čtení DP140; následovala zpráva `Battery reconnected`. To dokládá přechodnou chybu a následné obnovení komunikace, nikoli trvalý výpadek. Protože se log po 19. 12. neaktualizoval, nelze z něj potvrdit, zda později nastala další varování.

Dosavadní výsledek V4 je příznivý, ale nejde o dlouhodobě statisticky vyhodnocený test stability.

## Co zůstává neznámé

- Příčina přerušovaných CRC mismatch nebyla určena.
- Není prokázáno, zda jde o rušení, ztrátu nebo poškození BLE přenosu, časování, problém ve firmwaru BMS či jinou příčinu.
- Historická úspěšná kontrola rámců nevylučuje chybu v jiných podmínkách.
- Záznam surových dat byl v aktuální konfiguraci vypnutý (`BMS_CAPTURE_RAW_DATA = False`).

## Bezpečnost a soukromí

V tomto repozitáři nejsou zveřejněny Bluetooth MAC adresy, sériová čísla, osobní identifikátory ani surové záznamy obsahující identifikátory zařízení.

## Závěr

Integrace na popsané sestavě dokáže navázat BLE spojení a poskytovat živá data BMS. Před nasazením V4 byly pozorovány přerušované chyby CRC a nejméně jeden případ ukončení a následného obnovení služby. Po nasazení V4 uživatel nepozoroval výpadek dostupnosti živých dat; log z 19. 12. přesto zachytil přechodné chyby BLE a následné obnovení spojení. Příčina těchto chyb zůstává neobjasněná.
