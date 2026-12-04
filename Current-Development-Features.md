# Current development features

This guide describes [main at 907acdf](https://github.com/kaotickj/plagues-voice-studio/tree/907acdfe2b9cd487983144167d701cea792bdfa8), version **1.0.0rc4**, not the public RC1 installer. The frozen smoke test covers engine and model controls; it does not qualify every runtime, device or installer.

## Bark Large and MOSS VoiceGenerator

Open **Voice Engines**. **Test engine** checks configured assets; it does not generate speech or download dependencies.

| Engine | What to provide | First test |
| --- | --- | --- |
| **Bark Large** (experimental) | An isolated Python runtime, local Bark checkpoints, and a compatible encoded NPZ history prompt. A raw WAV is not a history prompt. The documented Transformers Large path requires GPU placement. | Generate a short sentence. Try cues sparingly and listen to how the model handles them. |
| **MOSS VoiceGenerator** (experimental) | On Linux, a configured audio.cpp Vulkan executable and the VoiceGenerator GGUF. Choose a description or one of eight labeled presets. MOSS is voice design, not reference-audio cloning. | Put the spoken words in the script box and the character description in the MOSS field. A preset or seed does not guarantee a fixed speaker identity. |

See [the source engine guide](https://github.com/kaotickj/plagues-voice-studio/blob/907acdfe2b9cd487983144167d701cea792bdfa8/OPTIONAL_ENGINES.md#bark-and-moss-voicegenerator-optional-development-engines) for setup and limitations.

## Narration, voice conversion, and effects

- **Narration Studio:** **Preview render plan** shows the planned input before generation. **Batch Queue** snapshots each Chatterbox job’s text, model, voice, and export settings. Do not assume these controls or markup apply to every Voice Engines model.
- **Reference transcripts:** Qwen3-TTS Base accepts an exact transcript of the selected reference. Without it, the documented fallback uses a speaker embedding without transcript conditioning.
- **Speak As:** hold the microphone control to capture a short take, then release to convert through the configured local runtime. See [Speak As](https://github.com/kaotickj/plagues-voice-studio/wiki/Speak-As) for setup and the 20-second capture limit.
- **Effect copies:** in **Voice Engines → Recordings and comparison**, select a WAV, choose **Robotic Radio** or **Demonic Double**, then select **Save effect copy**. The reviewed code accepts PCM16 mono/stereo WAV files at 8–48 kHz, up to two minutes. It writes a separate WAV without changing the original.
- **Bethesda on Linux:** RC4 source has a Wine-based workflow for separately installed tools. See [Export and Bethesda](https://github.com/kaotickj/plagues-voice-studio/wiki/Export-and-Bethesda) for output and verification boundaries.

Local and newer development builds may have more controls. Check the source and version for the copy you use before relying on a button shown in a demo.
