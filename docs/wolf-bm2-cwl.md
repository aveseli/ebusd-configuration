# BM‑2 und CWL: Bedienung und bestätigte Rückmeldungen

Stand 8. Dezember 2026. [Anlage und Prüfmethode](wolf-anlage.md). Die CWL-Stufe wird vom **BM‑2** vorgegeben; die tatsächliche CWL-Stufe ist ein eigener Messwert. Kein Luftmengen-Workaround, keine Simulation und keine konkurrierende Zeitsteuerung.

## Grundprogramm, Anforderung und Ist-Stufe

| Größe | Quelle | Befund |
|---|---|---|
| BM‑2-Programm | `35/5022`, TN 10127, `478f27` | 1 Automatik, 2 reduzierte Lüftung, 3 Nennlüftung jeweils mit frischer Rücklesung bestätigt. 4 dauerhafter Feuchteschutz nur Referenz. |
| BM‑2-Anforderung | TN 10180 | Im Automatik-Test Nachfragecode 8 („Automatik aus“), obwohl Reduziert weiter angefordert wurde. Keine CWL-Ist-Aussage aus diesem Test. |
| CWL-Befehl | BM‑2→`7c`, `40a1`, `lueftungsstufe_setzen` | Befehle sind von der Ist-Stufe zu trennen. |
| CWL-Ist | `cwl/lueftungsstufe_ist` | 0 Feuchteschutz, 1 Reduziert, 2 Normal, 3 Intensiv. Andere Nummerierung als beim BM‑2-Programm. Bestätigter Wechsel zwischen Normal und Reduziert, ca. 38/22 s nach HA-Umschaltung. |

Die Stufe‑1-Luftmenge (`stufe_1_volumenstrom_soll`) verändert **nicht** das Programm. Im Test 140→140, 210→180 (Begrenzung), 100→100 m³/h, bei weiterhin Reduziert. Historischer Fan und seine Automationen bleiben erhalten, sind aber kein Nachweis für eine BM‑2-Umschaltung. In der späteren Fotoreihe wechselten Befehle Normal→Intensiv→Normal→Reduziert; belegt wurden auf CWL-Seite tatsächlich Normal und Reduziert. Kurz ca. 165/177 m³/h, danach 100/101 m³/h; kein bestätigter Ist-Zustand Intensiv oder Feuchteschutz in dieser Reihe.

## Geräteverwaltete Zeitmodi

- **Intensiv** (TN 10166–10170) und **Feuchteschutz** (TN 10171–10175) haben getrennte Aktiv-, Start- und Endfelder. Beide Flags können gleichzeitig gesetzt sein, Intensiv hat Vorrang. Ein Wechsel des Grundprogramms beendet das Zeitfenster nicht. Für die HA-Bedienung **15/30/60/180 min** wird die Ablaufzeit am Gerät geführt, nicht per HA-Timer.
- Ablauf: Gerätezeit (TN 10160/10161) und Aktivflags prüfen. Aktivieren, natives Fenster samt Start/Ende frisch bestätigen, dann nur das Ende verkürzen und erneut lesen. Nie ein bereits kürzeres Fenster verlängern. Bei Datumssprung Uhrzeit vor Datum; nur einen bestätigten partiellen Zustand gezielt korrigieren. BM‑2-Uhr wich im Test einige Minuten ab; ein Test wurde deshalb vor dem Schreiben abgebrochen. Verkürzung über Mitternacht und natürliche Rückkehr zum Grundprogramm wurden in beiden Modi bestätigt.
- **Zeitmodus beenden** ist bei bereits inaktivem Modus ein No-op (auch live geprüft). Bei Überlappung bzw. nicht eindeutiger Rücklesung nicht blind schreiben oder wiederholen; aktives Ende per HA-Schaltfläche steht als gesonderte Abnahme aus. Geräte-ACK bzw. `ERR: read timeout` sind weder Nachweis für Erfolg noch für Misserfolg. Ausschlaggebend ist das frisch gelesene Ergebnis; Schreibwirkung trotz Timeout wurde beobachtet.

## HA und Zugriff

Separates Dashboard **BM‑2 Lüftung**, mit tatsächlichen Grundmodi/Timern und getrenntem CWL-Ist. HA verwendet einen authentifizierten TCP-Zugang mit Rolle `bm2ha`, feste benannte Schreiboperationen und exklusiven Controller-Lock. Anonym sind die BM‑2-Schreibdefinitionen nicht verfügbar. Keine Rohschreibschnittstelle, keine retained Steuerbefehle und keine automatische Zeitmodus-Steuerung. ACL, Authentifizierungsdaten und HA-spezifische Dateien gehören nicht in dieses CSV-Repo.

## Weitere Beobachtungen

Stufen-Luftmengen fotografiert: 0/100/180/250 m³/h. Bypass Auto 22 °C/2 K, während der Probe geschlossen; Vor-/Nachheizung deaktiviert. CO₂-/Feuchteanzeigen mit 0 sind keine brauchbaren Messwerte. `4050`-Indizes `34`–`3b` sind allenfalls Kandidaten für vier 400/1200-ppm-Grenzwertpaare, nicht für aktuelle CO₂-Messungen. Intermittierende Timeouts der vier vorhandenen Luftmengen-Polls und E104 bleiben offen. Kein Grund, zusätzliche Schreibwege oder alternative Stufensteuerung zu aktivieren.

Referenz: [Wolf BM‑2 Community-Konfiguration](https://github.com/stepper-ghost/Wolf-cbg2-ebus-/tree/420e2383dafc); abweichende Modelle, Adressen und die erste ID-Komponente nicht ungeprüft übernehmen.
