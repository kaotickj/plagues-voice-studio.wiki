# Release and support

[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Supported versions](https://github.com/kaotickj/plagues-voice-studio/wiki/Supported-Versions) · [Troubleshooting](https://github.com/kaotickj/plagues-voice-studio/wiki/Troubleshooting-and-Accessibility) · [Testing provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance)

Plague's Voice Studio is created by **KaotickJay (Kaotick Jay)**. The newest published download verified November 15, 2026 is **1.0.0rc1**, a prerelease. Merged source is **1.0.0rc4**. RC2 remains a draft and RC4 has no verified public release. No general-availability date or guaranteed support period is stated in the reviewed source.

## Current development is not a stable release

The newer Speak As work is published on `feature/linux-bethesda-export`, beyond
merged main. Its source tests pass, and a read-only merge comparison found no
conflicting main changes. That supports development integration, not a stable
release claim. Reconcile the separate RC4 launcher/checkpoint/GPU-lock and
smoke/packaging variants, qualify final Windows/Linux artifacts and data
preservation, complete supported microphone/listening/runtime acceptance, and
verify final checksums/assets. [Full current gate list](https://github.com/kaotickj/plagues-voice-studio/blob/49e0cf9d74e662a85f087e41014969306ba58fed/RELEASE_READINESS.md).

The October RC2 Windows setup exists but remains a draft; no latest-feature
Windows installer was built. No merge, release or paid build was performed by
this documentation update.


## Official downloads and update checks

Use the [official releases page](https://github.com/kaotickj/plagues-voice-studio/releases). Match the filename to the correct platform and verify it using that asset set's SHA-256 manifest. Current public assets include separate Windows and Linux formats and DJ companion downloads; a shared release page does not make the companions part of Studio's installer.

In Studio, choose **Check for updates**, then **Check now**. **View official release** opens a validated GitHub release page when offered. The optional **Check for updates automatically when Voice Studio starts** preference is off by default. This performs a metadata lookup, not software installation.

The checker accepts newer stable releases only and rejects drafts, prereleases and alpha/beta/RC version tags. A new RC may appear on GitHub without appearing as a stable update in the app. The app does not download or execute an updater, replace program files, or upload recordings/scripts in this lookup. GitHub receives the ordinary request for release metadata.

Source: [update checker](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/update_checker.py), [dialog](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/update_dialog.py), [tests](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/tests/test_update_checker.py).

## Upgrade, backup and rollback

Close generation jobs and Studio before replacing program files. Back up scripts, WAV/MP3 plus JSON sidecars, voice metadata/reference audio, engine configuration and relevant settings as described in [storage and recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery). Keep a verified copy of the prior installer/package and its checksum if rollback is important to you.

The Windows installer retains its existing identity, directory and settings identity for upgrades. Debian replaces packaged files and preserves per-user data on removal. Historical isolated lifecycle tests preserved seeded files; they do not certify every possible user profile or backward compatibility after a downgrade. There is no automatic rollback manager evidenced here. Restore only from your own verified backup and use paths compatible with the chosen version.

## What is still open

- Public RC4 installer/release qualification and publication remain distinct from the merged source. Do not substitute planned asset names or a local install for verified published binaries.
- Optional runtimes/models still require separate setup. Current source includes the earlier Multilingual/Qwen/Index readiness repairs, but file checks and mocked download tests are not full clean-machine onboarding.
- Original English Chatterbox ROCm and one short Index Linux GPU sample have recorded machine-specific execution/listening results. Other variants, longer scripts, other devices, fresh Windows Index setup and native Qwen Vulkan speech need their own acceptance.
- PR #14 merged Linux Wine-based Bethesda export into current RC4 source. Four real Wine exports and three local-process failure checks are recorded; native Windows, other Wine builds, WMAEncodeRS under Wine and in-game dialogue/lip-sync acceptance remain open.
- New-version startup/performance, reference fidelity and production workload acceptance must be measured on the exact installed build. A source test count is not a blanket acoustic or speed claim.
- Installers are unsigned. Model/full-offline redistribution remains subject to upstream terms.

See [current release readiness](https://github.com/kaotickj/plagues-voice-studio/blob/49e0cf9d74e662a85f087e41014969306ba58fed/RELEASE_READINESS.md), [Testing and provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance), and [Export and Bethesda](https://github.com/kaotickj/plagues-voice-studio/wiki/Export-and-Bethesda).

## Reporting a useful problem

First use **Help center**, the model/engine diagnostic log and **About → Diagnostics → Copy diagnostics**. A useful report includes:

- Visible Studio version, platform, package filename and whether this was a fresh installation or an upgrade.
- Engine, model choice, configured processor and separate runtime version/path where relevant.
- Exact action, expected result, actual error and a short reproducible script using synthetic text.
- Whether models were newly downloaded or already cached, and which stage failed.
- Relevant redacted log excerpt and whether a tiny plain-text CPU job works.

Do not publish private voice recordings, full personal scripts, credentials or unredacted personal paths. Diagnostics is an environment summary; its bundled-model note does not enumerate every cache.

Follow-up repository metadata on October 23, 2026 reports **Issues and Discussions enabled**. Use the repository's [Issues](https://github.com/kaotickj/plagues-voice-studio/issues) for a reproducible defect, or an appropriate existing [Discussion](https://github.com/kaotickj/plagues-voice-studio/discussions) for questions. No support email or response-time promise is stated here; preserve the maintainer's actual channel guidance and redact private data before posting.

## Credits and licensing

Original application design and development: **KaotickJay (Kaotick Jay)**. Chatterbox: Resemble AI; Qwen3-TTS: Qwen team; IndexTTS: its upstream authors; Kokoro: hexgrad and contributors, with the separately installed kokoro-onnx/ONNX Runtime stack. See the application's **About → Credits & licenses** and the repository's notices for full attribution.

Original code retains the [MIT license](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/LICENSE). Combined GUI binaries follow the [binary distribution notice](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/BINARY_LICENSE.md) and [third-party notices](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/THIRD_PARTY_NOTICES.md). Optional runtimes/models have separate terms, including IndexTTS's Bilibili Model Use License. Bethesda tools and game assets are supplied by the user. Voice permission and upstream Chatterbox watermark behavior remain relevant.

Voluntary project support: [GitHub Sponsors](https://github.com/sponsors/kaotickj), [Patreon](https://www.patreon.com/KaotickJay) and [PayPal](https://paypal.me/kaotickj). These links are also available under **Help → Support Project Development**; supporting the project does not change engine compatibility or model licenses.
