# Wolf BWL‑1S und direkter Heizkreis: verifizierte eBUS-Zuordnungen

Stand 8. Dezember 2026. Gilt für die untersuchte BWL‑1S mit direktem Heizkreis und BM‑2, nicht automatisch für CHA/FHA oder andere Softwarestände. [Anlage und Prüfmethode](wolf-anlage.md). Registerkennungen `cc…` beziehen sich, sofern nicht anders angegeben, auf Slave `08`, Lesedienst `5022`, [wolf/08.csv](../ebusd-2.x.x/de/wolf/08.csv). **Belegt** heißt am BM‑2/Bus abgeglichen; **Kandidat** heißt nicht als eigener Messwert oder Schaltzustand ausgeben. Zahlen in diesem Dokument sind Messbeispiele, keine Einstellvorschläge.

## Temperaturen und Hydraulik

| BM‑2-Anzeige | Busquelle | Befund |
|---|---|---|
| Außentemperatur aktuell | `cc0c00`; `broadcast/sollw.aussentemp`; BM‑2 `30→fe/0301`, erstes signiertes Wort `/10` | Belegt. Der MQTT-Name `bwl/aussentemperatur_gemittelt` ist historisch falsch, bleibt aus Kompatibilitätsgründen bestehen. Das JSON-Feld heißt seit 25.1 `Aussentemperatur_gemittelt`. Am 8.12. um 22:36:32, 22:37:31, 22:38:35 CET: −0,1 → −0,2 → −0,1 °C, Broadcast jeweils ebenfalls auf dem entsprechenden Wert. |
| Außentemperatur gemittelt | BM‑2 `35/5022/4bc327` (TN 10179), `SIN/10`; `bm2/aussentemperatur_gemittelt_kandidat.wert` | Einmalig um 22:36:41 CET gelesen: 0,0 °C, am BM‑2 ebenfalls 0,0 °C; aktuell separat ca. −0,1 °C. Keine Dauerabfrage. Referenzziel `85` nicht auf diese Anlage übernehmen. |
| Kessel-Ist / Kessel-Soll | `cc0d00` / `cc0200` | Belegt: 36,0 / 35,5 °C. Kessel-Soll im Heizbetrieb z. B. 35,5 °C, im Standby-Test 5,0 °C, bei WW zeitweise fehlend. |
| Rücklauf-Ist / Rücklauf-Soll | `cc1600` / `cc312a` (roh, `SIN/10`) | Belegt: 30,1 / 30,5 °C; 305→50→305 bei Standby und Rückkehr. Bei WW `0x8000` ↔ `--.-`, also kein Sollwert. |
| Vorlauf-Ist, direkter HK | `280d00` ohne bestätigte Antwort; `cc0d00` nur Kessel-Ist | Kessel-Ist als Näherung im Heizbetrieb brauchbar (z. B. beide 34,8 °C), nicht als eigener HK-Wert. Bei der Ablesung um den Übergang WW→Abtauen fiel der Kessel rasch von 53,9 auf 34,0 °C: kein zeitstabiler Gegenversuch zur Sensoridentität. |
| Vorlauf-Soll, direkter HK | `b80200` ohne bestätigte Antwort; Regler `0507.kesselsolltemp` | 35,56 °C → 35,6 °C passt wiederholt zur Anzeige, auch beim WW-/Abtau-Übergang. Als **Regler-Soll (Näherung)** anzeigen. `broadcast/sollw.kesselsolltemp` kann stattdessen 5 °C melden. |
| Druck / Durchfluss | `cc1a27` / `ccd917` | 1,20 bar / 19,5 l/min exakt im Interview; während des Abtauens auch ca. 0,89–0,94 bar im Mitschnitt. |
| WW Ist / aktuell wirksamer Sollwert | `cc0e00` / `cc1300` (`SIN/10`) | 52,7 °C Ist und 10 °C Soll bei Anzeige **Aus**. Im freigegebenen WW-Betrieb 70 °C Soll. Das ist nicht automatisch der dauerhaft eingestellte Wunschwert. Altes `e40300` lieferte einen Fehlwert statt eines Sollwerts. |
| Zuluft / Verdampfer / Heißgas | `cc5530` / `cc5330` / `cc5730` | −2 / −6 / 61 °C bestätigt; Zuluft ist hier am Außengerät, nicht an der CWL. |
| Kältemittel ICT / Verflüssiger IRT | `cc5930` / `cc5a30`, `SIN/10` | 39 / 31 °C im Interview. Fotos und Archiv belegen separat −12 / −7 °C. IRT vor Vorzeichenkorrektur als 6546,6 °C fehlinterpretiert. |
| Drehzahl Pumpe / Verdichterfrequenz / Ventilatordrehzahl | `cc5727` / `cc6130` / `cc6327` | 100 % / 50 Hz / 500 U/min bestätigt. Beim Abtauen kann der Verdichter bei 55 Hz laufen, während der Ventilator steht. Prozentwert ist weder WP015 noch Pumpen-Ein/Aus. |

## Leistung und Zähler

| Größe | Register | Befund |
|---|---|---|
| Elektrische Leistungsaufnahme WP/EHZ | `cc6530` | 1,6 kW am BM‑2/Bus. Gerätemeldung, kein unabhängiger Stromzähler. |
| Thermische Heizleistung | `cc5c30`, `SIN/10` | 6,9 kW im Heizbetrieb; −1,5 kW beim Abtauen am BM‑2 verifiziert. Separater Ausreißer 23,5 kW bei 0 Hz und 0 kW Aufnahme am WW-Ende ungeklärt; daraus keinen COP ableiten. |
| Thermische Kühlleistung | `cc5b30`, `SIN/10` nach Modellreferenz | 0,0 kW am Display und im Bus, auch beim Abtauen. Nicht-Null-Wert und Skalierung bei aktiver Kühlung nicht geprüft. |
| Angeforderte Geräteleistung | `cc6f01` | 0 % beim Abtauen trotz 55 Hz. Keine elektrische/thermische Istleistung. |
| Wärmemenge Heizen / WW / Kühlung | `cc6f30`+`cc7030` / `cc7a30`+`cc7b30` / `cc7c30`+`cc7d30` | Jeweils Low + 65.536 × High, in kWh. 25.228 / 5.587 / 322 kWh im Interview. High bisher 0. Kühlung in HA aus Rohwörtern gebildet. Keine elektrischen kWh. |
| Verdichterstarts / Verdichterstunden / E-Heizungsstunden | `cc2602` / `cc2a02` / `cc3e2a` | Fotoabgleich 28.781 / 5.917 h / 92 h. `cc2702` als mögliches oberes Wort der Starts nicht belegt (bisher 0). |

HA-Energiedashboard: elektrische **Schätzung** per nativem Integral aus `sensor.ebus_bwl_leistungsaufnahme_wp_ehz` (kW → kWh, Stundenbasis, linksseitige Integration, maximal 1 min zwischen Integrationsschritten; Quelle läuft nach 300 s ohne Update ab). Nicht rückwirkend und nicht mit den thermischen Zählern addieren.

## Zustände und Ausgänge

| Anzeige | Register | Befund |
|---|---|---|
| Betriebsart Heizgerät | `cc6730` | 6 Abtaubetrieb, 8 Warmwasser, 10 Heizen, 15 Standby beobachtet. Keine BM‑2-Heizkreis-Programmwahl. |
| Verdichterstatus | `cc6830` | 3 Standby, 4 Vorspülen, 5 Regelbetrieb, 8 Sperrzeit beobachtet. Code 5 allein heißt nicht, dass der Verdichter dreht. |
| Verdichter läuft (Statuswort) | `cc7930`, Bit 6 (LSB = Bit 0) | 398 von 402 Zeitpaaren (≤12 s) stimmen mit Frequenz >0 Hz überein. Frequenz daneben anzeigen, nicht mit Betriebsart gleichsetzen. |
| 3WUV Heizung/Warmwasser | `cc7930`, Bit 2 | **0 = HZ, 1 = WW** am Display in beiden Richtungen belegt. Rund 22:09 Rohwort 67/HZ; 22:11:44 71/WW nach 1× Warmwasser; 22:16:50 3/HZ beim Übergang zum Abtauen und 0 Hz; danach 67/HZ bei wieder laufendem Verdichter; 22:22:26 wieder 71/WW. Belegt die BM‑2-Anzeige, keine unabhängige physische Stellungsprüfung. |
| Nachtbetrieb | `cc792a` | 0 = Aus, 1 = Ein. 13 Wechsel passend zum BM‑2-Zeitfenster; nicht mit der Leistungsbegrenzung verwechseln. |
| Zubringerpumpe (ZHP) | `cc7930`, Bit 1 | Abgeleiteter Zustand: 7.616/7.616 Paare mit ≤12 s Abstand passend zu Durchfluss >0, darunter neun Nullpaare in zwei Aussetzern. Kein unabhängig gemessener Pumpenlauf. Bit 0 (HKP?) bleibt offen. |
| E-Heizung aktiv | `cc7930`, Bit 5 | Abgeleiteter Zustand: bei einer WW-Ladung Wechsel 71→103 zusammen mit 1,1→7,3 kW elektrischer Aufnahme. Nicht am Ausgang selbst geprüft. `cc7330` war schon vorher 100 statt 0; mögliche Anforderung, keine gemessene Leistung. |
| 3WUV HZ/Kühlung / A1 | offen | Zweites Ventil HZ beim Heizen und Abtauen; A1 Aus (WP003 keine). Keine bitgenaue Zuordnung. |
| Status E-Heizung / ZWE | `cc6930` / `cc6a30` | E-Heizung 11 = AT-Abschaltung und 3 = Standby (bei WW direkt bestätigt); ZWE 1 = Deaktiviert. Das sind keine Schaltzustände. |
| Status PV / Eingang E1 | `cc3f2a` / `cc1627` | PV 1 = Normalbetrieb. E1 geschlossen ↔ Rohwert 2000 (`0x07d0`), Altdekodierung 200,0; keine Temperatur. Offen noch nicht bestätigt. |
| Softwarestand Heizgerät | `cc9a01` `/100` | 210 → 2.10. Separat von eBUS-Scan-Version 4001. |

## Parameter, Warmwasser und offene Prüfungen

- **WP053** `cc142f` = 250 → 25,0 °C Außentemperaturschwelle zur Kühlfreigabe. **WP058** `cc192f` = 1 → aktive Kühlung freigegeben. Beide über Foto und passive Busantwort bestätigt und ohne Polling dekodiert. Freigabe ist kein Kühlbetrieb.
- Fotoeinstellungen (nicht als Buszuordnung belegt): WP010 Spreizung 5 K; WP020 WW-Hysterese 2 K, WP021 Ladezeitbegrenzung Ein, WP022 120 min, WP023 ZWE-Verzögerung 60 min, WP024 WW-Minimum 45 °C; A13/A14 45/70 °C; Schnellheizung Aus; WP090 EHZ für Heizen Ein, WP091 −5 °C, WP094 6 kW. BM‑2 A04 Mittelung 3 h fotografiert, nicht als Einstellung abgefragt.
- **WW ECO:** Laut BWL‑1S-Anleitung 2016, §29.4.3, schließt ECO Zusatzwärme nicht grundsätzlich aus: nach Verzögerung bzw. bei Bedarf an der Verdichtergrenze bis zur Mindesttemperatur. Komfort kann bis WW-Soll nachheizen. Beobachtete ca. 54 °C sind keine nachgewiesene feste ECO-Grenze. „Bereit, keine Ladung“ bei 70 °C Soll und ca. 53,5 °C Ist wurde beobachtet.
- **1× Warmwasser** wurde bewusst am BM‑2 gestartet: Broadcast-Soll 10→70 °C, danach WW-Betrieb und physikalischer Übergang im Heizwasser. Abtauung unterbrach die Ladung, danach lief WW weiter. Das Sinken des Kesselwerts beim Umschalten war kein entsprechender Abfall der Speichertemperatur. Kein eBUS-Schreibbefehl nachgebaut.
- Getrennt offen bleiben die BM‑2-Programmwahl und Statusfelder des direkten Heizkreises, WW-Status/Zeitprogramm und Party-/Urlaub-Timer. Beobachtete Sollwert- oder Betriebsartwechsel ersetzen keinen Readback dieser Zustände. Referenzdateien zu CHA/FHA sind keine Freigabe zum Übernehmen ihrer Kennungen.
- Historische Meldungen **107 Druck HK** und **52 maximale Speicherladezeit** waren als beendet fotografiert. Nicht mit dem ungeklärten Broadcast **E104** gleichsetzen. Bei erneutem 107 oder fallendem Drucktrend fachlich prüfen lassen; aus einem Einzelwert keine Diagnose.
- PV/SG bleibt außerhalb der Steuerung: WP025 war Aus; beobachtete PV-/SG-Status änderten sich auch bei Exportspitzen von 6,65/5,11 kW nicht. Wolf dokumentiert native X1-Kontakte; ein kabel­loser BWL-eBUS-Schreibpfad ist nicht bestätigt. `50` im Wolf-Scan beweist keine GoodWe-Verbindung.

Quellen: Wolf BWL‑1S-Montageanleitung `3064968_201912`, S. 60 (§§26.1–26.2) und S. 85–87 (PV/SG); BWL‑1S-Anleitung 2016 §29.4.3 (ECO); [Community-Referenz](https://github.com/ces1254/wolf_ebusd_config/tree/fc19f0fd5927) für Kandidaten, nicht als alleiniger Nachweis. Beobachtete Codes hier dokumentiert, nicht beobachtete Codes nur mit getrenntem Handbuchbeleg anzeigen.
