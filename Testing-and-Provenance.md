# Testing and provenance

[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Version matrix](https://github.com/kaotickj/plagues-voice-studio/wiki/Supported-Versions) · [Release and support](https://github.com/kaotickj/plagues-voice-studio/wiki/Release-and-Support) · [Troubleshooting](https://github.com/kaotickj/plagues-voice-studio/wiki/Troubleshooting-and-Accessibility)

Reviewed **November 8, 2026**. The current merged source is [`fa33c43586dfc754f38841a90947db0ba98da125`](https://github.com/kaotickj/plagues-voice-studio/tree/fa33c43586dfc754f38841a90947db0ba98da125) (**1.0.0rc4**); the newest published Voice Studio download remains **v1.0.0rc1**, marked prerelease. RC2 is an unpublished draft. Source, local packages and public downloads must not be treated as the same artifact.

## November 15 source and artifact update

The current feature application's `e799e06` tree passed **905 tests, 17 subtests,
three skips**, with Python 3.12, offscreen Qt, temporary state and offline model
settings. Subsequent commits change documentation only. See the
[pinned assessment](https://github.com/kaotickj/plagues-voice-studio/blob/49e0cf9d74e662a85f087e41014969306ba58fed/RELEASE_READINESS.md) and
[sync record](https://github.com/kaotickj/plagues-voice-studio/blob/49e0cf9d74e662a85f087e41014969306ba58fed/docs/SYNC_VALIDATION_20261115.md).
No new inference, microphone session or installer build was run for this update.

The RC1 Windows installer asset and RC2 draft installer asset responded to
read-only availability checks. The RC2 retained installer artifact is unexpired;
[its successful build](https://github.com/kaotickj/plagues-voice-studio/actions/runs/40228431649)
used `8ed5d5a`, not the current feature source. Neither current feature push
started Actions. Public RC1, draft RC2 and local RC4 evidence are not interchangeable.

Documented Debian Chatterbox/Index GPU speech, Linux real-tool Bethesda exports
and bounded Seed-VC trials remain useful but scoped evidence. The latter used
one natural recording, not a new live microphone session; Windows/frozen GPU
lifecycle and full supported-platform qualification remain open.


## Evidence labels

| Label | Meaning |
| --- | --- |
| Source/UI inspection | Behavior derived from pinned code, labels, validation and tests, not a runtime success claim. |
| Historical recorded test | A dated result in repository/release records; its platform, runtime and revision matter. |
| Mocked or synthetic test | Fixtures exercise contracts, not real downloads, codec audio, listening or game behavior. |
| Real-tool check | The actual external executable ran and its output was checked; still not in-game acceptance. |
| Local installed qualification | A result on one creator machine, not a public release or universal hardware claim. |
| Pending acceptance | Verification not established by the available evidence. |

## What this wiki update did

- Read all 15 existing pages and navigation from wiki revision `82e405c8ae7eb359aff1930348cb267bd9929700`.
- Compared the October 23 baseline with merged RC4 source, including model handling, narration profiles, GPU adapters, plugin contracts, export metadata, storage and packaging records.
- Rechecked release metadata and exact-main workflow/check results through GitHub. The wiki is initialized and populated; the old “Create the first page” observation described an earlier prepublication check only.
- Reconciled the merged Linux export work with the exact candidate commit, workflow and validation report, keeping source/installed evidence separate from public releases.
- Checked wiki navigation, source file references, Markdown/code-fence structure and whitespace before publication.

**Not performed by this wiki update:** model/runtime installation, model downloads, speech generation, GPU inference, audible playback, application installation, game deployment, converter execution or new app screenshots. The candidate validation results below are recorded separately and were not rerun for this wiki update. Historical local plugin files were not re-inspected and remain version/hash scoped.

## Current release and CI status

GitHub release metadata checked November 8 lists public Voice Studio RC1 and the separate DJ Writer prerelease. RC2 has `draft: true` and no publication date. There is no public RC4 release in the checked list. The current README's intended RC4 asset names are not verified downloads.

For the **previous main `6d52d85`**, [Windows run 40291122765](https://github.com/kaotickj/plagues-voice-studio/actions/runs/40291122765) concluded **failure**. Its isolated install/data-preservation, fresh Windows installer and release-publication jobs were **skipped**. The [Script Prep plugin run 40290422516](https://github.com/kaotickj/plagues-voice-studio/actions/runs/40290422516) passed. No new Actions run was triggered for this documentation audit, and these results must not be described as successful RC4 release qualification.

After the merge, the separate [DJ Writer Windows run 42512544135](https://github.com/kaotickj/plagues-voice-studio/actions/runs/42512544135) passed at `fa33c43` and uploaded its companion installer, portable and checksums. That result is not Voice Studio release qualification.

The original `v1.0.0rc1` tag resolves to `1538be7c5c67cfadc1f970145b5cd670db7910b1`. Linux assets later added to that release incorporate `e07bbf8` and `1b906cb`. The Windows tag and later Linux assets therefore have distinct provenance. Use the matching asset manifest, never a historical local-build checksum.

## RC4 source and local qualification

The merged source includes repairs previously described as unpublished: reachable Multilingual tokenizer repair, expanded Qwen offline-file checks, Index shared-checkpoint fallback, host operation guards, narrower Nano/Turbo acquisition and exact Export Library script handling. Nano/Turbo readiness also requires tokenizer files. These are implementation improvements, not proof of a fresh model acquisition or every runtime's compatibility.

Current narration includes optional profiles, selected passages, no-audio render-plan preview, English clock preparation and separate original/prepared text/effective settings. The recorded Natural Narration listening preference was bounded to two short voice comparisons; it does not prove better quality for every passage.

[RC4 release notes](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/RELEASE_NOTES_1.0.0rc4.md) and the [IndexTTS installation record](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/INDEXTTS_INSTALLATION.md) describe:

- Real Original English Chatterbox AMD ROCm speech including reference conditioning and vocoder execution, creator audition acceptance and settings persistence on the tested Debian installation.
- One short IndexTTS 2.5 Linux ROCm render through the installed adapter and observed BigVGAN GPU execution. The 4.23-second reference-conditioned WAV was finite and accepted by the creator.
- The instrumented cold Index run took 119.66 seconds overall, peak process RSS 8.70 GiB and peak Torch GPU allocation 6.04 GiB. There was no CPU comparison; these are not speedup, universal resource or acoustic-quality claims.

Nano/Turbo/Multilingual GPU speech, Linux Qwen speech on this RC4 stack and native Vulkan Qwen speech were not qualified by those tests. Index native Vulkan Generate remains disabled. Fresh Windows setup of the pinned Index revision remains unqualified. Source documents contain older “unpublished”/“uninstalled” wording; their historical preparation state does not override the current merge/release distinctions above.

## Merged Linux Bethesda source

[PR #14](https://github.com/kaotickj/plagues-voice-studio/pull/14) was merged November 8, 2026 at 18:57:16 UTC. Current main is `fa33c43586dfc754f38841a90947db0ba98da125`; its source tree matches tested feature head `0aaeb57b9d65b2aab47d22352ef779406a7d8c2d`. The change retains RC4 features and carried-forward runtime patches, with manual GPU scheduling and no artificial CPU-thread/RAM/VRAM caps. No public RC4 release is verified.

Recorded qualification is **765 passed, 1 skipped, 17 subtests passed**, frozen runtime/Qt checks and **101 source comparisons**. The local Debian package was installed and its source, four runtime modules and 60 existing user-state files checked. This is one-machine acceptance. Voice Studio PR CI was deliberately skipped and is not a passing release check.

The pinned [Linux validation record](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/BETHESDA_LINUX_VALIDATION.md) distinguishes **four real Wine exports** (official Fallout 4; FaceFXWrapper Fallout 4, Skyrim and Skyrim SE) from **three native-process failure controls** (exit-zero/missing output, timeout, cancellation). The latter use harmless local processes in place of the LIP tool and do not validate Wine process-tree cancellation. Real exports used Debian 13 / Python 3.12.14 / GE-Proton 11-11 Wine 11.0 staging and a new disposable prefix/staging mod. FUZ round-tripped exactly and real xWMA decoded to non-silent 44.1 kHz mono audio, including paths with spaces.

These results do **not** establish native Windows execution, fresh-machine setup, other Wine builds, WMAEncodeRS Wine compatibility, actual game dialogue or lip animation. Every export generates fresh LIP; there is no imported-LIP mode or native xWMA codec fallback. See [Export and Bethesda](https://github.com/kaotickj/plagues-voice-studio/wiki/Export-and-Bethesda) and [complete setup/licensing](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/BETHESDA_LINUX.md).

## Historical speech and packaging evidence

The following records are retained as history, not rerun by this wiki update and not relabeled as RC4 results:

| Record | What it reports | What it does not prove |
|---|---|---|
| [Final local RC acceptance](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/BUILD_VALIDATION.md#L75) | Frozen Windows offline Nano, Multilingual V3, both Qwen Base sizes, IndexTTS 2.5 and Kokoro; finite/non-silent output and matching script metadata. | Fresh online model installation; all Chatterbox choices; Linux; listening quality; reference fidelity; every hardware configuration. |
| [Windows acceptance and publication](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/RELEASE_READINESS.md#L28) | Isolated upgrade/reinstall/startup/uninstall retaining 15 seeded data files; source/package comparisons; published tag workflow `39527403701` passed. | Recovery of every real user profile; a rollback tested on the current user's computer; a new stable release. |
| [Linux release addendum](https://github.com/kaotickj/plagues-voice-studio/releases/tag/v1.0.0rc1) | Hosted native build, fresh extraction and Debian install/reinstall/remove checks; offline runtime/GUI/plugin startup; local Kokoro CPU speech on October 21. | Complete Linux optional-engine setup/inference matrix or broad desktop acceptance. |
| [Kokoro validation](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/KOKORO_VALIDATION.md) | Windows preset CPU/DirectML execution and profiling on the tested Radeon system. | Reference cloning, DirectML on Linux, other GPUs or a fresh environment installer. |
| [GPU audit](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/GPU_MODEL_AUDIT.md) | Isolated experimental model/backend results, with explicit failures and limitations. | That every probe is integrated into supported Studio menus or shipped. |

The October audit recorded [Windows run 39868121743](https://github.com/kaotickj/plagues-voice-studio/actions/runs/39868121743) passing at `5b3ed5e`. In [Linux run 39868121845](https://github.com/kaotickj/plagues-voice-studio/actions/runs/39868121845), build and Debian lifecycle jobs passed but fresh extraction/GUI startup was cancelled. Earlier [run 39558162073](https://github.com/kaotickj/plagues-voice-studio/actions/runs/39558162073) at `1b906cb` was reported as fully successful with the identical source tree. These old checks do not qualify current main.

## Historical October source audit

| Revision / artifact | Recorded result | Boundary |
| --- | --- | --- |
| `486d618ca016d22b4d433687faa595b5c297a3a1` | 342 passed, 1 skipped, 4 subtests; Python 3.12.15 source-overlay GUI including exact script/clipboard/stale-preview checks | Existing installed dependencies, not a new frozen package; Windows cancellation skip. |
| `2ca0f765b6c88a38d662e872d47b9012b08ffe4c` | 121 unique targeted cases plus Linux source-overlay GUI for the Windows-only Bethesda gate | Windows branches/spec rules simulated; no real converters or game check in that audit. |
| Focused `b072544b1326c0959b77654c406d9c969c00428b` payload | 53 embedded-module tests plus workspace frozen/rollback rehearsal | Only three readiness repairs, not later operation/download/platform changes; actual installation was not established by that record. |

The 342-test run is not reassigned to `2ca0f76`. Its final 121 targeted cases were 101 unaffected cases plus 20 corrected cases, after one obsolete assertion was removed and a real Qt busy-close case added. Thirteen recorded candidate hashes were matched in the earlier reconciliation. The 65 Bethesda cases at `486d618` used real FFmpeg on synthetic WAVs and real application packing, but simulated FaceFX/LIP/xWMA packets. No playable codec or game acceptance was established there.

The old Nano manifest analysis estimated 1,942,099,748 requested bytes and 4 GiB planning space for the full candidate, versus 2,998,584,368 bytes and 6 GiB for the focused/older catalogue. These were manifest-derived plans, not downloads, enforced quotas or current upstream-size guarantees. Old local audit revisions are retained for traceability, not recommended installation targets. Their repaired behavior has since reached merged source.

## Model, GUI and production acceptance still differ

Current tests cover required files and fake transfer completion, tokenizer archive/hash rejection, local repair, optional-process protocol/isolation/cancellation, profiles, text preparation, UI lifecycle, packaging and safe destinations. They intentionally do not download every model or install every external runtime. A successful GUI/no-audio diagnostic does not verify physical playback, every display/assistive technology or actual synthesis.

Keep each future result tied to the exact artifact/checksum, source revision, OS, engine/runtime/model pins, fresh versus cached assets, operation, logs and output checks. State whether it was mocked, real-tool, fresh install, speech/listening or in-game acceptance. Record failures/skips as explicitly as passes. Preserve private scripts, recordings, presets and personal paths outside public reports.
