# Storage, backup and recovery

[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Engine setup](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models) · [Advanced configuration](https://github.com/kaotickj/plagues-voice-studio/wiki/Advanced-Configuration) · [Troubleshooting](https://github.com/kaotickj/plagues-voice-studio/wiki/Troubleshooting-and-Accessibility)

This page covers the existing storage layout retained by RC2, with historical RC1 source citations and a dated actual-upgrade result below. Plague's Voice Studio keeps program files, application state, model assets, Python environments, reference recordings and generated exports in separate locations. Replacing the program alone is not a complete backup or restore.

## Default locations

| Item | Windows | Linux |
| --- | --- | --- |
| Shared AI root | `%LOCALAPPDATA%\PlaguedAI` | `$XDG_DATA_HOME/PlaguedAI`, normally `~/.local/share/PlaguedAI` |
| Studio state | `<shared-root>/apps/voice-studio` | Same relative layout |
| Shared reference audio/index | `<shared-root>/voices`, `<shared-root>/voices.json` when shared mode is active | Same relative layout |
| Chatterbox models | `<shared-root>/models/chatterbox/<variant>` | Same relative layout |
| Hugging Face data | `<shared-root>/models/huggingface`, or a reused legacy cache | Same relative layout |
| Kokoro weights/voice pack | `<shared-root>/models/speech/kokoro` | Same relative layout |
| IndexTTS shared checkpoints | `<shared-root>/models/index-tts/2.5` | Same relative layout; configured repository checks still apply |
| Writing GGUFs/runtime | `<shared-root>/models/text`, `<shared-root>/runtimes/llama.cpp` in normal shared mode | Same relative layout |
| New default exports | `~/Music/Plague's Voice Studio` when `~/Music` exists; otherwise `<studio-state>/exports` | Same rule, using the literal `~/Music` path |
| Independent engine environments | Saved absolute paths; new setup helpers use the shared runtime tree | Saved native Linux interpreter/repository paths |

`PLAGUED_AI_HOME` overrides the shared root. An override changes lookup/default locations; it does not move an existing library. Existing saved custom absolute paths remain relevant. The default export resolver checks a literal `Music` directory; do not assume it automatically follows every localized/custom desktop Music location.

Hugging Face resolution deliberately preserves a preexisting cache: if the shared `models/huggingface` destination does not exist and a legacy `HF_HOME` (default `~/.cache/huggingface`) does, it reuses that legacy location. Once the shared destination exists, it is preferred. Optional engine children receive `HF_HOME`, `HF_HUB_CACHE` and `HUGGINGFACE_HUB_CACHE` derived from that resolver.

Sources: [shared storage contract](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/plagued_ai/__init__.py#L10), [Studio paths](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/paths.py#L23), [export location](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/pvs_library.py#L29).

## Important state files

Under Studio's state directory, preserve files and folders together rather than selecting only one profile:

- `optional_engines.json`: saved interpreter/repository/model paths.
- `character_profiles.json`: named characters and per-engine settings.
- `engine_logs/`: probe, download and generation diagnostics.
- Plugin state and profile libraries under the plugin's configured data directory.
- `bethesda_profiles.json`: current Bethesda project and voice mappings.
- `bethesda_source/`: retained Bethesda source/conversion files and backups, when created by that workflow.
- Other application-owned files present in the directory.

GUI preferences, the selected narration profile/custom controls, Export Library folder roots and Bethesda tool paths also use Qt **QSettings** with organization `KaotickJay` and application `PlaguesVoiceStudio`. They are outside the shared state directory, using the platform's Qt-native settings location. The old `KaotickJay/PlaguesVoiceStudio030Experimental` settings identity is read for missing preferences; current choices are not overwritten. Back up the relevant QSettings store separately when preserving the full GUI configuration. A data-home environment override does not itself change this QSettings identity.

An exported audio file's same-name `.json` sidecar stores the source script and generation metadata. RC2 keeps original manuscript, prepared/render input, render scope, voice ID/profile, effective settings and render plan separate; a selected passage must not be mistaken for the full manuscript. Keep the audio and its sidecar together. Moving only the WAV/MP3 loses the script metadata relationship. Keep external source scripts and original recordings as well if they matter to the project.

Sources: [engine/character stores](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/optional_engines.py#L175), [QSettings identity](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/app.py#L90), [missing-only settings migration](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/settings_migration.py).

## Legacy discovery and first-launch migration

Current writable state uses the stable shared `apps/voice-studio` path. On first launch, when that directory does not exist, the application can copy portable state from the prior `PlaguesVoiceStudio` or `PlaguesVoiceStudio-v030-Experimental` data directory. The copy is staged and committed only as a complete directory. An existing current destination is authoritative and is never merged over.

The migration excludes independent `engines`, `models`, `engine_logs`, `exports` and `__pycache__` directories, and avoids copying linked paths. When a shared `voices.json` already exists, it avoids copying the old voice index/audio. The original source directory remains unchanged; `migration.json` describes the copy. Failure cleans the temporary staging tree.

Chatterbox can reuse complete weights from prior app or legacy paths when running with canonical storage. Installed optional environments remain at their saved absolute paths. Virtual environments can contain absolute references; relocating them as ordinary folders can break them.

Legacy voice-library handling is conditional. With an active shared `voices.json`, Studio uses that shared library. Without shared mode it can expose stable `PlaguesVoiceStudio-v021` and old `ChatterboxStudio` reference libraries read-only, with prefixed IDs. A displayed read-only voice should be imported as a new copy if editing/removal is required. New reference imports copy audio rather than linking back to the source file.

Older exports remain browsable from known historical export directories. The old stable Bethesda project database is not automatically migrated; recreate or explicitly review/import compatible mappings in the current profile store.

Sources: [staged migration and excluded assets](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/paths.py#L39), [conditional voice library and read-only IDs](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/pvs_library.py#L54), [reference import](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/voices.py#L31).

## Backup procedure

1. Finish or cancel generation, downloads and plugin work, wait for the app to become idle, then close Studio and related model servers/writers.
2. Record Studio version, platform, package checksum, current shared root, custom app root and saved engine/model/export paths. Include any `PLAGUED_AI_HOME`, `HF_HOME` or app-home overrides you use to launch it.
3. Copy Studio state, the active voice index **and** its audio directory, all required exports **and** their sidecars, project files and plugin libraries to the backup. Back up the platform's QSettings data separately.
4. For offline recovery, also preserve model assets, their provenance/checksums and compatible optional runtime setup information. A small state-only backup cannot reconstruct large weights offline. Preserve original runtime paths when relying on an existing environment.
5. Preserve symlinks/junctions and their targets deliberately. A backup containing an alias without its target is incomplete. Verify that the backup resolves to actual files rather than only to original live locations.
6. Test a copy in an isolated data environment before replacing the live data tree. Confirm reference resolution, profiles, script sidecars and a representative export without overwriting the current library.

Studio has no single GUI command that produces a verified complete backup archive. These are operator steps, not a claim that restore acceptance has been performed for every profile or filesystem.

## Recover from common storage failures

| Symptom | Check and next action |
| --- | --- |
| Voices seem missing after an upgrade | Check the active shared root, operating-system/data scope and app-home override, then whether the active `voices.json` and referenced audio exist. Compare preserved indexes before assuming deletion. Restore index/audio as a matching set, or re-import original recordings/exemplars you have permission to use. |
| Optional engine path no longer exists | Keep model/state backups, recreate a compatible native environment or restore it at its original supported path, then select the actual interpreter in **Voice Engines** and save. A copied Windows venv is not a Linux runtime. |
| Existing models are not found | Check configured root/cache and exact variant filenames. Partial/zero-byte files are not ready. Restore the missing files or retry the explicit installer; do not delete the entire shared store. |
| New current data folder is empty while old data exists | Current destination blocks automatic merge by design. Back it up, compare both trees and reconcile selected compatible state deliberately; do not expect repeated launches to merge them. |
| A migrated old path is broken | Check the consolidation journal and real target. Restore the alias or recover the target from backup only after establishing where the complete data lives. Deleting a junction is not the same as safely deleting its target. |
| Export lacks its script preview | Confirm a matching `.json` sidecar with the same basename exists beside the audio. Older audio without saved metadata cannot reliably recover the original tagged source script. |
| Low disk space | Identify the actual cache/model/export volume. Cancel work and preserve partial/cache files until their purpose is known. Review duplicate assets with the audit tools below; do not treat similarly named speech and writing models as duplicates. |

In one investigated eleven-versus-five library discrepancy, the five-entry Debian index was byte-identical before and after RC2. The eleven-record index belonged to the original Windows data scope. No RC2 deletion was demonstrated, and six missing identities were not established. Check the original index and recordings/exemplars before re-importing; a package upgrade does not automatically merge separate Windows and Linux libraries.

If JSON state is malformed, preserve the failing file and its error before replacing anything. `optional_engines.json` and character stores report parsing errors; blindly deleting them loses custom paths/profiles. Restore a known-good matching backup or repair a copy first.

## Explicit consolidation and deduplication tools

These are advanced maintenance tools, separate from application installation. They audit by default and do not download models. From a matching source checkout:

```sh
python scripts/consolidate_voices.py
python scripts/consolidate_ai_storage.py
python scripts/deduplicate_ai_models.py
```

Review the reported paths and collisions before using `--apply`. Close Studio, writers and model servers first; keep a backup. The shipped default folder-relocation inventory is Windows-oriented (`LOCALAPPDATA` legacy paths); do not assume it discovers every Linux legacy installation merely because the Python can run there.

- Voice consolidation validates source paths/audio, preserves IDs and deduplicates identical audio by hash. It writes `voice-consolidation.json` and creates old-path compatibility links.
- Storage consolidation refuses destination conflicts, overlapping trees and cross-volume moves. It renames existing trees and creates compatibility links; it does not merge over another installation. It writes `storage-consolidation.json` before each step. If link creation fails, the current rename rolls back; already completed earlier steps remain journaled.
- Model deduplication hashes candidate large files and replaces only byte-identical copies inside the shared model root with hard links. It rechecks content before applying and writes `model-deduplication.json`. Hard-linked weights must be treated as immutable: editing one file in place changes the shared data.

On Windows compatibility directory links are junctions; on other platforms the helper uses symlinks. Old folder names may therefore be aliases rather than a second copy consuming space. Do not remove aliases while saved paths or older applications depend on them. These scripts have no universal automatic undo command; recovery follows their journals and the backup.

Sources: [folder consolidation](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/plagued_ai/consolidation.py), [voice consolidation](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/plagued_ai/voices.py), [hash/hard-link deduplication](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/plagued_ai/deduplication.py).

## Evidence boundary

Migration, no-overwrite behavior, failed-copy cleanup, voice IDs, model precedence, aliases and deduplication have synthetic/fixture test coverage in the source. Historical validation records also describe creator-machine migrations and seeded installer preservation checks. They do not promise schema downgrade compatibility, full disaster recovery or preservation of files outside the tested locations. No migration, consolidation, deduplication or restore was executed for this wiki edit. Separately, the tested Debian RC1-to-RC2 upgrade backed up **47 scoped metadata/plugin files** and preserved the existing **five reference records and paths**. This is a scoped result, not a universal recovery guarantee.

Sources: [storage migration tests](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/tests/test_storage_migration.py), [shared storage tests](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/tests/test_shared_storage.py), [testing provenance](https://github.com/kaotickj/plagues-voice-studio/wiki/Testing-and-Provenance).
