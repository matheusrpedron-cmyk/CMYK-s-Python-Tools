# pywebz extensions

A pywebz extension is a plain Python file that hooks into the browser. There is
no build step, no packaging format and no separate runtime: the browser imports
the file with `importlib` and calls its `registrar(api)` function.

Because an extension is ordinary Python, it can use the whole standard library
and any installed package, including PySide6 widgets.

## Quick start

1. Open **Settings** (`Ctrl+,`) → **Extensions**.
2. Click **Import .py** and pick a file (for example `examples/youtube_focus.py`).
3. The file is copied to the extensions folder and loaded immediately.

To disable an extension, uncheck it in the list and press **Reload**. To delete
it, select it and press **Remove**.

## Where extensions live

```
%APPDATA%\python\pywebz\extensions\
    youtube_focus.py
    meu_script.py
```

The folder is created automatically on first run. Every `*.py` file whose name
does not start with `_` is discovered. Extensions are enabled by default; the
enabled/disabled state is stored per file name in `settings.json`.

## File format

```python
"""What this extension does."""

from PySide6.QtWidgets import QCheckBox, QWidget

MANIFEST = {
    "name": "YouTube Focus",       # optional, defaults to the file stem
    "version": "1.0",               # optional
    "description": "Hides Shorts",  # optional, shown as a tooltip
}


def registrar(api):
    """Required entry point. Called once per load."""
    api.injetar_css("ytd-reel-shelf-renderer { display: none !important; }")
```

`MANIFEST` is optional. `registrar(api)` is required, and its absence is
reported as an error in the Extensions list.

## The api object

Each extension gets its own `ApiExtensao` instance. Calls are recorded on the
instance and consumed by the browser.

### Configuration

| Call | Description |
| --- | --- |
| `api.config(chave, padrao=None)` | Reads a saved value for this extension. |
| `api.salvar(chave, valor)` | Persists a JSON-serialisable value. |

Values are stored under the file stem (`api.nome`) in `settings.json`:

```json
{
  "extension_config": {
    "youtube_focus": { "hide_comments": true }
  }
}
```

Renaming the file resets its configuration, because the stem is the key.

### Network filtering

```python
api.bloquear("ads.example.com")            # substring match
api.bloquear(lambda url: url.endswith(".gif"))  # callable
```

The filter runs for every request in the tab, inside the QtWebEngine request
interceptor. It is called from the IO thread, so it must be fast and must not
touch widgets or other UI state. A callable that raises is ignored and the
request continues.

### Injection

```python
api.injetar_css("body { background: #111; }")
api.injetar_js("console.log('loaded', location.href)")
```

- CSS is wrapped in a `<style>` element and appended to the document.
- JS is executed as-is in the page's main world.
- Both run after a full page load (`loadFinished`), not on in-page (SPA)
  navigation. For YouTube-style navigation, use `api.ao_carregar` to watch URLs.
- Both run on every full load, so keep the code idempotent.

### Load hook

```python
def ao_carregar(url: str, titulo: str) -> None:
    if "youtube.com/watch" in url:
        api.status(f"watching: {titulo}")

api.ao_carregar(ao_carregar)
```

Called after each page load with the final URL and title. If the callback
raises, the traceback is stored and shown in the Extensions list; the browser
continues running.

### User interface

```python
api.menu_tile("My Tool", "shield", lambda: api.status("clicked"))
api.pagina_config("My Tool", meu_widget)
```

- `menu_tile(nome, icone, acao)` adds a tile to the apps menu. `icone` can be a
  `QIcon` or a string naming one of the built-in icon types: `search`,
  `youtube`, `history`, `save`, `plus`, `theme`, `shield`, `sponsor`,
  `settings`.
- `pagina_config(titulo, widget)` adds a tab to the settings dialog. The widget
  is created during registration, so changes appear the next time the dialog
  opens.

### Navigation

| Call | Description |
| --- | --- |
| `api.aba_atual()` | Current tab object (`Aba`) or `None`. |
| `api.nova_aba(url="")` | Opens a new tab, optionally at a URL. |
| `api.abrir(url)` | Navigates the current tab. |
| `api.status(texto)` | Shows a message in the status bar for 4 seconds. |

Do not navigate during registration: the window is not fully built yet.
`aba_atual()` returns `None` and `abrir()` is a no-op at that point.

## Lifecycle

1. The browser starts and creates the extension manager.
2. Each enabled `*.py` file is imported and `registrar(api)` is called.
3. Network filters are handed to the request interceptor.
4. After every page load, CSS, JS and load hooks run.
5. Pressing **Reload** (or toggling a checkbox) clears everything and repeats
   steps 2-3; the apps menu is rebuilt.
6. A file is only re-imported when reloaded. Editing an extension requires a
   **Reload** in the Extensions tab.

Extensions stay in memory for the whole session. Removing or disabling one
drops its hooks, but its already-injected CSS stays on pages that were loaded
before (reload the page to clear it).

## Complete example

`examples/youtube_focus.py` shows every main hook: a manifest, conditional
CSS, a load hook, a menu tile and a settings page with a persisted checkbox.

```python
def registrar(api):
    esconder = bool(api.config("hide_comments", True))
    css = "ytd-reel-shelf-renderer { display: none !important; }"
    if esconder:
        css += "\n#comments { display: none !important; }"
    api.injetar_css(css)

    api.ao_carregar(lambda url, titulo: api.status(titulo[:40]))
    api.menu_tile("YT Focus", "youtube", lambda: api.abrir("https://www.youtube.com"))
```

## Recipes

**Block one tracker:**

```python
def registrar(api):
    api.bloquear("tracker.example.com")
```

**Hide an element only on one site:**

```python
def registrar(api):
    def ajustar(url, titulo):
        if "reddit.com" in url:
            api.injetar_css("shreddit-ad-post { display: none !important; }")
    api.ao_carregar(ajustar)
```

**Add a config page with PySide6:**

```python
from PySide6.QtWidgets import QCheckBox, QVBoxLayout, QWidget

def registrar(api):
    caixa = QCheckBox("Enable feature")
    caixa.setChecked(bool(api.config("ativo", True)))
    caixa.stateChanged.connect(lambda estado: api.salvar("ativo", bool(estado)))

    pagina = QWidget()
    layout = QVBoxLayout(pagina)
    layout.addWidget(caixa)
    api.pagina_config("My Extension", pagina)
```

**Run slow work without freezing the UI:**

```python
from PySide6.QtCore import QRunnable, QThreadPool

class Tarefa(QRunnable):
    def run(self):
        ...  # network or file work

def registrar(api):
    QThreadPool.globalInstance().start(Tarefa())
```

Never update widgets from a worker thread; emit a signal and handle it on the
main thread.

## Debugging

- Errors appear in red in the Extensions list; hover for the traceback.
- `api.status(...)` writes to the status bar.
- `Diagnostics` shows how many extensions loaded and failed, and the folder path.
- A syntax error, an exception in `registrar` or a missing `registrar` function
  only disables that one file.

## Security

Extensions run **in-process, with no sandbox**: they can read files, open
sockets, change browser state and execute arbitrary code with your user
permissions. Only import code you trust or have read. There is no permission
system per extension; the whole Python process is the boundary.

## Limitations

- Chrome/Edge `.crx` extensions are not supported; QtWebEngine has no
  extension API.
- Injected CSS/JS runs after load, so it cannot intercept scripts before they
  execute.
- No isolated world: page scripts and extension scripts share the same context.
- Settings pages are created at registration time and shown when the dialog is
  reopened.
- Network filter callables run off the UI thread.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| Extension missing from the list | File is not a `*.py` in the folder, or starts with `_`. |
| Red entry "no registrar" | The file does not define `registrar(api)`. |
| Red entry with traceback | Import error or exception inside `registrar`. |
| CSS/JS has no effect | Page loaded before the extension; reload the page. |
| Config page missing | Reopen Settings after enabling the extension. |
| Filter does not block | URL does not contain the pattern, or the callable returned `False`. |
