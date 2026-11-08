# Exports and the Bethesda dialogue pipeline

[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Narration workflows](https://github.com/kaotickj/plagues-voice-studio/wiki/Voice-and-Narration-Workflows) · [Storage and recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery) · [Testing and provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance)

## Audio, scripts and metadata

Narration Studio exports **16-bit PCM WAV** or **192 kbps MP3**. Voice Engines exports **WAV only**. Export Library can browse WAV, MP3, FLAC, OGG and M4A recordings, including older/imported files; a browseable format is not a promise that every codec will play on every system. [Narration encoding](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/engine.py), [optional-engine validation](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/optional_engines.py), [browser formats](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/export_browser.py).

New audio has a same-stem `.json` sidecar, for example `bulletin.wav` with `bulletin.json`. RC4 Chatterbox metadata separates the original manuscript from prepared render input, scope and effective settings, alongside actual output path, engine/device, sample rate and time. The original retains its tags, punctuation and line breaks; the render input can contain only a selected passage and prepared English clock wording. **Save text...** is a separate explicit script export, useful before rendering. Keep sidecars beside their audio when copying or renaming files. Chatterbox chooses numbered filenames when an audio or matching metadata filename is already occupied; optional-engine validation refuses an existing output path. This is not an audio project format with editable tracks. [Metadata writer and reader](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/export_metadata.py), [collision handling](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/engine.py).

In **Export Library**, select the appropriate folder or choose **Add folder... → Refresh**. The browser scans recursively and displays at most 3,000 files per selected root. Select a recording to inspect **Render input** and **Original manuscript**, use **Copy script** to copy Render input, or choose **Open containing folder**. Older sidecars without prepared text show the original text in both views. Missing/unreadable metadata produces a clear status and empty preview; it cannot reconstruct text from audio. Double-clicking a recording starts playback. [Browser source](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/export_browser.py).

## Bethesda platform support clarification

**Published packages and merged source differ.** Public RC1 packages remain the latest verified download. Current RC4 main at `fa33c43` includes Linux Bethesda export, merged in [PR #14](https://github.com/kaotickj/plagues-voice-studio/pull/14) on November 8. The tested feature source `0aaeb57` has the same source tree as that merge. No public RC4 binary release is established.

On Linux, Studio runs user-supplied Windows LIP/xWMA tools through explicitly selected Wine and an initialized dedicated prefix; native FFmpeg prepares audio. This is **not** a native Linux xWMA codec or imported-LIP workflow: every export generates a new LIP. It does not install tools, a prefix, models or game resources automatically. Native Windows execution remains available in source but was not runtime-tested in this Linux change.

WMAEncodeRS depends on Windows Media Format; its selector entry is not proof of Wine compatibility. The four recorded real Wine exports used Creation Kit `xwmaencode`, not WMAEncodeRS. See [Linux setup/licensing](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/BETHESDA_LINUX.md), [exact validation](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/BETHESDA_LINUX_VALIDATION.md), [Microsoft xWMA documentation](https://github.com/microsoft/DirectXTK/wiki/XWBTool), and [WMAEncodeRS requirements](https://github.com/MSIVST/WMAEncodeRS).

## What Bethesda export supports

The **Bethesda Voice Export** tab consumes an existing recording. It prepares audio, invokes user-supplied converters, creates a FUZ container, and installs that FUZ into a chosen folder. It does not generate dialogue records, edit ESP/ESM/ESL plugins, infer VoiceTypes or response names, build BA2 archives, or verify a mod in the game.

The UI offers Fallout 4, Skyrim (2011), and Skyrim Special Edition / Anniversary Edition. These are selectable export profiles, not blanket claims of tested in-game compatibility. Real FaceFX/xWMA execution and in-game acceptance remain separate gates. The FaceFX path uses `USEnglish`; the tested Linux LIP cases are English. Do not infer multilingual lip-sync support from the speech engine's language list. [UI profiles](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/bethesda_widget.py), [pipeline](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/bethesda_export.py).

## Required tools and information

| Requirement | Where it comes from |
| --- | --- |
| Source recording and its actual spoken words | A completed narration or compatible existing recording |
| Owning plugin filename (`.esp`, `.esm` or `.esl`) | Your configured dialogue in the Creation Kit |
| Exact VoiceType EditorID | Your configured actor/dialogue voice assignment; not an NPC display name |
| Exact expected response basename | Creation Kit dialogue response/export information |
| Chosen LIP generator and `FonixData.cdf` | User-supplied FaceFXWrapper, or official CK LipGenerator for Fallout 4 only |
| Linux Wine executable and initialized dedicated prefix | Existing compatible local runtime; not the Proton launcher or a valuable game prefix |
| WMAEncodeRS or Creation Kit `xwmaencode` executable | Your local encoder installation; choose the matching **Encoder** entry |
| FFmpeg | Packaged `imageio-ffmpeg` resolution or a manually selected executable |
| Existing game **Data** folder or existing MO2 mod root | A writable target you intentionally select |

These external FaceFX/Fonix/xWMA resources are user supplied, not bundled. Current main offers native Windows execution and Linux execution through Wine, with the limited real-tool evidence below. Use legitimate tool installations and their applicable licenses. FaceFXWrapper's MIT wrapper code does not establish redistribution rights for embedded Creation Kit resources or Fonix assets. See the repository's [Bethesda release check](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/BETHESDA_RELEASE_CHECK.md).

## Configure and build one line

1. Generate and audition a short recording first. From **Export Library**, choose **Use selected for Bethesda export**; from **Voice Engines**, choose **Send selected to Bethesda Export**. Alternatively use **Choose audio...** or **Last narration** in the Bethesda tab.
2. Under **Saved mod project**, choose **New project** and enter **Project name**, **Game**, **Dialogue owner plugin**, **Destination type**, and **Exact destination root**. **Save project** stores these choices for later use.
3. Enter **VoiceType EditorID**. **Save voice profile** stores an assignment with the selected Chatterbox voice/model. Applying that saved assignment updates Narration Studio; it is not a voice-training action.
4. Review the dialogue transcript against the recording. New sidecars supply the recording's own script with bracketed tags removed. Old/imported audio may have no saved transcript; selecting it clears a stale line. Paste the actual words. **Copy dialogue from Narration Studio (remove tags)** explicitly copies the current editor, so use it only when that editor matches this recording.
5. Enter the **Exact expected response filename (extension optional)**. A value such as `000F1B2C_1` is only an illustrative basename, not a name to use for every line. Obtain the real filename from the Creation Kit.
6. Set **Lip generator**, the matching converter paths, **Windows tool runner**, **Encoder**, and 32 or 48 kbps bitrate. On Linux complete the Wine/prefix setup below; on Windows choose native execution. Leave **Keep WAV, XWM, LIP and transcript separately in this application's project files** selected if you want retained source material.
7. Choose **Check destination** and review the exact path. Previewing calculates the target; it does not create the project files or perform conversion.
8. Choose **Build LIP + XWM + FUZ and install to destination**. If a FUZ exists, the app asks before replacement and backs up the old FUZ when replacement is accepted.
9. Inspect the status and output. Then test the exact configured dialogue in the game before calling the asset accepted.

[UI implementation and transcript handoff](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/bethesda_widget.py), [project save/delete behavior](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/bethesda_widget.py), [build and overwrite confirmation](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/bethesda_widget.py).

## Destination examples

Both destination modes place `Sound/Voice` directly below the chosen root.

```text
Game Data mode:
<existing game Data>/Sound/Voice/ExampleMod.esp/ExampleVoice/<exact CK basename>.fuz

MO2 mod-root mode:
<existing MO2 mods/ExampleMod>/Sound/Voice/ExampleMod.esp/ExampleVoice/<exact CK basename>.fuz
```

Choose the actual **Data** folder for game Data mode. Choose the mod's root for MO2 mode, without adding a `Data` level. Filename fields reject paths and unsafe Windows names. Response names may omit the extension or use `.fuz`, `.wav`, `.lip` or `.xwm`; the installed output becomes `.fuz`. [Path validation](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/bethesda_export.py).

## Conversion and retained sources

The conversion stages are:

1. Resample to **16 kHz, 16-bit mono PCM WAV** for LIP generation.
2. Generate game-specific LIP using the selected generator and local Fonix data.
3. Resample to **44.1 kHz, 16-bit mono PCM WAV** for the selected xWMA encoder.
4. Validate nonempty LIP and complete RIFF/xWMA, then pack and round-trip-check a version-1 `FUZE` container.
5. Publish the completed FUZ into the target. A target appearing during a non-overwrite export is preserved rather than silently replaced.

The GUI stores retained WAV/LIP/XWM/transcript files under the current application data directory's `bethesda_source/<Plugin>/<VoiceType>/`, with overwritten FUZ backups in its `backups/` child. These files stay outside the mod deployment tree. Deleting a saved project removes its saved configuration; it does not delete generated audio or installed FUZ files. Use [Storage, backup and recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery) to locate the actual data root for your installation. [Retention and publication source](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/bethesda_export.py).

## Common failures

| Symptom | Check |
| --- | --- |
| Transcript empty after selecting audio | Find/paste the actual output script; do not use the reference speaker's transcript |
| Destination preview incomplete | Exact owning plugin, VoiceType, response basename and existing root |
| LIP tool fails or creates no file | Correct FaceFX/Fonix installation and game profile; the app reports the tool's exit/error details |
| Encoder returns success but export fails | Output must be real RIFF/xWMA, not renamed PCM/MP3 or a truncated file |
| Game plays no dialogue | Creation Kit response filename, owning plugin, VoiceType, destination deployment and game-side configuration |
| Lips do not match | Actual spoken words, correct game profile and real-tool/in-game acceptance; a valid FUZ container alone is insufficient |

## What has and has not been verified

Historical Windows export tests exercised paths, container validation, transcript handoff, overwrite protection and simulated external tools. Those fixtures are not actual compressed speech. The October 17 report recorded 144 tests including 85 focused export/handoff cases; it did not establish in-game playback.

Current source has four recorded **real Wine exports** plus three **local-process failure checks**, detailed below. Those results supersede the old blanket statement that no real Linux converter execution was available. They do not qualify native Windows execution, every encoder or in-game lip sync.

For each claimed game/version, the remaining acceptance is to deploy the exact dialogue, trigger it in game, listen through the complete line and check actor assignment and lip synchronization. A valid FUZ or successfully decoded xWMA is not that acceptance. See [Testing and provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance).

## Local platform-gate evidence

The October local gate at `2ca0f76` removed unsupported Linux production controls and reached the earlier RC4 main. November 8 PR #14 replaces that gate with explicit Linux Wine support. Its 121 targeted/source-GUI checks remain historical and are not the test count for the new Linux exporter. See [historical audit provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance#historical-october-source-audit).

## Linux setup and workflow

**Status:** merged source, not a public RC4 release. [PR #14](https://github.com/kaotickj/plagues-voice-studio/pull/14) merged feature `0aaeb57` as `fa33c43`. Local Debian installation of that feature head was verified; this does not qualify every machine. Follow the pinned [Linux dependency guide](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/BETHESDA_LINUX.md) for complete setup/licensing instructions.

1. Prepare one completed recording and its actual spoken transcript. Select Fallout 4, Skyrim (2011), or Skyrim Special Edition / Anniversary Edition. Obtain the exact owning plugin filename, VoiceType EditorID and response basename from your configured Creation Kit dialogue.
2. Under **Lip generator**, choose **Official CK LipGenerator (Fallout 4 only)** for Fallout 4, or **FaceFXWrapper (user supplied)** for the matching supported game profile. The official Fallout 4 generator is not a Skyrim generator.
3. On Linux set **Windows tool runner → Wine / Proton Wine executable**. Choose the actual Wine binary, for example `/usr/bin/wine` or your Proton distribution's `files/bin/wine`, **not the `proton` launcher**.
4. Set **Wine prefix** to an existing, initialized, dedicated absolute directory. Resolve a path such as `~/.local/share/pvs-bethesda/wine-prefix` before choosing it. Studio validates the prefix; it does not create or install one.
5. Select your legitimate `LipGenerator.exe` or `FaceFXWrapper.exe`, `FonixData.cdf`, and an `xwmaencode.exe` or WMAEncodeRS path matching the **Encoder** choice. Native FFmpeg is auto-discovered or explicitly selected, such as `/usr/bin/ffmpeg`. No alternative codec is silently substituted.
6. **Check tools and save settings** validates paths and configuration only. It does not execute a converter, download dependencies or prove a working Wine/tool combination. **Open Linux dependency guide** opens bundled read-only setup/licensing instructions.
7. Choose **Install into game Data directory** or **Install into MO2 mod root**, set the existing exact root and dialogue fields, then **Check destination**. The result is `Sound/Voice/<Plugin>/<VoiceType>/<Response>.fuz` beneath that root, without an extra Data folder in MO2 mode.
8. Review the transcript, tool/game selections and target before building. Existing FUZ replacement requires confirmation and a backup. The default keeps WAV/XWM/LIP/transcript in application project files outside the mod tree. Publication is atomic and rejects unsafe path components/symlink escapes.
9. Wait for completion or cancel the owned tool process. Each external-tool stage has a configurable timeout, default 240 seconds. A tool that exits zero without creating its required output is still a failure. This exporter does no speech synthesis or GPU locking.
10. Inspect outputs, then perform game-specific acceptance. New Linux configurations default to official Fallout 4 LIP plus CK encoding; existing saved FaceFX selections are preserved.

The tested FaceFX route required six vendor VKD3D DLLs from the same installed GE-Proton build's default prefix, three each in the new prefix's `system32` and `syswow64`. No existing files were replaced. The official Fallout 4 route did not need that addition. This is a specific tested prerequisite, not permission to download arbitrary DLLs or modify a working game prefix. Follow the bundled guide and matching vendor provenance.

## Linux real-tool validation

For feature head `0aaeb57` (same tree as merge `fa33c43`), recorded source/package validation includes **765 passed, 1 skipped, 17 subtests passed**, frozen runtime/Qt checks and **101 source comparisons**. Local installation checks confirmed the package source, retained runtime patches and all 60 checked existing user-state files. These are one-machine checks, not new speech generation, universal clean-install acceptance or hosted CI. Voice Studio PR CI was deliberately skipped, not passed.

The [real-tool report](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/BETHESDA_LINUX_VALIDATION.md) used **Debian 13, Python 3.12.14, GE-Proton 11-11 Wine 11.0 staging**, a new disposable prefix and a staging mod folder. Four real Wine exports passed:

- Official Fallout 4 LipGenerator plus Creation Kit xWMA and FUZ.
- FaceFXWrapper 0.41 Fallout 4.
- FaceFXWrapper 0.41 Skyrim.
- FaceFXWrapper 0.41 Skyrim Special Edition.

Successful outputs passed exact FUZ round-trip checks and real xWMA decode to non-silent **44.1 kHz mono** audio, including paths with spaces. No game installation or existing game prefix was modified.

Three additional negative controls used **harmless native Linux test processes in place of the LIP tool**, not Wine tools: exit-zero without output was rejected; a sleeping process timed out; and cancellation stopped that process. All preserved an existing destination and removed temporary output. They validate the shared process/export failure path, **not Wine process-tree cancellation**.

**Native Windows execution, in-game playback/animation, fresh-machine setup, other Wine versions and WMAEncodeRS-under-Wine compatibility remain unverified.** These results are recorded application validation, not tests rerun for the wiki.
