# Local DJ plugin addenda

[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Plugins and DJ tools](https://github.com/kaotickj/plagues-voice-studio/wiki/Plugins-and-DJ-Tools) · [Supported versions](https://github.com/kaotickj/plagues-voice-studio/wiki/Supported-Versions) · [Export and Bethesda](https://github.com/kaotickj/plagues-voice-studio/wiki/Export-and-Bethesda)

**Historical local installation note, October 23, 2026; retained in the November 8 wiki review.** These exact plugin files were not re-inspected in this update. Later installed runtime patches can differ, so the instructions below apply only to the recorded hashes, not every current installation. This page describes separately installed **Mister The Plague — Vulkan DJ 1.0.0rc1** and **Mama Mire — Vulkan DJ 1.0.0** by reading their installed README, manifest, panel and runtime code. These folders are absent from the reviewed host source packaging. This is not a promise that the official Voice Studio installer includes the plugins, models, native binaries, private voice references or prepared presets. No panel, worker, playback or inference was run for this documentation.

## Before using either panel

These are local Linux native presets for an existing audio.cpp Qwen3-TTS 0.6B Base/Vulkan recipe, independent of the general **Voice Engines** Python runtime configuration and Narration Studio controls. Both call an owned worker using the existing preset and request **Vulkan device 0**. Their runtime checks require placement evidence for both the talker and speech decoder before accepting a final output. There is no documented automatic CPU fallback.

The existing model volume must be mounted, the configured native runtime/reference must match the saved preset, and the shared GPU reservation must be available. The reservation waits cooperatively, up to 300 seconds in the inspected recipe; it is not permission to interrupt other GPU jobs. This reservation behavior describes the October 23 recipe only. Current host/candidate runtime behavior can differ; use the matching plugin documentation and do not infer or change current coordination settings from this historical record. If assets are missing or changed, restore/review the intended preset rather than downloading an arbitrary model or substituting a voice. Public installation automation and Windows support are not established for these local additions.

## Common workflow

1. Finish and review one DJ script in the standalone writer or another text editor. Use plain spoken wording; these panels do not invoke the host's Chatterbox narration-directive renderer.
2. Start/restart a compatible Voice Studio host after plugin installation. Choose the character under **Plugins**.
3. Paste the script into the character's script field. The panel permits 1–3,000 characters; the runtime also checks short-spot constraints described below.
4. Choose **Export folder → Browse…** for an absolute writable output directory. The panel defaults to the user's `Music/Plague's Voice Studio` folder.
5. When rendering is appropriate, choose the character's **Generate … · Vulkan** button. Read status messages while the owned worker waits/runs. **Cancel** requests stopping that worker; wait for idle before closing/retrying.
6. On success, the generated WAV path appears and **Play new spot** becomes available. Audition words, name pronunciation, voice, pacing, clipping and the full ending before importing it elsewhere.

Both write new uniquely named **24 kHz mono 16-bit WAV** files and retain a render working directory with request/command/log/receipt data. They refuse an existing final WAV. Keep a useful receipt/log with the result; it can contain the script and private model paths, so redact before sharing.

## Mister The Plague: reference-only conditioning

Choose **Plugins → Mister The Plague — Vulkan DJ…**, paste the reviewed text, choose the export folder, then **Generate Mister The Plague · Vulkan**. **Play voice reference** plays the configured reference recording; it is not an approved performance demo. **Play new spot** plays the most recent accepted output.

The local recipe uses reference-only speaker conditioning (`x_vector_only_mode=true`) because a matching reference transcript and approved pace sample were not available in its recorded setup. It preserves script spelling and uses native natural timing. Final loudness normalization does not apply tempo/pitch changes. The runtime requires at least three words and rejects invalid duration/output; the inspected duration cap is 240 seconds, not a promise that every long script will complete well.

The reference preparation tool converts the complete selected recording to a seekable mono 24 kHz PCM derivative without trimming or tempo/pitch changes, while leaving the original untouched. Preset checks verify the derivative/runtime identity. This is a maintainer/preset preparation route, not an instruction to overwrite a working private preset. Missing/changed data disables generation in the panel. The local README reports a prior native audition, but expressly does not claim an approved finished voice/performance; this documentation did not repeat or evaluate it.

## Mama Mire: approved pronunciation and overall pace

Choose **Plugins → Mama Mire — Vulkan DJ…**, paste the reviewed text, choose the export folder, then **Generate Mama Mire · Vulkan**. **Play approved sample** plays a retained demo; the demo is distinct from the synthesis conditioning reference. New scripts still need auditioning.

The display/script spelling stays **Mama Mire**. The inspected runtime substitutes the spoken input **Mama Meyer** for that name, implementing the documented pronunciation “Mire rhymes with fire.” It uses the saved reference and matching transcript (`x_vector_only_mode=false`). Its preset records a previously approved overall speaking pace; the runtime calculates a target duration, rejects extreme drift, then applies pitch-preserving tempo adjustment and loudness normalization.

The README describes calibration from a 50-word/17.5855-second sample (about 170.6 words per minute). That is a local preset basis, not a new measurement or guarantee of identical internal emphasis, pauses or speaker fidelity on every script. The runtime bounds its target to at most three minutes at that saved pace. Do not replace the demo and assume that this changes the conditioning reference or approvals.

## Find outputs and hand them off

The panels write into the chosen export folder; their code does not automatically register that folder with the host Export Library. Use **Export Library → Add folder... → Refresh** to find the WAVs, or use the saved path in another application's ordinary audio import.

There is a metadata compatibility limitation in the inspected local versions: their receipt sidecars store `script`/`spoken_text`, while the host's script preview and Bethesda transcript reader expect a `text` key. The WAV may be browseable while its script preview is empty. Preserve the receipt. For Bethesda production, use a correctly configured host and review/paste the finished recording's actual spoken wording into its transcript field. These local plugin versions do not themselves implement Bethesda conversion. Current merged RC4 includes a separate Linux Wine-based exporter documented under [Export and Bethesda](https://github.com/kaotickj/plagues-voice-studio/wiki/Export-and-Bethesda). Do not silently rename metadata fields or substitute reference words. This page does not claim automatic interpretation of the plugins' receipts by the host.

Broadcast Station has no matching API-1 Qt plugin interface evidenced by these packages. Import the finished WAV through its existing media workflow rather than copying PyQt6 plugin code into a different host. These panels do not install into or redesign Broadcast Station.

## Local evidence record

The read-only inspection covered `plugin.json`, `README.md`, `panel.py` and `runtime.py` in each installed code folder. Private `preset.json`, reference recordings, generated audio and personal settings are not included in this wiki. For identifying the exact inspected implementation:

| File | SHA-256 |
| --- | --- |
| Mister `panel.py` | `e054f354dc2804c38082b007a4b6eb57eed6cd0996617bbb91fe5b60ed401740` |
| Mister `runtime.py` | `2b8b6cb4d92d0e9a56d4f90adbf7fe5378c79d3f05c2a90abed1d50e0b4f50b8` |
| Mama `panel.py` | `a509d5d5fd37d565aa0eeccc62afa14e193b82c0fecc7f46776a7e88fde3ff7b` |
| Mama `runtime.py` | `4bbbeff598bad92661cfa88c646035962514ea27b569155ade0987996c991a17` |

For the host metadata contract, see [Export Library reader](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/export_metadata.py) and [Bethesda transcript reader](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/bethesda_export.py). Installation discovery and UI evidence are distinct from fresh inference, listening acceptance or public-release inclusion; see [Testing and provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance).
