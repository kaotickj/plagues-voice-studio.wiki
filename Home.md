# Plague's Voice Studio wiki

Created by **KaotickJay (Kaotick Jay)**. Status checked **November 15, 2026**.
The latest published Voice Studio download is **v1.0.0rc1**, a prerelease.
An older RC2 Windows installer exists in an unpublished draft. There is no
published RC4 or stable release and no installer for the latest feature push.

Merged main remains `fa33c43`. Newer RC4 development, including **Speak As**,
is on `feature/linux-bethesda-export`; application source `e799e06` passed
**905 tests, 17 subtests, three skips**. [Current README](https://github.com/kaotickj/plagues-voice-studio/blob/49e0cf9d74e662a85f087e41014969306ba58fed/README.md)
and [release gates](https://github.com/kaotickj/plagues-voice-studio/blob/49e0cf9d74e662a85f087e41014969306ba58fed/RELEASE_READINESS.md) distinguish tested source,
older packages and remaining acceptance. A clean Git merge is not installer or
stable-release qualification.

The November 8 guides remain pinned to their reviewed main baseline unless a
section explicitly identifies the newer feature source. Start with
[supported versions](https://github.com/kaotickj/plagues-voice-studio/wiki/Supported-Versions),
[installation](https://github.com/kaotickj/plagues-voice-studio/wiki/Installation-and-Platforms), or
[Speak As development](https://github.com/kaotickj/plagues-voice-studio/wiki/Speak-As).

## Start here

| Goal | Read |
|---|---|
| Choose the right download and understand platform limits | [Supported versions](https://github.com/kaotickj/plagues-voice-studio/wiki/Supported-Versions), then [installation and platforms](https://github.com/kaotickj/plagues-voice-studio/wiki/Installation-and-Platforms) |
| Make a first recording | [Quickstart](https://github.com/kaotickj/plagues-voice-studio/wiki/Quickstart) |
| Install models, select runtimes or investigate cache status | [Engines and models](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models) |
| Move storage, reuse existing weights or protect work | [Storage, backup and recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery) |
| Tune environment overrides, diagnostics or source builds | [Advanced configuration](https://github.com/kaotickj/plagues-voice-studio/wiki/Advanced-Configuration) |
| Produce narration and manage voice profiles/batches | [Voice and narration workflows](https://github.com/kaotickj/plagues-voice-studio/wiki/Voice-and-Narration-Workflows) |
| Export recordings or prepare game dialogue assets | [Export and Bethesda](https://github.com/kaotickj/plagues-voice-studio/wiki/Export-and-Bethesda) |
| Use writing/script-preparation plugins or identify DJ additions | [Plugins and DJ tools](https://github.com/kaotickj/plagues-voice-studio/wiki/Plugins-and-DJ-Tools) |
| Use the observed local Mister/Mama speech panels | [Local DJ plugin addenda](https://github.com/kaotickj/plagues-voice-studio/wiki/Local-DJ-Plugin-Addenda) |
| Build a compatible plugin | [Plugin development](https://github.com/kaotickj/plagues-voice-studio/wiki/Plugin-Development) |
| Diagnose failures or find keyboard/help controls | [Troubleshooting and accessibility](https://github.com/kaotickj/plagues-voice-studio/wiki/Troubleshooting-and-Accessibility) |
| Understand updates, support and release gates | [Release and support](https://github.com/kaotickj/plagues-voice-studio/wiki/Release-and-Support) |
| See what was inspected, tested historically, or remains untested | [Testing and provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance) |

## Current boundaries

- Installers supply the host application. Models and optional engine runtimes remain separate.
- Current RC4 source includes **Current settings**, **Clear Narration**, **Natural Narration (Original English)**, selected-passage rendering, render-plan preview, and separate original/prepared script metadata.
- Model readiness now includes Nano/Turbo tokenizer assets, reachable Multilingual repair, expanded Qwen offline-file checks and Index shared-checkpoint fallback. Readiness is not a real inference or fresh-install guarantee.
- The host PyTorch remains CPU-only. RC4 provides a separately configured experimental **AMD ROCm** Chatterbox route. Original English and one short Linux IndexTTS GPU sample have recorded, machine-specific qualification.
- Qwen **Native Vulkan** is an explicit Linux source option with strict validation, not a qualified general GPU speech release. Index native Vulkan generation remains disabled. Kokoro uses six fixed presets and cannot clone references.
- Current source includes Linux Wine-based LIP/XWM/FUZ export, merged in [PR #14](https://github.com/kaotickj/plagues-voice-studio/pull/14). Its setup and evidence are documented under [Export and Bethesda](https://github.com/kaotickj/plagues-voice-studio/wiki/Export-and-Bethesda); it does not establish real game acceptance.
- Generic Promotional Writer and Pronunciation & Script Prep are bundled. Branded DJ tools and local character plugins have separate versions and validation.

## Documentation status

November 15 refreshed the home/version/release/install/provenance pages and added Speak As guidance. The paragraphs below describe the earlier baseline review, not a new audit of every page.

On November 8, all 15 then-current wiki pages were reviewed against that baseline source, release metadata and version-specific records. Public source citations are pinned to `fa33c43`; older RC1 package evidence remains clearly historical. PR #14 was merged November 8, but source publication and one verified local installation do not establish a public RC4 binary release.

No new app screenshot, model download, speech render, listening session or game test was performed for this wiki update. The repository product screenshot is an older interface, not proof of current RC4 controls. See [Testing and provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance).
