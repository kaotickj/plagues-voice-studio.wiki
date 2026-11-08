# Advanced configuration

[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Engine/model setup](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models) · [Storage and recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery) · [Troubleshooting](https://github.com/kaotickj/plagues-voice-studio/wiki/Troubleshooting-and-Accessibility)

This page documents controls and configuration boundaries in merged `1.0.0rc4` source `fa33c43586dfc754f38841a90947db0ba98da125`, reviewed November 8, 2026. Public RC1 packages may have older controls. Setup examples describe actions a user may choose to run; they were not executed during wiki preparation.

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

Sources: [root/cache resolution](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/plagued_ai/__init__.py), [app-home precedence](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/paths.py), [QSettings and export resolver](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery).

## Choose compute per engine

| Engine | Available RC4 source choices | Meaning and evidence limits |
| --- | --- | --- |
| Chatterbox host | Auto, CPU, Host PyTorch GPU (CUDA / ROCm) | The standard frozen host Torch is CPU-only. GPU requires a compatible runtime; a menu item cannot supply it. |
| Chatterbox external | AMD ROCm — external Chatterbox (experimental, Linux) | Separate ROCm Python and reviewed Chatterbox overlay, existing local weights; no automatic CPU fallback. Original English has recorded real GPU qualification. |
| Qwen3/IndexTTS Python | CPU, Auto, GPU via PyTorch (CUDA / ROCm runtime) | Uses the saved independent interpreter. One short Linux Index ROCm sample is recorded; this is not a general speed/quality claim. |
| Qwen Native Vulkan | Explicit Linux backend, Vulkan GPU 0 (no fallback) | Reviewed audio.cpp executable/hash and converted models; strict placement checks. Software coverage exists, real RC4 native Qwen speech remains unqualified. |
| Index Native Vulkan | Configuration/probe only | Generate remains disabled pending qualified native execution; Python Index is separate. |
| Kokoro Windows | Auto (prefer DirectML GPU), DirectML GPU, CPU | Independent ONNX runtime. Some unsupported operations may execute on CPU. |
| Kokoro Linux | Auto (CPU), CPU | Windows DirectML is not offered. |
| Promotional/DJ writer | Its own AI Setup interface | Text-generation CPU/Vulkan runtime, not a speech backend. |

A selected GPU, successful import probe or runtime-reported device name is not sufficient GPU evidence. Check the generation backend and actual execution record. ROCm uses PyTorch's `torch.cuda` API name for AMD HIP; it is not NVIDIA CUDA or Vulkan. Do not replace a working runtime or change system drivers just to match a control label.

The merged November 8 source preserves manual GPU scheduling and removes artificial CPU-thread/RAM/VRAM caps from the carried-forward runtime patches. The **Legacy GPU lock (ignored)** field is retained for compatibility; cancellation, timeouts, hardware/output checks and no-silent-fallback behavior remain. This is not an automatic resource scheduler or a promise that simultaneous heavy AI workloads are safe on every machine. RC1 packages do not acquire these changes automatically. See [version-specific evidence](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance).

Sources: [Narration controls](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/app.py), [Voice Engines controls](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/engine_lab.py), [ROCm](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/rocm.py), [Vulkan](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/native_vulkan.py).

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

The application restores model, processor, external ROCm paths, export format, narration profile and custom tuning through QSettings. Last-reference selection is saved separately. Current settings, Clear Narration and Natural Narration preserve distinct effective values; switching back to Current settings restores the custom controls. The entire script/editor is not automatically a durable project merely because preferences persist; save important text explicitly.

Sources: [job validation/defaults](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/jobs.py), [model cache and render](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/engine.py), [saved UI settings](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/app.py).

## Optional runtime paths and character presets

Use **Voice Engines → Engine environments**, browse to the actual independent interpreter, repository/model folders, then choose **Save runtime paths**. Selecting a Python-looking file is only preliminary validation. **Test selected engine** launches a probe; a successful probe is separate from loading model weights and generating real audio.

Runtime locations are saved in `optional_engines.json`. Named characters are saved in `character_profiles.json`, retaining shared reference information and separate engine choices. Reusing one character name for Qwen and Index does not train or merge their weights. Qwen's reference transcript is optional and can help fidelity; Index's emotion is a requested control, not a guarantee of perceived emotion.

Python optional-engine text is limited to 1–5,000 nonblank characters per generation, including a prepared-text length check. Native Vulkan and external Chatterbox ROCm have a 1,000-prepared-character limit in current source. Qwen/Index accept local WAV, MP3, FLAC or OGG references. Outputs are WAV only and existing recordings are not overwritten. Output names are made unique. Chatterbox markup is not parsed by this optional workflow; use plain spoken text. The Chatterbox queue does not apply to the optional engine tab.

**Speed has opposite meanings:** Kokoro speaking speed above `1.0` is faster; Index's duration factor above `1.0` is slower. Both accept `0.5–2.0`. Qwen Base does not use this field. Kokoro character profiles retain preset/speed and cannot supply arbitrary reference cloning. Qwen/Index comparison runs sequentially; Kokoro is excluded from that cloning comparison.

Sources: [request validation](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/optional_engines.py), [runtime/profile stores](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/optional_engines.py), [dynamic speed/preset controls](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/engine_lab.py).

## Cancellation, logs and memory pressure

Independent engines run as owned local subprocesses, exchanging request/response JSON files; they are not loaded into the Chatterbox host environment. The launcher strips host Python paths and applies isolated Python mode. Windows cancellation targets the owned process tree. A process import/probe can succeed even when later native libraries fail while loading weights.

Read live stages and elapsed time before assuming a hung GUI: first import, checkpoint loading and CPU inference can take substantial time. Probe/generation/download logs go under Studio's `engine_logs`. Preserve the relevant log with version, engine, model, runtime path and device when reporting a failure; remove private script/voice/path information before sharing publicly.

Run memory-heavy speech and writing jobs sequentially when memory is tight. The code does not provide a proven fix or universal measured bound for startup/GPU queue latency. A known creator-machine Index access violation improved after closing the writer, but that observation does not diagnose every `0xC0000005`. Use the native faulting module/logs and resource conditions for triage.

Application close is deferred while generation, downloads, conversion or updates are active. Cancel/stop the relevant work and wait for it to finish before closing again. Chatterbox model transfer Stop waits for the current Hub file transfer; Qwen model tasks use subprocess termination. No general immediate-stop guarantee applies to every stage.

Sources: [isolated child environment](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/optional_engines.py), [native failure hint](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/optional_engines.py), [close behavior](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/app.py).

## Kokoro DirectML graph cache

The Windows DirectML integration can create a derived padding-compatible ONNX graph under the shared Kokoro model folder's `directml` directory. The source model bytes and learned tensors are retained; the derived cache is keyed to the source and transformation version. CPU uses the original model. The historical validation reports approximately 114 MB additional shared cache use and real DirectML provider execution on the creator's machine. This is separate from downloading a second full model or changing graphics drivers.

See the [Kokoro validation record](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/KOKORO_VALIDATION.md) for its exact graph limitations, operator parity scope and measured samples. Those historical results do not establish identical audio across CPU/GPU or general quality across all scripts.

## Update checks

**Check for updates** queries the official GitHub Releases API for a newer stable version. Manual checking is the default; startup checking is opt-in. **View official release** opens a validated release page after a user click. Studio does not download or execute an installer, update models or install runtime dependencies automatically.

Alpha, beta and RC versions are intentionally excluded from stable update offers, even if their GitHub metadata is incorrect. A message saying no newer stable version exists does not mean the currently installed RC is general availability or that no newer prerelease exists. Check the release page when evaluating an RC. A failed network check is separate from voice generation.

Sources: [Updates UI](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/update_dialog.py), [stable filtering and trusted URLs](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/update_checker.py).

Next: [Storage and recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery) · [Troubleshooting](https://github.com/kaotickj/plagues-voice-studio/wiki/Troubleshooting-and-Accessibility) · [Testing provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance)
