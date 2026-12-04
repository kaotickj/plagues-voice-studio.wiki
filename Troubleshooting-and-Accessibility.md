# Troubleshooting, accessibility and support

> **December 4, 2026:** See [Current development features](https://github.com/kaotickj/plagues-voice-studio/wiki/Current-Development-Features) for RC4 main, including Bark and MOSS. The public installer is still RC1. Detailed older procedures below preserve the validation baseline named in each section.

[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Quickstart](https://github.com/kaotickj/plagues-voice-studio/wiki/Quickstart) · [Engine/model setup](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models) · [Storage and recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery) · [Testing and provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance)

Start with the README's basic setup/troubleshooting. This page provides deeper diagnosis for the current source and documents where verification stops. Preserve original scripts, reference recordings and project data before changing configuration.

## Locate the failure stage

| Stage | Useful evidence | Next step |
| --- | --- | --- |
| Application will not launch | Package name/version, OS/architecture, launcher error | Check [platform requirements](https://github.com/kaotickj/plagues-voice-studio/wiki/Installation-and-Platforms), native Qt dependencies and extraction/install instructions |
| Model shown as missing/incomplete | Selected engine/model, status, cache path | Follow [model discovery and repair](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models); do not assume a folder name proves complete weights |
| Optional engine probe fails | Exact Python path, repository/model path and probe log | Check the engine's independent runtime, not the host interpreter |
| Model loads but generation stalls/fails | Last diagnostic stage, elapsed time, memory use and native exit code | Separate loading/download time from generation; finish other memory-heavy jobs |
| Audio exists but playback fails | Exact file, size, format and desktop/audio error | Try its saved folder and another local audio player; avoid rerendering until the file itself is assessed |
| Plugin absent or will not open | Manifest/API or import error | Use **Plugins → Plugin loading details…**, then [plugin installation/development](https://github.com/kaotickj/plagues-voice-studio/wiki/Plugin-Development) |
| Bethesda conversion fails | Tool versions, exact stage and export error | Follow [Bethesda export](https://github.com/kaotickj/plagues-voice-studio/wiki/Export-and-Bethesda); validate real converter output and destination |

Current merged RC4 source exposes Linux Bethesda controls, whereas older builds may omit them or lack a working Linux runner. Confirm the exact version, Wine executable, initialized prefix and separately supplied tools. The configuration and real-tool boundary are documented under [Export and Bethesda](https://github.com/kaotickj/plagues-voice-studio/wiki/Export-and-Bethesda).

## Model installation is more than one step

The standard release is model-on-demand. The application, model weights, optional Python runtimes, and converter tools are distinct assets. **Save runtime paths** records configuration; it does not install dependencies. **Test selected engine** checks a runtime probe; it does not establish successful clean installation, full model download, speech quality or in-game acceptance. IndexTTS does not have a complete first-time graphical installer in this RC. See [Engines and models](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models) for the supported setup route and [Testing and provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance) for actual installer evidence.

When a download is incomplete, keep the exact error and follow the documented retry/repair route for that model. Avoid deleting a shared cache or consolidation/deduplication tree as a first response: other tools may use the same assets. Offline use requires complete model/tokenizer files and compatible runtimes already installed. A failed network lookup is not proof that an otherwise cached model is complete.

## First generation is slow, or a job appears idle

First use may initialize a runtime, load large checkpoints or fetch required files. CPU loading and inference can be slow; a quiet progress bar does not identify which stage is responsible. In **Voice Engines**, read **Live engine diagnostics** and use **Open diagnostic logs**. The UI records engine loading and process messages; the Python optional-engine runner has a bounded generation limit (default 45 minutes) and cancellation. The native Vulkan adapter caps a generation at 300 seconds. A timeout is a failure result, not a throughput benchmark. [Diagnostics UI](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/engine_lab.py), [process watch and limits](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/optional_engines.py).

For reproducible latency triage, record the exact model/version, compute backend, reference duration, script length, cold versus warm start, last loading stage, whole-job time and any reported first-text timing. Writer text timings and speech render timings measure different work. Do not extrapolate a writer Vulkan token rate into speech latency. The known GPU-queue/startup latency concern has **not been measured or declared fixed by this documentation pass**.

Run large speech/writing jobs one at a time, including in separate standalone apps. Host busy checks are coordination aids, not a global GPU/RAM scheduler. The source does not justify a universal minimum RAM/VRAM value for every model. See the selected engine/model's requirements.

## Memory errors and native process exits

For Windows error **1455** / **paging file is too small**, the app recommends a system-managed or enlarged paging file, sufficient free disk space and a reboot; Nano is the lower-memory Chatterbox choice suggested by the error handler. The handler preserves the original exception text. [Error source](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/error_messages.py).

A native Windows exit `3221225477` (`0xC0000005`) is an access violation, not a diagnosis by itself. Capture the engine log and Windows Event Viewer details, along with runtime/dependency versions and concurrent jobs. The repository discusses resource contention as one possible cause; do not label every native crash as out-of-memory. [Repository troubleshooting context](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/help_center.py).

The standard Windows package's CPU PyTorch does not enable AMD speech acceleration automatically. Chatterbox Auto uses host PyTorch GPU availability; the bundled host remains CPU-only. RC4 external AMD ROCm is a separate explicit route requiring its own interpreter/overlay. Kokoro's Windows DirectML choice, shared writer Vulkan, local character plugins and experimental native speech probes have different support/evidence boundaries. See [Supported versions](https://github.com/kaotickj/plagues-voice-studio/wiki/Supported-Versions).

## GPU option is present but unavailable

Check the backend, not just the device name. Chatterbox external ROCm requires Linux, a compatible ROCm interpreter/overlay and complete local weights. Python Qwen/Index use their separately saved interpreter. Native Qwen Vulkan needs the reviewed executable/hash and compatible converted tensors; a missing/contradictory device or required CPU buffer fails rather than falling back. Native Index generation is intentionally disabled.

Current source guards external ROCm/native text length and native reference duration. Split/select a smaller passage when a validation message requests it; do not silently crop a reference or describe a CPU render as GPU. Current main preserves manual GPU scheduling without artificial thread/RAM/VRAM caps; timeouts and output validation remain. See [Advanced configuration](https://github.com/kaotickj/plagues-voice-studio/wiki/Advanced-Configuration).

## Cancellation and closing windows

| Operation | Expected behavior |
| --- | --- |
| Main Narration Studio render | **Cancel after current segment** is cooperative; model loading/current segment may need to finish |
| Optional Voice Engines process | **Cancel** requests stopping the owned isolated engine process; wait for idle |
| Busy plugin window | Close requests cancellation and keeps the panel alive until its worker stops |
| Host close during work | Close is deferred with an explanatory message; retry after tasks finish |

Avoid force-killing an application while expecting unfinished output or state writes to be complete. Preserve completed files; assess partial files as incomplete. The source GUI intentionally keeps worker-owning windows alive. [Main close behavior](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/app.py), [plugin close lifecycle](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/plugin_manager.py).

## Missing, wrong or unexpectedly spoken text

- **Reference voice import rejected:** use a supported, decodable recording longer than five seconds and at most two minutes, with mono/stereo channels and a unique 1–80 character name. A clean 6–20 second sample is the UI recommendation.
- **A reference is listed but cannot be removed:** shared/legacy discovery can be read-only. Locate its original library before making changes; see [Storage and recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery).
- **Vocal tags are spoken aloud:** tags supported by Turbo/Nano are not universal. Main application rate/volume/pause directives have their own parser. Use plain text in other engine workflows unless supported by that engine.
- **Wrong words in a Bethesda handoff:** use the recording's actual spoken words. Older/imported audio may lack sidecar text; the app intentionally clears stale transcripts. The reference audio's transcript is not the output dialogue.
- **A queued render uses older text/settings:** each queue entry is a snapshot. Remove/recreate that entry while idle if its contents must change.
- **No saved script in Export Library:** keep the matching same-stem `.json` beside the audio. The app does not transcribe old recordings or substitute the editor's current text.

[Reference validation](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/voices.py), [script metadata](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/export_metadata.py), [transcript handoff](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/bethesda_widget.py).

## Plugin problems

For an absent plugin, check its folder layout and API-1 manifest in the executable discovery roots. The per-plugin data folder stores dictionaries/settings; it is not searched for executable code. Restart after installation/update. An external same-ID plugin can override a bundled one; restore/remove that external override while the host is closed if it is the cause. Keep its data backup separate from executable files.

For a plugin opening error, collect the exact message and plugin version. For a busy writer, finish or cancel its operation before starting host model operations. If Script Prep reports an unreadable dictionary, it blocks saving to preserve the original file: copy the file aside, repair the copy or retain it for recovery, then follow [Storage and recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery). Do not overwrite it with an empty profile simply to dismiss the warning.

## Accessibility and keyboard use

The source provides the following explicit main-window shortcuts:

| Shortcut | Action |
| --- | --- |
| `Ctrl+O` | Open/import a script |
| `Ctrl+S` | Save the current script |
| `Ctrl+Return` | Generate main Narration Studio speech |
| `Ctrl+Shift+P` | Preview the RC4 narration render plan without generation |
| `F1` | Open Help and focus its search field |

Help has searchable topics, keyboard-selectable topic entries, named search/topic/article/text-size widgets, and text sizes **90%, 100%, 115%, 130%, 150%**. Choose **Help center** or F1, type a search term, then navigate topics. Narration Studio has a splitter to resize script/settings areas; Voice Engines and Bethesda settings use scrollable panels. [Shortcuts](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/app.py), [Help controls](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/help_center.py), [F1 focus route](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/app.py).

Known limitations: Help zoom changes the article, not every application control. The main window has a minimum size of 940×650; plugin dialogs have a 900×680 minimum. The Help sidebar displays a Ctrl+F hint, but no global Ctrl+F binding was found in the inspected main/Help source; use F1 to focus search. Formal screen-reader, keyboard-only, high-DPI, contrast and small-display acceptance has not been established here. Accessible names on selected controls are useful implementation details, not a certification. Report the OS/display scale, screen-reader version if used, focused control and exact blocked action. [Window bounds](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/app.py), [plugin bounds](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/plugin_manager.py).

## Updates and release support

**Check for updates** consults the official repository's latest stable release. Startup checks are **off by default** and can be enabled in the Updates dialog. The app never downloads or executes an installer automatically. Drafts/prereleases and alpha/beta/RC tags are filtered from stable update offers, so an RC being absent from this checker is expected. Read the [official release page](https://github.com/kaotickj/plagues-voice-studio/releases) for candidate packages and platform-specific notes. [Checker policy](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/update_checker.py), [update dialog](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/update_dialog.py).

Use [Supported versions](https://github.com/kaotickj/plagues-voice-studio/wiki/Supported-Versions) to separate an original Windows RC, later Linux package fixes, source main, standalone companions and local plugins. An existing stable data directory/executable identity can intentionally retain an older-looking internal name for compatibility. Do not rename installed program/data directories to make their names match a marketing version.

For a useful support report, include:

1. App version from **About**, package filename/checksum, OS version/architecture, and whether this is source, portable or installer.
2. Engine/model, runtime Python path/version, compute backend and plugin version where relevant.
3. Minimal steps, expected result, actual message, stage/elapsed time, and whether it repeats with the same small input.
4. Relevant diagnostic excerpt; for audio defects, the selected script/reference settings and an output sample you have permission to share.
5. For Bethesda: game/Creation Kit/converter versions, target mode and response naming, plus real in-game result.

Remove private transcripts, reference voices, personal paths and credentials before sharing logs. Use the maintainer's established Issues/Discussions channels. Do not send a complete shared model cache as a bug report.

## Verification limits

No models, text/audio inference, playback, installed-app UI actions or real Windows/Bethesda runs were performed for these documentation pages. Source/tests establish intended behavior and useful diagnostics; they do not establish every machine's compatibility. See [Testing and provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance) for historical reports, fresh audit evidence and remaining acceptance gates.
