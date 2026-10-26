# Plague's Voice Studio wiki

Created by **KaotickJay (Kaotick Jay)**. Voice Studio is a general-purpose local tool for video narration, communication, storytelling and character dialogue. Optional plugins add specialized writing and production workflows. This draft tracks the **local 1.0.0rc4 candidate**, updated **October 26, 2026**, while retaining clearly dated RC1/RC2 evidence.

The locally installed RC4 revision is `2746de5dd41a87bd0eec6f596f95b7cde3399973`. Original English Chatterbox completed AMD ROCm GPU speech, including reference conditioning and the vocoder. The creator accepted the Plague audition and verified settings persistence; general manual acceptance remains conditional on Index installation. The separate Linux Index runtime, verified weights, adapter import and offline frontend passed; a short reference-conditioned GPU render passed through the vocoder; the short sample was accepted by the creator. Read the [detailed Windows/Linux Index guide](https://github.com/kaotickj/plagues-voice-studio/wiki/IndexTTS-Installation).

**Publication remains held.** Matching final Windows and Linux installers, required release checks and asset uploads are not complete. Refer to the [official Releases page](https://github.com/kaotickj/plagues-voice-studio/releases) for assets actually published. Historical RC2 evidence at `ebb921a` does not qualify RC4 binaries or every engine. See [Testing and provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance) for the separate evidence scopes.

For basic installation, first recording and common recovery, start with the [README](https://github.com/kaotickj/plagues-voice-studio/blob/main/README.md). This wiki holds detailed configuration, workflows, plugin development and verification limits. A supported menu entry is not proof of a successful fresh install or of compatibility with every computer.

## Start here

| Goal | Read |
|---|---|
| Choose the right download and understand platform limits | [Supported versions](https://github.com/kaotickj/plagues-voice-studio/wiki/Supported-Versions), then [installation and platforms](https://github.com/kaotickj/plagues-voice-studio/wiki/Installation-and-Platforms) |
| Make a first recording | [Quickstart](https://github.com/kaotickj/plagues-voice-studio/wiki/Quickstart) |
| Install models, select runtimes or investigate cache status | [Engines and models](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models) |
| Install IndexTTS 2.5 on Windows or Linux | [Detailed IndexTTS installation](https://github.com/kaotickj/plagues-voice-studio/wiki/IndexTTS-Installation) |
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
- Natural Narration is an optional Original English profile using CFG 0.3. Current settings preserves existing controls; Clear Narration retains CFG 0.5 where supported. No profile adds vocal effects. Preview and selected-passage rendering preserve the original manuscript separately from render input.
- Full Bethesda LIP/XWM/FUZ production is Windows-only. RC2 excludes its production UI/handoffs on Linux while retaining ordinary WAV/MP3 exports. Automated fixtures do not establish real Windows tools or in-game lip sync.
- RC2 includes the earlier model-readiness repairs and requires Nano/Turbo tokenizer metadata as well as weights. Fresh model acquisition and broad optional-engine acceptance remain separate checks; see [model setup](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models).

## Documentation status

These pages distinguish current RC2 behavior and local qualification from historical RC1 source citations. Documentation publication alone does not publish binaries or establish model/game acceptance. Release commit and CI run links will be reconciled after the release jobs finish.

No new user-app screenshots are included. The repository's existing product screenshot shows an older `0.3.0-alpha4` interface and is not evidence of the current release UI. Current labels and behavior are traced to committed UI code and tests, with limitations recorded in [provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance).
