# Plugin development: API 1

[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Using plugins](https://github.com/kaotickj/plagues-voice-studio/wiki/Plugins-and-DJ-Tools) · [Advanced configuration](https://github.com/kaotickj/plagues-voice-studio/wiki/Advanced-Configuration) · [Testing and provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance)

Reviewed November 8, 2026 against merged RC4 source. Voice Studio API 1 loads local Python/QWidget plugins inside the host. It is not a native DLL ABI, process sandbox, package dependency resolver or a way to turn a renamed executable into a plugin. Plugin code must match the host Python/Qt environment and be trusted by the person installing it. The application and plugin integration are attributed to **KaotickJay / Plagued Mods**. [API architecture](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/plugins/PLUGIN_ARCHITECTURE.md).

## Manifest and layout

```text
plugins/
  example-text/
    plugin.json
    __init__.py
```

```json
{
  "id": "example-text",
  "name": "Example Text",
  "version": "0.1.0",
  "api_version": 1,
  "entry_point": "__init__.py"
}
```

The loader enforces an ID matching `[a-z][a-z0-9-]{0,63}`, an integer API version equal to 1, a nonempty name of at most 80 characters, a string version, and an existing `.py` entry point within that plugin's directory. Manifests larger than 65,536 bytes are rejected. Duplicate IDs within one root are errors; a later external root may override a bundled ID. Discovery happens at host initialization and reads manifests without importing entry points. [Validation](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/plugin_manager.py).

The selected entry point is imported into a unique package namespace derived from plugin ID and directory. Use relative imports for plugin-local modules. Export `create_plugin(context)` and return a `QWidget` with an `is_busy` attribute/property and a callable `cancel()` method. A factory raising an error, returning the wrong type, or omitting lifecycle members is rejected on opening.

## Context contract

| Member | Meaning |
| --- | --- |
| `parent` | Host widget; use it for ownership, rather than restyling the application globally |
| `data_dir` | Stable per-plugin data path under `<host data>/plugins/<plugin id>` |
| `can_generate()` | Empty string when available; otherwise a user-facing busy reason |
| `handoff(text)` | Requests reviewed text replacement in Narration Studio; returns whether accepted |

The context is a dataclass exposing these members, not a security boundary. A plugin should call `can_generate()` before expensive work, maintain its own busy state, and implement safe cancellation. The host checks its main narrator, Voice Engines, Model Manager and other plugin activity for plugin-start availability. In current source, exporting already-recorded Bethesda audio is independent and does not block speech/writing generation. It cannot manage arbitrary processes spawned outside a plugin's lifecycle. [Context and host checks](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/plugin_manager.py), [host integration](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/plugin_manager.py).

## Minimal text-only example

This small example demonstrates the factory, lifecycle and explicit handoff. It performs no inference or downloads. Validate any example in a disposable source environment before distributing it.

```python
from PyQt6.QtWidgets import (
    QWidget, QVBoxLayout, QPlainTextEdit, QCheckBox, QPushButton
)


class ExampleText(QWidget):
    def __init__(self, context):
        super().__init__(context.parent)
        self.context = context
        layout = QVBoxLayout(self)
        self.editor = QPlainTextEdit()
        self.reviewed = QCheckBox("Reviewed wording")
        self.send = QPushButton("Send to Voice Studio")
        self.send.setEnabled(False)
        layout.addWidget(self.editor)
        layout.addWidget(self.reviewed)
        layout.addWidget(self.send)
        self.editor.textChanged.connect(self._changed)
        self.reviewed.toggled.connect(self._actions)
        self.send.clicked.connect(self._send)

    @property
    def is_busy(self):
        return False

    def cancel(self):
        pass

    def _changed(self):
        self.reviewed.setChecked(False)
        self._actions()

    def _actions(self, *_):
        self.send.setEnabled(
            self.reviewed.isChecked() and bool(self.editor.toPlainText().strip())
        )

    def _send(self):
        if self.reviewed.isChecked():
            self.context.handoff(self.editor.toPlainText())


def create_plugin(context):
    return ExampleText(context)
```

The host asks before replacing a nonempty narration script, refuses empty text or replacement during active main narration, and switches to Narration Studio only after acceptance. It does not start speech. The plugin is responsible for its review gate and invalidating approval after edits; `handoff` itself does not prove editorial review. [Handoff implementation](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/app.py).

## Long-running work and shutdown

Use a background worker for model/download work and marshal UI updates through Qt signals. Keep `is_busy` true until the owned worker/process is fully stopped. `cancel()` should request cancellation without blocking Qt or destroying a running thread. Only terminate processes that the plugin owns. The host reuses one nonmodal dialog per ID; closing a busy dialog calls `cancel()` and postpones close. Host shutdown similarly waits for active work.

Use the inherited theme and accessible labels. Do not set a new global QApplication stylesheet or take ownership of host-wide settings. Create `data_dir` deliberately before writing, preserve unreadable data for recovery, validate saved JSON, and use atomic updates. Keep models/runtimes at shared or selected paths rather than copying large weights into the plugin folder. [Lifecycle](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/plugin_manager.py), [reference implementations](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/plugins/PLUGIN_ARCHITECTURE.md).

## Distribution and discovery

Source launches search the checkout's `plugins/`. Frozen builds search the bundled plugins directory and `plugins/` beside the executable. A data-only directory under the user-data root does not make executable code discoverable. Restart the host after installation/update. A separate Python package dependency must actually be available to the frozen/source environment; the manifest does not install it.

The existing source plugin builders illustrate ZIP packaging:

```text
python plugins/promotional-writer/build_plugin.py
python plugins/script-prep/build_plugin.py
```

These are developer commands, not required first-run setup. Their archives do not bundle model weights or a complete host. Existing frozen hosts without API 1 need a compatible rebuilt host; plugin files cannot retrofit the loader. Preserve upstream licenses/notices when packaging dependencies.

## Meaningful validation

Use a disposable user-data/cache root for source tests. Validate at least: malformed/escaping/API-incompatible manifests; lazy import; unique module names/relative imports; repeat opening; factory failure; busy-close cancellation; host shutdown; worker cleanup; handoff decline/accept; review reset after editing; corruption recovery; and archive contents without models, virtual environments or unrelated user data.

The repository's [`test_writer_plugin.py`](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/tests/test_writer_plugin.py) and [`test_script_prep.py`](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/tests/test_script_prep.py) are references for expected behavior. This documentation pass inspected them; it did not execute the example or certify a third-party plugin. Record the exact host/package version and actual test result before advertising compatibility.
