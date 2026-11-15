# Plugins and DJ tools

[Wiki home](https://github.com/kaotickj/plagues-voice-studio/wiki/Home) · [Narration workflows](https://github.com/kaotickj/plagues-voice-studio/wiki/Voice-and-Narration-Workflows) · [Plugin development](https://github.com/kaotickj/plagues-voice-studio/wiki/Plugin-Development) · [Model setup](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models)

Voice Studio has a **Plugins** menu for API-1 Python panels. Plugins are trusted installed code loaded in the host process. Install code only from a source you trust, and keep the plugin version compatible with the host. Discovery reads manifests without executing the plugin; selecting its menu entry imports the code. [Loader source](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/plugin_manager.py).

## Product and distribution boundaries

| Tool | Source/package position | Main purpose |
| --- | --- | --- |
| **Promotional Writer 1.1.2** | Generic plugin included by the Voice Studio packaging spec | Local copywriting and reviewed narration handoff |
| **Pronunciation & Script Prep 1.0.0** | Plugin included by the Voice Studio packaging spec | Offline dictionary substitutions and plain spoken wording |
| **DJ Writer** | Separate branded standalone product/download | DJ/radio-specific writing, profiles and editorial workflows |
| **Mister The Plague — Vulkan DJ** | Separately installed local API-1 plugin observed on the documentation host, manifest version `1.0.0rc1` | Consult its own supplied workflow/validation; not a bundled host capability |
| **Mama Mire — Vulkan DJ** | Separately installed local API-1 plugin observed on the documentation host, manifest version `1.0.0` | Consult its own supplied workflow/validation; not a bundled host capability |

The local Mister/Mama manifest observations are historical, from October 23; they were not re-inspected during the November 8 update. They were originally read without opening panels or running inference. Their presence does not establish that a public release ships them, that every platform supports them, or that the main Qwen/Index engines gain Vulkan support. The source packaging explicitly separates the generic plugins from the branded DJ standalone. Shared writer Vulkan acceleration is also distinct from supported speech-engine compute choices. [Packaging architecture](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/plugins/PLUGIN_ARCHITECTURE.md), [bundled writer manifest](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/plugins/promotional-writer/plugin.json), [Script Prep manifest](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/plugins/script-prep/plugin.json).

## Open, close or diagnose a plugin

Choose **Plugins → Promotional Writer…** or **Plugins → Pronunciation & Script Prep…**. The host reuses one nonmodal window per plugin: selecting it again brings the existing panel forward. Closing a busy panel asks its worker to cancel and leaves the panel alive until the operation stops. Closing the host during plugin work requests cancellation and asks you to close again after completion.

If no valid manifests are discovered, the menu shows **No plugins installed**. Invalid/API-incompatible manifests appear under **Plugin loading details…**. An import or factory error instead produces **Plugin could not open** when the panel is selected. These are different failure stages; collect the exact message when reporting a problem. [Dialog lifecycle and menu](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/plugin_manager.py).

## Promotional Writer: brief to reviewed speech

This plugin uses a **text-writing GGUF and llama.cpp runtime**, separate from the speech models. A speech model installed in Model Manager does not satisfy writer setup. **Writing model…** and **Interview model…** configure separate preferences; stages run sequentially. Existing valid model/runtime preferences may be reused on first setup without copying weights or importing DJ profiles. See [engine/model setup](https://github.com/kaotickj/plagues-voice-studio/wiki/Engines-and-Models) and [advanced configuration](https://github.com/kaotickj/plagues-voice-studio/wiki/Advanced-Configuration).

1. Open **Plugins → Promotional Writer…** and check the displayed model selection. Configure **Writing model…** if needed.
2. Choose a saved **Advertiser**, or **No saved advertiser / one-off brief**. Use **Profile / interview…** to create or review a reusable library.
3. Under **Writing brief**, choose **Format**, **Tone** and target **Words** (10–2,000), then enter **Product**, **Audience** and **Call to action**.
4. Fill **Source material and custom direction** with supported facts, offers, dates, required wording and constraints. The format list covers spoken advertisements, promos, announcements, product descriptions, social promotion, taglines and custom writing.
5. Choose **Write draft**, then edit and verify the result. The target word count is guidance for the model, not a guaranteed duration or exact length.
6. Use **Copy** or **Export text…** for ordinary draft editing. Before narration, check **Reviewed for narration** and choose **Send to Voice Studio**.
7. If Narration Studio contains text, confirm the replacement only after saving anything you need. Select a speech engine/voice and generate separately.

Editing the draft clears its narration approval. Failed/cancelled/incomplete writer jobs restore the previous draft. The handoff never starts speech automatically. [Panel controls](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/plugins/promotional-writer/panel.py), [completion/export/review gate](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/plugins/promotional-writer/panel.py), [host replacement confirmation](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/app.py).

### Example one-off brief

```text
Product: Community workshop
Audience: Local beginners
Call to action: Visit the supplied registration desk
Supplied facts: Saturday, 2–4 PM. Free entry. Bring a notebook.
Custom direction: 60 spoken words. Warm, direct wording. Do not invent a
street address, sponsor, qualification, discount, phone number or URL.
```

Review prices, dates, claims and contacts even when the instructions forbid invention. Generated copy is a draft. A saved profile is reference context, not evidence that a changing offer remains valid.

### Advertiser and interview libraries

Profiles store reusable facts/answers and campaign-only answers separately. AI follow-up questions propose questions; only user-confirmed answers become saved facts. Campaign-only material is available for that brief and excluded from later reusable context. Current brief fields override saved defaults. The documented prompt retrieval is bounded to the selected advertiser's stable context; this is not model training, a merged writing/interview model, or an automatic proofreading pass. Review and remove obsolete facts from the profile. [Profile behavior](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/plugins/promotional-writer/README.md).

Settings, advertiser data and logs belong to the plugin's directory under the current Voice Studio data root, `plugins/promotional-writer/`. The model files stay at the selected paths. Generation reports elapsed/model-load/first-text timing and CPU thread budgets where available. These measurements help separate startup delays from inference; they are not a promise that a reported latency issue is fixed.

## Pronunciation & Script Prep

This tool works offline without a model. It prepares **plain spoken text**; it does not synthesize audio or generate SSML, emotion tags, phonemes or exact pause timings.

1. Open **Plugins → Pronunciation & Script Prep…**.
2. Choose **Load Studio script**, **Open text…**, or paste into **Original script**.
3. Choose a **Dictionary** or **New profile…**. Use **Add entry** for **Written term → Spoken form**, then explicitly **Save dictionaries**.
4. Choose **Spoken numbers**, **Titles & abbreviations**, and optional **Comma pauses** as appropriate.
5. Choose **Prepare preview**. Compare original/prepared text and the change summary; edit the prepared wording if necessary.
6. Choose **Copy** or **Export text…**, or check **Reviewed wording → Send to Voice Studio**. The host asks before replacing an existing narration script.

Example dictionary entries are user choices, not asserted canonical pronunciations:

| Written term | Possible spoken form to audition |
| --- | --- |
| `PVS` | `P V S` |
| `KaotickJay` | A spelling supplied and approved by the speaker |

Matching is case-insensitive for whole words/phrases, longest first, and non-cascading. Conservative US English rules cover certain dollar amounts, percentages, explicit AM/PM times, ISO dates and radio frequencies. RC4 shares its non-cascading clock preparation with Narration Studio and Voice Engines; ambiguous slash dates are flagged. URLs, email addresses and existing bracketed tags are preserved for review. A comma suggests delivery rather than guaranteeing duration. Check the generated voice's actual pronunciation. [Plugin controls](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/plugins/script-prep/panel.py), [supported preparation rules](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/plugins/script-prep/README.md).

Dictionary storage is `plugins/script-prep/dictionaries.json` under the current application data root. A corrupt dictionary is preserved and saving is blocked until it is repaired or moved aside. Back it up before any manual repair. Editing inputs/prepared text invalidates review.

## Install or update a compatible source plugin

For frozen builds, executable plugin folders are searched in bundled `plugins/` and a `plugins/` folder beside the application executable. A source launch searches the checkout's `plugins/`. A plugin's **data** directory is not an additional executable discovery root. A valid layout is:

```text
<application executable directory>/plugins/example-plugin/plugin.json
<application executable directory>/plugins/example-plugin/__init__.py
```

Follow the plugin package's own install instructions and permissions. Restart the host after changing installed plugin files. An external plugin with the same ID overrides the bundled manifest at the next start; keep a known-good version to remove/replace that override if necessary. Never edit a live plugin while it is working. A ZIP dropped beside an older executable cannot add host API support that the executable lacks. [Search roots and precedence](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/src/chatterbox_studio/plugin_manager.py).

## DJ Writer: a separate writing desk

The committed standalone source identifies itself as **Goodneighbor / Plague Radio DJ Writer 0.9.4**. The published Windows companion is separately versioned **0.9.3**; Linux 0.9.4 native and Ollama-labelled packages are separate assets. Use each package's own source/validation notes: a shared UI concept or version number does not prove identical backends. The workflow below follows committed 0.9.4 source; do not assume its newer prepared-template features exist in an older Windows binary. See [supported versions](https://github.com/kaotickj/plagues-voice-studio/wiki/Supported-Versions).

### Prepared copy, Classic Generator or AI

1. Select **DJ**, **Format** and **Mood** in the broadcast controls. Supply **Song**/**Artist** for song links or choose an **Advertiser** for ads.
2. For an authored format in 0.9.4, choose **Prepared copy** to use the selected template without loading a writing model. The optional AI brief applies to **Write with AI**, not this prepared path. Original stories still need an original draft.
3. For **Website Promo**, select the relevant invitation/offer/feature template and choose **Edit terms**. Enter exact prices, billing periods, introductory duration, renewal conditions and any code/deadline/eligibility. Missing required terms stop generation before loading a model. Recheck saved terms before reuse.
4. **Classic Generator** retains the finite authored scene/story library, mood/length controls and custom authored ad spots. Prepared/classic text is not a newly AI-written result.
5. For original model writing, select **AI Studio**, configure the separate writing model/runtime in **AI Setup** or the package's model setup, set **Target words**, optionally add a brief, and choose **Write with AI**.
6. Edit the single draft and inspect warnings. **Cancel**/failure restores the previous script rather than claiming an unfinished or curated fallback is AI output. **Previous result** browses completed historical scripts; there is no variants/bulk quantity control.

The generic host Promotional Writer is not this branded desk. Qwen3 **Instruct GGUF** writes text; Qwen3-**TTS Base** speaks supplied text. A speech installation does not satisfy the standalone's writer model requirements. For Ollama-labelled packages, follow their supplied Ollama configuration rather than assuming the native llama-server path/installer applies. [Prepared templates and terms](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/plugins/dj-writer/README.md#prepared-spots-and-reusable-offer-terms), [standalone UI/version](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/plugins/dj-writer/goodneighbor_dj.py), [standalone guide](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/plugins/dj-writer/README.md).

### Advertisers, lore and character memory

Use **Ad Manager** for supplied campaign facts and exact slogans. Generated prices, locations or contact details still require review. **Profiles / continuity** stores editor-maintained personality, shared lore and episode notes; label observations, rumors, disproven theories and unresolved threads separately.

**Lore library** supplies bounded reference retrieval with source/license metadata. Automatic wiki lookup can be disabled there. When enabled, the documented lookup sends relevant topic names rather than full briefs/profiles/scripts; it may expose spoilers and cached references may be refreshed. Website/offer templates deliberately exclude Fallout lore and character-memory lookups.

In **Lore library → DJ character notes**, accept/reject generated candidates or add established notes. Only accepted notes enter later bounded context; model inventions do not automatically become continuity, and neither saved notes nor repeated use trains the model. **View writing prompt** reveals assembled local guidance before a model is installed; later lookup may add references before generation. Context, repetition and story-quality checks are review aids, not canon or factual guarantees. [Library/notes limits](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/plugins/dj-writer/README.md#v091-curated-starter-pack-and-character-notes).

### Review and narrate

Mark **I have reviewed this script for narration**, then **Export for Voice Studio** to write one UTF-8 TXT, or copy the reviewed wording. In current Voice Studio, use **Narration Studio → Import text...** for Chatterbox or paste plain text into **Voice Engines** for an optional engine. The standalone README's older **Load script** wording refers to this import action.

**Speech-ready output** and **Apply cues to script** add selected Turbo/Nano event tags after writing. Qwen/Index selections retain plain text with separate delivery guidance; exported JSON guidance needs an explicit consumer and is not evidence that Voice Studio automatically applies every cue. The writer does not add long-form batching to the optional engines. Displayed duration uses an assumed speaking rate rather than measured TTS time. Audition the final voice independently. [Speech-direction guide](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/plugins/dj-writer/SPEECH_DIRECTION.md).

DJ profiles/history remain separate from host settings and shared weights. Current code uses the shared app-specific DJ data root with legacy/custom-home compatibility; use [Storage and recovery](https://github.com/kaotickj/plagues-voice-studio/wiki/Storage-Backup-and-Recovery) rather than moving a legacy directory based on an older README paragraph.

## Local Mister/Mama speech panels

Practical, version-scoped instructions for the locally installed character panels are in [Local DJ plugin addenda](https://github.com/kaotickj/plagues-voice-studio/wiki/Local-DJ-Plugin-Addenda). These local additions do not expand the published host's engine/platform matrix. No public download location, private preset, voice licensing or production acceptance is inferred from their presence.

## Verification scope

Inspected tests cover lazy discovery, invalid/API-incompatible entries, dialog reuse, busy cancellation, narration review/reset, host confirmation, generic packaging exclusions, profile scoping and separate model/thread settings. Script Prep tests cover conversion rules, dictionary corruption and reviewed handoff. This documentation pass did not run these tests, install/update plugins, open local character panels or generate text/audio. [Writer tests](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/tests/test_writer_plugin.py), [Script Prep tests](https://github.com/kaotickj/plagues-voice-studio/blob/fa33c43586dfc754f38841a90947db0ba98da125/tests/test_script_prep.py).
