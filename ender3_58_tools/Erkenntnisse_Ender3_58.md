# Erkenntnisse – Ender-3_58

Betriebserfahrungen mit der Firmware aus Branch `ender3_58`, die nicht in der Config selbst stehen.

## Unterextrusion PLA durch EXTRUDE_MINTEMP (29.12.2026)

**Symptom**
- Viel zu wenig Flow beim Druck mit Cura-Profil „Ender PLA VB“ (Düse 210 °C, Flow 100 %)
- OctoPrint-Terminal zeigt wiederholt `echo: cold extrusion prevented`

**Ursache**
- `EXTRUDE_MINTEMP 210` in `Configuration.h` = Drucktemperatur
- Die Düse schwankt im Druck um ca. ±3 °C (gemessen 211,9–218,3 °C bei Ziel 215 °C; bei Einbrüchen heizt das Hotend mit voller Leistung, `@:127`)
- Jedes Absinken unter 210 °C → Marlin verwirft die E-Bewegung dieses Segments

**Nicht durch das Update 2.0.9.2 → 2.1.2.9 verursacht**
- PID Hotend `M301 P51.51 I8.68 D76.41` und `EXTRUDE_MINTEMP 210` sind in beiden Versionen identisch (EEPROM geprüft)

**Lösung (umgesetzt)**
- Erste Zeile im Cura-Start-G-Code:
  ```
  M302 S180 ; Mindesttemperatur Extrusion 180 °C (Firmware-Standard 210 zu knapp)
  ```
- Kein Neuflashen nötig; `M302` wird nicht im EEPROM gespeichert und gilt daher pro Druck

**Optional später**
- ~~`EXTRUDE_MINTEMP` in `Configuration.h` auf 180 senken~~ → am 30.12.2026 eingetragen, wirkt ab dem nächsten Firmware-Build
- ~~Hotend-PID-Autotune~~ → erledigt am 30.12.2026, siehe unten

## PID-Autotune Hotend und Bett (30.12.2026)

**Neue Werte (per `M500` im EEPROM, mit `M503` geprüft)**

| | vorher (seit 2021) | neu |
|---|---|---|
| Hotend `M301` | P51.51 I8.68 D76.41 | **P36.07 I4.51 D72.13** |
| Bett `M304` | P70.41 I13.72 D240.81 | **P125.71 I23.81 D442.52** |

**Messbedingungen**
- Hotend: `M303 E0 S220 C8 U1`, Bauteillüfter 100 %, Düse leer, 10 mm über dem kalten Bett (220 °C = Mitte zwischen PLA und PETG)
- Bett: `M303 E-1 S65 C8 U1`, Lüfter aus (65 °C = Mitte zwischen PLA und PETG)

**Test (im Stand, ohne Extrusion)**

| Ziel | Ergebnis nach dem Einschwingen |
|---|---|
| Düse 210 °C, Lüfter aus | 209,80–210,24 °C |
| Düse 210 °C, Lüfter 0 → 100 % | kurzer Einbruch auf 209,49 °C, danach 209,83–210,21 °C |
| Düse 235 °C, Lüfter 100 % | Überschwingen bis 237,4 °C, danach ca. ±0,2 bis 0,4 °C |
| Bett 60 °C | 59,72–60,45 °C |

**Offen / zu beachten**
- Kein Probedruck gemacht: Verhalten unter Extrusion ist nicht geprüft
- `M302 S180` im Cura-Start-G-Code bleibt nötig, bis die nächste Firmware geflasht ist (die laufende hat `EXTRUDE_MINTEMP 210`)
- `Configuration.h` und `apply_ender3_58.py` enthalten seit 30.12.2026 die neuen PID-Werte. Die **laufende** Firmware (Commit `610f943483`) hat aber noch die alten als Standard. Dort nach `M502` + `M500` oder einem EEPROM-Reset neu setzen:
  ```
  M301 P36.07 I4.51 D72.13
  M304 P125.71 I23.81 D442.52
  M500
  ```

**Beobachtung: Temperaturanzeige „klebt“ an festen Werten**
- Unter ca. 60 °C bleiben Düse und Bett beim Abkühlen/Aufheizen zeitweise an denselben Werten stehen (z. B. 51,65 / 44,34 / 38,33 / 35,67 °C) und springen dann weiter
- Beide Fühler zeigen dieselben Werte → vermutlich Messelektronik (ADC) des Boards, kein Wackelkontakt
- Bei Drucktemperatur keine Auswirkung auf die Regelung erkennbar

## Vorbereitet für die nächste Firmware (Stand 30.12.2026)

Eingetragen in `Marlin/Configuration.h` und `apply_ender3_58.py`, **noch nicht gebaut und nicht geflasht**:

| Option | laufende Firmware | nächste Firmware |
|---|---|---|
| `DEFAULT_KP / KI / KD` | 51.51 / 8.68 / 76.41 | 36.07 / 4.51 / 72.13 |
| `DEFAULT_BED_KP / KI / KD` | 70.41 / 13.72 / 240.81 | 125.71 / 23.81 / 442.52 |
| `EXTRUDE_MINTEMP` | 210 | 180 |

**Ablauf beim nächsten Mal**
1. Auf dem Mac im Ordner `~/Documents/PlatformIO/Ender3_58_Marlin.nosync` den Branch `ender3_58` aktualisieren (`git pull`)
2. Bauen: `pio run -e STM32F103RC_btt`
3. `M503` sichern, dann per SD-Karte flashen
4. Prüfen: `M503` zeigt die neuen PID-Werte, `M302` (ohne Zusatz) meldet 180 °C als Mindesttemperatur
5. **Erst danach** `M302 S180` aus dem Cura-Start-G-Code löschen (bei Rückkehr zur alten Firmware wieder eintragen)
