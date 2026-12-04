# Engines and models

> **December 4, 2026:** See [Current development features](https://github.com/kaotickj/plagues-voice-studio/wiki/Current-Development-Features) for RC4 main, including Bark and MOSS. The public installer is still RC1. Detailed older procedures below preserve the validation baseline named in each section.

[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Installation](https://github.com/kaotickj/plagues-voice-studio/wiki/Installation-and-Platforms) · [Version matrix](https://github.com/kaotickj/plagues-voice-studio/wiki/Supported-Versions) · [Storage](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery)

This page is grounded in merged RC4 source `fa33c43586dfc754f38841a90947db0ba98da125`, reviewed November 8, 2026. Public RC1 packages may not contain these later repairs. **UI support is not a guarantee that a fresh installation, every language or every device has been tested.** The standard host packages are model-on-demand. Runtime packages, model files and saved voice references are different things.

## Speech engines exposed in Studio

| Workflow | Engine/model | Voice input | Output and important limits |
| --- | --- | --- | --- |
| **Narration Studio** | Chatterbox Nano | Imported reference or built-in voice when supplied by the loaded model. | English; WAV/MP3; Studio markup and queue. CPU-friendly label is not a measured latency promise. |
| **Narration Studio** | Chatterbox Turbo | Imported reference required by job validation. | English; native Turbo/Nano vocal-event tags; WAV/MP3. |
| **Narration Studio** | Chatterbox Original English | Reference or available built-in voice. | English; expressiveness and CFG controls; WAV/MP3. Turbo vocal tags can be spoken literally. |
| **Narration Studio** | Chatterbox Multilingual V3 | Reference or available built-in voice. | 23 language choices; local Cangjie mapping and Chinese segmenter needed even for English. |
| **Voice Engines** | Qwen3-TTS 12Hz Base 0.6B / 1.7B | Existing local reference; transcript optional. | Ten language choices; WAV only; independent interpreter and Hub cache. |
| **Voice Engines** | IndexTTS 2.5 | Existing local reference. | Five language choices; emotion and duration factor; WAV only; independent repository, interpreter and checkpoints. |
| **Voice Engines** | Kokoro 82M v1.0 INT8 | One of six stock preset embeddings; no reference cloning. | English US/UK by preset; speaking speed; WAV only; separate ONNX interpreter, model and voice pack. |

Chatterbox languages: Arabic, Danish, German, Greek, English, Spanish, Finnish, French, Hebrew, Hindi, Italian, Japanese, Korean, Malay, Dutch, Norwegian, Polish, Portuguese, Russian, Swedish, Swahili, Turkish and Chinese.

Qwen choices: English, Spanish, French, German, Italian, Chinese, Japanese, Korean, Russian and Portuguese. Index choices are `EN`, `ES`, `JA`, `ZH`, `AR`. These lists describe request validation and selection controls, not a test of every language's pronunciation.

Kokoro presets: **Michael**, **Fenrir**, **Heart**, **Bella** (US); **George**, **Emma** (UK). Studio selects the matching accent. Saved reference voices belong to cloning workflows and cannot be converted into a new Kokoro preset by importing audio.

Sources: [Chatterbox models/languages and constraints](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/jobs.py), [optional-engine catalogue/presets](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/optional_engines.py), [optional request limits](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/optional_engines.py).

## Keep speech and writing models separate

Promotional Writer and separate DJ tools use text-generation GGUF models and a writing runtime. **Qwen3 Instruct is not Qwen3-TTS.** A text GGUF is not a replacement for speech weights. Script Prep requires no AI model. Shared storage can also contain imported ACE-Step/music or Ollama assets without making those supported Studio speech engines.

RC4 adds an explicit Linux Native Vulkan option for Qwen Base, separate from Python engines and the Chatterbox AMD ROCm route. Qwen native synthesis remains unqualified in the recorded RC4 tests; Index native generation is disabled. ACE-Step remains outside Studio speech support. Writer Vulkan and Kokoro DirectML are different backends; none changes the bundled CPU PyTorch into a GPU build. See [advanced configuration](https://github.com/kaotickj/plagues-voice-studio/wiki/Advanced-Configuration).

## Chatterbox through Model Manager

1. Open **Model Manager**, select the desired variant and read its status/destination.
2. Use **Download selected model** when available, review the confirmation, then allow the transfer to finish. Transfers require network access and may use several GB; the application does not publish a universal minimum disk/RAM requirement.
3. Read the diagnostic pane. **Refresh status** rechecks Chatterbox files; it does not render audio.
4. Return to **Narration Studio**, select that model, use CPU initially and generate a short test only when you are ready to perform inference.

The catalogue downloads from `ResembleAI/chatterbox-nano`, `ResembleAI/chatterbox-turbo`, or `ResembleAI/chatterbox`. Canonical new downloads go to `PlaguedAI/models/chatterbox/<key>`. Isolated application homes use `<app-home>/models/<key>`. Existing complete shared, prior-app or legacy model directories can be reused before a download. The read-only application bundle is another source when a separately built offline package contains models.

| Model key | Required files used by presence checks |
| --- | --- |
| `nano` | `ve.safetensors`, `t3_nano_v1.safetensors`, `s3gen_meanflow.safetensors`, `tokenizer_config.json`, plus `tokenizer.json` or both `vocab.json` and `merges.txt` |
| `turbo` | `ve.safetensors`, `t3_turbo_v1.safetensors`, `s3gen_meanflow.safetensors`, `tokenizer_config.json`, plus `tokenizer.json` or both `vocab.json` and `merges.txt` |
| `english` | `ve.safetensors`, `t3_cfg.safetensors`, `s3gen.safetensors`, `tokenizer.json`, `conds.pt` |
| `multilingual-v3` | `ve.pt`, `s3gen.pt`, `conds.pt`, `t3_mtl23ls_v3.safetensors`, `grapheme_mtl_merged_expanded_v1.json`, `Cangjie5_TC.json`; segmenter assets checked separately. |

These readiness checks require nonempty files. They are not complete cryptographic verification of Chatterbox checkpoints and do not prove successful model initialization or usable speech. If no complete local model is found, the core loader can fall back to upstream `from_pretrained`, which may fetch weights during first generation. For predictable offline use, complete explicit installation and a deliberate test render first.

**Stop** during a Chatterbox download is cooperative: it takes effect after the current Hugging Face transfer, not necessarily immediately. Completed/partial transfers may be reusable on retry; Studio does not automatically delete the user's cached models. Keep the application open until the task has stopped.

Source: [catalogue, discovery, validation and transfer implementation](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/model_downloads.py), [core loading fallback](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/engine.py).

## Multilingual tokenizer repair limitation

Multilingual requires local `Cangjie5_TC.json` plus the `spacy_ontonotes` segmenter (`features.msgpack` and `weights.npz`). The installer validates a pinned archive SHA-256, exact members, sizes and hashes. Generation uses the installed local assets.

**Fixed in current RC4 source:** **Tokenizer download required (select Download to repair)** now enables **Download selected model** while idle. Select Multilingual, run the repair and refresh status. Existing complete weights are reused. An older package may still show the previously disabled button; preserve weights and identify the exact app version rather than deleting the model to force a download.

Sources: [repair enablement](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/model_manager.py), [model discovery](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/model_downloads.py), [tokenizer installer](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/tokenizer_assets.py).

## Qwen3-TTS setup and cache discovery

Qwen uses a separate interpreter. On Windows, the source includes `scripts/setup_qwen_windows.ps1`, requiring 64-bit Python 3.12. It creates/reuses a separate environment and pins `qwen-tts`, Transformers, SoundFile and safetensors. It does not download speech weights during its import probe.

After reviewing the [official Qwen project and model terms](https://github.com/QwenLM/Qwen3-TTS), from the matching Studio source root:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\setup_qwen_windows.ps1
```

The helper prints the interpreter path. New default runtimes use `%LOCALAPPDATA%\PlaguedAI\runtimes\python\qwen3-tts\Scripts\python.exe`; existing older environments may be reused in place. In **Voice Engines**, browse to that printed **Qwen3 Python**, choose **Save runtime paths**, then **Test selected engine**. A probe checks installation/import readiness; it does not establish actual speech inference.

In **Model Manager**, select Qwen 0.6B or 1.7B, then use **Check Qwen cache** or **Download selected model** with the configured interpreter. Cache checks are local-only. Current source requires the primary config/weights, tokenizer config/vocabulary/merges, generation/preprocessor configuration, and speech-tokenizer config/weights/preprocessor file. Weight files must be at least 1,024 bytes and metadata must be nonempty. This replaces the older four-file heuristic; it remains a completeness check, not a checksum or inference test.

The download path uses `snapshot_download` with one worker and can resume existing cache files. On success Studio explicitly advises running generation to validate inference. Stop terminates the owned Qwen operation process. Diagnostics are stored in the app's `engine_logs` folder. The shared cache resolver prefers an existing legacy `HF_HOME` cache until a shared cache already exists or explicit consolidation is done; see [storage](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery).

Sources: [Windows Qwen helper](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/scripts/setup_qwen_windows.ps1), [Qwen cache/download script](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/model_downloads.py), [child cache environment](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/optional_engines.py).

## IndexTTS 2.5 setup

IndexTTS is not a Model Manager catalogue entry and has no complete graphical dependency/model installer. It needs its own repository, Python environment and checkpoints. Read the upstream [license and disclaimer](https://github.com/index-tts/index-tts), then follow the pinned [Windows/Linux IndexTTS installation guide](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/INDEXTTS_INSTALLATION.md).

The reviewed upstream revision is `d9e41aac89fd00b3d71497fddb287b7f24613712`; its Python requirement is **3.10 or 3.11**, not the host build's Python 3.12. The guide records a Linux 3.11.17 / Torch 2.8.0+rocm6.4 setup and pinned model manifest. CPU, NVIDIA CUDA and AMD ROCm need matching, separate dependencies. The upstream `uv sync --frozen` route defaults to CUDA and must not be applied over a working AMD environment.

Set **IndexTTS Python** and **IndexTTS repository** under Voice Engines and **Save runtime paths**. Current configuration checks accept repository-local `checkpoints/config.yaml`, or the configured shared Index checkpoint directory when the local config is absent. **Test selected engine** is an import/configuration probe, not speech acceptance.

A short Linux reference-conditioned GPU render through BigVGAN was recorded and accepted by the creator. Fresh Windows installation of the pinned revision, all languages and long-form Linux generation remain unqualified. Historical Windows success is a separate record. Do not extrapolate a short render's memory/timing to every workload.

Sources: [configuration validation](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/optional_engines.py), [detailed setup and qualification](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/INDEXTTS_INSTALLATION.md).

## Kokoro setup

Kokoro requires its own Python 3.12 environment and both `kokoro-v1.0.int8.onnx` and `voices-v1.0.bin`. The Windows helper supports separate CPU and DirectML environments. Do not install both ONNX Runtime distributions into the same environment: they provide the same Python module. The helper detects and rejects this mixture.

Windows first setup with explicit model download:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\setup_kokoro_windows.ps1 -DownloadModels
```

For a separate CPU-only environment:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\setup_kokoro_windows.ps1 -Backend CPU -DownloadModels
```

New default paths are `PlaguedAI/runtimes/python/kokoro-directml` or `kokoro-onnx`, with models in `PlaguedAI/models/speech/kokoro`. Existing complete defaults can be detected by Studio; custom paths must be saved in **Voice Engines**. The helper downloads from the pinned upstream `model-files-v1.1` release, verifies SHA-256, writes through temporary files and refuses to overwrite an existing file that differs from the pinned model. Choose a separate folder if you intentionally use different assets.

Use **Test selected engine** and then a deliberate short render to distinguish probe readiness from inference. Windows **Auto** prefers DirectML when available; explicit **DirectML GPU** should report unavailability rather than be described as successful GPU work. DirectML can still use CPU for unsupported operators. Linux offers CPU only in this UI.

Source: [Kokoro setup helper](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/scripts/setup_kokoro_windows.ps1), [platform-specific device controls](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/engine_lab.py).

## Linux optional-engine setup boundary

Use native Linux interpreters and actual model/repository paths. Windows `.exe` runtimes and copied Windows virtual environments are not Linux installations. RC4 supplies a detailed Index guide, but no complete automatic Linux installer for every optional engine.

For **AMD ROCm — external Chatterbox (experimental, Linux)**, configure the separate **ROCm Python** and **Chatterbox overlay** paths; the core bundle remains CPU-only. It requires existing local weights and explicit Linux ROCm support. Main-source jobs accept at most 1,000 prepared characters on this route. The recorded qualification is Original English, not every Chatterbox variant. See [compute configuration](https://github.com/kaotickj/plagues-voice-studio/wiki/Advanced-Configuration).

For Qwen **Native Vulkan**, provide a reviewed audio.cpp executable/hash and compatible converted model folder. It is explicitly selected, does not install/download a runtime, does not silently fall back to Python/CPU, and limits prepared text to 1,000 characters and the reference to 30 seconds. Required Vulkan0 placement/device declarations must pass. These are runtime-reported checks, not an independent hardware audit or proof of speech quality. **Index Native Vulkan Generate remains disabled.**

Sources: [ROCm adapter](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/rocm.py), [native adapter](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/native_vulkan.py), [backend controls](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/engine_lab.py).

## What installation tests establish

The source contains mocked/fixture tests for Chatterbox destination and cancellation, Qwen command completion/cache completeness, tokenizer checksum/member rejection and backend repair, optional-runtime isolation, and Kokoro request/provider rules. They intentionally avoid real model downloads. Reading those tests is not a new passing test run and a passing run would not establish a clean model installation.

A complete acceptance record should capture package/source version, platform, fresh/retained cache state, runtime path, download result/hash checks, probe result, short real inference and saved output/script metadata. Real download availability, disk exhaustion, proxy/TLS behavior, Windows fresh installs and listening quality remain distinct gates. This documentation task did not install or download models or run GPU generation.

Sources: [model tests](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/tests/test_model_downloads.py), [tokenizer tests](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/tests/test_tokenizer_assets.py), [release acceptance gates](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/RELEASE_READINESS.md).

Next: [Advanced configuration](https://github.com/kaotickj/plagues-voice-studio/wiki/Advanced-Configuration) · [Storage and recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery) · [Troubleshooting](https://github.com/kaotickj/plagues-voice-studio/wiki/Troubleshooting-and-Accessibility)


## Local audit fixes and remaining setup limits

The October audit's Multilingual repair, expanded Qwen readiness, shared Index checkpoint fallback, operation guards and narrower Nano/Turbo acquisition are present in merged RC4 source. Older local audit commit names are historical, not the current version to install.

No wiki update installs runtimes or models. File completeness, download success, probe success and real synthesis are separate gates. See [Testing and provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance) for release-specific and pending-work evidence.
