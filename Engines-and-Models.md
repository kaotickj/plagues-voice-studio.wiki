# Engines and models

**October 26 RC4 update:** the [detailed IndexTTS Windows/Linux installation guide](https://github.com/kaotickj/plagues-voice-studio/wiki/IndexTTS-Installation)
records exact source/model pins, Python/backend requirements, actual Linux
dependency ordering and current paths. Linux Index imports, verified weights and
offline frontend and short reference-conditioned GPU speech passed through the
vocoder; the short sample was accepted by the creator. Original English
Chatterbox has completed AMD ROCm GPU speech; it is not a Vulkan backend.
Qwen/native Vulkan generation and Index native generation remain unqualified.
The dated RC2 sections below retain historical behavior/evidence only.

[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Installation](https://github.com/kaotickj/plagues-voice-studio/wiki/Installation-and-Platforms) · [Version matrix](https://github.com/kaotickj/plagues-voice-studio/wiki/Supported-Versions) · [Storage](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery)

This page tracks RC2 behavior qualified locally at `ebb921a`; retained pinned RC1 links provide historical implementation context. **UI support is not a guarantee that a fresh installation, every language or every device has been tested.** The standard host packages are model-on-demand. Runtime packages, model files and saved voice references are different things.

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

Sources: [Chatterbox models/languages and constraints](https://github.com/kaotickj/plagues-voice-studio/blob/main/src/chatterbox_studio/jobs.py), [optional-engine catalogue/presets](https://github.com/kaotickj/plagues-voice-studio/blob/main/src/chatterbox_studio/optional_engines.py), [optional request limits](https://github.com/kaotickj/plagues-voice-studio/blob/main/src/chatterbox_studio/optional_engines.py).

Natural Narration is opt-in for **Original English only**, using generation CFG 0.3 with exaggeration/reference conditioning 0.5. Clear Narration retains supported CFG 0.5; Current settings preserves existing values. See [profile and passage workflows](https://github.com/kaotickj/plagues-voice-studio/wiki/Voice-and-Narration-Workflows#narration-profiles-and-selected-passages).

Qwen in this adapter uses **Base voice cloning** with reference audio and an exact transcript, or an explicitly labeled embedding-only fallback when no transcript is supplied. CustomVoice/VoiceDesign are separate APIs/model families, not silent switches. Saved instruction metadata does not train a model or establish instruction consumption. Index uses its selected engine emotion control; per-sentence vectors exported by a separate writer are not automatically applied.

## Keep speech and writing models separate

Promotional Writer and separate DJ tools use text-generation GGUF models and a writing runtime. **Qwen3 Instruct is not Qwen3-TTS.** A text GGUF is not a replacement for speech weights. Script Prep requires no AI model. Shared storage can also contain imported ACE-Step/music or Ollama assets without making those supported Studio speech engines.

Native Vulkan Qwen/Index and ACE-Step scripts in the repository are diagnostic experiments. They are outside the supported Studio engine selector. Writer Vulkan and Windows Kokoro DirectML are different backends; neither makes Chatterbox's CPU PyTorch package use the GPU. See [advanced configuration](https://github.com/kaotickj/plagues-voice-studio/wiki/Advanced-Configuration).

## Chatterbox through Model Manager

1. Open **Model Manager**, select the desired variant and read its status/destination.
2. Use **Download selected model** when available, review the confirmation, then allow the transfer to finish. Transfers require network access and may use several GB; the application does not publish a universal minimum disk/RAM requirement.
3. Read the diagnostic pane. **Refresh status** rechecks Chatterbox files; it does not render audio.
4. Return to **Narration Studio**, select that model, use CPU initially and generate a short test only when you are ready to perform inference.

The catalogue downloads from `ResembleAI/chatterbox-nano`, `ResembleAI/chatterbox-turbo`, or `ResembleAI/chatterbox`. Canonical new downloads go to `PlaguedAI/models/chatterbox/<key>`. Isolated application homes use `<app-home>/models/<key>`. Existing complete shared, prior-app or legacy model directories can be reused before a download. The read-only application bundle is another source when a separately built offline package contains models.

| Model key | Required files used by presence checks |
| --- | --- |
| `nano` | `ve.safetensors`, `t3_nano_v1.safetensors`, `s3gen_meanflow.safetensors`, `tokenizer_config.json`, plus either `tokenizer.json` or both `vocab.json` and `merges.txt` |
| `turbo` | `ve.safetensors`, `t3_turbo_v1.safetensors`, `s3gen_meanflow.safetensors`, `tokenizer_config.json`, plus either `tokenizer.json` or both `vocab.json` and `merges.txt` |
| `english` | `ve.safetensors`, `t3_cfg.safetensors`, `s3gen.safetensors`, `tokenizer.json`, `conds.pt` |
| `multilingual-v3` | `ve.pt`, `s3gen.pt`, `conds.pt`, `t3_mtl23ls_v3.safetensors`, `grapheme_mtl_merged_expanded_v1.json`, `Cangjie5_TC.json`; segmenter assets checked separately. |

These readiness checks require nonempty files. RC2 no longer marks Nano/Turbo installed from their three weight files alone; incomplete tokenizer metadata remains repairable through the explicit download path. Both supported tokenizer representations are accepted. They are not complete cryptographic verification of Chatterbox checkpoints and do not prove successful model initialization or usable speech. If no complete local model is found, the core loader can fall back to upstream `from_pretrained`, which may fetch weights during first generation. For predictable offline use, complete explicit installation and a deliberate test render first.

**Stop** during a Chatterbox download is cooperative: it takes effect after the current Hugging Face transfer, not necessarily immediately. Completed/partial transfers may be reusable on retry; Studio does not automatically delete the user's cached models. Keep the application open until the task has stopped.

Source: [catalogue, discovery, validation and transfer implementation](https://github.com/kaotickj/plagues-voice-studio/blob/main/src/chatterbox_studio/model_downloads.py), [core loading fallback](https://github.com/kaotickj/plagues-voice-studio/blob/main/src/chatterbox_studio/engine.py).

## Multilingual tokenizer repair

Multilingual requires local `Cangjie5_TC.json` plus the `spacy_ontonotes` segmenter (`features.msgpack` and `weights.npz`). Its installer verifies a pinned archive SHA-256, exact members, member sizes and member hashes before publishing files. Generation uses the installed local assets.

RC2 makes **Download selected model** available for **Tokenizer download required (select Download to repair)** as well as a missing model. Preserve the complete weights and use the repair action; do not delete a model directory to force another download. Backend/GUI regression coverage and real fresh network acquisition remain different evidence. The disabled-button inconsistency described in the October 23 RC1 audit is historical.

Sources: [tokenizer installer/local use](https://github.com/kaotickj/plagues-voice-studio/blob/main/src/chatterbox_studio/tokenizer_assets.py), [status generation](https://github.com/kaotickj/plagues-voice-studio/blob/main/src/chatterbox_studio/model_downloads.py), [button enablement](https://github.com/kaotickj/plagues-voice-studio/blob/main/src/chatterbox_studio/model_manager.py).

## Qwen3-TTS setup and cache discovery

Qwen uses a separate interpreter. On Windows, the source includes `scripts/setup_qwen_windows.ps1`, requiring 64-bit Python 3.12. It creates/reuses a separate environment and pins `qwen-tts`, Transformers, SoundFile and safetensors. It does not download speech weights during its import probe.

After reviewing the [official Qwen project and model terms](https://github.com/QwenLM/Qwen3-TTS), from the matching Studio source root:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\setup_qwen_windows.ps1
```

The helper prints the interpreter path. New default runtimes use `%LOCALAPPDATA%\PlaguedAI\runtimes\python\qwen3-tts\Scripts\python.exe`; existing older environments may be reused in place. In **Voice Engines**, browse to that printed **Qwen3 Python**, choose **Save runtime paths**, then **Test selected engine**. A probe checks installation/import readiness; it does not establish actual speech inference.

In **Model Manager**, select Qwen 0.6B or 1.7B, then use **Check Qwen cache** or **Download selected model**. Both require a valid configured interpreter. The host uses an isolated child interpreter and a shared Hub cache environment. A cache check is local-only. RC2 requires the main model and speech-tokenizer weights plus their config/preprocessor metadata, `tokenizer_config.json`, `vocab.json`, `merges.txt` and `generation_config.json`. Weight files must be at least 1,024 bytes; metadata must be nonempty. It does not trust revision metadata alone. This is a completeness check, not a hash/inference test.

**Historical RC1 readiness gap:** its four-file heuristic could miss required offline processor/tokenizer files. RC2 includes the repair introduced at `486d618`. Fresh setup and usable speech still require explicit acceptance; a complete cache is not proof of either. See [testing provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance).

The download path uses `snapshot_download` with one worker and can resume existing cache files. On success Studio explicitly advises running generation to validate inference. Stop terminates the owned Qwen operation process. Diagnostics are stored in the app's `engine_logs` folder. The shared cache resolver prefers an existing legacy `HF_HOME` cache until a shared cache already exists or explicit consolidation is done; see [storage](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery).

Sources: [Windows Qwen helper](https://github.com/kaotickj/plagues-voice-studio/blob/main/scripts/setup_qwen_windows.ps1), [Qwen cache/download script](https://github.com/kaotickj/plagues-voice-studio/blob/main/src/chatterbox_studio/model_downloads.py), [child cache environment](https://github.com/kaotickj/plagues-voice-studio/blob/main/src/chatterbox_studio/optional_engines.py).

## IndexTTS 2.5 setup

IndexTTS has no complete graphical dependency/model installer in this RC and is not a Model Manager catalogue entry. It requires Git, `uv`, its own repository/environment and checkpoints. Read the upstream [IndexTTS license and disclaimer](https://github.com/index-tts/index-tts) before setup; do not assume the application's license grants rights to redistribute its weights.

Windows advanced setup from the matching source root:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\setup_index_windows.ps1 -LicenseReviewed -DownloadModels
```

The helper defaults to CPU wheels, pins a new repository clone to the tested commit `d9e41aac89fd00b3d71497fddb287b7f24613712`, and applies explicit Windows dependency overrides using the compatibility helper. `-Backend CUDA` selects the upstream CUDA 12.8 wheel index; it is not proof of acceptance on that GPU. `-RepositoryDir` and `-ModelDirectory` allow explicit locations. Omitting `-DownloadModels` skips the checkpoint transfer.

Copy the printed interpreter and repository paths into **Voice Engines**, **Save runtime paths**, then **Test selected engine**. New defaults are `PlaguedAI/runtimes/index-tts-2.5` and `PlaguedAI/models/index-tts/2.5`. Existing runtime/checkpoint paths can be retained. RC2 requires `<repository>/indextts/infer_v2_5.py` and accepts checkpoint configuration from the repository or the configured shared checkpoint directory, matching the child runner. Fresh full onboarding, compatible dependencies and real inference remain acceptance gates.

Source: [Index setup helper](https://github.com/kaotickj/plagues-voice-studio/blob/main/scripts/setup_index_windows.ps1), [configuration validation](https://github.com/kaotickj/plagues-voice-studio/blob/main/src/chatterbox_studio/optional_engines.py).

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

Source: [Kokoro setup helper](https://github.com/kaotickj/plagues-voice-studio/blob/main/scripts/setup_kokoro_windows.ps1), [platform-specific device controls](https://github.com/kaotickj/plagues-voice-studio/blob/main/src/chatterbox_studio/engine_lab.py).

## Linux optional-engine setup boundary

Configure native Linux `bin/python` interpreters and actual model/repository paths. Windows PowerShell helpers, `.exe` runtimes and copied Windows virtual environments do not constitute Linux installers. This snapshot has no equivalent fully guided Linux installer for all optional engines. The adapter UI and subprocess protocol exist; fresh Linux optional-runtime installation and per-engine inference require separate evidence. Historical Windows tests do not close that gap. The Linux release notes separately report local Kokoro CPU validation; see [testing provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance) for dates and source scope.

## What installation tests establish

The source contains mocked/fixture tests for Chatterbox destination and cancellation, Qwen command completion/cache completeness, tokenizer checksum/member rejection and backend repair, optional-runtime isolation, and Kokoro request/provider rules. They intentionally avoid real model downloads. Reading those tests is not a new passing test run and a passing run would not establish a clean model installation.

A complete acceptance record should capture package/source version, platform, fresh/retained cache state, runtime path, download result/hash checks, probe result, short real inference and saved output/script metadata. Real download availability, disk exhaustion, proxy/TLS behavior, Windows fresh installs and listening quality remain distinct gates. This documentation task did not install or download models or run GPU generation.

Sources: [model tests](https://github.com/kaotickj/plagues-voice-studio/blob/main/tests/test_model_downloads.py), [tokenizer tests](https://github.com/kaotickj/plagues-voice-studio/blob/main/tests/test_tokenizer_assets.py), [release acceptance gates](https://github.com/kaotickj/plagues-voice-studio/blob/main/RELEASE_READINESS.md).

Next: [Advanced configuration](https://github.com/kaotickj/plagues-voice-studio/wiki/Advanced-Configuration) · [Storage and recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery) · [Troubleshooting](https://github.com/kaotickj/plagues-voice-studio/wiki/Troubleshooting-and-Accessibility)


## RC2 readiness fixes and remaining setup limits

RC2 includes reachable Multilingual repair, complete Qwen offline processor/tokenizer checks, Index shared-checkpoint fallback, operation guards, narrower Nano/Turbo weight downloads and the added Nano/Turbo tokenizer-readiness alternatives. These source repairs do not install optional runtimes or prove fresh model acquisition. Historical `2ca0f76` and focused `b072544` evidence remains identified separately in Testing and Provenance.

The October 23 Nano manifest audit estimated 1,942,099,748 bytes for that candidate versus 2,998,584,368 for the older/focused catalog. These historical revision-specific estimates are not a current download-size guarantee or an enforced quota. Read [candidate provenance and remaining acceptance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance#local-audit-candidate--separate-from-published-packages) before interpreting any readiness status as installation or synthesis success.
