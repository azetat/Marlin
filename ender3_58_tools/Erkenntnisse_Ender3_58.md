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
- `EXTRUDE_MINTEMP` in `Configuration.h` auf 180 senken (beim nächsten Firmware-Build)
- Hotend-PID-Autotune: `M303 E0 S210 C8 U1`, danach `M500`
