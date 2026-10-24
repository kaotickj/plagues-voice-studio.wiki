# Release and support

[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Supported versions](https://github.com/kaotickj/plagues-voice-studio/wiki/Supported-Versions) · [Troubleshooting](https://github.com/kaotickj/plagues-voice-studio/wiki/Troubleshooting-and-Accessibility) · [Testing provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance)

Plague's Voice Studio is created by **KaotickJay (Kaotick Jay)**. Version **1.0.0rc1** is a release candidate for acceptance and feedback. No general-availability date or guaranteed support period is stated in the reviewed source.

## Official downloads and update checks

Use the [official releases page](https://github.com/kaotickj/plagues-voice-studio/releases). Match the filename to the correct platform and verify it using that asset set's SHA-256 manifest. Current public assets include separate Windows and Linux formats and DJ companion downloads; a shared release page does not make the companions part of Studio's installer.

In Studio, choose **Check for updates**, then **Check now**. **View official release** opens a validated GitHub release page when offered. The optional **Check for updates automatically when Voice Studio starts** preference is off by default. This performs a metadata lookup, not software installation.

The checker accepts newer stable releases only and rejects drafts, prereleases and alpha/beta/RC version tags. A new RC may appear on GitHub without appearing as a stable update in the app. The app does not download or execute an updater, replace program files, or upload recordings/scripts in this lookup. GitHub receives the ordinary request for release metadata.

Source: [update checker](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/update_checker.py), [dialog](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/update_dialog.py), [tests](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/tests/test_update_checker.py).

## Upgrade, backup and rollback

Close generation jobs and Studio before replacing program files. Back up scripts, WAV/MP3 plus JSON sidecars, voice metadata/reference audio, engine configuration and relevant settings as described in [storage and recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery). Keep a verified copy of the prior installer/package and its checksum if rollback is important to you.

The Windows installer retains its existing identity, directory and settings identity for upgrades. Debian replaces packaged files and preserves per-user data on removal. Historical isolated lifecycle tests preserved seeded files; they do not certify every possible user profile or backward compatibility after a downgrade. There is no automatic rollback manager evidenced here. Restore only from your own verified backup and use paths compatible with the chosen version.

## What is still open

- Installer automation for optional runtimes and model onboarding is incomplete. IndexTTS still has advanced setup rather than a complete graphical installer. Local candidate `2ca0f76` inherits repairs for the published-source Multilingual, Qwen and Index readiness gaps from `486d618`; those local fixes are not a new shipped package. See [revision-specific provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance).
- Fresh online model installation and recovery on target machines need dedicated acceptance. Cached offline speech and fake download tests are different evidence.
- Linux inference and optional-runtime acceptance need coverage beyond startup/package checks and recorded Kokoro CPU use.
- Full Bethesda LIP/XWM/FUZ production is Windows-only. Local candidate `2ca0f76` removes the Linux production UI/handoffs and retains ordinary WAV/MP3 exports. Fresh platform-gated packages, actual Windows FaceFX/xWMA utilities and in-game lip sync remain acceptance work.
- Listening quality, voice fidelity and production workload acceptance remain user checks. The completed source audit does not establish a new package-level latency/startup fix or acceptance.
- Installer signing infrastructure is not supplied in the reviewed release record. Model/full-offline redistribution needs review of the relevant upstream terms.

See the pinned [release-readiness record](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/RELEASE_READINESS.md) and [testing provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance) for dates and evidence boundaries.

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

Original code retains the [MIT license](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/LICENSE). Combined GUI binaries follow the [binary distribution notice](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/BINARY_LICENSE.md) and [third-party notices](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/THIRD_PARTY_NOTICES.md). Optional runtimes/models have separate terms, including IndexTTS's Bilibili Model Use License. Bethesda tools and game assets are supplied by the user. Voice permission and upstream Chatterbox watermark behavior remain relevant.

Voluntary project support: [GitHub Sponsors](https://github.com/sponsors/kaotickj), [Patreon](https://www.patreon.com/KaotickJay) and [PayPal](https://paypal.me/kaotickj). These links are also available under **Help → Support Project Development**; supporting the project does not change engine compatibility or model licenses.
