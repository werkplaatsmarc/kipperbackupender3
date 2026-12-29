# kipperbackupender3

Dit is de backup van de Klipper instellingen van mijn eigen Ender 3.

**Neem deze bestanden niet zomaar over.** Elke printer is anders, en verkeerde instellingen kunnen je printer beschadigen.

## Wat staat er in deze repository

| Bestand | Wat het is |
|---|---|
| `printer_data/config/printer.cfg` | De hoofdconfiguratie van de printer. Hierin staan de pinnen, motoren, temperaturen en de instellingen voor de assen en de extruder. |
| `printer_data/config/marcos.cfg` | Eigen G-code macro's, zoals `START_PRINT`, `PREHEAT_PLA`, `PREHEAT_PETG`, `BED_MESH` en `NOZZLE_CHANGE`. |
| `printer_data/config/moonraker.conf` | De instellingen van Moonraker, de koppeling tussen Klipper en de webinterface. Ook de update-instellingen staan hierin. |
| `printer_data/config/moonraker.conf.backup` | Een oudere versie van `moonraker.conf` met extra update-instellingen voor Crowsnest, Timelapse en KlipperScreen. |
| `printer_data/config/crowsnest.conf` | De instellingen van de camera. |
| `printer_data/config/KlipperScreen.conf` | De instellingen van het KlipperScreen-scherm op de printer. |

## Hardware

- Ender 3 met een BIGTREETECH SKR Mini E3 V3 als hoofdbord
- BIGTREETECH CB1 als computer waarop Klipper draait
- Klipper als firmware, met Moonraker en Mainsail als webinterface
- Camera via Crowsnest
- KlipperScreen op het scherm

## Hoe de backup werkt

De backup gebruikt het script Klipper-Backup van Staubgeborener, dat via KIAUH is geïnstalleerd. Het script maakt op deze momenten een backup naar GitHub.

- Na een belangrijke wijziging aan de configuratie
- Bij elke herstart van de printer
- Elke 4 uur, als die optionele taak aanstaat
- Handmatig, via de knop Klipper Backup in het tabblad Machine van Mainsail

Onderaan `KlipperScreen.conf` staat een stuk dat KlipperScreen zelf aanmaakt.

## Wat niet in deze repository staat

Wachtwoorden, GitHub-tokens en andere geheimen staan bewust niet in deze repository. De `.gitignore` sluit de bestanden `secrets.conf` en `.env` uit. Ook logbestanden, CSV-bestanden, zip-bestanden en tijdelijke bestanden worden niet meegenomen.

## Configuratie terugzetten

Hoe je een backup terugzet na een crash, zie je in de video vanaf 09:32. De pinnen in `printer.cfg` zijn voor de SKR Mini E3 V3 en passen niet op een ander bord.

## Video's en uitleg

- Video over backups en updates in de Klipper-serie: https://youtu.be/s4ICSJQda-I
- Geschreven handleiding: https://www.werkplaatsmarc.be/klipper-updates.html
- Het backupscript: https://github.com/Staubgeborener/klipper-backup
