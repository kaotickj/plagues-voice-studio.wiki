# Advanced configuration

[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Engine/model setup](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models) · [Storage and recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery) · [Troubleshooting](https://github.com/kaotickj/plagues-voice-studio/wiki/Troubleshooting-and-Accessibility)

This page documents actual controls and configuration boundaries in `1.0.0rc1` source `5b3ed5e7a811e7950820359a3b91ce45dcb810aa`. Setup examples describe actions a user may choose to run; they were not executed during wiki preparation.

## Data roots and process environment

| Variable | Effect in current code | Limits |
| --- | --- | --- |
| `PLAGUED_AI_HOME` | Overrides the common PlaguedAI root for shared assets/application directories. | Does not move old data, rewrite saved absolute paths or choose GPU hardware. |
| `XDG_DATA_HOME` | Linux base for the default shared/legacy per-user paths when no shared-root override is set. | Does not change all arbitrary custom paths or the literal `~/Music` export test. |
| `LOCALAPPDATA` | Windows base for normal shared and historical per-user paths. | A Windows process environment convention; Linux defaults do not use it in the shared root resolver. |
| `PLAGUES_VOICE_STUDIO_HOME` | Explicit Studio application-data directory; takes precedence over the historical override below. Bypasses automatic legacy migration. | Not a complete sandbox: QSettings retains the normal identity and default exports may still use `~/Music`. |
| `PLAGUES_VOICE_STUDIO_030_HOME` | Historical Studio data-home override, retained when the current override is absent. | Same limits as above. |
| `HF_HOME` | Legacy Hugging Face cache candidate, reused by the resolver until the shared cache is established. | Studio's optional child environment sets its Hub variables from the shared resolver; do not assume an arbitrary external cache variable always wins. |

For example, a separate **data-root** launch on Linux:

```sh
PLAGUED_AI_HOME="$HOME/VoiceStudio-Acceptance/PlaguedAI" \
PLAGUES_VOICE_STUDIO_HOME="$HOME/VoiceStudio-Acceptance/PlaguedAI/apps/voice-studio" \
plagues-voice-studio
```

This separates the default data tree but does not redirect Qt preferences, `~/Music`, manually selected paths or external processes. Do not treat it as a fully isolated acceptance test. The dedicated diagnostic code has its own settings-isolation behavior; using those diagnostics is different from a normal interactive launch.

Sources: [root/cache resolution](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/plagued_ai/__init__.py#L10), [app-home precedence](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/paths.py#L86), [QSettings and export resolver](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery).

## Choose compute per engine

| Engine | Available UI choices | What the choice actually means |
| --- | --- | --- |
| Chatterbox | Auto, CPU, NVIDIA CUDA | Auto uses CUDA only if the installed PyTorch runtime reports it available; explicit CUDA errors when unavailable. Standard release PyTorch is CPU-only. |
| Qwen3/IndexTTS | CPU, Auto, NVIDIA CUDA | The independently installed engine runtime must support the selected device. Selecting CUDA does not install its packages or drivers. |
| Kokoro on Windows | Auto (prefer DirectML GPU), DirectML GPU, CPU | Uses the independent ONNX Runtime environment. DirectML can execute unsupported operators on CPU. Explicit GPU unavailability is an error. |
| Kokoro on Linux | Auto (CPU), CPU | Windows DirectML is not offered. |
| Promotional/DJ writer | Settings in its own AI Setup interface | A llama.cpp CPU/Vulkan writing runtime is separate from speech runtime selection. |

A filename, installed GPU, imported model or passing probe does not establish that inference used the GPU. Check the generation's actual backend/provider metadata. The repository's native Vulkan speech probes and music models do not add supported Studio speech backends. Historical RX 7600 XT results are machine-specific; no universal latency or speedup is promised.

Sources: [Chatterbox device selection](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/engine.py#L24), [Voice Engines device switching](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/engine_lab.py#L302).

## Narration controls and limits

Narration Studio snapshots the current text, voice, model and export settings into each job. Editing the editor after queuing does not rewrite that queued snapshot. The core retains one loaded model/device pair at a time. Switching model/device drops that cached model reference; it is not a multi-model server.

| Control | Current validation/default |
| --- | --- |
| Model | Nano, Turbo, Original English, Multilingual V3 |
| Format | WAV or MP3, with matching filename suffix |
| Chunk length | 60–2,000 characters; default 220 |
| Segment pause | 0–2,500 ms; default 180 ms |
| Exaggeration / CFG | 0–1; defaults 0.5, model-dependent |
| Temperature | 0.1–1.5; default 0.8 |

Original English and Multilingual receive exaggeration/CFG generation arguments; Turbo/Nano do not. Multilingual receives the selected language ID. Turbo requires an imported reference; other models can use a built-in voice only when their loaded model provides it. Local markup effects alter the exported audio after synthesis; emphasis is a gain lift, not a promise of natural model prosody.

The application restores model, export format, pause and chunk length from QSettings, and writes them on clean close. Last-reference selection is saved separately. The entire script/editor is not automatically a durable project merely because preferences persist; save important text explicitly.

Sources: [job validation/defaults](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/jobs.py#L22), [model cache and render](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/engine.py#L105), [saved UI settings](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/app.py#L818).

## Optional runtime paths and character presets

Use **Voice Engines → Engine environments**, browse to the actual independent interpreter, repository/model folders, then choose **Save runtime paths**. Selecting a Python-looking file is only preliminary validation. **Test selected engine** launches a probe; a successful probe is separate from loading model weights and generating real audio.

Runtime locations are saved in `optional_engines.json`. Named characters are saved in `character_profiles.json`, retaining shared reference information and separate engine choices. Reusing one character name for Qwen and Index does not train or merge their weights. Qwen's reference transcript is optional and can help fidelity; Index's emotion is a requested control, not a guarantee of perceived emotion.

Optional engine text is limited to 1–5,000 nonblank characters per generation. Qwen/Index accept local WAV, MP3, FLAC or OGG references. Outputs are WAV only and existing recordings are not overwritten. Output names are made unique. Chatterbox markup is not parsed by this optional workflow; use plain spoken text. The Chatterbox queue does not apply to the optional engine tab.

**Speed has opposite meanings:** Kokoro speaking speed above `1.0` is faster; Index's duration factor above `1.0` is slower. Both accept `0.5–2.0`. Qwen Base does not use this field. Kokoro character profiles retain preset/speed and cannot supply arbitrary reference cloning. Qwen/Index comparison runs sequentially; Kokoro is excluded from that cloning comparison.

Sources: [request validation](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/optional_engines.py#L111), [runtime/profile stores](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/optional_engines.py#L175), [dynamic speed/preset controls](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/engine_lab.py#L302).

## Cancellation, logs and memory pressure

Independent engines run as owned local subprocesses, exchanging request/response JSON files; they are not loaded into the Chatterbox host environment. The launcher strips host Python paths and applies isolated Python mode. Windows cancellation targets the owned process tree. A process import/probe can succeed even when later native libraries fail while loading weights.

Read live stages and elapsed time before assuming a hung GUI: first import, checkpoint loading and CPU inference can take substantial time. Probe/generation/download logs go under Studio's `engine_logs`. Preserve the relevant log with version, engine, model, runtime path and device when reporting a failure; remove private script/voice/path information before sharing publicly.

Run memory-heavy speech and writing jobs sequentially when memory is tight. The code does not provide a proven fix or universal measured bound for startup/GPU queue latency. A known creator-machine Index access violation improved after closing the writer, but that observation does not diagnose every `0xC0000005`. Use the native faulting module/logs and resource conditions for triage.

Application close is deferred while generation, downloads, conversion or updates are active. Cancel/stop the relevant work and wait for it to finish before closing again. Chatterbox model transfer Stop waits for the current Hub file transfer; Qwen model tasks use subprocess termination. No general immediate-stop guarantee applies to every stage.

Sources: [isolated child environment](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/optional_engines.py#L250), [native failure hint](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/optional_engines.py#L70), [close behavior](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/app.py#L830).

## Kokoro DirectML graph cache

The Windows DirectML integration can create a derived padding-compatible ONNX graph under the shared Kokoro model folder's `directml` directory. The source model bytes and learned tensors are retained; the derived cache is keyed to the source and transformation version. CPU uses the original model. The historical validation reports approximately 114 MB additional shared cache use and real DirectML provider execution on the creator's machine. This is separate from downloading a second full model or changing graphics drivers.

See the [Kokoro validation record](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/KOKORO_VALIDATION.md) for its exact graph limitations, operator parity scope and measured samples. Those historical results do not establish identical audio across CPU/GPU or general quality across all scripts.

## Update checks

**Check for updates** queries the official GitHub Releases API for a newer stable version. Manual checking is the default; startup checking is opt-in. **View official release** opens a validated release page after a user click. Studio does not download or execute an installer, update models or install runtime dependencies automatically.

Alpha, beta and RC versions are intentionally excluded from stable update offers, even if their GitHub metadata is incorrect. A message saying no newer stable version exists does not mean the currently installed RC is general availability or that no newer prerelease exists. Check the release page when evaluating an RC. A failed network check is separate from voice generation.

Sources: [Updates UI](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/update_dialog.py#L32), [stable filtering and trusted URLs](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/update_checker.py#L47).

Next: [Storage and recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery) · [Troubleshooting](https://github.com/kaotickj/plagues-voice-studio/wiki/Troubleshooting-and-Accessibility) · [Testing provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance)
