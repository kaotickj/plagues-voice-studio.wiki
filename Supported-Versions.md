# Supported versions and capability matrix

[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Installation](https://github.com/kaotickj/plagues-voice-studio/wiki/Installation-and-Platforms) · [Engines and models](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models) · [Testing provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance)

Snapshot: **October 26, 2026**. **1.0.0rc4** is a locally installed candidate at `2746de5dd41a87bd0eec6f596f95b7cde3399973`; publication is held pending remaining Index and final Windows/Linux artifact gates. The RC1/RC2 entries below retain historical evidence. Local qualification, historical published assets and future hosted CI results are separate evidence.

## Versions and packages

| Version / artifact | Status and scope | Evidence and limits |
|---|---|---|
| Voice Studio 1.0.0rc4 local Debian candidate | Installed; retained RC3 rollback; public release held | Original English Chatterbox ROCm GPU speech completed. Plague audition accepted and settings restart persistence user-verified. Index Linux dependencies/models/frontend ready; short reference-conditioned GPU speech passed through the vocoder; short-sample listening accepted by the creator. Windows RC4 installer and final release assets not yet qualified/uploaded. |
| Voice Studio 1.0.0rc2 Windows setup/slim portable and Linux portable/amd64 DEB | Planned established CI outputs; publication gated | Local EBB Linux source/frozen/archive/upgrade evidence exists; final release commit is documentation/CI-only with identical application code. Do not infer hosted Windows or Linux job success before completion. |
| Voice Studio Windows 1.0.0rc1 setup and slim portable | Published RC; model-on-demand, CPU PyTorch | Original tag commit `1538be7c5c67cfadc1f970145b5cd670db7910b1`. Recorded Windows frozen inference and installer acceptance exist; this documentation task did not rerun them. |
| Voice Studio Linux 1.0.0rc1 x86-64 portable | Added to the same release October 22; glibc ≥2.39 | Release notes identify subsequent `e07bbf8`/`1b906cb` Linux changes. Linux assets are not byte-equivalent to the original Windows tag source. Runtime/GUI/extraction success is reported; broad engine/hardware acceptance remains separate. |
| Voice Studio Debian package `1.0.0~rc1-1`, amd64 | Added October 22; Debian 13 acceptance target | Public filename `plagues-voice-studio_1.0.0.rc1-1_amd64.deb`. Install/reinstall/remove and seeded data checks are reported; not a universal desktop/inference guarantee. |
| Historical October 23 reviewed `main`, `5b3ed5e` | RC1 source baseline for retained citations | Merge of Linux Debian packaging work. Not a newly published stable release or a new Windows binary. |
| Historical local audit candidate `2ca0f76` | Earlier unpublished stage; fixes inherited by RC2 | 121 targeted cases and Linux source-overlay GUI passed for the gate. The earlier 342-test suite belongs to `486d618`. No new distributable or native Windows acceptance. |
| Focused `b072544` payload | Separate three-readiness-fix artifact; no platform gate | 53 embedded-module tests and workspace rollback/frozen checks reported; production installation remains unverified. |
| Previous 0.3 alpha builds | Upgrade compatibility and historical evidence | Executable/installation names retain `030Experimental`; that name does not identify the visible release version. |
| Previous stable 0.2.4 and 0.1.x | Legacy compatibility references only | Separate identities and read-only legacy voice discovery are documented. No current support period or fresh revalidation is established here. |

At the October 23 audit, release metadata was checked through GitHub's read-only API. The following links describe historical RC1 artifacts, not the pending RC2 upload set. See the [official RC1 release and asset list](https://github.com/kaotickj/plagues-voice-studio/releases/tag/v1.0.0rc1), [tag source](https://github.com/kaotickj/plagues-voice-studio/tree/v1.0.0rc1), and [reviewed source](https://github.com/kaotickj/plagues-voice-studio/tree/5b3ed5e7a811e7950820359a3b91ce45dcb810aa). Use each artifact's own manifest rather than historical local-build checksums.

## Platform scope

| Platform | Application package | Speech / acceleration limits |
|---|---|---|
| Windows 10+, x86-64 | Setup EXE or extracted slim portable; bundled app Python/core libraries | CPU core. Optional engine interpreters and weights separate. Kokoro DirectML is exposed on Windows with a compatible runtime; writer Vulkan is a separate text backend. CUDA requires a suitable runtime, not merely a menu choice. |
| Debian 13 amd64 | `.deb`, or complete extracted portable | Native Linux runtimes required. Release notes report local Kokoro CPU inference; other optional engines and listening acceptance remain open. |
| Other glibc x86-64 Linux | Portable only when its declared ABI/dependencies fit | Read each artifact's BUILD-INFO and DEB dependencies. The locally qualified Debian 13 RC2 build uses glibc 2.41; hosted CI artifacts must carry their own build provenance. No universal distribution acceptance is implied. |
| ARM Linux, musl/Alpine, macOS, Android, 32-bit | No supported package evidenced in this snapshot | No release or test claim is made. |

## Speech engines

| Engine / choice in UI | Workflow and installation | Evidence scope / known limit |
|---|---|---|
| Chatterbox Nano | Narration Studio; managed model download | Historical final Windows frozen offline speech recorded. Intended compact CPU starting point; no fresh online install performed here. |
| Chatterbox Turbo | Narration Studio; managed model download; reference required | Supported by code/UI. The final frozen acceptance list does not separately name Turbo; do not treat a Nano test as Turbo evidence. |
| Chatterbox Original English | Narration Studio; managed model download; optional Natural Narration | Local CPU comparisons used built-in and authorized custom reference voices. CFG 0.3 was preferred on one short passage/seed; this is bounded listening evidence, not a general quality or latency benchmark. |
| Chatterbox Multilingual V3 | Narration Studio; managed weights plus tokenizer assets | Historical Windows offline speech recorded. RC2 includes tokenizer-repair access; fresh onboarding still needs acceptance; [details](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models). |
| Qwen3-TTS Base 0.6B / 1.7B | Voice Engines; separate Qwen Python environment; managed cache downloads | Both sizes have historical Windows frozen offline speech records. A cache check does not install Python/dependencies or prove inference. Linux fresh setup not established by those records. |
| IndexTTS 2.5 | Voice Engines; separate Python/repository/checkpoints; advanced setup | Historical Windows frozen offline speech recorded. Full graphical first-time installation remains incomplete; no Model Manager entry. |
| Kokoro six presets | Voice Engines; separate ONNX Python runtime/model/voice pack | Historical Windows CPU/DirectML and release-note Linux CPU evidence. No reference cloning. No Model Manager entry; DirectML is Windows-only. |

Native Vulkan Qwen/Index, ACE-Step, vision/text probes and related GPU audit experiments are **not supported Studio speech engines** merely because scripts or model files exist. Historical Radeon audit results do not add those backends to the application menu. See [release scope](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/RELEASE_NOTES_1.0.0rc1.md) and [build evidence](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/BUILD_VALIDATION.md).

## Plugins, companions and export

| Capability | Distribution / verification boundary |
|---|---|
| Promotional Writer | Generic bundled host plugin; separate local text model/runtime. Speech handoff requires reviewed text and does not generate automatically. |
| Pronunciation & Script Prep | Bundled host plugin; deterministic preparation/review workflow; not a speech engine. |
| DJ Writer 0.9.3 Windows | Separate published companion prerelease `dj-writer-v0.9.3`; not bundled host functionality. |
| DJ Writer 0.9.4 Linux / Ollama variants | Separate assets currently listed on the Voice Studio RC release. Their versions/runtime requirements and test limits are independent of Studio. See [DJ tools](https://github.com/kaotickj/plagues-voice-studio/wiki/Plugins-and-DJ-Tools). |
| Mister The Plague / Mama Mire | Verified installed locally per task context and read-only manifests. Local plugins are absent from the reviewed host source packaging; no claim that official Studio downloads bundle them. See [local version-specific instructions](https://github.com/kaotickj/plagues-voice-studio/wiki/Local-DJ-Plugin-Addenda). |
| Chatterbox WAV/MP3 | Narration pipeline with sidecar metadata. MP3 requires FFmpeg availability. |
| Optional engine WAV | Voice Engines output with sidecar metadata. Do not assume the Chatterbox MP3/markup/batch controls apply. |
| Bethesda WAV/LIP/XWM/FUZ and dialogue handoff | Full production is Windows-only; simulated tools do not establish real converter/game acceptance. RC2 excludes the unsupported Linux production UI/handoffs. Ordinary Linux WAV/MP3 export remains. |

See [Plugins and DJ tools](https://github.com/kaotickj/plagues-voice-studio/wiki/Plugins-and-DJ-Tools), [Export and Bethesda](https://github.com/kaotickj/plagues-voice-studio/wiki/Export-and-Bethesda), and [Testing provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance) before interpreting a feature as release-ready.


## Bethesda platform boundary

Full Bethesda LIP/XWM/FUZ production is Windows-only. RC2 omits the Linux production tab/handoff actions and excludes that UI module from Linux packaging. Ordinary WAV/MP3 export, portable format/project helpers and saved project data remain. Wine is not integrated or validated.

The earlier platform gate had 121 targeted tests. Current RC2 Linux frozen/upgrade qualification is recorded separately; actual Windows converter execution and in-game acceptance remain unrun. See [Bethesda workflow](https://github.com/kaotickj/plagues-voice-studio/wiki/Export-and-Bethesda) and [revision-specific test evidence](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance#local-audit-candidate--separate-from-published-packages).
