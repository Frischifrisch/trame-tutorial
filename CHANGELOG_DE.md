# Changelog (Deutsch)

## Neue Funktionen

- **Modellauswahl `auto`**: Copilot wählt automatisch das beste verfügbare Modell für jede Sitzung aus.
- **`--print-debug-info`-Flag**: Zeigt Version, Terminal-Fähigkeiten und Umgebungsvariablen an.
- **Nutzungswarnungen**: Warnhinweise bei Erreichen von 75 % und 90 % des wöchentlichen Kontingents.
- **Dateianhänge**: Unterstützte Dokumentdateien können an Prompts angehängt werden, damit der Agent sie liest und verarbeitet.
- **`--connect`-Flag**: Direkte Verbindung zu einer Remote-Sitzung per ID.

## Fehlerbehebungen

- `/feedback` speichert das Bundle im TEMP-Verzeichnis, wenn das Arbeitsverzeichnis nicht beschreibbar ist.
- `copilot login --host` authentifiziert nun korrekt bei GitHub Enterprise Cloud (GHE)-Instanzen.
- Datum und Uhrzeit im Agenten-Kontext enthalten jetzt den lokalen Zeitzonen-Offset.
- Der Terminal-Fortschrittsindikator bleibt sichtbar, während der Agent denkt.
- Die Statuszeile zeigt nach `/clear` keine verstreuten Unicode-Zeichen mehr in Terminals wie Neovim.
- Rewind funktioniert nach der Verwendung von `/cd` zum Verzeichniswechsel wieder korrekt.
- Mehrzeilige Eingaben bleiben bei der Verwendung von `/plan` und im Plan-Modus erhalten.
- Backspace verlässt den Shell-Modus jetzt nur noch korrekt, wenn die Eingabe leer ist.
- Mausrad-Scrollen funktioniert im `/ask`-Dialog korrekt.
- Kurze Sitzungs-ID-Präfixe (7+ Hex-Zeichen) werden bei `--resume` und `/resume` anstelle der vollständigen ID akzeptiert.
- Rate-limitierte Sitzungen pausieren jetzt ausstehende Nachrichten und versuchen es automatisch erneut, anstatt sie zu verwerfen.
- Tabellen werden mit korrekten Spaltenbreiten, Emoji-Unterstützung und stabilen Rahmen bei Terminal-Größenänderungen angezeigt.
- Fehlermeldungen bei Rate-Limits zeigen jetzt spezifischen Kontext basierend auf der Art des erreichten Limits.
- Der Sitzungs-Idle-Timeout ist jetzt über `--session-idle-timeout` konfigurierbar; standardmäßig deaktiviert.
- Skills, die das Token-Limit überschreiten, sind weiterhin auffindbar und per Name aufrufbar.
