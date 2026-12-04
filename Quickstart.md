# Quickstart

> **December 4, 2026:** See [Current development features](https://github.com/kaotickj/plagues-voice-studio/wiki/Current-Development-Features) for RC4 main, including Bark and MOSS. The public installer is still RC1. Detailed older procedures below preserve the validation baseline named in each section.

[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Installation](https://github.com/kaotickj/plagues-voice-studio/wiki/Installation-and-Platforms) · [Version matrix](https://github.com/kaotickj/plagues-voice-studio/wiki/Supported-Versions) · [Troubleshooting](https://github.com/kaotickj/plagues-voice-studio/wiki/Troubleshooting-and-Accessibility)

Choose an actual published package using [Installation and platforms](https://github.com/kaotickj/plagues-voice-studio/wiki/Installation-and-Platforms). Public RC1 downloads and current RC4 source differ; the current README also describes intended, unreleased RC4 outputs. The installer does not include speech weights. This procedure starts with the simplest Chatterbox workflow; optional engine setup is in [Engines and models](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models).

## 1. Prepare one model

Open **Model Manager**, choose **Chatterbox Nano**, review its local status and destination, then choose **Download selected model** if offered. Watch the log until completion. You need connectivity for the first download, space for weights/cache/temporary files, and permission to write the destination. Merely opening Model Manager starts no download.

Existing models may be discovered without another download. A directory or cache revision alone is not enough: required files must be present. A successful download or a runtime probe still needs a short generation test before relying on that setup.

Current RC4 source checks Nano/Turbo tokenizer assets as well as weights and enables Multilingual tokenizer repair. Older RC1 packages may differ. See [model recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models) rather than deleting complete weights to force a repair.

## 2. Prepare text and voice

Open **Narration Studio**. Choose **Nano, efficient English (CPU friendly)**, set **Processor → CPU**, and paste:

```text
Welcome to Plague's Voice Studio. This is my first recording.
```

Keep the first job short and unmarked. Nano can use **Built-in voice (when available)** only if the loaded model supplies one. Otherwise select **Import reference...**, give the reference a recognizable name, and select it in the voice list. Import accepts WAV, FLAC, OGG or MP3 and checks the decoded audio: longer than five seconds, at most two minutes, mono or stereo. The UI recommends 6–20 seconds of clean, single-speaker speech with no music. Only use recordings you own or have permission to clone.

Do not assume all models accept the same voice or tags. Turbo requires a reference; Kokoro uses its own presets. See [workflows](https://github.com/kaotickj/plagues-voice-studio/wiki/Voice-and-Narration-Workflows).

## 3. Generate and review

Leave the filename empty to use automatic naming, select **WAV (PCM 16-bit)**, and choose **Generate now**. Wait for the job to complete; initial model loading can be slow. **Cancel after current segment** stops the Chatterbox job at a segment boundary.

In RC4, leave **Current settings** and **Full document** selected for this first test, or inspect **Preview render plan** before generation. Choose **Play last result** to listen. Open **Export Library** to browse the result. RC4 separates **Render input** and **Original manuscript**; older builds have a single script preview. The preview comes from the matching JSON sidecar, not speech recognition. Keep that sidecar with the audio when copying or backing up exports.

If the file is silent, speech is incorrect, or the reference voice is poor, stop before batching: inspect the log and simplify the test. Valid audio file checks do not assess listening quality.

## 4. Save and expand

Use **Save text...** to save a reusable source script. For Chatterbox, validate app markup with **Check tags** before generating:

```text
Welcome back.[pause:0.8s]
[rate:0.90]Take your time with this sentence.[/rate]
```

For longer jobs, see [batch and narration workflows](https://github.com/kaotickj/plagues-voice-studio/wiki/Voice-and-Narration-Workflows). For Qwen3, IndexTTS or Kokoro, configure a native runtime and model paths under **Voice Engines**, choose **Test selected engine**, then generate a short plain-text WAV. Qwen and Index markup is not processed by the Chatterbox markup parser.

## Evidence and limits

These steps reflect [Narration Studio controls](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/app.py), [reference validation](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/voices.py) and [model handling](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/model_manager.py). No fresh online model installation, inference, audible playback or installed-app changes were performed while preparing this wiki. See [testing provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance).
