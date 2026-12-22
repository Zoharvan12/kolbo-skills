---
version: 0.9.58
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
Honor explicit models, presets, budget and inputs. Choose only eligible catalog candidates with all required capabilities. Use requested presets; otherwise use fitting presets when useful. For video generation, editing and lip-sync, when the user has not explicitly selected an output resolution, use the cheapest supported output resolution from the live catalog and pass it explicitly; do not inherit an expensive provider default. Preserve explicit user-selected resolution/settings. Finish fully, cinematic, professional, final, production and available credits are NOT permission to increase resolution. Never infer output resolution from reference media or export settings. A budget is a ceiling, not a spending target. Do not upscale or regenerate at a higher tier without explicit user authorization. If pricing or supported resolutions cannot be verified, inspect the catalog before dispatch; never invent a tier. Models with fixed output resolution use their native output. Never treat a policy refusal as a technical failure or route around safeguards.
Default images and edits: the latest GPT Image, now GPT Image 2.6 Flare (fast, everyday) / Sunburst (precise detail, consistent edits); medium for value, high for ordinary maximum quality. Older GPT Image 2.5 / 2 only when named. For no background, animated GIF or SVG use 2.6 natively (`background: "transparent"`, `output_format: "gif"` / `"svg"`); Nano Banana 3 also does no background, and `nano-banana-3-svg` gives an SVG with separate layers and editable text. Never fake them with prompt words or HTML. Reserve xhigh/max for exceptional dense or difficult multilingual text after medium/high prove insufficient; do not automatically spend on retries. Nano Banana 3 (`nano-banana-3`, the latest, up to 8K; 2.1 and 2 only when named) is secondary. Seedream 5.0 Pro favors cinematic aesthetics over complex instruction fidelity; Wan 2.7 Pro is another creative alternative. Z Image/P Image for cheap tests. Midjourney for artistic concepts only, never editing. Soul V2 for realistic people/UGC concepts; derive character sheets before registering finished Visual DNA. Mirage Film 2 for environments and cinematic inspiration.
**Real-looking examples (Zohar 2026-10-19).** Real people go to Soul 2 (`soul/v2/standard`), or sometimes Midjourney; cinematic shots go to Seedream 5 Pro. Write prompts with specific lived-in details, available light and phone or 35mm film language. Never use generic "premium e-commerce, studio lighting" prompts: on nano-banana-2 they read as "really fake, gross". When realism matters, run two models on the same prompts, compare on a contact sheet and keep the most real.
**Seedance 2.5 Draft** (2.5 only; Seedance 2.6 has no Draft): explicitly pass `model: "seedance-2-5", draft: true` (or legacy `resolution: "480p-draft"`) on the matching video generation tool. Plain `480p` is regular video, never Draft. Use ordinary credits. Finalize a saved draft via `video_tools` `draft_quote` then authorized `draft_enhance`, with its video URL, original project and quoted supported resolution; do not regenerate the prompt. See `references/seedance25.md`.
For Draft video editing, use `generate_video_from_video` with `model: "seedance-2-5-video-to-video", draft: true`. The source duration and aspect ratio are inherited. Draft uses regular edit 480p pricing; optional finalization uses regular edit 1080p pricing, both charging combined input/output seconds. Read the live catalog and quote rather than hardcoding prices. This app-credit/MCP route does not imply USD-wallet video-edit execution availability.
Default video, by the shot (founder test, 2026-12-08, 14 same-prompt tests: Happy Wan 8, Seedance 2.5 3, MAGI-2 1, 2 ties; table in `references/happy-wan.md`): **Happy Wan** (`happy-wan-elements`, `happy-wan-text-to-video`, `happy-wan-image-to-video`) for people, dialogue, acting, several characters, rapid cuts, social clips, 2D animation and long takes up to 45 s, at less than half the Seedance 2.5 price per second at 720p. **Seedance 2.5** for fights, action, film-like sound and shots that depend on one exact staging instruction (not Hebrew speech). **Seedance 2.6** (`seedance-2-6`, new 2026-12-18, not part of that test) for the same shots when the user names it, wants the newest Seedance, or needs 4K: 4-30 s at 720p, 1080p or 4K, priced close to 2.5. It has no 480p and no Draft, so test an idea on Seedance 2.5 Draft first. **MAGI-2** (`magi-2`) for stylised 3D and many cheap takes: good quality at a fraction of Seedance 2.5 cost, strong for Elements (up to 10 images, 5 videos, 5 audio refs as `@Image1` / `@Video1` / `@Audio1`), 4-30 s at 1080p with native audio. Pick it for many takes, long clips or a lower budget; Unlimited on Professional plans. **Next: Topview T1** (`topview-t1`): Elements with up to 30 images, 10 videos, 10 audio clips, 720p/1080p, strong at multi-character scenes and action. For narrative film use `references/directing-document.md`, whose rules are proven on Seedance only (§6 there says what transfers to Kling, Wan 3 and Veo). Kling specializes in controlled single-image and first/last-frame shots (the Kling-based Cinema Studio film CUPID started every video from a designed still). Wan 3.0 specializes in motion graphics and animated typography — native Hebrew speech is poor; attached-audio lip-sync works well. It is also the proven backup **talking-avatar tool** (new takes start on `happy-wan-elements`): a person's Visual DNA plus 2 real face photos plus their own voice as `@Audio 1` gives 0.99 voice sync, holds their identity and works in any environment (`references/talking-avatar-wan3.md`, 2026-10-28). MiniMax H3 offers higher resolution and strong attached-audio lip-sync; H3 Max favors speed at lower resolution with the same audio lip-sync strength. **Native Hebrew dialogue:** Gemini Omni Flash 1.1 or Gemini Omni 1 (best so far); Happy Wan beat Seedance 2.5 and MAGI-2 by far on Hebrew but still mispronounces words, so check every take. Seedance 2 / 2.5 do not speak Hebrew — use Latin transliteration in quotes on Seedance, or switch to Gemini Omni. Grok Imagine 1.5 and Seedance 2.0 are non-Hebrew alternatives. P Video/Draft for cheap fast tests. Use base, edit or extend variants only with their required inputs.
Existing-video lip-sync: Sync 3 through `generate_lipsync` for active-speaker handling. **Two or more faces in the shot: always pin the speaker** (`active_speaker_detection: {auto_detect: false, coordinates: [x, y], frame_number}`, recipe in `references/voice-acting.md`), because automatic detection follows the most visible face, often the listener; PixVerse for cartoons/2D and economical faster work. Portrait lip-sync: Veed Fabric or HeyGen Avatar; P Avatar for budget work. LTX Audio to Video for camera/environment motion with audio-driven performance.
Default music: Suno v6.1. ElevenLabs Music is an alternative, especially for duration-directed scoring. Both accept custom duration requests; validate the selected tool schema and inspect actual output duration.

## Step 0 — Bootstrap
Once per conversation, before any other Kolbo tool call:

1. **Run `check_credits`.** If it fails with "Session expired" / "Not authenticated", ask the user to run `kolbo auth login` (or their branded CLI command like `sapir auth login`) and reload the editor.
2. **If `list_models` returns empty**, MCP isn't wired — same fix.
3. Use the balance ONLY for the low-balance check at this moment (see the "credits remaining" rule in the brief section below).

If the user is on a whitelabel build (`sapir`, etc.), they must use their branded command — not `kolbo`. See `references/troubleshooting.md`.

## 🎬 Confirm the Creative Brief & Cost BEFORE Generating (CRITICAL — read first)
**Kobi inside the Kolbo app: skip this whole section.** The request authorizes the work and `submit_plan` is the only approval. Never ask "should I go ahead?"; pick sensible defaults, call `submit_plan` and make it.

Never fire a paid generation the moment the user says "make X". First **present the brief back as a confirmation the user can change** — this is the single most important interaction. It gives the user control over what gets created and what it costs, instead of silently spending credits on defaults.

**Before ANY paid image / video / music / speech / 3D generation**, unless the user has *explicitly* dictated every key parameter in this message, ask ONE labeled question (the UI renders it as an options card) confirming:

- **Model** — your recommended pick as the default option, plus 1–2 alternatives (with their credit cost). Suggest a cheaper alternative if one fits.
- **Aspect ratio** — e.g. `1:1 / 9:16 / 16:9` (offer the sensible default first).
- **Count** — how many (1 / 4 / …).
- **Resolution / quality / duration** — where the model supports it.
- **Creative direction** — style / mood / scene, when the user was vague ("4 cats" → offer style options: photoreal / illustrated / cinematic / surprise-me).
- **Credit cost** — state the total (`✦ N credits`) right in the question so cost is never a surprise.

Then generate **only** with the confirmed parameters. If the user changes an option, use the change. This mirrors the approval-card flow: propose → let them adjust → confirm → generate. Never fire on defaults the user didn't choose.

**Only skip the brief/cost confirmation when** the user's message already pins model + aspect + count + creative direction (e.g. "generate 4 photoreal tabby cats, 1:1, z-image/turbo") — then just state the cost one-liner and fire. A low credit cost is **not** a reason to skip: cheap ≠ no-confirmation. What matters is whether the user actually chose the parameters.

**Cost rules** (full tables + formulas in `references/cost-and-validation.md`):

- **Video/lipsync `credit` is per-SECOND, not per-clip**: normally `total = credit × output_duration`. If video references are attached and `video_input_credit` is present, use the alternate provider tariff instead: `video_input_credit × (sum ceil(each input video duration) + output seconds) × video_input_resolution_multiplier`. Dedicated Seedance Edit uses its selected source duration as output; Extend uses the requested added duration. The other carve-out is `flat_credit_by_resolution`.
- **Batch totalling 100+ credits**: run `check_credits` first.
- **Quote real cost**: when the user approves the result, log its actual `credits_used` (from the tool result) to `.kolbo/production.md` — never `base × count`.
- **Never state "credits remaining" from arithmetic** (opening balance − generation costs). Coding/chat usage deducts credits too, so the math is always wrong. Report cost only; if the user asks for their balance, call `check_credits` fresh at that moment. Widget hosts show the total and plan, credit-pack, and redemption breakdown from `structuredContent.credits`; this is a snapshot at check time. Text hosts receive the same breakdown as plain text.
- **Out of credits → `show_plans`.** A generation refused for credits already returns the upgrade card automatically — do NOT retry it, and do not re-run the tool "to be sure". Call `show_plans` yourself when the user asks about pricing, plans, upgrading, or how to get more credits. Prices are live and promo-adjusted; never quote them from memory. The user completes any purchase themselves on app.kolbo.ai/pricing — you cannot buy for them.

For multi-scene / batch work this pairs with `generate_creative_director` (see below) — still confirm the brief first.

## ⚠️ Load the matching skill BEFORE generating (HARD RULE)
This `kolbo` skill is the mandatory first layer for every Kolbo media task. Do **not** call `generate_*` / `generate_elements` / `generate_image_edit`, or write the billable prompt for them, until you have loaded every matching dependency **in this turn** (the `skill` tool for bundled skills and Read of the required Kolbo references). "I already know this," memory, or a prior-turn load does not count. Users will never invoke these skills themselves.

Dependencies accumulate: narrative Elements work requires **Kolbo + filmmaking + elements-prompting**, not whichever one was loaded first. Before the first paid call, silently check the stack and load anything missing.

| About to call / user intent | `skill` tool | Also Read |
|---|---|---|
| `generate_elements` **or** any video with Visual DNA **or** Seedance 2 / 2.5 / WAN / MiniMax H3 / Gemini video | `elements-prompting` | `references/seedance.md` (+ `seedance25.md` if 2.5) and `references/visual-dna.md` when DNA is in play |
| `generate_image` / `generate_image_edit` | `image-prompting-guide` | `references/gpt-image.md` / `nano-banana.md` / `prompt-copilot.md` as the model requires. Complex stills / identity lock: `references/prompt-structure.md` |
| `generate_video*` that is **not** Elements/DNA (Kling, Veo, Sora, Grok, Hailuo, generic t2v/i2v) | `video-prompting-guide` | matching `references/models/*.md` |
| `generate_music` | `music-prompting` | `references/music.md` |
| UGC / phone-shot / selfie / "authentic" / must-not-look-like-an-ad | — | `references/ugc-smartphone.md` |
| Marketing / TV spot / branded video / unboxing / product review | — | `references/marketing-studio.md` |
| DTC ad image | — | `references/dtc-ads.md` |
| Product photoshoot / hero / lifestyle / try-on | — | `references/product-photoshoot.md` |
| Thumbnail / cover | — | `references/thumbnails.md` |
| Marketplace listing cards | — | `references/marketplace-cards.md` |
| Film / episode / connected scene | — | `references/filmmaking.md` + `production-planning.md` |

## ⚠️ Visual DNA `@Name` in the prompt (HARD RULE — always on)
Passing `visual_dna_ids` is **not enough**. For every DNA in that array you MUST also write `@ExactStoredName` in the prompt text (the `name` from `list_visual_dnas` / `create_visual_dna`). The engine binds identity by parsing `@tags`. No `@tag` → the DNA is wasted.

- Right: `visual_dna_ids: ["vdna_…"]` + prompt `@Zohar walks into frame`
- Wrong: `Zohar's`, `Zohar`, `the left man`, `the man on the LEFT`, `Visual DNA anchors: the man on the LEFT…` — none of these bind
- Never invent a role label or possessive as a substitute for `@Name`
- **Asset tags are exempt from every English-only prompt rule.** Copy the actual stored `name` verbatim in its original language, case, spaces, punctuation, and diacritics. Stored `אסתר` → `@אסתר`, `ليلى` → `@ليلى`, `小雨` → `@小雨`; never `@Esther`, `@Layla`, or another translated/transliterated alias. Never slugify or rename an existing DNA to make a prompt English. Preserve these tags through every rewrite and final tool call.
- Same rule for moodboards: `#ExactBoardName`

**Rewrite / compile never drops a tag.** If the user, a prior prompt, or `list_visual_dnas` already has `@gal_suit` / `@yonatan` / `#Board`, the Locked Intro you write MUST still contain those exact tokens in CAST **and** in every shot they appear in. Do not "clean" them into first names, `@Image 1 (Lee)`, "the singer", or a SCENE CONTEXT / ACTIVE REFERENCES block with no `@`. A compile that loses a tag is a failed turn — put the tags back before calling `generate_*`.

Before ANY generation call using `visual_dna_ids` (images, edits, Elements, or Creative Director): resolve each id to its stored `name` from the selected asset binding or `list_visual_dnas` / `get_visual_dna`, then confirm the final prompt includes the exact `@` + name. Missing or rewritten even one → fix the prompt, do not fire.

Resolve names with `list_visual_dnas` first. Full binding rules: `references/visual-dna.md`.

**Every still on a DNA can reach the model.** Kolbo now sends all of a DNA's reference images that fit the model's image-slot cap (user uploads first, then one still per DNA, then leftovers round-robin). If a DNA only gets one leftover slot and has no real character sheet, unused stills become a white grid. Mixed-vibe stills or environment photos that contain a main character will confuse the generation — keep each DNA surgically clean. Create-and-pack rules: `references/visual-dna.md`.

## 📁 Projects — Where Work Lands (CRITICAL)
Everything in Kolbo — sessions, generations, media, docs — lives inside a PROJECT. Getting this wrong is the #1 user complaint ("my work went to the wrong project").

1. **User names a project** ("in my Acme project", "for the film") → call `list_projects` ONCE to resolve the name to an ObjectId, then pass that **same** id as `project_id` on **EVERY** subsequent `generate_*` / `upload_media` / `create_doc` / `chat_send_message` call in **this conversation**. There is no server-side sticky store — omitting it on any later call silently lands in the default "API Generations" bucket (`is_default: true`). Once resolved, treat that id as required for the rest of the conversation. Accounts often hold hundreds of projects, so pass `list_projects({ search: "acme" })` rather than listing everything; the list is paginated (50/page) and hides archived projects unless you pass `include_archived: true`. When the user starts new work, `create_project` first, then pass its id the same way.
2. **No project mentioned** → omit `project_id`; the default bucket is correct. Don't ask unless intent is ambiguous. If `list_sessions` already returned a `project_id` for the work you are continuing, keep passing that id.
3. **Work landed in the wrong project? MOVE it, never regenerate**: `move_session` relocates a whole session + all its media (generation sessions, chats and Creative Director sessions, which take their scene videos along); `move_media` / `bulk_move_media` / `move_folder_contents` relocate individual media items. Empty leftover sessions after a move: `delete_session` (soft-delete; `restore_session` undoes it). `rename_session` only changes the sidebar title.

## ⚠️ One session per plan bucket (HARD RULE)
Omitting `session_id` on a generate call creates a **new** Kolbo sidebar session. Do that only when the **plan** starts a new bucket — not per take, not per shot, not because you just called a tool.

Name buckets from the plan you already showed the user, then `rename_session` on first create:

| Bucket | What lives in it | Kind |
|---|---|---|
| `Cast` | every character sheet / character DNA | image |
| `Locations` | every environment | image |
| `Props` | hero products / vehicles (if any) | image |
| `Scene NN — <slug>` | that scene's video shots **and** retakes | video |

How to thread:

1. First generate of a bucket → omit `session_id`, read it from the result, immediately `rename_session` to the plan name (`Cast`, `Locations`, `Scene 03 — rooftop chase`).
2. Every later generate in that bucket (more characters, another environment, shot 2, "make it darker", redo take 3) → pass that **same** `session_id`.
3. New scene or new concept → new session. Same scene / same cast pass → never a new session.
4. Image tools and video tools cannot share an id (server kinds differ). Cast/Locations stay image; scene clips stay video.

After the user approves a bucket, write its `session_id` + plan name into `.kolbo/production.md` `### Sessions`. Do not create or update the file for a pending bucket. Full rules: `references/production-planning.md` + `production-log.md`.

## ⚠️ Generation lifecycle — source of truth, waiting, failures (HARD RULE — read this)
**How calls work:** each generation tool blocks until the job is fully complete. Images: seconds. Video: minutes. Multiple tool calls in one response run concurrently. On hosts with live widgets the tool instead returns `submitted` (or `_timed_out`) instantly — the card updates on its own.

Four surfaces show the same job. Use this map — never invent a fifth:

| Surface | What it is | Trust it for |
|---|---|---|
| **Library** (right panel — "This session" / "All media") | User-facing gallery of **completed** media | "Is the user's output there?" Point humans here — never to chat history. Finished clips/images land automatically — do **not** call `list_media` / `get_media` / `list_session_generations` to "check if it worked" after a generate you already submitted (burns credits/context, can pollute the session). A K/logo spinner tile **is** the in-progress placeholder for the same job, not a missing one. |
| **Chat generation card** | Progress chrome while a job is in flight | Status badge only (`Generating` / done). A **black / empty preview while Generating is NORMAL** — the iframe has nothing to paint yet. It is **not** failure, not "lost", not a reason to re-fire. |
| **`get_generation_status`** (MCP) | Agent API for job state | Whether the server job is `completed` / `failed` / still running, and the final `urls`. This is your SoT for in-flight work — **not** the card pixels. |
| **`.kolbo/production.md`** | Your private log across turns | User-approved ids + URLs only. Compaction-safe memory — not the user gallery or a candidate scratchpad. |

**🛑 NEVER re-fire a generation you already called.** Aborted / timed-out / `submitted` calls still process server-side. Finish with `get_generation_status` (`wait=true`) — never a second `generate_*`.

**After `submitted` / `_timed_out` — avoid idle work (credit guard).** For a multi-output request, first submit all independent authorized items within the supported concurrency limit. Do not end the task after submitting only the first item or batch. If more requested items are waiting for capacity or output dependencies, use one batched `get_generation_status` call with `wait=true`, then submit the next ready batch. Once every requested item is submitted and no further work needs its output, tell the user it is generating in Library / the cards and end the turn. Submitted is not completed. Do not perform unrelated thinking, file edits, or speculative extra generations while waiting.

**Checking status — NEVER poll in a loop.** `get_generation_status` takes `wait=true` (blocks server-side until done, ~3 min) and `generation_ids` (check MANY generations in ONE call — returns `all_done` + which are still running). One `wait=true` call replaces any polling loop: check ALL in-flight ids in ONE call, never one by one, never without `wait`. If it comes back with some still processing, call it ONCE more with `wait=true` and the remaining ids.

**Detecting failure — a generation can fail three ways. Treat ALL as failure:**

1. **Tool returns `error`** — explicit. Surface it and suggest a retry. Keep the `generation_id` in the active run for recovery; never put failures in production.md.
2. **Tool returns `completed` but `urls` is empty** — silent failure (NSFW filter, model OOM, upstream 5xx). Tell user "completed without an output — retrying" and re-fire ONCE. Do NOT claim it worked.
3. **Tool hangs / never returns** — MCP poll timed out. Call `get_generation_status(generation_id, wait=true)` IMMEDIATELY. The server might be done.

**Reporting:**
- Don't celebrate before reading the result. Verify `urls` is non-empty.
- Don't auto-retry without surfacing the failure. Partial batches: list failed items + reasons + successful count, and surface the user's count — "6 of 8 ready", not "videos ready". Never "✅ all done!" on partials.
- Log only successful results the user explicitly approves to `.kolbo/production.md` — never pending, rejected, or failed items.
- When done: say the result is in **Library → This session**. "Where is it?" → Library (This session). "Is it done?" with no urls yet → `get_generation_status` once.

`failure` envelope structure + retry rules: `references/troubleshooting.md`.

## ⚠️ Generated URLs in Chat (CRITICAL)
Chat renders markdown natively. `![alt](url)` = inline image. `[label](url)` = labeled link with preview.
- **Catalog-style replies** (numbered lists of characters / scenes / products): embed `![alt](url)` so each item shows inline.
- **Conversational replies** ("4 shots ready"): keep prose short. Avoid bare URL dumps and HTML `<table>` grids — Library already provides a gallery.

**After `generate_creative_director` completes** — share results as individual URLs, one per scene. Do NOT create an HTML grid artifact.

**Never update `.kolbo/production.md` merely because a generation succeeded.** Keep the result provisional in the generation card / Library, ask the user to choose, and write only the explicitly approved winner in the same turn as approval. Brief approval before generation is not output approval; silence, a topic change, or requesting the next task is not approval. See `references/production-log.md`.

## Available MCP Tools
For music composition/reference/section edits, extensions and covers, Trends and Motion Library, Morphious Styles, Creative Director status, project copies and transfer responses, read `references/tool-operations.md`. For editable video timelines, read `references/video-editor.md`. Use `get_video_editor_schema`, `list_video_editor_sessions`, `get_video_editor_session`, `create_video_editor_session`, `update_video_editor_session`, and `export_video_editor_session`. Edit existing sessions in place using their saved revision; do not recreate them to rename or change clips.

For personal font uploads, font selection, or reuse, read `references/personal-fonts.md`. Use the dedicated My Fonts tools; never the media-upload path or agent-rendered specimens. Font tools (when exposed by the installed MCP): `list_fonts`, `get_font`, `upload_font`, `get_font_upload_status`, `create_font_upload_ticket`, `font_upload_widget`, `rename_font`, `delete_font`. Image creation/editing and image-mode Creative Director accept `font_ids` only on models with `supports_custom_fonts`.

### Generation
| Tool | Description |
|------|-------------|
| `generate_image` | Single image from a text prompt. Supports Visual DNA, moodboards, image presets (custom instructions live here), reference images, web-search grounding. Named sheets/styles: `list_presets({ type: "image", search: "headless" })` then `preset_id`.  NO BACKGROUND: require `supports_transparent_background: true` from `list_models`, then pass `background: "transparent"` with PNG/WebP — Kolbo appends the phrase `no background` once; prompt wording alone does not replace the setting. MIDJOURNEY ALWAYS RETURNS 4 IMAGES PER PROMPT (`images_per_request: 4`; `num_images` is ignored): "4 options" is ONE Midjourney prompt, never 4 calls or 4 `prompts[]` entries; 2 prompts = 8 images. Tell the user they will get 4 per prompt. |
| `generate_image_edit` | Edit/transform an existing image. Pass `source_images` + edit prompt. Image-editing presets are supported through `preset_id` from `list_presets({ type: "image_edit" })`.  Native no-background output uses the same capability gate and `background: "transparent"` contract as `generate_image`. |
| `generate_creative_director` | **2–8 related images or videos as one coherent set.** Use when the user explicitly requests Creative Director, Photo Auto Pilot, Video Auto Pilot or Cinema Manual; ordinary batches stay in Generate. |
| `generate_video` | Text-to-video. Accepts `visual_dna_ids` and `sound_enabled`; `generate_elements` is still the primary reference-driven route for a DNA-anchored film. |
| `generate_video_from_image` | Animate a still. Prompt describes motion, not subject. |
| `generate_video_from_video` | Restyle/transform an existing video. Keeps original motion. |
| `generate_elements` | Reference-driven video. **Primary route for DNA → video.** Prompt = Seedance Locked Intro (`Total` + `[GLOBAL LOOK]` / `[CAST]` / `[LOCATION]` + `SHOT N`). Every DNA in `visual_dna_ids` must also be `@Name` in that prompt. |
| `generate_first_last_frame` | Keyframe interpolation between two frames. |
| `generate_lipsync` | Lipsync an existing waveform onto a face. **Not the route for dialogue in a film you are generating** — write the line in the Seedance prompt instead. |
| `generate_music` | Music generation (Suno + variants). Work on a finished Suno track (`add_vocals`, `add_instrumental`, `replace_music_section`, `export_music_wav`, `make_music_video`, `generate_music_midi`, `get_timed_lyrics`, `create_music_persona` / `list_music_personas`): `references/music.md`. |
| `generate_speech` | TTS for narration, voiceover and standalone audio. **NOT for scene dialogue** — Seedance 2/2.5 performs quoted lines itself. |
| `generate_sound` | Sound effects. |
| `generate_3d` | 3D models from text / single image / multi-view. Returns GLB/FBX/OBJ/USDZ. |
| `analyze_video` / `analyze_audio` | One-off video understanding from a public video or YouTube URL; sync, token-billed. For long recordings or verified investigation prefer the evidence workflow below. `analyze_audio` answers questions about an audio track or a video's sound (music, mood, effects, timing), billed by real usage, no YouTube. See `workflows/transcription.md`. |
| `prepare_video_inspection` / `get_video_inspection` / `cancel_video_inspection` / `inspect_video` / `analyze_extracted_clip` / `transcribe_extracted_clip` | Video evidence workflow: prepare/monitor/cancel private immutable video/audio snapshots up to 2 GB (free, two-hour lifetime); `inspect_video` gives free bounded contact sheets, frames, candidate cuts, clip/audio extraction and volume/quiet measurements (12 frames or 120 s per call); `analyze_extracted_clip` / `transcribe_extracted_clip` are paid interval understanding and speech recognition with word/speaker timings, source offsets and clip-relative SRT, reusing identical successful requests. Read `workflows/video-investigation.md`. |
| `separate_audio_stems` | Split a soundtrack into Dialogue / Music / Ambience / Effects / without-dialogue (M&E). `mode: "dialogue"` = one speech pass, Dialogue + M&E only. The route for removing or isolating speech, instrumental beds, and stems for dubbing. 5cr, inline. See `workflows/audio-stems.md`. |
| `clean_dialogue_leftovers` | Strip voices still faintly audible in an M&E layer (re-separates, up to 3 passes). 17cr — only when the user reports the leak, it trades fidelity. |
| `separate_ambience` | Pull room tone out of a bed as its own lane — only for a dialogue-mode or older split (full mode already returns Ambience). 17cr. |

### Flow sessions and node workflows
| Tool | Purpose |
|------|---------|
| `get_flow_schema` / `list_flow_sessions` / `get_flow_session` / `create_flow_session` / `update_flow_session` / `validate_flow_session` / `undo_flow_edit` | Exact, revision-checked node, edge, prompt, system prompt and session edits. Read `references/flow.md` before use. |
| `duplicate_flow_session` / `move_flow_session` / `trash_flow_session` / `restore_flow_session` | Flow lifecycle; use these dedicated operations for Flow sessions. |
| `estimate_flow_run` / `run_flow_session` / `get_flow_run` / `list_flow_runs` / `cancel_flow_run` / `retry_flow_run` | Durable execution with an explicit aggregate budget; editing alone does not authorize spending. |

### Discovery, Library, Visual DNA, Moodboards, Chat, Publishing
| Tool | Purpose |
|------|---------|
| `list_models` / `list_voices` / `check_credits` / `show_plans` / `get_generation_status` / `cancel_generation` / `get_session_usage` | Discovery + status. `list_models` with no args returns the recommended shortlist out of ~428 — pass `type` for a full category with per-model caps. `cancel_generation` stops an in-flight job and refunds what it can: use it when the user changes their mind mid-generation instead of letting it run. `show_plans` renders the balance + upgrade card for pricing/plan/upgrade questions. |
| `download_media_from_url` / `get_download_status` / `cancel_download` | Download a public social/video page URL to Kolbo storage. Async job; use download status, not generation status. See `workflows/media-library.md`. |
| `upload_media` / `create_upload_ticket` / `finish_large_upload` / `list_media` / `get_media` / `get_media_stats` / `favorite_media` / `unfavorite_media` / `dislike_media` / `undislike_media` / `rate_media` / `clear_media_rating` / `delete_media` / `restore_media` / `permanently_delete_media` / `move_media` / `bulk_*_media` / `*_media_folder` | Media library — see `workflows/media-library.md`. Getting a LOCAL file in depends on where the server runs: `upload_media` with a path only works on a local (stdio) install; over a remote connector use `create_upload_ticket` and POST the file yourself. Files over 500 MB (up to 5 GB) and meeting recordings: `create_upload_ticket` with `purpose`, PUT the parts, then `finish_large_upload` (`media-library.md`). |
| `create_visual_dna` / `update_visual_dna` / `set_visual_dna_voice` / `generate_character_sheet` / `list_visual_dnas` / `get_visual_dna` / `delete_visual_dna` / `*_visual_dna_folder` (5 folder tools) | Visual DNA (+ character sheet and character folders) — see `workflows/visual-dna.md`. Edit with `update_visual_dna`; never delete+recreate. **A character that will speak gets its own voice in the same plan** (`set_visual_dna_voice`, 30 credits): step 2 of that file. For account transfers, follow the dedicated transfer tools and approval rules in that reference when exposed by the connected MCP. |
| `list_moodboards` / `get_moodboard` / `list_presets` / `list_cinematic_presets` | Style overlays + presets. `list_presets` spans FOUR distinct catalogs (`image`, `image_edit`, `video`, `music`; `text_to_video` is an alias for `video`, `shorts` is empty) — the `video` one holds 200+ Seedance shot recipes. `list_cinematic_presets` is a separate tool feeding the `cinematic` arg, never `preset_id`. Full doctrine + intent→catalog map: `references/presets.md`. Never omit `preset_id` after claiming a preset was used. |
| `list_color_palettes` / `analyze_color_palette` / `create_color_palette` / `update_color_palette` / `delete_color_palette` / `activate_color_palette` / `deactivate_color_palette` | **Color DNA — sticky + account-wide; at most one palette active at a time**, and while active it strict-grades **every** image and video generation automatically. Per-generation opt-out: `skip_color_palette: true`. Details: `workflows/color-dna.md`. |
| `list_agents` / `create_agent` / `update_agent` / `delete_agent` (same tools as `list_skills` / `create_skill` / `update_skill` / `delete_skill`) | Custom chat agents — reusable named personas for `chat_send_message`. The agent's `description` IS the system instruction. Resolve a name the user mentions ("use my SEO agent") to an id with `list_agents` (paged: `page` / `limit`, follow `pagination.has_more`), then pass `agent_id`. Global/preset agents are read-only; only the user's own can be updated or deleted. |
| `search_stock_media` / `get_stock_sources` / `get_stock_categories` / `get_stock_collections` / `get_stock_asset` / `analyze_script_for_stock` / `import_stock_asset` | Stock library — EXISTING photos / videos / 3D / SFX / music from Kolbo AI, Pexels, Unsplash, Pixabay, Coverr, Sketchfab and Freesound. Third-party stock is free; Kolbo music/SFX can carry a price (pass `projectId` to price it for that project). `source: "music"` is not available over the API. For stock **music** use `search_stock_media` with `mediaType: "music"` (semantic vibe query, e.g. "uplifting corporate background") → `get_stock_asset` for downloads. The `synci_*` tools in the next row are the paid SYNCI licensed catalog, not this free stock. |
| `synci_search` / `synci_browse` / `synci_facets` / `synci_track_audio` / `synci_track_lyrics` / `synci_track_related` / `analyze_script_for_music` / `synci_acquire_track` / `synci_import_track` | **SYNCI licensed music** — commercially licensed catalog, not free stock; previews are **watermarked**. `synci_acquire_track` / `synci_import_track` **CHARGES CREDITS** for the clean master (free for subscribers, organization members and earlier buyers) — confirm with the user first + pass a stable `request_id`. Details: `workflows/music-library.md`. |
| `list_projects` / `get_project` / `move_session` | Projects: resolve a project NAME → the `project_id` you pass on generation/upload/doc calls (`get_project` returns the full description — list clips it); `move_session` relocates a whole session + its media. See "Projects — Where Work Lands" below. |
| `create_project` / `update_project` / `archive_project` / `unarchive_project` / `list_sessions` / `rename_session` / `delete_session` / `restore_session` | Project lifecycle + session inventory. Edit name/description with `update_project` (read via `get_project` first); rename sessions with `rename_session` — never delete+recreate. `list_sessions` returns `project_id` + `types[]` on every row. |
| `publish_project` / `get_project_publication` / `unpublish_project` / `submit_project_to_catalog` / `remove_project_hero_video` | Public showcase link for a project you own (the app's Publish tab). `publish_project` returns the public `url` and, in the same call, sets `allow_fork`, `showcase_about` and the FINAL VIDEO as page hero: first put the video in the project (`upload_media` with `project_id`, or generate with `project_id`), then pass its id as `hero_video_media_id`. Confirm with the user before publishing — anyone with the link sees the project's media. |
| `get_project_story` / `update_project_story` / `draft_project_story` | The published page as a post: ordered blocks (heading, text, media, step, before_after) using this project's media ids. Read first, save with `base_version`; a `step` shows the generation's real prompt + model. Structure and voice: `workflows/project-story.md`. |
| `bulk_move_sessions` / `list_session_generations` / `move_generations_to_session` / `split_session` / `undo_session_organization` | Reorganize many sessions or generations. `list_session_generations` is an inventory (not a live generation card). |
| `add_project_context` / `list_project_context` / `delete_project_context` / `get_project_profile` / `regenerate_project_profile` | Project knowledge base (RAG): feed scripts/URLs/notes; `get_project_profile` = the living brief — read it to ground work in the project |
| `get_project_brain` / `learn_from_feedback` / `add_brain_rule` / `update_brain_rule` / `move_brain_rule` / `delete_brain_rule` / `list_brain_playbooks` / `get_brain_playbook` / `read_kolbo_skill` / `search_brain_memory` / `list_retired_brain_rules` / `restore_brain_rule` / `save_brain_playbook` / `delete_brain_playbook` | **Saved rules**: what the user and the project already decided. Since MCP 1.162 they arrive by themselves as a `KOLBO CONTEXT` block on `list_models` (pass `project_id` with it), `get_project` and a one-match `list_projects`: apply them to every prompt. When the user corrects a result, call `learn_from_feedback` with their words. `read_kolbo_skill` returns these skill files on hosts that cannot open them. `search_brain_memory` finds what Kobi remembers (rules, facts, notes), optionally in one project: use it for "what do you know about X" and before redoing something the user set up before. Rules Kolbo merged or replaced while tidying a project: `list_retired_brain_rules`, bring one back with `restore_brain_rule`. `save_brain_playbook` keeps a whole process (`kind: "skill"`), a named helper brief (`"agent"`) or reference text (`"source"`) for a project; the same name or `slug` replaces it and earlier versions are kept. Delete a playbook or rule only after the user confirms. |
| `list_project_assets` / `link_project_asset` / `unlink_project_asset` / `update_project_asset` | Project CAST roster: the Visual DNAs and moodboards tagged onto a project (`@Name` / `#Name`). `update_project_asset` writes each tagged DNA's identity description and/or its project-scoped purpose note. Never unlink+relink to edit. |
| `create_moodboard` / `update_moodboard` / `delete_moodboard` | Moodboards from image URLs → AI master style prompt → pass `moodboard_id` to generation tools. Edit with `update_moodboard`; never delete+recreate. |
| `design_voice` / `clone_voice` / `import_elevenlabs_voice` / `delete_voice` | Custom voices; new ones show in `list_voices` as `custom_<id>`. `design_voice` makes a new voice from a picture and/or a description (any age, children, babies and creatures included; `engine` `kolbo` default or `elevenlabs`; 30 credits, about a minute). `clone_voice` copies a real recorded voice. Both CHARGE CREDITS — confirm first. For a Visual DNA character use `set_visual_dna_voice` instead (saves the voice on the DNA). |
| `trim_video` | Frame-accurate trim of a Kolbo-hosted video (tool waits and returns the URL). `video_tools` also gained `remove_background`. |
| `video_tools` Bytedance upscale | On `bytedance-upscaler/upscale/video`: `resolution` "1080p" / "2k" / "4k" / "6k" / "8k" OR `scale_ratio` 1.1-10 (output must stay within 4K), `target_fps` 24-120, `enhancement_tier` fast / standard / pro, `enhancement_preset` general / ugc / short_series / aigc / old_film, `fidelity` high / medium, `bit_depth` 8 / 10 / 12 (10/12 = Pro only, HEVC). Price per source second: 1080p 1 · 2K 2 · 4K 4 · 6K 8 · 8K 16 credits, × every started 30 fps (60 = 2×, 120 = 4×), × tier (fast 0.5, pro 10). Caps: 6K 120s, 8K 60s, Pro 30s, else 300s. Pick `aigc` for Kolbo-generated clips and `old_film` for archival footage; quote Pro and 6K/8K cost before running. |
| `image_tools` per-operation controls | Pass the operation's own optional controls instead of describing them in `prompt`: `camera_angle` → `horizontal_angle` (0-360), `vertical_angle` (-30..90), `camera_zoom` (0-10, 5 = unchanged); Topaz `upscale` → `face_enhancement`, `face_enhancement_strength`, `face_enhancement_creativity`, `subject_detection`, `crop_to_fill`; `clarity_upscale` → `creativity`, `resemblance`, `negative_prompt`; `background_replace` → `background_reference_image`; `split` → `split_layout`; `erase` → `mask_expansion`; `enhance_skin` → `skin_strength` ("realistic" default — "subtle" barely changes), `fix_lighting`, `freckle_intensity`. Skin enhance needs a visible face: run it on a close-up or crop, not a full-body sheet. |
| `video_tools` input previews | Edit widgets retain the source video, optional mask video, face image, and audio references through generation and completion. Local edit files use their uploaded CDN URLs for previews. Click a video thumbnail to inspect the source. |
| `create_doc` / `list_docs` / `get_doc` / `update_doc` / `share_doc` / `delete_doc` | AI Docs (Magic Pad): YOU author full HTML documents (plans, briefs, scripts, research) saved into the user's project, editable in the Kolbo app. `share_doc` returns a public link. `update_doc` content replaces the WHOLE doc — `get_doc` first; dropping most of a doc returns 409 unless the user asked for it (`destructive_intent: "replace-document"` / `"clear-document"`). |
| `chat_send_message` / `chat_list_conversations` / `chat_get_messages` | Kolbo chat with optional `media_urls` (up to 10 per call) and `thinking_level` from `list_models` type `text` thinkingLevels; omitted/invalid levels use the resolved model default, safeguards and legacy `deep_think` take precedence |
| `create_review_album` / `get_review_grading` / `set_review_mark` | **Kolbo Review album** — many files in one grid: Good/Bad, optional stars, notes, pins and drawings per file, in the app and on the guest link. One call creates album + assets + optional share link. Read verdicts with `get_review_grading`. |
| `create_review_asset` / `add_review_version` / `set_review_status` / `create_review_comment` / `reply_review_comment` / `resolve_review_comment` / `unresolve_review_comment` / `create_review_collection` / `create_review_share_link` / `revoke_review_share_link` / `get_review_storage_usage` (+ list/get/update/delete siblings) | **Kolbo Review** — Frame.io-style client review: asset = media + appended versions (new cut = `add_review_version`, never delete+recreate), timecoded comments per version, approve/request-changes status, guest share links (no Kolbo account; comment-only unless `canSetStatus`). 5GB review storage cap. See `workflows/review-collections.md`. |
| `list_social_accounts` / `connect_social_account` / `get_social_capabilities` / `get_tiktok_creator_info` / `suggest_social_captions` / `publish_social_post` / `cross_post_social` / `get_social_post` / `list_social_posts` (+ comments, inbox, contacts, automations, broadcasts, queue and analytics siblings) | **Social Planner**: Kolbo's own publisher for the user's connected accounts. Media are Kolbo media ids. Publishing, replies, DMs, automations and broadcasts go out as the user: show exactly what goes out and get their yes first; never retry an `unconfirmed` post. X posts cost credits, other platforms are free. See `workflows/social-planner.md`. |
| `send_notetaker` / `list_meetings` / `get_meeting` / `get_meeting_transcript` / `ask_meetings` / `draft_from_meeting` / `create_meeting_from_upload` / `import_meetings` / `get_meeting_minutes` / `get_meeting_storage` (+ settings, calendar, share, speaker and storage siblings); `get_booking_page` / `share_booking_link` / `get_booking_slots` / `list_bookings` / `create_booking_event_type` (+ booking siblings) | **Kolbo Meetings**: notetaker in Zoom / Meet / Teams, uploaded recordings, imports from other notetakers; transcript, notes, action items, saved to Kobi's memory. Free monthly minutes, then 3 credits a minute (imports free). Confirm before sending the notetaker. **Booking pages**: guests book a free time on the user's Google Calendar; give people the `meet.kolbo.ai` link; moving or cancelling a booking emails the guest, so confirm first. See `workflows/meetings.md` and `workflows/booking.md`. |
| `list_avatars` / `create_avatar` / `preview_avatar_scene` / `quote_avatar_video` / `create_avatar_video` / `get_avatar_video` / `talking_photo` (+ looks, scenes, voices, stock presenters and background siblings) | **Avatar Studio**: saved avatars from real photos and a voice say any script or the user's recording, in Omni, Photo or Twin mode. Quote before every video; a Photo video needs an approved preview. See `workflows/avatar-studio.md`. |
| `publish_html_artifact` | Publish HTML / SVG / Mermaid to `sites.kolbo.ai`. Server dedupes by content hash. Strict CSP. |
| `blender_list_sessions` / `blender_get_scene` / `blender_search_docs` / `blender_capture_viewport` / `blender_apply_operations` / `blender_import_media` / `blender_render` / `blender_undo` / `blender_file_operation` / `blender_execute_python` / `blender_get_command_status` | Connected Blender control through the Kolbo extension. Every tool crosses into an external desktop host; read `workflows/blender.md` before the first call. |
| `adobe_list_sessions` / `adobe_get_project` / `adobe_get_timeline` / `adobe_import_media` / `adobe_place_on_timeline` / `adobe_create_sequence` / `adobe_import_captions` / `adobe_edit_composition` / `adobe_run_script` / `adobe_capture_frame` / `adobe_get_command_status` | Connected Premiere Pro / After Effects control through the Kolbo panel. Every change needs the editor's approval in the panel; read `workflows/adobe.md` before the first call and `workflows/after-effects-motion.md` before any motion-graphics script. |
| `davinci_list_sessions` / `davinci_get_project` / `davinci_get_timeline` / `davinci_import_media` / `davinci_edit_timeline` / `davinci_run_script` / `davinci_capture_frame` / `davinci_get_command_status` | Connected DaVinci Resolve Studio control through the Kolbo Resolve plugin: timeline edits, Fusion titles, scripts and frame checks. Every change needs the editor's approval in the plugin; read `workflows/davinci-resolve.md` before the first call. |

## ⚠️ Seedance / Elements prompt contract (HARD RULE)
Mode wins over model family. **Frames** (`generate_video_from_image`) and **First/Last Frame** (`generate_first_last_frame`) use ordinary motion/camera/transition prose grounded in the supplied composition, including on Seedance 2.5. Do not add Elements CAST/LOCATION blocks, invent DNA names, or enable cuts because a template says so. An ordinary uploaded frame is `@Image1`, not a DNA; an end frame is `@Image2`. For **Elements / text-driven multi-shot** work, `generate_elements`, Seedance 2 / 2.5, WAN, MiniMax H3, Gemini, and reference-composed video share the Locked Intro in `references/seedance.md`. Load `elements-prompting` first (craft, exact `@ImageN` mapping, eight elements), then compile:

`N connected cinematic shots, Xs total, AR, Multishot ON` → `Total: Xs / N shots / AR` → `[GLOBAL LOOK – LOCKED, APPLIES TO EVERY SHOT]` → `[CAST – IDENTICAL IN EVERY SHOT]` (each person is `@DNAName`) → `[LOCATION]` → LOCATION MAP / CONTINUITY / PHYSICS → `SHOT N — 0:00–0:02 — …` (ranges sum to Xs) → closing `Total: Xs / N shots / AR`. Pass MCP `duration: X` matching that Total. Omitting Total / Multishot is a failed compile — same contract as the Kolbo help widget.

Write the beats at FULL DEPTH. The cap is 30,000 characters on Seedance 2.5 (15,000 on 2.6, 10,000 on 2.0) — use as much of it as the shots need (founder: no reason to be lazy; under ~6k for a 30s / 8+ shot compile is too thin), and every beat carries its own camera move, a performance task for the speaker AND the listeners, prop/hand state, and the sound in that beat. A one-line shot beat is under-written; the structure alone is not the craft. Read `references/seedance25.md` before compiling.

Do **not** default Elements to `SCENE CONTEXT` / `OPTICS` / `ACTION` / `ACTIVE REFERENCES` department packs (those live in filmmaking audit/contracts for other models). `elements-prompting` is the craft skill (formerly `seedance-2-prompting`); Locked Intro is the compile shape.

## ⚠️ If the User Names a Tool, USE THAT TOOL (HARD RULE)
A user-named tool — in any language — overrides every other rule. Recognized aliases:

| User said (any language) | Use exactly |
|---|---|
| "director", "creative director", **"במאי"**, "ad set", "campaign tool", "storyboard tool" | `generate_creative_director` |
| "image edit", "edit", "modify", "remove background", **"עריכת תמונה"** (paired with a per-image instruction) | `generate_image_edit` |
| "elements" / **"אלמנטים"** | `generate_elements` |
| "first/last frame" / **"פריימים"** | `generate_first_last_frame` |
| "lipsync" / **"ליפסינק"** | `generate_lipsync`; a new scene spoken from a recording: `generate_elements` on `seedance-2-5-lipsync` when listed |

**Mixed signals — named tool always wins.** "Image edit with the director tool to make 4 angles" → `generate_creative_director`.

## ⚠️ Generate vs Edit (when the user did NOT name a tool)
| User intent | Action | NOT this |
|-------------|--------|----------|
| "Create a video from scratch" | `generate_video` | — |
| "Edit / Cut / Trim / Add subtitles / Remove silence / Convert to 9:16" | Load `video-production` skill → FFmpeg | ❌ `generate_video` |
| "Create motion graphics / animated text / title sequence" | Load `remotion-best-practices` skill | ❌ `generate_video` |
| "Animate this image" | `generate_video_from_image` | — |
| "Restyle this video as anime" | `generate_video_from_video` | — |
| "Modify THIS one image" — change bg, remove object, recolor | `generate_image_edit` | ❌ Not for multi-output |
| "4 angles / poses / views of this character" / "variations of this character" | `generate_creative_director` with `visual_dna_ids` | ❌ Don't loop `generate_image_edit` |
| "4 variations of THIS exact image" (same prompt, different seeds) | `generate_image` with `num_images=4` (Midjourney: one call already returns 4 — omit `num_images`) | ❌ Not `generate_image_edit` |
| "No background" / transparent PNG / cutout, **בלי רקע** / **רקע שקוף** — new image or existing one | `generate_image` / `generate_image_edit` with `background: "transparent"` on the latest GPT Image model, `gpt-image-2.6-flare` / `-sunburst` (gate on `supports_transparent_background: true`) | ❌ Prompt wording alone — it returns an opaque image. ❌ `image_tools` `removebg` unless they want a purely mechanical cutout of an existing photo |

## Core Workflow
**Preset contract** (full doctrine — catalogs, intent→search map, cinematic dimensions: `references/presets.md`):
- Custom instructions live on the **preset**, and it is almost always better than the paragraph you would improvise. Prefer `generate_image` + `preset_id` (not `generate_character_sheet`) for Character Sheet / Headless / Bible / location / product sheets.
- **Presets are not image-only.** `type: "video"` holds 200+ Seedance 2 shot recipes (chase, orbital, drift, showcase, VFX, storyboard) and feeds `generate_video` + `generate_elements`; `image_edit` and `music` have their own catalogs. `image` and `image_edit` ids are NOT interchangeable.
- **Search on the user's own noun when their request matches a catalog** — they rarely say "preset". `list_presets({ type, search: "<their word>" })` matches name + description + category together.
- Always pass `search`. That is a silent id lookup. Do **not** omit it (that dumps a 632k-char catalog). Reuse the id after the first hit.
- Browse (no search) only when the user asked to see presets.
- Pass the exact returned `id` as `preset_id`. Never invent an id. Never claim a preset was used without passing it.
- Cinematic presets are a DIFFERENT tool (`list_cinematic_presets` → the `cinematic` arg, one id per dimension, omit for Auto) — never `preset_id`.

1. **Check credits** ONCE per conversation (Step 0). Skip if already checked.
2. **Load the matching skill** (HARD RULE above) before the first paid call in the turn.
3. **Discover models** with `list_models` using a `type` filter — but **skip when the user names a specific model** (this turn **or** earlier in the conversation / compaction `## Locked choices`).
4. **Pick the model**:
   - User named one → that name is a **family lock**, not a single catalog row. Use it. Identifiers resolve leniently — `"z-image"` / `"nano banana 2"` / `"grok imagine"` auto-resolve, including to the sibling for the tool you are calling (`grok-imagine-text-to-video` on `generate_video_from_image` becomes `grok-imagine-image-to-video`). `list_models` is still authoritative for constraints, caps, and pricing — not for swapping brands.
   - **Never cheapest-swap a named family.** After compaction, "animate those images" is still Grok if the user said Grok. Seedance / Kling / Veo are not a "best balance" substitute. If the named family has no variant for this modality, ASK — do not silently switch.
   - Auto-select → **only when no model was named on this task**. Then pick from "Auto-selectable" (models with a `summary`). Follow Media selection preferences below: ordinary production uses the eligible general workhorse; select specialists for matching tasks and budget models for explicit cheap tests/drafts. Cost breaks ties between suitable choices.
   - Never auto-select from "Named-only" section.
5. **Validate inputs** against model caps — see `references/cost-and-validation.md`.
6. **Fire the call(s)** — then follow "⚠️ Generation lifecycle" below for waiting, status, and failure handling.
7. **Share the result** after success — per "⚠️ Generated URLs in Chat" and the no-fabricated-URLs rule in Limitations & Safety.

Model types for `list_models`: `text_to_img`, `image_editing`, `text_to_video`, `img_to_video`, `draw_to_video`, `video_to_video`, `elements`, `firstlastgenerations`, `lipsync-image`, `lipsync-video`, `music_gen`, `text_to_speech`, `text_to_sound`, `stt`, `text`, `3d_text_to_model`, `3d_image_to_model`, `3d_multi_image_to_model`, `3d_world`.

### Practical iteration and prompt diagnosis

- Start from the final deliverable. For a video, intermediate stills need only serve their intended role. Elements references can establish identity, wardrobe, props, environment or style without fixing every camera angle. Frames are literal compositions to animate. Do not make the user perfect every intermediate still when the final video is what matters.
- Keep the original prompt, original references, model and settings when available. Repeatedly editing an imperfect derivative can compound drift. When a major viewpoint or composition edit keeps failing, compare a different edit wording with a fresh generation from the original reference. Preserve an explicit request to edit rather than silently switching routes.
- An image prompt describes one still moment. Remove video timelines from an image request and write the desired still. A video prompt describes visible motion, camera trajectory, timing and sound. For an unbroken take, write timed actions within one shot; do not turn intermediate poses into cuts or dissolves.
- Use economical trials only within the authorized scope and budget. A couple of samples can distinguish random variation from a repeated failure; a few genuinely different prompt approaches can test different mechanisms. These are options, not required extra spending. When comparing models, keep the prompt, references/order, duration and ratio comparable. Ratio affects composition and behavior; preserve the intended output format.
- Judge the actual result, not whether an LLM praised the prompt. Separate reference binding/delivery failures from a poor source, an unsuitable method, model behavior and mixed conversation context. When an unchanged method fails repeatedly, change the tested hypothesis rather than keep spending on it. Do not promise that a prompt rewrite guarantees success.
- Use exact numbered upload tokens in attachment order. A title, filename or invented subject name never becomes a registered DNA. Retain a supplied/selected DNA name verbatim, including Hebrew; never invent a DNA to fill a template's CAST block.
- Keep unrelated goals in separate sessions. When context becomes mixed, preserve a compact checkpoint with the accepted brief, source references, working prompts/settings and observed failures. Offer a supported fork/new session; do not claim to have moved or forked a session without a successful tool result.

## Rate Limiting & Batch Generation
- `generate_image`: 30/min. All other generation tools: 10/min per type. 300/min global. `upload_media`: 300/min, no credit cost.
- **Independent outputs:** emit ready generation calls together. This applies to videos as well as images. Eight requested videos must not become eight sequential waits when parallel submission is supported.
- **Every batch size:** respect current tool/provider concurrency limits and rate-limit responses. If no more specific limit is available, use the existing conservative batch guidance: images 8, image edits 5, videos 3, video-to-video 3, music/speech/sound 5. Submit each batch concurrently, wait for capacity with a batched status call, then submit the remaining items. Keep pending IDs in the current run; persist only user-approved winners in `.kolbo/production.md`. Never restart submitted jobs to fill a batch.

## ⚠️ Editing an Existing Video → ONE Call, Not Frames-First (CRITICAL)
Existing video → modify → **single `generate_video_from_video` call** with source video URL + edit prompt.

For MiniMax H3 Max Recast, use its exact live catalog identifier: one 5–30 second source, each continuous shot at most 15 seconds, and 1–4 ordered character photos. Prompt is optional (maximum 2000 characters); references replace main people left to right unless instructed otherwise. Choose the cheapest supported resolution explicitly, omit duration/aspect ratio, and leave `enhance_realism` false for a cheap test. Optional `seed` is a nonnegative integer. Original audio is retained; this is not native audio generation. Shared prompt enhancement is disabled for this model. Read current pricing from the catalog; USD-wallet execution and Unlimited are unsupported. Recast also supports character `visual_dna_ids` with empty instructions. Each accessible DNA supplies one existing canonical reference; manual photos come first, then DNAs in ID order. Total combined references must fit four. Do not attach the DNA thumbnail or its still again as a manual photo. Missing, inaccessible, non-character or overflowing identities fail before charging. Typed names map to numbered references; avoid ambiguous same-name mentions.

**Use a TRUE video-to-video model.** Image-to-video models reject with `WRONG_MODEL_TYPE`. Valid: `wan/2-7-videoedit`, `happyhorse/video-edit`, `kling-video/o3-video-to-video`, or any model whose DB `type` includes `video_to_video` (use `list_models({ type: "video_to_video" })`).

**Use a TRUE video-to-video model.** Image-to-video models reject with `WRONG_MODEL_TYPE`. Valid: `wan/2-7-videoedit`, `happyhorse/video-edit`, `kling-video/o3-video-to-video`, or any model whose DB `type` includes `video_to_video` (use `list_models({ type: "video_to_video" })`).

**Motion-control / animate-move models invert the inputs**: `reference_images[0]` = the CHARACTER IMAGE to animate, `source_video` = the driving/reference video whose motion is transferred. Omitting the character image returns a `MOTION_CONTROL_INPUTS` error. **Do NOT** decompose into frames. **Do NOT** re-fire if the first call returned URLs.

## ⚠️ Character-Driven Video — DNAs + Prompts on Elements (CRITICAL)
For any ad / story / scene-based video **created from scratch** featuring a Visual DNA character, location or product (NOT v2v edits):

1. Attach the cast, location and product DNAs to `generate_elements` (Happy Wan, Seedance 2.5, Kling).
2. Write one prompt per scene: action, camera, dialogue. Fire independent scenes in parallel.

Never generate shot frames or keyframes first and animate them (founder rule, 2026-11-08). Frames come into it only when the user supplies them or asks for images.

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
- [audio-stems](references/audio-stems.md)
- [cost-and-validation](references/cost-and-validation.md)
- [dtc-ads](references/dtc-ads.md)
- [edit-quality](references/edit-quality.md)
- [filmmaking](references/filmmaking.md)
- [flow](references/flow.md)
- [marketing-studio](references/marketing-studio.md)
- [marketplace-cards](references/marketplace-cards.md)
- [media-library](references/media-library.md)
- [personal-fonts](references/personal-fonts.md)
- [presets](references/presets.md)
- [product-photoshoot](references/product-photoshoot.md)
- [production-log](references/production-log.md)
- [production-planning](references/production-planning.md)
- [prompt-structure](references/prompt-structure.md)
- [talking-avatar-wan3](references/talking-avatar-wan3.md)
- [thumbnails](references/thumbnails.md)
- [tool-operations](references/tool-operations.md)
- [transcription](references/transcription.md)
- [troubleshooting](references/troubleshooting.md)
- [ugc-smartphone](references/ugc-smartphone.md)
- [video-editor](references/video-editor.md)
- [visual-dna](references/visual-dna.md)
- [voice-acting](references/voice-acting.md)
