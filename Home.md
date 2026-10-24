# Plague's Voice Studio wiki

Created by **KaotickJay (Kaotick Jay)**. This guide documents the published-source baseline, its visible controls and the evidence available for **1.0.0rc1**, a release candidate. Reviewed **October 23, 2026**, against [source commit `5b3ed5e`](https://github.com/kaotickj/plagues-voice-studio/tree/5b3ed5e7a811e7950820359a3b91ce45dcb810aa).

The separate local audit candidate `2ca0f765b6c88a38d662e872d47b9012b08ffe4c` includes the earlier model/setup fixes at `486d618` and a Windows-only Bethesda production gate. It is unpublished; it has not replaced the installed app or the public packages. [Revision-specific evidence](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance#local-audit-candidate--separate-from-published-packages) distinguishes the earlier full source suite from the later targeted gate.

For basic installation, first recording and common recovery, start with the [README](https://github.com/kaotickj/plagues-voice-studio/blob/main/README.md). This wiki holds detailed configuration, workflows, plugin development and verification limits. A supported menu entry is not proof of a successful fresh install or of compatibility with every computer.

## Start here

| Goal | Read |
|---|---|
| Choose the right download and understand platform limits | [Supported versions](https://github.com/kaotickj/plagues-voice-studio/wiki/Supported-Versions), then [installation and platforms](https://github.com/kaotickj/plagues-voice-studio/wiki/Installation-and-Platforms) |
| Make a first recording | [Quickstart](https://github.com/kaotickj/plagues-voice-studio/wiki/Quickstart) |
| Install models, select runtimes or investigate cache status | [Engines and models](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models) |
| Move storage, reuse existing weights or protect work | [Storage, backup and recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery) |
| Tune environment overrides, diagnostics or source builds | [Advanced configuration](https://github.com/kaotickj/plagues-voice-studio/wiki/Advanced-Configuration) |
| Produce narration and manage voice profiles/batches | [Voice and narration workflows](https://github.com/kaotickj/plagues-voice-studio/wiki/Voice-and-Narration-Workflows) |
| Export recordings or prepare Windows game dialogue assets | [Export and Bethesda](https://github.com/kaotickj/plagues-voice-studio/wiki/Export-and-Bethesda) |
| Use writing/script-preparation plugins or identify DJ additions | [Plugins and DJ tools](https://github.com/kaotickj/plagues-voice-studio/wiki/Plugins-and-DJ-Tools) |
| Use the observed local Mister/Mama speech panels | [Local DJ plugin addenda](https://github.com/kaotickj/plagues-voice-studio/wiki/Local-DJ-Plugin-Addenda) |
| Build a compatible plugin | [Plugin development](https://github.com/kaotickj/plagues-voice-studio/wiki/Plugin-Development) |
| Diagnose failures or find keyboard/help controls | [Troubleshooting and accessibility](https://github.com/kaotickj/plagues-voice-studio/wiki/Troubleshooting-and-Accessibility) |
| Understand updates, support and release gates | [Release and support](https://github.com/kaotickj/plagues-voice-studio/wiki/Release-and-Support) |
| See what was inspected, tested historically, or remains untested | [Testing and provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance) |

## Current boundaries

- Application installers install program files and core dependencies. Models are obtained separately; optional Qwen3, IndexTTS and Kokoro runtimes need their own setup.
- Chatterbox Narration Studio and optional Voice Engines use different controls. Narration markup and batch behavior should not be assumed to apply to every engine.
- Kokoro uses fixed preset voices; it does not clone a reference recording.
- The generic Promotional Writer and Pronunciation & Script Prep are bundled. Branded DJ tools and locally installed character plugins have separate distribution and validation.
- The shipped core PyTorch packages are CPU builds. Experimental native Vulkan speech/music probes are outside supported Studio menus.
- Full Bethesda LIP/XWM/FUZ production is Windows-only. The local candidate removes its production UI/handoffs on Linux while retaining ordinary WAV/MP3 exports. Automated fixtures do not establish real Windows tools or in-game lip sync.
- The published-source Multilingual repair status can leave Download disabled; the unpublished local candidate contains a repair. See [model limitations](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models).

## Documentation status

These Wiki pages document the published-source baseline and have been reconciled with unpublished local candidate `2ca0f76`. Documentation publication does not publish that candidate or establish package/model/game acceptance. The application source references remain pinned to the reviewed public revision; revision-specific local audit evidence is identified separately.

No new user-app screenshots are included. The repository's existing product screenshot shows an older `0.3.0-alpha4` interface and is not evidence of the current release UI. Current labels and behavior are traced to committed UI code and tests, with limitations recorded in [provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance).
