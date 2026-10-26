# Testing and provenance

**October 26 RC4 update:** locally installed application revision `2746de5dd41a87bd0eec6f596f95b7cde3399973`. Original English Chatterbox completed reference-conditioned ROCm GPU speech through the vocoder; the Plague audition and actual settings restart persistence are accepted by the creator. Current experience is accepted pending Index installation. The new Linux Index environment, verified models, installed-adapter import and offline frontend passed; a short reference-conditioned GPU render passed through the vocoder, with short-sample listening accepted by the creator. Reviewed README/wiki drafts are accepted, with factual release/backend amendments in progress. The dated RC2/RC1 evidence below does not qualify final RC4 Windows/Linux release binaries. Publication remains held.


[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Version matrix](https://github.com/kaotickj/plagues-voice-studio/wiki/Supported-Versions) · [Release and support](https://github.com/kaotickj/plagues-voice-studio/wiki/Release-and-Support) · [Troubleshooting](https://github.com/kaotickj/plagues-voice-studio/wiki/Troubleshooting-and-Accessibility)

Documentation update: **October 25, 2026**, tracking RC2. Current local application qualification belongs to `ebb921addeb59193565bbf296888a933ab12bdb8`; older RC1/audit results remain dated below. The forthcoming final release commit changes documentation/CI only and retains identical application code. Local results do not assert future hosted CI or upload success.

## RC2 local qualification and user acceptance

| Evidence | Recorded result | Scope and limits |
|---|---|---|
| EBB source, Python 3.12 CPU environment | **458 passed, 1 skipped, 17 subtests passed** | Source regression coverage. The Windows-specific skipped work is not a pass. |
| EBB frozen Linux application | **53 runtime checks**, no-audio UI checks passed | Native startup/import/UI contracts; no-audio smoke does not establish physical playback or every desktop. |
| RC2 portable and Debian archives | **23 portable** and **45 DEB** checks passed | Exact local artifacts, embedded EBB provenance and package structure. Separate from hosted release jobs. |
| Actual Debian RC1-to-RC2 upgrade | **47 scoped metadata/plugin files backed up**; existing five reference records/paths and reviewed personal state preserved | Actual tested host/upgrade only. The five-entry Debian index remained byte-identical; this is not fresh-machine or universal downgrade acceptance. |
| Original English blind listening | CFG 0.3 preferred over 0.5 for built-in and approved custom voices on one **138-character passage, seed 731** | Perceived naturalness preference for those files. It does not prove pronunciation accuracy, every word, other texts/voices or universal quality. |
| Installed RC2 manual use | User reported faster, concise/natural behavior and verified restart persistence | Setup-specific user feedback, not a controlled latency or acoustic benchmark. |

Natural Narration packages the tested CFG 0.3 choice as an **opt-in Original English profile**. Other profile settings remain at the fixed neutral values; Current settings and Clear Narration defaults are preserved. Preview/selection metadata and capability restrictions also have synthetic regression coverage.

The established Windows and Linux release workflows are intended to build the final documentation/CI-only commit. The planned [v1.0.0rc2 release](https://github.com/kaotickj/plagues-voice-studio/releases/tag/v1.0.0rc2) must not be treated as fully available until all jobs and matching uploads finish. Actual release commit/run links will be recorded after completion. No future CI pass is claimed here.

Fresh-machine onboarding, broad optional-engine/model/device speech, Windows converters and in-game acceptance remain separate gates. A successful actual Debian upgrade does not close them.

## Evidence labels

| Label | Meaning |
|---|---|
| Source/UI inspection | Behavior derived from code, widget labels, validation and test definitions at the pinned commit. No runtime success is implied. |
| Historical recorded test | A result written in repository validation documents or published release notes. Its date, platform and build matter; not rerun by this documentation task. |
| Mocked / synthetic test | Test doubles, generated fixtures or simulated external tools exercise a contract. They cannot establish actual downloads, model compatibility, listening quality or game behavior. |
| Current read-only observation | Release metadata, repository flags or local plugin manifests read during this task; no inference or live-app workflow was exercised. |
| Pending acceptance | Required real-world verification for which adequate current evidence is not available. |

## Historical October 23 documentation audit

- Fetched current public source into an isolated checkout; the release audit's working checkout and its local code edits were not copied into the baseline or modified.
- Inspected committed application UI, engine adapters, model handling, plugin packaging, tests and validation records with two scoped documentation workers.
- Read GitHub release metadata, the annotated RC tag target and repository flags. An initial snapshot reported Wiki and Issues disabled. After the maintainer enabled features, a follow-up API read reported `has_wiki: true`, `has_issues: true` and `has_discussions: true`. The authenticated prepublication check displayed **Create the first page**; the Wiki was uninitialized at that check.
- Read installed character-plugin manifests without loading their executable code. Their local presence is separate from shipped package content.
- Validated documentation navigation, local/repository link destinations, source permalink paths/line bounds, examples and archive contents. The handoff includes the exact check output.

**Not performed by the October 23 wiki task:** dependency installation, model downloads/generation, playback, installed-app changes or Windows/game acceptance. That documentation environment lacked the listed test/ML packages and claimed no source-suite run. These historical limits do not describe the separate October 25 RC2 qualification above. The present wiki edit likewise runs no app, model or GUI workflow.

## Historical speech and packaging evidence

The following are recorded results, not fresh executions:

| Record | What it reports | What it does not prove |
|---|---|---|
| [Final local RC acceptance](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/BUILD_VALIDATION.md#L75) | Frozen Windows offline Nano, Multilingual V3, both Qwen Base sizes, IndexTTS 2.5 and Kokoro; finite/non-silent output and matching script metadata. | Fresh online model installation; all Chatterbox choices; Linux; listening quality; reference fidelity; every hardware configuration. |
| [Windows acceptance and publication](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/RELEASE_READINESS.md#L28) | Isolated upgrade/reinstall/startup/uninstall retaining 15 seeded data files; source/package comparisons; published tag workflow `39527403701` passed. | Recovery of every real user profile; a rollback tested on the current user's computer; a new stable release. |
| [Linux release addendum](https://github.com/kaotickj/plagues-voice-studio/releases/tag/v1.0.0rc1) | Hosted native build, fresh extraction and Debian install/reinstall/remove checks; offline runtime/GUI/plugin startup; local Kokoro CPU speech on October 21. | Complete Linux optional-engine setup/inference matrix or broad desktop acceptance. |
| [Kokoro validation](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/KOKORO_VALIDATION.md) | Windows preset CPU/DirectML execution and profiling on the tested Radeon system. | Reference cloning, DirectML on Linux, other GPUs or a fresh environment installer. |
| [GPU audit](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/GPU_MODEL_AUDIT.md) | Isolated experimental model/backend results, with explicit failures and limitations. | That every probe is integrated into supported Studio menus or shipped. |

Repository records contain a chronology of builds and may contradict earlier sections because later work superseded them. The public release notes and their Linux addendum are newer than some source documentation. Use the exact artifact's checksum and provenance; never substitute a historical local-build digest.

At the October 23 audit, remote CI was read directly: [Windows run 39868121743](https://github.com/kaotickj/plagues-voice-studio/actions/runs/39868121743) completed successfully for `5b3ed5e`. In [Linux main run 39868121845](https://github.com/kaotickj/plagues-voice-studio/actions/runs/39868121845), build and Debian install/reinstall/removal succeeded, while **Fresh Linux extraction and GUI startup** was cancelled. The separate audit established that [earlier fully successful run 39558162073](https://github.com/kaotickj/plagues-voice-studio/actions/runs/39558162073), at `1b906cb`, used an identical source tree. Do not describe every current-main Linux job as passed. None of these build/lifecycle checks establishes fresh optional-model installation.

The original annotated `v1.0.0rc1` tag resolves to commit `1538be7c5c67cfadc1f970145b5cd670db7910b1`. Later Linux assets on that release incorporate the `e07bbf8` and `1b906cb` changes. That RC1 `main` snapshot was a documentation baseline, not proof that all RC1 assets were built from the same commit.

## Historical RC1 model-installation coverage and gaps

| Source tests inspected | Coverage | Remaining real acceptance |
|---|---|---|
| [test_model_downloads.py](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/tests/test_model_downloads.py) | Required nonempty files, cancellation between files, fake Hugging Face transfers, fake Qwen subprocess completion and complete/incomplete synthetic cache snapshots. | Actual network transfer, disk use, interruption/resume, service changes, permission failures and usable inference after a fresh install. |
| [test_tokenizer_assets.py](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/tests/test_tokenizer_assets.py) | Small fixture archive verification, checksum/member rejection, cancellation, local tokenizer setup and backend repair without replacing weights. | The GUI Download button is not exercised by the backend repair test; real asset retrieval and full new-user Multilingual onboarding need acceptance. |
| [test_optional_engines.py](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/tests/test_optional_engines.py) | Fake runner protocol, metadata, paths, environment isolation, validation and cancellation contracts. | Actual upstream dependency installation or compatibility; fresh IndexTTS shared-checkpoint setup; real inference. |
| [test_kokoro.py](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/tests/test_kokoro.py) | Kokoro configuration/preset/adapter contracts and runtime choices. | A fresh download+runtime setup on each target platform and hardware. |
| [test_linux_deb_packaging.py](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/tests/test_linux_deb_packaging.py) and [Linux workflow](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/.github/workflows/linux-build.yml) | Packaging identity and acceptance-job definition; release notes report actual package lifecycle checks. | A definition alone is not a passing workflow result; installer startup does not install or validate all models. |

The following RC1 source-derived problems were forwarded to the separate audit and are repaired in RC2; their original evidence is retained:

1. **Multilingual repair action:** [`chatterbox_status`](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/model_downloads.py#L91) can return a tokenizer-repair instruction, while [`ModelManager._show_model`](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/model_manager.py#L149) enables Chatterbox Download only for `Download available`. The backend test does not prove this GUI path works.
2. **Fresh IndexTTS shared checkpoints:** the [setup script](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/scripts/setup_index_windows.ps1#L15) defaults to shared model storage, while [configuration validation](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/optional_engines.py#L99) expects repository-local `checkpoints/config.yaml` before the later shared fallback. This is a source-derived fresh-setup risk, not a download failure reproduced here.

The release audit also reproduced **Qwen false readiness**: the Model Manager's four-file cache heuristic omits processor/tokenizer files needed by [offline source selection](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/optional_engine_runner.py#L178). It identified asymmetric busy guards that can allow overlapping host operations, and added a missing GUI exact-script/clipboard/stale-preview gate. The local repairs are committed in `486d618` and inherited by `2ca0f76`. At that audit they were **not part of the pinned RC1 public source or a newly verified installed application**. RC2 now includes these repairs; the old audit still does not establish fresh model acquisition or generation. The revision-specific audit results below separate source validation from package acceptance.

## Other limits

- [Bethesda fixtures](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/tests/conftest.py#L1) contain structural xWMA packet bytes, not real encoded audio. Conversion tests simulate external tools. Real tools and in-game voice/lip acceptance remain open.
- [GUI smoke code](https://github.com/kaotickj/plagues-voice-studio/blob/5b3ed5e7a811e7950820359a3b91ce45dcb810aa/src/chatterbox_studio/ui_smoke_test.py) exercises window/plugin/dialog lifecycle with temporary settings and no generation. It does not establish every user's window manager, focus behavior, screen-reader support or physical audio output.
- Plugin manifest presence establishes discovery eligibility, not writer/model performance. Locally installed character plugins are not evidence of host distribution contents.
- Voice startup/queue latency needs measured triage. No fix, performance target or universal render time is claimed by these pages.

## Recording a future acceptance result

Keep each result tied to the exact app artifact, checksum, source/build provenance, operating system, engine/runtime/model revisions, whether models were pre-cached, operation performed, log/report and output validation. Mark whether the test was mocked, offline with cached assets, a real fresh install, or user listening/in-game acceptance. Record failures and skipped work as explicitly as passes.

A planned installer that handles more setup needs fresh-machine dependency and model onboarding evidence before the README can describe that automation as working. Do not mark fresh model-install acceptance complete merely because a build, GUI launch or cache check passed.


## Local audit candidate — separate from published packages

This section preserves the October 23 audit identities and counts. Its then-current remote `main` was `5b3ed5e7a811e7950820359a3b91ce45dcb810aa`; these historical local stages precede RC2. Retained pinned links refer to that RC1 baseline, while current RC2 behavior/evidence is described above.

| Revision / artifact | Recorded acceptance | Limits |
|---|---|---|
| Earlier full source fixes `486d618ca016d22b4d433687faa595b5c297a3a1` | Python 3.12.15 source overlay: **342 passed, 1 skipped, 4 subtests passed**, plus actual Qt GUI smoke including Export Library exact script/clipboard/stale-preview checks | Existing installed dependencies reused. The skipped case requires Windows cancellation. This is not a new frozen distribution or a test of later platform-gate changes. |
| Historical platform-gate candidate `2ca0f765b6c88a38d662e872d47b9012b08ffe4c` | Windows-only Bethesda production gate; **121 unique targeted cases passed** and actual Linux Python 3.12 source GUI smoke passed | Windows branches/spec rules were simulated on Linux. No native Windows runtime, freshly rebuilt platform-gated package, real converters or in-game acceptance. |
| Separate focused payload `b072544b1326c0959b77654c406d9c969c00428b` | **53 embedded-module tests**, frozen GUI/runtime checks and workspace install/rollback rehearsal reported | Only Multilingual repair reachability, Qwen offline completeness and Index shared checkpoints. No new busy guards, download allowlist or platform gate. Actual production installation remains unverified. |

The earlier 342-test result is **not relabeled as a full run at `2ca0f76`**. The gate's first targeted run had 119 passes and one obsolete implementation-string assertion failure. That assertion was removed and a real Qt busy-close test added; the two corrected files then passed 20 cases. The unique final total is 101 unaffected cases plus 20 corrected cases = **121**, without double-counting reruns. Original failure reports are retained. All 13 recorded candidate file hashes were independently matched to the local committed snapshot during documentation reconciliation.

These checks use a source overlay of owned application code plus existing compiled Python 3.12 libraries. No model acquisition, inference, audible playback, dependency installation or production application change occurred in these source checks. A writable isolated XDG cache was required for focused runtime checking; its earlier NumBA-cache error was reproduced on the original binary and attributed to harness permissions. These are test-method details, not evidence that a fresh installer works.

The local source repairs cover Multilingual repair-button access, Qwen offline processor/tokenizer readiness, Index shared-checkpoint fallback, symmetric operation guards, narrower Nano/Turbo acquisition and exact Export Library preview/copy coverage. At the audited Nano model manifest revision, the full candidate's requested files total **1,942,099,748 bytes**, with a **4 GiB planning allowance**. The separate focused/older catalog retains **2,998,584,368 bytes** and a **6 GiB allowance**. No model was acquired in this audit; these allowances are plans, not enforced quotas or measured downloads.

### Windows-only Bethesda production

Full LIP/XWM/FUZ production uses Windows FaceFX/xWMA utilities. WMAEncodeRS is an alternative encoder but still requires Windows Media Format (`wmvcore.dll`); FaceFXWrapper targets Win32 and needs separately supplied Fonix resources. See [Microsoft xWMA documentation](https://github.com/microsoft/DirectXTK/wiki/XWBTool), [WMAEncodeRS requirements](https://github.com/MSIVST/WMAEncodeRS), and [FaceFXWrapper's project](https://github.com/Nukem9/FaceFXWrapper/blob/master/FFXW32/FFXW32.vcxproj).

The historical RC1 baseline could still show Bethesda controls on Linux. The `2ca0f76` gate, retained in RC2, removes those non-Windows production controls while preserving ordinary WAV/MP3 exports and portable helpers. RC2 has local Linux frozen/package qualification; actual Windows converters and in-game behavior remain unverified. Wine is not integrated or validated.

At `486d618`, **65 Bethesda cases** passed: export (6), validation (47), widgets (12). They exercise real FFmpeg conversion of synthetic valid WAVs, real application FUZ packing/reading and preservation/handoff behavior. FaceFX, Fonix resources, LIP motion and encoded packet output are simulated. Structural xWMA fixtures are not real playable codec audio. The later 121-case gate includes the relevant platform/export/lifecycle fixtures; neither count establishes genuine Windows tool execution, Creation Kit playback, actor assignment or in-game lip sync.

### Remaining acceptance and evidence location

Remaining gates include final hosted Windows/Linux release jobs and uploads, fresh-machine installation, broader real model acquisition/optional-runtime onboarding, Windows FaceFX/Fonix/xWMA execution and in-game output. Local RC2 package/upgrade and bounded listening results above close only their stated scopes. The mostly automatic installer remains a design and verification goal, not a delivered promise. No test result authorizes new model downloads, GPU work, app installation or Actions pushes.

Detailed audit receipts remain in the separate review archive. This Wiki summarizes their revision-specific results; private paths, voice recordings, presets and raw user data are excluded. The retained reports include the committed platform-gate hashes, GUI result, earlier source suite, focused payload and remaining acceptance gates.
