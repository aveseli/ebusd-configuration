# Wolf-Anlage: Konfigurationsstand und Betriebsgrenzen

Stand 8. Dezember 2026. Zuordnung für diese konkrete Anlage; keine allgemeine Installationsanleitung. Details: [BWL‑1S und direkter Heizkreis](wolf-bwl-1s.md), [BM‑2 und CWL](wolf-bm2-cwl.md).

| Gerät | eBUS | Live-Definition unter `ebusd-2.x.x/de` |
|---|---|---|
| Wolf BWL‑1S, nicht CHA | `03` Master, `08` Slave, Scan SW4001 | [`wolf/08.csv`](../ebusd-2.x.x/de/wolf/08.csv), Circuit `bwl` |
| Wolf BM‑2 | `30` Master, `35` Slave, SW0204/HW0100 | [`wolf/35.csv`](../ebusd-2.x.x/de/wolf/35.csv), Circuit `bm2` |
| CWL‑T 300 Excellent | `77` Master, `7c` Slave, ENCON; nicht `3c` | [`encon/7c.csv`](../ebusd-2.x.x/de/encon/7c.csv), Circuit `cwl` |
| Wolf Solar | `50` | Unverändert; kein Beleg für eine Kopplung an den PV-Wechselrichter |

## Konfiguration und Betrieb

- `9826d1a`: `kwl`→`cwl`, 61 Lese- und 14 Schreibdefinitionen, vier bestehende Polls, 17 deaktivierte Definitionen bleiben deaktiviert. `936660d`: BWL-Namen, Telemetrie und BM‑2-Definitionen. Neue Namen: deutsche ASCII-`snake_case`; gleiche Namen für echte Lese-/Schreibpaare, getrennte Namen für Aktion und Status. Ungeprüfte Dekodierung kennzeichnen, nicht allein durch Umbenennung aktivieren.
- Die gezeigten CSVs sind gegen **ebusd 25.1** geprüft. Für ARMv6/Buster gibt es das MQTT-Release-Paket `ebusd-25.1_armv6l-buser_mqtt1.deb`; der Name enthält tatsächlich `buser`. Das ARMv6-Paket ohne `_mqtt1` enthält kein MQTT. Die serielle Empfangsseite mit `/dev/ttyebus` v1.8 ist live geprüft. Ein Treiber-/Kernelupgrade ist davon unabhängig. Die Konfigurationsquelle bleibt der oben genannte CSV-Baum, nicht `latest` oder das Standard-CDN.
- 25.1 akzeptiert keine mit einer Ziffer beginnenden BWL-Rohmeldungs- und Feldnamen und keine Leerzeichen in Feldnamen. Die angepassten Rohmeldungen tragen `roh_`; die bestehende Nachricht `aussentemperatur_gemittelt` liefert nun das Feld `Aussentemperatur_gemittelt`. Register, Skalierung und Poll-Prioritäten blieben unverändert. MQTT-Verbraucher müssen die neuen Namen verwenden; in HA bleiben Discovery-Topics, Unique IDs und Entity-IDs gleich.
- HA verwendet MQTT JSON unter `ebusd/<circuit>/<name>`. Bestehende Entity-IDs und JSON-Felder nicht nebenbei ändern; beispielsweise bleiben die alten Leistungs-, WW- und Ventilator-IDs bestehen. Die native HA-`ebusd`-Integration des geprüften Stands ersetzt diese Wolf-Abbildung nicht. Diagnose ist read-only und von Overview und Wandtablet getrennt.
- Keine globale MQTT-Retention für Messwerte aktivieren. Discovery-Konfiguration darf gespeichert werden, das macht Messwerte nicht frisch. Alte retained CWL-Kommandos nicht ohne gesonderte Freigabe löschen bzw. erneut veröffentlichen. Bei geplantem Daemon-Neustart mögliche Wiederzustellung vorab prüfen. Home Assistant fragt derzeit nur den WW-Sollwert gezielt auf Start und alle 15 min per nicht-retained `/get` ab; keine neue regelmäßige Heizungs- oder BM‑2-Abfrage.
- Vor CSV-Deployment Baseline sichern, Parser-Dump mit der Live-Version und richtigen Scan-ID vergleichen; nach `reload` Signal, Gerätezuordnung, Definitionen und vier bestehende Polls gegenprüfen. `reload` hält den Prozess, leert aber Scan-/Wertcache; vorübergehende `35`/`7c`-Timeouts traten auf und erholten sich. `find -d` ist Cachebeobachtung; `read -f` ist eine aktive Abfrage. In 21.1 sendet auch `read -h` für eine unbekannte Definition nicht: `ERR: element not found` lokal, keine Busantwort. Kein `--enablehex` oder `--enabledefine` zur Umgehung einschalten.

## Belege und Auswertung

1. Der passive OMV-Mitschnitt hört auf `listen -u -N` und `ebusd/#`, veröffentlicht nichts und löst keine Reads aus. JSONL mit UTC für MQTT, dekodierte und rohe Listener-Daten, Ereignisse; Status mit Zeitstempeln/Verbindungszustand. Rotation: aktueller UTC-Tag plus 13 vorherige, ältere Tagesdateien komprimiert. Bekannte Listener-Meldungen sind oft dekodiert statt als Rohtelegramm enthalten: kein vollständiger Wire-Dump.
2. Abgleich am 8.12.: 94 unterschiedliche BM‑2-Fotos aus vier Archiven; EXIF CET berücksichtigen, nicht die um ca. 2–3 min abweichende BM‑2-Uhr. Danach Interview mit zeitnahen Ablesungen sowie beobachteter Umschaltung HZ→WW→Abtauen→WW. Zeitpaare sind asynchron; Gleichstand allein ist kein Nachweis für denselben Kanal. Bestätigte Zustände, Modellreferenzen und offene Kandidaten getrennt führen.
3. Erster passiver Auszug (15:14–19:44 CET): 12.474 Listener- und 28.844 MQTT-Zeilen, 101 MQTT-Topics. Vier vollständige Abtauungen von ca. 4–6 min und eine beginnende; eine ca. 47 min lange WW-Ladung (42,9→53,4 °C, danach 54,1 °C). In dem Fenster thermische Zähler +17 kWh Heizen/+3 kWh WW; Aufnahme 0–2,4 kW, Verdichter 0–90 Hz, E-Heizungsstunden unverändert bei 92 h. Der auffällige 23,5-kW-Einzelwert ist nicht als reale Leistung bestätigt.
4. Rohdaten, private Fotos, Logs, ACLs und Anmeldedaten bleiben außerhalb dieses Git-Repos. Hier stehen nur reproduzierbare Zuordnungen, verdichtete Belege und die offenen Grenzen. Weitere aktive Lesetests separat freigeben; Heizungsparameter nicht zum Erzwingen einer Gegenprobe ändern.
