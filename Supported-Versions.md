# Supported versions and capability matrix

> **December 4, 2026:** See [Current development features](https://github.com/kaotickj/plagues-voice-studio/wiki/Current-Development-Features) for RC4 main, including Bark and MOSS. The public installer is still RC1. Detailed older procedures below preserve the validation baseline named in each section.

[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Installation](https://github.com/kaotickj/plagues-voice-studio/wiki/Installation-and-Platforms) · [Engines and models](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models) · [Testing provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance)

Release/development snapshot refreshed **November 15, 2026**; older engine/platform rows retain their November 8 evidence. The public **v1.0.0rc1** release is marked **prerelease**, not general availability. Menu support, published assets, historical test reports and current local observations are different evidence categories.

## Versions and packages

| Version / artifact | Status and scope | Evidence and limits |
|---|---|---|
| Voice Studio Windows 1.0.0rc1 setup and slim portable | Published RC; model-on-demand, CPU PyTorch | Original tag commit `1538be7c5c67cfadc1f970145b5cd670db7910b1`. Recorded Windows frozen inference and installer acceptance exist; this documentation task did not rerun them. |
| Voice Studio Linux 1.0.0rc1 x86-64 portable | Added to the same release October 22; glibc ≥2.39 | Release notes identify subsequent `e07bbf8`/`1b906cb` Linux changes. Linux assets are not byte-equivalent to the original Windows tag source. Runtime/GUI/extraction success is reported; broad engine/hardware acceptance remains separate. |
| Voice Studio Debian package `1.0.0~rc1-1`, amd64 | Added October 22; Debian 13 acceptance target | Public filename `plagues-voice-studio_1.0.0.rc1-1_amd64.deb`. Install/reinstall/remove and seeded data checks are reported; not a universal desktop/inference guarantee. |
| Current merged `main`, `fa33c43` | RC4 source baseline; [PR #14](https://github.com/kaotickj/plagues-voice-studio/pull/14) merged November 8 | Preserves earlier RC4 narration/GPU/readiness changes and adds Linux Wine-based export. No public RC4 release/assets verified. |
| RC2 Windows installer | Uploaded October 25, still an unpublished draft | Build `40228431649` succeeded at `8ed5d5a`; EXE and unexpired installer artifact remain available to authorized maintainers. Not current RC4 code or a public download recommendation. |
| New feature source `e799e06`; docs `49e0cf9` | RC4 development on `feature/linux-bethesda-export` | 905 tests, 17 subtests, three skips; adds Speak As/direct conversion/Seed-VC. No matching final Windows/Linux installer. [Current gates](https://github.com/kaotickj/plagues-voice-studio/blob/49e0cf9d74e662a85f087e41014969306ba58fed/RELEASE_READINESS.md). |
| Historical feature head `0aaeb57` | Merged by `fa33c43`; same source tree | Local Debian package/install checks passed on the creator's machine. Voice Studio PR CI was deliberately skipped, not passed. See Export and Bethesda for exact tool/game limits. |
| Previous 0.3 alpha builds | Upgrade compatibility and historical evidence | Executable/installation names retain `030Experimental`; that name does not identify the visible release version. |
| Previous stable 0.2.4 and 0.1.x | Legacy compatibility references only | Separate identities and read-only legacy voice discovery are documented. No current support period or fresh revalidation is established here. |

The release metadata was checked directly through GitHub's read-only API. See the [official release and asset list](https://github.com/kaotickj/plagues-voice-studio/releases/tag/v1.0.0rc1), [tag source](https://github.com/kaotickj/plagues-voice-studio/tree/v1.0.0rc1), and [reviewed source](https://github.com/kaotickj/plagues-voice-studio/tree/fa33c43586dfc754f38841a90947db0ba98da125). Use each artifact's own manifest rather than historical local-build checksums.

## Platform scope

| Platform | Application package | Speech / acceleration limits |
|---|---|---|
| Windows 10+, x86-64 | Setup EXE or extracted slim portable; bundled app Python/core libraries | CPU core. Optional engine interpreters and weights separate. Kokoro DirectML is exposed on Windows with a compatible runtime; writer Vulkan is a separate text backend. CUDA requires a suitable runtime, not merely a menu choice. |
| Debian 13 amd64 | `.deb`, or complete extracted portable | Native Linux runtimes required. RC1 release notes record Kokoro CPU; RC4 source records Original English ROCm and a short Index GPU sample. Those later tests do not qualify the RC1 binary or every engine. |
| Other glibc x86-64 Linux ≥2.39 | Portable baseline only | Ubuntu 24.04-class ABI does not establish desktop acceptance on every distribution. System Qt/audio dependencies still needed. |
| ARM Linux, musl/Alpine, macOS, Android, 32-bit | No supported package evidenced in this snapshot | No release or test claim is made. |

## Speech engines

| Engine / choice in UI | Workflow and installation | Evidence scope / known limit |
|---|---|---|
| Chatterbox Nano | Narration Studio; managed model download | Historical final Windows frozen offline speech recorded. Intended compact CPU starting point; no fresh online install performed here. |
| Chatterbox Turbo | Narration Studio; managed model download; reference required | Supported by code/UI. The final frozen acceptance list does not separately name Turbo; do not treat a Nano test as Turbo evidence. |
| Chatterbox Original English | Narration Studio; managed model download | RC4 records real Original English AMD ROCm speech and creator listening acceptance on one Debian installation; the older Windows acceptance list is separate. |
| Chatterbox Multilingual V3 | Narration Studio; managed weights plus tokenizer assets | Historical Windows offline speech recorded. Tokenizer-repair button is reachable in current RC4 source; [details](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models). |
| Qwen3-TTS Base 0.6B / 1.7B | Voice Engines; separate Qwen Python environment; managed cache downloads | Both sizes have historical Windows frozen offline speech records. A cache check does not install Python/dependencies or prove inference. Linux fresh setup not established by those records. |
| IndexTTS 2.5 | Voice Engines; separate Python/repository/checkpoints; advanced setup | Historical Windows speech plus one short RC4 Linux ROCm sample are recorded. Fresh pinned Windows setup remains unqualified; no complete graphical installer or Model Manager entry. |
| Kokoro six presets | Voice Engines; separate ONNX Python runtime/model/voice pack | Historical Windows CPU/DirectML and release-note Linux CPU evidence. No reference cloning. No Model Manager entry; DirectML is Windows-only. |

Current RC4 source exposes a separate Linux **Native Vulkan** backend for Qwen Base with strict runtime/model validation. It has software-test coverage but no qualified real speech render in the RC4 record. Index native generation is disabled. ACE-Step and other music/vision probes remain outside Studio speech support. Historical Radeon experiments do not qualify newer adapters. See [release scope](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/RELEASE_NOTES_1.0.0rc4.md) and [build evidence](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/BUILD_VALIDATION.md).

## Plugins, companions and export

| Capability | Distribution / verification boundary |
|---|---|
| Promotional Writer | Generic bundled host plugin; separate local text model/runtime. Speech handoff requires reviewed text and does not generate automatically. |
| Pronunciation & Script Prep | Bundled host plugin; deterministic preparation/review workflow; not a speech engine. |
| DJ Writer 0.9.3 Windows | Separate published companion prerelease `dj-writer-v0.9.3`; not bundled host functionality. |
| DJ Writer 0.9.4 Linux / Ollama variants | Separate assets currently listed on the Voice Studio RC release. Their versions/runtime requirements and test limits are independent of Studio. See [DJ tools](https://github.com/kaotickj/plagues-voice-studio/wiki/Plugins-and-DJ-Tools). |
| Mister The Plague / Mama Mire | Historically observed installed in October 23 read-only manifests; not re-inspected November 8. Local plugins are absent from the reviewed host source packaging; no claim that official Studio downloads bundle them. See [local version-specific instructions](https://github.com/kaotickj/plagues-voice-studio/wiki/Local-DJ-Plugin-Addenda). |
| Chatterbox WAV/MP3 | Narration pipeline with sidecar metadata. MP3 requires FFmpeg availability. |
| Optional engine WAV | Voice Engines output with sidecar metadata. Do not assume the Chatterbox MP3/markup/batch controls apply. |
| Bethesda WAV/LIP/XWM/FUZ and dialogue handoff | Current RC4 source supports native Windows and Linux Wine-based conversion. See Export and Bethesda for configuration and actual tool checks. Structural fixtures do not establish playable codec audio or game acceptance. |

See [Plugins and DJ tools](https://github.com/kaotickj/plagues-voice-studio/wiki/Plugins-and-DJ-Tools), [Export and Bethesda](https://github.com/kaotickj/plagues-voice-studio/wiki/Export-and-Bethesda), and [Testing provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance) before interpreting a feature as release-ready.


## GPU and platform qualification

RC4 adds external AMD ROCm for Chatterbox, not Chatterbox Vulkan. Original English has recorded real GPU speech including reference conditioning/vocoder; Nano, Turbo and Multilingual GPU generation are not qualified by that result. One short IndexTTS 2.5 Linux ROCm render and listening acceptance is recorded; this does not establish longer scripts, all languages, fresh Windows setup or speedup.

Public RC1 assets, merged main, newer Speak As feature source and the tested local Debian package remain separate artifacts. Use [Testing and provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance) for evidence and [Export and Bethesda](https://github.com/kaotickj/plagues-voice-studio/wiki/Export-and-Bethesda) for the evolving export boundary.
