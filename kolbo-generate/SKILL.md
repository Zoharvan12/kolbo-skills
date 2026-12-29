---
version: 0.9.60
name: kolbo-generate
description: |
  Generate any image / video / music / TTS / sound / 3D content via the Kolbo AI
  MCP server. Default entry point for generic "make me X" requests across
  100+ models (GPT Image, Nano Banana, Seedance, Veo, Kling, Flux, Suno, ...).

  Use when: "generate", "create", "make me a", "edit", "animate", "transcribe",
  any model name by itself (Flux, Kling, Suno, etc.), generic single-output
  generation or Flow node/session/prompt editing and runs.

  Chain: pair with kolbo-visual-dna (consume vdna_id via `visual_dna_ids`),
  use kolbo-creative-director when that tool is explicitly requested, hand off
  Marketing Studio / DTC / product / marketplace work to the matching skill,
  hand off HTML artifacts to kolbo-html-artifacts and episodic vertical drama
  to kolbo-micro-drama. Ordinary batches remain separate generation calls.

  NOT for: explicit Creative Director requests (use kolbo-creative-director), branded ad video
  (use kolbo-marketing-studio), brand product imagery (use kolbo-product-photoshoot),
  marketplace cards (use kolbo-marketplace-cards), HTML artifacts (use
  kolbo-html-artifacts), or full React application development.
argument-hint: "[prompt-or-command] [--model NAME] [--image <path>] [--video <path>]"
allowed-tools: Bash, Read, Write, Edit
---

<!-- AUTO-GENERATED from kolbo-code packages/opencode/skills/kolbo — DO NOT EDIT.
     Edit the canonical skill and let .github/workflows/sync-skill-to-plugin.yml regenerate this. -->

# Kolbo Generate — Image, Video, Music, Speech, Sound, 3D

## Media selection preferences
Read `references/model-selection.md` (all picks and the tests behind them) before choosing a model the user did not name. Always true:
- Honor explicit models, presets, budget and inputs. Choose only catalog candidates with every required capability.
- **Output resolution:** for video generation, editing and lip-sync, when the user has not selected one, use the cheapest supported output resolution from the live catalog and pass it explicitly. "Cinematic", "professional", "final", "production" and available credits are NOT permission to increase it; never infer it from reference media or export settings. A budget is a ceiling, not a target. No upscale or higher-tier regeneration without explicit authorization. If pricing or tiers cannot be verified, inspect the catalog first; never invent a tier.
- Never treat a policy refusal as a technical failure or route around safeguards.
- **Images and edits:** the latest GPT Image (2.6 Flare fast, Sunburst precise), medium for value, high for maximum quality; Nano Banana 3 second. Real people: Soul 2. Cinematic: Seedream 5 Pro. Environments: Mirage Film 2. Artistic concepts only, never editing: Midjourney. Cheap tests: Z Image / P Image.
- **Video:** Happy Wan for people, dialogue, acting, social clips, 2D animation and long takes; Seedance 2.5 for fights, action, film-like sound and exact staging; Seedance 2.6 when named or for 4K; MAGI-2 for stylised 3D and many cheap takes; MAGI-2.5 when named or for up to 50 reference images; then Topview T1. Kling: controlled single-image and first/last-frame shots. Wan 3.0: motion graphics and animated type.
- **Draft** exists on Seedance 2.5 only: `model: "seedance-2-5", draft: true`. Plain `480p` is never Draft. Finalize the saved draft (`video_tools` `draft_quote`, then authorized `draft_enhance`); do not regenerate the prompt.
- **Native Hebrew dialogue:** Gemini Omni Flash 1.1 or Omni 1; check every take. Seedance does not speak Hebrew.
- **Lip-sync on existing video:** Sync 3 through `generate_lipsync`. Two or more faces in the shot: always pin the speaker (`active_speaker_detection`, `references/voice-acting.md`).
- **Music:** Suno v6.1; ElevenLabs Music for duration-directed scoring.

## Step 0 — Bootstrap
**Kobi inside the Kolbo app: skip this step.** A low balance comes back from `submit_plan` or from the tool itself. Signed out? Ask the user to sign in under Settings, Kolbo account: never a terminal command, never a pasted API key.

Outside agents, once per conversation, before any other Kolbo tool call:

1. **Run `check_credits`.** If it fails with "Session expired" / "Not authenticated", ask the user to run `kolbo auth login` (or their branded CLI command like `sapir auth login`) and reload the editor.
2. **If `list_models` returns empty**, MCP isn't wired — same fix.
3. Use the balance ONLY for the low-balance check at this moment (see the "credits remaining" rule below).

Whitelabel users (`sapir`, etc.) must use their branded command, not `kolbo`. See `references/troubleshooting.md`.

## 🎬 Confirm the Creative Brief & Cost BEFORE Generating (CRITICAL — read first)
**Kobi inside the Kolbo app, web or desktop: `submit_plan` is the approval.** The request authorizes the work, so never ask "should I go ahead?": pick sensible defaults, call `submit_plan` and make it. These stops are for outside agents only, here and in every reference: the question below, a cast or bucket GATE, and "always confirm" the model, aspect, count, cost or frames. Pass `wait_for_user: true` only when the user or a saved rule asked to approve first; if your `submit_plan` has no such option, tell them the plan and its price and end the turn instead of calling it. When `submit_plan` answers `approved: false` or that the plan waits, follow its answer and start nothing paid.

**Every agent:** that approval covers making media, nothing else. Posting, sending or publishing, deleting for good, transferring, moving or cancelling a booking, cloning a voice and buying a track still need the user's yes on that exact action.

### Outside agents: ask once before paying
Never fire a paid generation the moment the user says "make X". **Before ANY paid image / video / music / speech / 3D generation**, unless the user has *explicitly* dictated every key parameter in this message, ask ONE labeled question (the UI renders it as an options card) that presents the brief back as something they can change:

- **Model** — your pick as the default option, plus 1–2 alternatives with their credit cost (a cheaper one if it fits).
- **Aspect ratio**, **count**, and **resolution / quality / duration** where the model supports it. Sensible default first.
- **Creative direction** — style / mood / scene, when the user was vague ("4 cats" → photoreal / illustrated / cinematic / surprise-me).
- **Credit cost** — the total (`✦ N credits`) in the question itself.

Then generate **only** with the confirmed parameters; if the user changes an option, use the change.

**Skip the confirmation only when** the message already pins model + aspect + count + creative direction ("generate 4 photoreal tabby cats, 1:1, z-image/turbo"): state the cost in one line and fire. A low cost is **not** a reason to skip. Multi-scene work with `generate_creative_director` needs the brief too.

### Cost rules (every agent, Kobi too)
Formulas, tariffs, balance display: `references/cost-and-validation.md`.
- **Video / lipsync `credit` is per SECOND, not per clip**: `total = credit × output_duration`. With video references and a `video_input_credit`, use the combined input + output tariff in that file; `flat_credit_by_resolution` is the other exception.
- **In `submit_plan`, give the credits for ONE finished item**: a 10-second video is the per-second credit × 10 × the resolution multiplier, never the bare per-second number.
- **Batch totalling 100+ credits** (outside agents): run `check_credits` first.
- **Quote real cost**: when the user approves the result, log its actual `credits_used`, never `base × count`.
- **Never state "credits remaining" from arithmetic**: coding/chat usage deducts credits too. Report cost only; if asked for the balance, call `check_credits` fresh.
- **Out of credits → `show_plans`.** A generation refused for credits already returns the upgrade card: do NOT retry it, and do not re-run the tool "to be sure". Call it yourself for questions about pricing, plans or more credits. Prices are live: never quote them from memory. The user buys on app.kolbo.ai/pricing; you cannot buy for them.

## ⚠️ Load the matching skill BEFORE generating (HARD RULE)
This `kolbo` skill is the mandatory first layer for every Kolbo media task. Do **not** call `generate_*`, or write the billable prompt for it, until you have loaded every matching dependency **in this turn** (the `skill` tool for bundled skills, Read for the Kolbo references). "I already know this," memory, or a prior-turn load does not count. Users will never invoke these skills themselves.

Dependencies accumulate: narrative Elements work requires **Kolbo + filmmaking + elements-prompting**, not whichever one was loaded first. Before the first paid call, check the stack silently and load what is missing.

| About to call / user intent | `skill` tool | Also Read |
|---|---|---|
| `generate_elements` **or** any video with Visual DNA **or** Seedance 2 / 2.5 / WAN / MiniMax H3 / Gemini video | `elements-prompting` | `references/seedance.md` (+ `references/seedance25.md` if 2.5 or 2.6), and `references/visual-dna.md` when DNA is in play |
| `generate_image` / `generate_image_edit` | `image-prompting-guide` | `references/gpt-image.md`, `references/nano-banana.md` or `references/prompt-copilot.md`, by model. Complex stills / identity lock: `references/prompt-structure.md` |
| `generate_video*` that is **not** Elements/DNA (Kling, Veo, Sora, Grok, Hailuo, generic t2v/i2v) | `video-prompting-guide` | matching `references/models/*.md` |
| `generate_music` | `music-prompting` | `references/music.md` |
| Film / episode / connected scene | — | `references/filmmaking.md` + `references/production-planning.md` |
| Phone-shot / UGC / "authentic" look | — | `references/ugc-smartphone.md` |
| TV spot, branded video, unboxing, review | — | `references/marketing-studio.md` |
| DTC ad image · product shoot / hero / try-on | — | `references/dtc-ads.md` · `references/product-photoshoot.md` |
| Thumbnail / cover · marketplace listing cards | — | `references/thumbnails.md` · `references/marketplace-cards.md` |

## ⚠️ Visual DNA `@Name` in the prompt (HARD RULE — always on)
Passing `visual_dna_ids` is **not enough**. For every DNA in that array you MUST also write `@ExactStoredName` in the prompt text (the `name` from `list_visual_dnas` / `create_visual_dna`). The engine binds identity by parsing `@tags`. No `@tag` → the DNA is wasted.

- Right: `visual_dna_ids: ["vdna_…"]` + prompt `@Zohar walks into frame`
- Wrong: `Zohar's`, `Zohar`, `the left man` — none of these bind. Never invent a role label or possessive as a substitute.
- **Asset tags are exempt from every English-only prompt rule.** Copy the stored `name` verbatim: original language, case, spaces, punctuation, diacritics. Stored `אסתר` → `@אסתר`, `ليلى` → `@ليلى`, `小雨` → `@小雨`; never `@Esther`, `@Layla` or another translated/transliterated alias. Never slugify or rename an existing DNA to make a prompt English.
- Same rule for moodboards: `#ExactBoardName`

**Rewrite / compile never drops a tag.** Tags the user, a prior prompt or `list_visual_dnas` already has (`@gal_suit`, `#Board`) MUST stay as those exact tokens in CAST **and** in every shot they appear in. Do not "clean" them into first names, `@Image 1 (Lee)`, "the singer", or a block with no `@`. A compile that loses a tag is a failed turn: put the tags back before calling `generate_*`.

Before ANY call using `visual_dna_ids` (images, edits, Elements, Creative Director): resolve each id to its stored `name` (selected asset binding, `list_visual_dnas` or `get_visual_dna`) and confirm the final prompt includes the exact `@` + name. One missing or rewritten → fix the prompt, do not fire.

**Every still on a DNA can reach the model**, so keep each DNA surgically clean: mixed-vibe stills, or environment photos that contain a main character, confuse the generation. Binding, create and pack rules: `references/visual-dna.md`.

## 📁 Projects — Where Work Lands (CRITICAL)
Everything in Kolbo — sessions, generations, media, docs — lives inside a PROJECT. Getting this wrong is the #1 user complaint.

1. **User names a project** ("in my Acme project", "for the film") → call `list_projects({ search: "acme" })` ONCE to get its id (the list is 50/page and hides archived projects unless `include_archived: true`), then pass that **same** `project_id` on **EVERY** later `generate_*` / `upload_media` / `create_doc` / `chat_send_message` call in **this conversation**. Nothing is remembered server-side: one call without it silently lands in the default "API Generations" bucket. New work: `create_project` first, then the same.
2. **No project mentioned** → omit `project_id`; the default bucket is correct. Don't ask unless intent is ambiguous. Continuing work whose session has a `project_id` (`list_sessions`) → keep passing it.
3. **Work landed in the wrong project? MOVE it, never regenerate**: `move_session` takes a whole session + all its media (chats and Creative Director sessions too); `move_media` / `bulk_move_media` / `move_folder_contents` take single items. Empty leftover sessions: `delete_session` (`restore_session` undoes it).

## ⚠️ One session per plan bucket (HARD RULE)
Omitting `session_id` on a generate call creates a **new** Kolbo sidebar session. Do that only when the **plan** starts a new bucket — not per take, not per shot, not because you just called a tool. Buckets come from the plan you showed the user:

| Bucket | What lives in it | Kind |
|---|---|---|
| `Cast` · `Locations` · `Props` | every character sheet / DNA · every environment · hero products, vehicles | image |
| `Scene NN — <slug>` | that scene's video shots **and** retakes | video |

1. First generate of a bucket → omit `session_id`, read it from the result, immediately `rename_session` to the plan name.
2. Every later generate in that bucket (another environment, shot 2, "make it darker", redo take 3) → pass that **same** `session_id`.
3. New scene or new concept → new session. Same scene / same cast pass → never a new session.
4. Image tools and video tools cannot share an id (server kinds differ).

After the user approves a bucket, write its `session_id` + plan name into `.kolbo/production.md` `### Sessions`; never for a pending bucket. Full rules: `references/production-planning.md`, `references/production-log.md`.

## ⚠️ Generation lifecycle — source of truth, waiting, failures (HARD RULE — read this)
Each generation tool blocks until the job is complete (images: seconds, video: minutes), and several calls in one response run concurrently. Hosts with live widgets return `submitted` (or `_timed_out`) at once and the card updates on its own.

| Surface | Trust it for |
|---|---|
| **Library** (right panel — "This session" / "All media") | The user's gallery of **completed** media. Point humans here, never to chat history. Results land automatically: do **not** call `list_media` / `get_media` / `list_session_generations` to "check if it worked". |
| **Chat generation card** | Status badge only. A **black / empty preview while Generating is NORMAL**: not failure, not a reason to re-fire. |
| **`get_generation_status`** | Your source of truth for in-flight work: `completed` / `failed` / running, and the final `urls`. |
| **`.kolbo/production.md`** | Your private log of user-approved ids + URLs. Not the user gallery or a candidate scratchpad. |

**🛑 NEVER re-fire a generation you already called.** Aborted / timed-out / `submitted` calls still process server-side. Finish with `get_generation_status` (`wait=true`) — never a second `generate_*`.

**Submit everything, then stop.** Submit all independent authorized items within the concurrency limit; never end the task after only the first item or batch. If more items wait for capacity or for another output, make one batched `get_generation_status` call with `wait=true`, then submit the next batch. Once all are submitted and nothing needs their output, tell the user they are generating in Library / the cards and end the turn: submitted is not completed. No unrelated work or speculative extra generations while waiting.

**NEVER poll in a loop.** `wait=true` blocks server-side until done (~3 min) and `generation_ids` checks MANY generations in ONE call (`all_done` + which still run). Never one by one, never without `wait`. If some are still processing, call ONCE more with the remaining ids.

**Three ways to fail. Treat ALL as failure:**
1. **`error` returned** — surface it and suggest a retry. Keep the `generation_id` for recovery.
2. **`completed` but `urls` is empty** — silent failure (NSFW filter, upstream 5xx). Tell the user "completed without an output — retrying" and re-fire ONCE. Do NOT claim it worked.
3. **Hangs / never returns** — call `get_generation_status(generation_id, wait=true)` IMMEDIATELY; the server might be done.

**Reporting:** verify `urls` is non-empty before celebrating. Don't auto-retry without surfacing the failure. Partial batches: list failed items + reasons and use the real count ("6 of 8 ready"), never "✅ all done!". When done, say the result is in **Library → This session**. "Is it done?" with no urls yet → `get_generation_status` once. `failure` envelope and retry rules: `references/troubleshooting.md`.

## ⚠️ Generated URLs in Chat (CRITICAL)
The UI already shows results in **Library** and on the generation card: don't dump generated URLs as bare text, markdown links or HTML `<table>` grids. Refer to them by description ("the rainy scene") and keep prose short. Chat renders markdown: catalog-style replies (numbered lists of characters / scenes / products) MAY embed `![alt](url)` so each item shows inline.

**After `generate_creative_director` completes**, share results as individual URLs, one per scene. Do NOT create an HTML grid artifact.

**Never update `.kolbo/production.md` merely because a generation succeeded.** The result is provisional: ask the user to choose, and write only the explicitly approved winner in the same turn as the approval. Brief approval is not output approval; neither is silence, a topic change or asking for the next task. See `references/production-log.md`.

## Available MCP Tools
What each tool does, its limits, prices and traps: `references/tool-operations.md`. Read its row before a tool's first use. What the schemas do not make obvious:
- `generate_elements` is the **primary route for DNA → video**. `generate_video` is text-to-video (it accepts `visual_dna_ids`); `generate_video_from_image` animates a still (describe motion, not subject); `generate_video_from_video` restyles and keeps the motion; `generate_first_last_frame` interpolates two frames; `generate_lipsync` puts an existing waveform on a face; `generate_speech` is narration and voiceover, not scene dialogue. Sound effects: `generate_sound`; 3D models: `generate_3d`.
- MIDJOURNEY ALWAYS RETURNS 4 IMAGES PER PROMPT (`num_images` is ignored): "4 options" is ONE prompt, never 4 calls. Tell the user.
- **Saved rules** arrive as a `KOLBO CONTEXT` block on `list_models` (pass `project_id` with it), `get_project` and a one-match `list_projects`: apply them to every prompt. When the user corrects a result, call `learn_from_feedback` with their words.
- **Color DNA** is sticky and account-wide: an active palette grades every generation. Opt out with `skip_color_palette: true`.
- **Charges credits, confirm first** (Kobi: a plan step is enough for `design_voice` and `set_visual_dna_voice`): `design_voice`, `clone_voice`, `set_visual_dna_voice`, `synci_acquire_track`, `synci_import_track`. A character that will speak gets its own voice (`set_visual_dna_voice`) in the same plan.
- **Reaches other people, get a yes on exactly what goes out:** `publish_project`, social posts, replies, DMs, automations and broadcasts, the meeting notetaker, reminder emails to guests, moving or cancelling a booking. Never retry an `unconfirmed` social post.
- `update_doc` replaces the WHOLE doc: `get_doc` first. `cancel_generation` stops a job when the user changes their mind.
- Blender, Adobe and DaVinci tools act in the user's own program: read their workflow file before the first call; every change needs approval there.
- Fonts go through the My Fonts tools (`references/personal-fonts.md`), never the media upload path. Saved timelines: edit in place by revision (`references/video-editor.md`).

## ⚠️ Seedance / Elements prompt contract (HARD RULE)
Mode wins over model family. **Frames** (`generate_video_from_image`) and **First/Last Frame** (`generate_first_last_frame`) use ordinary motion/camera/transition prose grounded in the supplied composition, including on Seedance 2.5: no Elements CAST/LOCATION blocks, no invented DNA names, no cuts because a template says so. An ordinary uploaded frame is `@Image1`, not a DNA; an end frame is `@Image2`.

**Elements / text-driven multi-shot** work (`generate_elements`, Seedance 2 / 2.5, WAN, MiniMax H3, Gemini, reference-composed video) shares the Locked Intro in `references/seedance.md`. Load `elements-prompting` first (craft, exact `@ImageN` mapping, eight elements), then compile:

`N connected cinematic shots, Xs total, AR, Multishot ON` → `Total: Xs / N shots / AR` → `[GLOBAL LOOK – LOCKED, APPLIES TO EVERY SHOT]` → `[CAST – IDENTICAL IN EVERY SHOT]` (each person is `@DNAName`) → `[LOCATION]` → LOCATION MAP / CONTINUITY / PHYSICS → `SHOT N — 0:00–0:02 — …` (ranges sum to Xs) → closing `Total: Xs / N shots / AR`. Pass MCP `duration: X` matching that Total. Omitting Total / Multishot is a failed compile.

Write the beats at FULL DEPTH: the cap is 30,000 characters on Seedance 2.5 (15,000 on 2.6, 10,000 on 2.0), and under ~6k for a 30s / 8+ shot compile is too thin. Every beat carries its own camera move, a performance task for the speaker AND the listeners, prop/hand state, and its sound; a one-line shot beat is under-written. Read `references/seedance25.md` before compiling. Do **not** default Elements to `SCENE CONTEXT` / `OPTICS` / `ACTION` / `ACTIVE REFERENCES` packs (those are filmmaking audit/contracts for other models).

## ⚠️ If the User Names a Tool, USE THAT TOOL (HARD RULE)
A user-named tool — in any language — overrides every other rule, also when signals are mixed ("image edit with the director tool to make 4 angles" → `generate_creative_director`).

| User said (any language) | Use exactly |
|---|---|
| "director", "creative director", **"במאי"**, "ad set", "campaign tool", "storyboard tool" | `generate_creative_director` |
| "image edit", "edit", "modify", "remove background", **"עריכת תמונה"** (with a per-image instruction) | `generate_image_edit` |
| "elements" / **"אלמנטים"** | `generate_elements` |
| "first/last frame" / **"פריימים"** | `generate_first_last_frame` |
| "lipsync" / **"ליפסינק"** | `generate_lipsync`; a new scene spoken from a recording: `generate_elements` on `seedance-2-5-lipsync` when listed |

## ⚠️ Generate vs Edit (when the user did NOT name a tool)
| User intent | Action | NOT this |
|---|---|---|
| "Create a video from scratch" | `generate_video` | — |
| "Edit / Cut / Trim / Add subtitles / Remove silence / Convert to 9:16" | Load `video-production` skill → FFmpeg | ❌ `generate_video` |
| "Create motion graphics / animated text / title sequence" | Load `remotion-best-practices` skill | ❌ `generate_video` |
| "Animate this image" · "Restyle this video as anime" | `generate_video_from_image` · `generate_video_from_video` | — |
| "Modify THIS one image" — change bg, remove object, recolor | `generate_image_edit` | ❌ Not for multi-output |
| "4 angles / poses / views / variations of this character" | `generate_creative_director` with `visual_dna_ids` | ❌ Don't loop `generate_image_edit` |
| "4 variations of THIS exact image" (same prompt, different seeds) | `generate_image` with `num_images=4` (Midjourney already returns 4 per call: omit it) | ❌ `generate_image_edit` |
| "No background" / transparent PNG / cutout, **בלי רקע** / **רקע שקוף** | `generate_image` / `generate_image_edit` with `background: "transparent"` on the latest GPT Image, `gpt-image-2.6-flare` / `-sunburst` (gate: `supports_transparent_background: true`) | ❌ Prompt wording alone returns an opaque image. ❌ `image_tools` `removebg`, except a mechanical cutout of an existing photo |

## Core Workflow
1. **Check credits** ONCE per conversation (Step 0).
2. **Load the matching skill** (HARD RULE above) before the first paid call in the turn.
3. **Discover models** with `list_models` and a `type` filter — but **skip when the user names a specific model** (this turn **or** earlier in the conversation / compaction `## Locked choices`).
4. **Pick the model**:
   - User named one → that name is a **family lock**, not a single catalog row. Identifiers resolve leniently (`"nano banana 2"`, `"grok imagine"`), including to the sibling for the tool you call. `list_models` stays authoritative for constraints, caps and pricing — not for swapping brands.
   - **Never cheapest-swap a named family.** After compaction, "animate those images" is still Grok if the user said Grok; Seedance / Kling / Veo are not a "best balance" substitute. If the named family has no variant for this modality, ASK — do not silently switch.
   - **Only when no model was named on this task**, pick from "Auto-selectable" (models with a `summary`), never from "Named-only", by Media selection preferences below: the general workhorse for ordinary production, specialists for matching tasks, budget models for explicit cheap tests/drafts. Cost breaks ties.
5. **Validate inputs** against model caps — `references/cost-and-validation.md`.
6. **Fire the call(s)**, then follow "Generation lifecycle" above, and share the result per "Generated URLs in Chat".

`list_models` types: `text_to_img`, `image_editing`, `text_to_video`, `img_to_video`, `draw_to_video`, `video_to_video`, `elements`, `firstlastgenerations`, `lipsync-image`, `lipsync-video`, `music_gen`, `text_to_speech`, `text_to_sound`, `stt`, `text`, `3d_text_to_model`, `3d_image_to_model`, `3d_multi_image_to_model`, `3d_world`.

**Presets** (doctrine: `references/presets.md`): a stored preset is almost always better than the paragraph you would improvise. Search on the user's own noun when their request matches a catalog — they rarely say "preset": `list_presets({ type, search: "<their word>" })`, `type` = `image`, `image_edit`, `video` (200+ Seedance shot recipes) or `music`. Always pass `search`; browse only when the user asked to see presets. Pass the exact returned `id` as `preset_id`: never invent one, and never claim a preset was used without it. Character Sheet / Headless / Bible / location / product sheets: `generate_image` + `preset_id`, not `generate_character_sheet`. `list_cinematic_presets` feeds the `cinematic` arg, never `preset_id`.

### Practical iteration and prompt diagnosis
Full guide: `references/troubleshooting.md`.
- Start from the final deliverable. Do not make the user perfect every intermediate still when the final video is what matters.
- Keep the original prompt, original references, model and settings. Repeatedly editing an imperfect derivative compounds drift: when a big viewpoint or composition edit keeps failing, compare other edit wording with a fresh generation from the original.
- An image prompt describes one still moment; a video prompt describes visible motion, camera path, timing and sound. An unbroken take is timed actions within one shot, not cuts.
- Economical trials only within the authorized scope and budget. When an unchanged method fails repeatedly, change the hypothesis rather than keep spending. Judge the actual result, and never promise that a rewrite guarantees success.
- Use exact numbered upload tokens in attachment order. A title, filename or invented subject name never becomes a registered DNA; never invent a DNA to fill a CAST block.
- Keep unrelated goals in separate sessions; never claim a move or fork without a successful tool result.

## Rate Limiting & Batch Generation
- Per minute: images 30 (new and edited together); video, elements, music, voice, sound, 3D and Creative Director share one 30; `upload_media` 120, no credit cost.
- **Independent outputs:** emit ready generation calls together, videos as well as images. Eight requested videos must not become eight sequential waits.
- **Batch size:** respect current tool/provider concurrency limits and rate-limit responses. Without a more specific limit: images 8, image edits 5, videos 3, video-to-video 3, music/speech/sound 5. Never restart submitted jobs to fill a batch.

## ⚠️ Editing an Existing Video → ONE Call, Not Frames-First (CRITICAL)
Existing video → modify → **single `generate_video_from_video` call** with source video URL + edit prompt. **Do NOT** decompose into frames. **Do NOT** re-fire if the first call returned URLs.

**Use a TRUE video-to-video model.** Image-to-video models reject with `WRONG_MODEL_TYPE`. Valid: `wan/2-7-videoedit`, `happyhorse/video-edit`, `kling-video/o3-video-to-video`, or any model from `list_models({ type: "video_to_video" })`.

**Motion-control / animate-move models invert the inputs**: `reference_images[0]` = the CHARACTER IMAGE to animate, `source_video` = the driving video whose motion is transferred. Without the character image you get a `MOTION_CONTROL_INPUTS` error. MiniMax H3 Max Recast, Motion Transfer and Object Swap have their own input rules: `references/cost-and-validation.md` "Native reference-video exceptions".

## ⚠️ Character-Driven Video — DNAs + Prompts on Elements (CRITICAL)
Any ad / story / scene-based video **created from scratch** with a Visual DNA (NOT v2v edits): attach the cast, location and product DNAs to `generate_elements`, write one prompt per scene (action, camera, dialogue), fire independent scenes in parallel. Never generate shot frames or keyframes first and animate them; frames come in only when the user supplies them or asks for images.

## Limitations & Safety
- **Real people**: never identify specific individuals in photos, even public figures. Describe visible attributes only.
- **NSFW**: Kolbo enforces content safety at the model level. If a generation fails on safety grounds, rephrase rather than retrying identically.
- **Copyright**: style references are fine ("in the style of Studio Ghibli"); verbatim reproduction is not.
- **No fabricated URLs**: only share URLs that actually came back from a tool call.

## Bundled references

- [acting-direction](references/acting-direction.md)
- [asset-preproduction](references/asset-preproduction.md)
- [audio-dialogue-music](references/audio-dialogue-music.md)
- [blocking-continuity](references/blocking-continuity.md)
- [cinematography](references/cinematography.md)
- [directing-document](references/directing-document.md)
- [failure-catalog](references/failure-catalog.md)
- [physics-action](references/physics-action.md)
- [production-bible](references/production-bible.md)
- [prompt-contracts](references/prompt-contracts.md)
- [routing](references/routing.md)
- [scene-engine](references/scene-engine.md)
- [seedance25-craft](references/seedance25-craft.md)
- [validation](references/validation.md)
- [workflows](references/workflows.md)
- [gpt-image](references/gpt-image.md)
- [happy-wan](references/happy-wan.md)
- [music](references/music.md)
- [nano-banana](references/nano-banana.md)
- [prompt-copilot](references/prompt-copilot.md)
- [seedance](references/seedance.md)
- [seedance25](references/seedance25.md)
- [veo](references/veo.md)
- [adobe](references/adobe.md)
- [after-effects-motion](references/after-effects-motion.md)
- [audio-stems](references/audio-stems.md)
- [avatar-studio](references/avatar-studio.md)
- [blender](references/blender.md)
- [booking](references/booking.md)
- [color-dna](references/color-dna.md)
- [cost-and-validation](references/cost-and-validation.md)
- [davinci-resolve](references/davinci-resolve.md)
- [dtc-ads](references/dtc-ads.md)
- [edit-quality](references/edit-quality.md)
- [filmmaking](references/filmmaking.md)
- [flow](references/flow.md)
- [marketing-studio](references/marketing-studio.md)
- [marketplace-cards](references/marketplace-cards.md)
- [media-library](references/media-library.md)
- [meetings](references/meetings.md)
- [model-selection](references/model-selection.md)
- [music-library](references/music-library.md)
- [personal-fonts](references/personal-fonts.md)
- [presets](references/presets.md)
- [product-photoshoot](references/product-photoshoot.md)
- [production-log](references/production-log.md)
- [production-planning](references/production-planning.md)
- [project-story](references/project-story.md)
- [prompt-structure](references/prompt-structure.md)
- [review-collections](references/review-collections.md)
- [social-planner](references/social-planner.md)
- [talking-avatar-wan3](references/talking-avatar-wan3.md)
- [thumbnails](references/thumbnails.md)
- [tool-operations](references/tool-operations.md)
- [transcription](references/transcription.md)
- [troubleshooting](references/troubleshooting.md)
- [ugc-smartphone](references/ugc-smartphone.md)
- [video-editor](references/video-editor.md)
- [video-investigation](references/video-investigation.md)
- [visual-dna](references/visual-dna.md)
- [voice-acting](references/voice-acting.md)
