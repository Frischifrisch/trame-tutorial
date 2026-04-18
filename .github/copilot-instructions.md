# Copilot-Anweisungen für trame v2 Tutorial

Dieses Repository enthält Unterrichtsmaterial für **trame v2**, ein Web-Framework das Open-Source-Visualisierungskomponenten (VTK, ParaView) mit Web-UI-Frameworks (Vue2, Vuetify) kombiniert.

## Projektübersicht

Dies ist ein **progressives Lernrepository** strukturiert um sechs Kernkonzepte:

- `00_setup/` — Grundlegende trame-App-Initialisierung
- `01_vtk/` — VTK-Pipeline-Integration mit trame (Kegel, Strömungsvisualisierung)
- `02_layouts/` — Vuetify-Layout-Muster (Einzelseite, Mehrseite, Schubladen)
- `03_html/` — HTML-Widget-Integration und Styling
- `04_application/` — Vollständiges Anwendungsbeispiel (Datenladen, Steuerung, Visualisierung)
- `05_paraview/` — ParaView-Integration (serverbasiertes Rendering mit `simple.Show()`)
- `course/` — Begleitmaterialien (Videoaufzeichnung, Folien, Übungen)

Jedes Verzeichnis enthält typischerweise:
- `app.py` — Gerüst/unvollständiges Beispiel
- `solution*.py` — Vollständige Referenzimplementierungen

## Schlüssel-Architekturmuster

### Anwendungsstruktur

Trame-Apps folgen einem einheitlichen Muster:

```
1. Importe: trame-Kern + UI-Bibliothek (vuetify) + Rendering-Backend (vtk oder paraview)
2. VTK/ParaView-Setup: Rendering-Pipeline erstellen (Renderer, Render-Fenster usw.)
3. Trame-Server: Initialisierung mit `get_server(client_type="vue2")`
4. State & Controller: Zugriff über `server.state` und `server.controller`
5. Callbacks: `@state.change()`-Dekorator für reaktive Aktualisierungen verwenden
6. GUI-Layout: `SinglePageLayout`-Kontextmanager mit `layout.toolbar`, `layout.content`
7. Main: `server.start()` aufrufen, um den Webserver zu starten
```

### Zwei Rendering-Ansätze

1. **Lokales Rendering (VTK)**: Direktes VTK-Rendering zum Client
   - Import: `from trame.widgets import vtk`
   - Widget: `vtk.VtkLocalView(renderWindow)`
   - Dateien: `01_vtk/`, `02_layouts/`, `03_html/`

2. **Remote-Rendering (ParaView)**: Serverseitiges ParaView-Rendering zum Client
   - Import: `from trame.widgets import paraview` + `from paraview import simple`
   - Widgets: `paraview.VtkRemoteView()` oder `paraview.VtkLocalView()`
   - Dateien: `05_paraview/`
   - Hinweis: Erfordert `import paraview.web.venv` für ParaView 5.10+

### Reaktives State-Muster

```python
server = get_server(client_type="vue2")
state, ctrl = server.state, server.controller

@state.change("parameter_name")
def on_parameter_change(parameter_name, **kwargs):
    # VTK/ParaView-Objekte aktualisieren
    ctrl.view_update()  # Rendering aktualisieren
```

Vuetify-Widgets mit `v_model=("state_key", default_value)` für Zwei-Wege-Bindung verwenden.

## Beispiele ausführen

### Umgebungs-Setup

```bash
# Virtuelle Umgebung aktivieren
Scripts\activate.bat          # Windows
source Scripts/activate       # Unix/macOS

# Abhängigkeiten installieren (je nach Übung)
pip install trame trame-vuetify vtk paraview
```

### Eine App starten

```bash
# Einfache trame-App
python 00_setup/app.py

# VTK-Beispiel
python 01_vtk/app_cone.py

# ParaView-Beispiel
python 05_paraview/SimpleCone.py
```

Die Web-Oberfläche ist erreichbar unter `http://localhost:8080` (oder dem in der Konsole angezeigten Port).

## Code-Konventionen

### Dateiorganisation

- VTK/ParaView-Setup in eigenem Abschnitt halten (Kommentare: `# VTK pipeline`, `# Trame setup`)
- GUI-Layout verwendet Kontextmanager: Code innerhalb von `with`-Blöcken minimal halten
- Callbacks werden vor dem GUI-Abschnitt definiert
- Haupteinstiegspunkt: `if __name__ == "__main__": server.start()`

### Namenskonventionen

- State-Schlüssel: Kleinbuchstaben mit Unterstrichen (z. B. `state.resolution`)
- Widget-Variablen: beschreibende Namen (z. B. `view`, `slider_resolution`, `cone_actor`)
- Callbacks: Präfixe `update_*` oder `on_*`
- Konstanten: GROSSBUCHSTABEN (z. B. `DEFAULT_RESOLUTION`)

### Controller-Methoden

- `ctrl.view_update()` — VTK/ParaView-Ansicht aktualisieren
- `ctrl.view_reset_camera()` — Kameraposition zurücksetzen
- Eigene Methoden können zugewiesen werden: `ctrl.custom_action = some_function`

### Layout-Struktur

Alle Beispiele verwenden `SinglePageLayout` mit drei Bereichen:

```python
with SinglePageLayout(server) as layout:
    layout.title.set_text("App-Titel")
    
    with layout.toolbar:
        # Obere Toolbar-Widgets (Steuerungen, Schieberegler, Schaltflächen)
        pass
    
    with layout.content:
        # Hauptinhaltsbereich (Visualisierung)
        pass
```

Alternative Layouts befinden sich in `02_layouts/solution_*.py` (Mehrseite, Schubladen).

## Debugging-Tipps

- **Port-Konflikte**: Trame verwendet standardmäßig Port 8080. Bei Belegung alternativen Port in der Konsolenausgabe prüfen.
- **VTK rendert nicht**: Sicherstellen, dass `vtkRenderingOpenGL2` importiert ist (auch wenn ungenutzt).
- **Interactor-Stil**: `vtkInteractorStyleSwitch` oder `SetCurrentStyleToTrackballCamera()` verwenden.
- **State wird nicht aktualisiert**: Prüfen, ob `@state.change()`-Dekorator angewendet und `ctrl.view_update()` aufgerufen wird.
- **Modul nicht gefunden**: Zuerst die virtuelle Umgebung aktivieren, dann fehlende Pakete installieren.

## Referenzen

- [trame Tutorial](https://kitware.github.io/trame/guide/tutorial/)
- [trame Website](https://kitware.github.io/trame/)
- Tutorial-Materialien: Kursvideo, Folien und Übungen in `course/introduction/`
