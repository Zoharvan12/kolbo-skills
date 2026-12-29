---
version: 0.9.60
name: kolbo-visual-dna
description: |
  Train a Visual DNA — a personalized model that captures the visual identity
  of a character, style, product, or scene from reference media. Kolbo uses
  the trained DNA for identity-faithful image and video generation across
  every DNA-aware tool.

  Use when: "create a Visual DNA", "train my face", "make my digital twin",
  "build me an avatar", "learn my appearance", "create a character of me",
  "set up identity for video", "I want my face in generated images",
  "consistent character across X", "keep the same look/face/product".

  Chain: train Visual DNA (one-time, returns vdna_id) → use in
  kolbo-generate / kolbo-creative-director / kolbo-marketing-studio /
  kolbo-product-photoshoot / kolbo-marketplace-cards via `visual_dna_ids: ["..."]`
  with the `@NAME` tag in the prompt.

  NOT for: one-shot face swaps (use kolbo-generate with `source_images`),
  named real public figures (refuses on policy), one-time edits without
  reusing the identity.
argument-hint: "[name] [photo paths...] [--type character|style|product|scene]"
allowed-tools: Bash, Read, Write, Edit
---

<!-- AUTO-GENERATED from kolbo-code packages/opencode/skills/kolbo — DO NOT EDIT.
     Edit the canonical skill and let .github/workflows/sync-skill-to-plugin.yml regenerate this. -->

# Kolbo Visual DNA — Character / Style Consistency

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

## Visual DNA — Character / Style Consistency

Load this file when the user wants character or style consistency across multiple images/videos, OR when any generation call passes `visual_dna_ids`, OR when the user references a stored DNA by name.

### What Visual DNA Is

Visual DNA profiles capture the visual "identity" of a character, style, product, or scene from reference media. Pass `visual_dna_ids` to any compatible generation tool — the server expands the DNA's reference images and auto-routes to the model's edit variant when appropriate.

### Workflow

#### Creation failure recovery

Create DNA through the available tool when the user requested it; do not default to asking for manual wizard work. A reference-preparation error **before submission** means this attempt did not create a profile. For an uncertain submission, reconcile with a personal/project-scoped list and inspect the matching profile before retrying. Existence alone does not establish that an errored call created it. Stop repeating an identical runtime error; report the exact failure and the verified scope, without inventing an auth outage or claiming reconnect will fix it. After success, check the returned ID, exact stored name, type and references; correct confirmed metadata errors in place rather than recreating. A headless wardrobe sheet for a recurring person remains character DNA.

1. **Sheet first, then DNA.** For any production asset (character / location / prop), resolve the sheet **preset** (`list_presets` with `search`) and `generate_image` with that `preset_id` — custom instructions live on the preset. Then `create_visual_dna` with the sheet as `character_sheet_url`, plus extra stills only if they help (10 images at most, all **the same identity and vibe**; fewer clean ones are better, so from a big pile pick the most representative). Optionally up to 3 videos (3-10 s each) and 3 voice clips (5-30 s each). See **Purity** below before you generate those stills.
2. **A character that will speak gets its own voice in the same plan** (founder, 2026-12-10). When the character talks in this production (dialogue, narration in its voice, a talking avatar) or the user asks for its voice, put `set_visual_dna_voice` right after `create_visual_dna`: `voice_source: "design"`, engine `kolbo` (default), `language` = the language it speaks, and the user's own words about the voice as `direction`. Or do both in one call: `create_visual_dna` with `voice_source: "design"`. 30 credits (part of the cost you confirm), about a minute. It casts the voice from the character's own picture and description (adults, children, babies, creatures, robots), records about 30 s in that language and saves it on the DNA: every line is then `generate_speech` with voice `dna_<id>`, and lipsync and video references hear the same voice (pass the returned `reference_audio_url` as `@AudioN` on a model with audio slots). Play `preview_audio_url` to the user before any paid video that uses the voice. `engine: "elevenlabs"` (V4 voice design) is the second choice; it counts toward the plan's ElevenLabs voices. A character that does not speak: one line offering a voice, never an extra step. Skip it when the DNA already has a speaking voice (`get_visual_dna`). Audio passed only as a reference clip: `voice_source: "none"`.
3. **Types**: `character` (default), `style`, `product`, `scene`, `environment`.
4. **Use** the profile by passing its `id` in `visual_dna_ids` in: `generate_image`, `generate_creative_director`, `generate_elements`, `generate_video_from_image`, `generate_video_from_video`, `generate_first_last_frame`.
5. **List/inspect** profiles with `list_visual_dnas` / `get_visual_dna`.
6. **Edit in place** with `update_visual_dna` (name, `prompt_helper`, stills, `character_sheet_url`, type, attributes). NEVER `delete_visual_dna` + `create_visual_dna` to rename, restyle, swap stills, or change a description — the old id is what generations and `@Name` already bind to. Providing `images` replaces the whole still set and re-analyzes; omit images to keep them.
7. **Tag it onto the project cast.** After `create_visual_dna` for named-project work, call `link_project_asset` (`asset_type: "visual_dna"`) with a `note`: what this asset is for in THIS project. `update_project_asset` changes the note later. **Never send a `description` because you linked a DNA:** it replaces the DNA's identity text in every project that uses it, so send it only when the user asks to change the character itself. List first with `list_project_assets`. Same for moodboards (`asset_type: "moodboard"`, note only — style edits stay on `update_moodboard`). Never unlink+relink to change a note.

**Server-side auto-routing:** passing `visual_dna_ids` is enough — the server expands the DNA's reference images and auto-routes the selected text-to-image model to its image-editing variant (e.g. `nano-banana-3` → `nano-banana-3/edit`, `gpt-image-2.6-sunburst` → `gpt-image-2.6-sunburst/edit`). You do NOT need to also pass `reference_images` when using DNA. If the chosen model has no edit variant at all, the server falls back to using the DNA's images as style references on the t2i model. DNA payloads are never silently dropped.

### How those images actually reach the model (packing)

Kolbo no longer sends only the first still or the character sheet. For every attached DNA:

1. **User-uploaded refs take image slots first.**
2. **Remaining slots:** one main still per DNA, then leftover stills from each DNA **round-robin** until the model's image-slot cap (`elements_max_images` / equivalent) is full.
3. **If every still fits the cap, every still is sent** as its own reference. A 4-image character DNA on a 9-slot model is four slots, not one.
4. **If a DNA only gets one leftover slot**, has **no distinct character sheet**, and still has unused stills, those leftovers are composited into a **white grid / collage** (up to 9 cells) so the model still sees them. A real character sheet is never overwritten by a collage.
5. **Native Kling Elements** stays one element per DNA (sheet / frontal). Other providers use the slot pack above.

So every image you store on a DNA can appear in the generation — as its own slot or as a cell in that grid. Unused stills are no longer ignored.

### Purity — what may live on a DNA (HARD)

Because leftover stills now travel with the DNA, a junk-drawer profile poisons every generation that uses it.

- **One DNA = one identity + one vibe.** All stills must feel like the same person / place / product / look. Do not mix two lighting moods, two eras, or two art directions on one profile.
- **Character DNA:** only that character. No second hero, no "also include the friend." Extra people only as **anonymous crowd / background extras** — never a named, readable, or story-important second face.
- **Environment / scene / location DNA:** architecture, light, materials, geography. Empty, or with anonymous crowd / atmosphere extras, is OK. **Do not put a main character, hero, or recognizable face that is not supposed to live in that place** — they will bleed into every shot that uses the location.
- **Product DNA:** only that product (angles, materials, label). No hand-model hero unless the product is worn-on-body and the body is generic / faceless.
- **Style DNA:** one art direction. A style board applied to varied subjects is OK. Two conflicting looks in one style DNA is not.
- **Separate states = separate DNAs** (clean vs bloodied, day vs night, intact vs broken). Do not dump both into one profile.
- When **generating** stills for a DNA, lock subject + wardrobe/era/palette in the prompt and explicitly forbid extra heroes / wrong-location characters.
- If the user hands you mixed refs, pick the stills that share vibe + identity (or generate clean ones). Do not register a junk drawer. `create_visual_dna` takes 10 images at most and **all of them can reach the model**, so three clean ones beat ten mixed ones.

### ⚠️ Pre-flight: Verify the Visual DNA Exists Before Using It (MANDATORY)

NEVER reference a Visual DNA by name, role, or assumed identity without first confirming it exists in the user's library. This is a frequent failure mode: the user mentions a character ("אסתר", "Maya", "the model from before"), the agent assumes a matching Visual DNA exists, calls `generate_image` / `generate_elements` with a guessed or fabricated `visual_dna_ids` value, and the generation fails or produces the wrong identity.

**Before** any generation call that uses `visual_dna_ids`:

1. Call `list_visual_dnas` to get the actual available DNAs (id + name).
2. Match the user's reference (by name, type, or your `.kolbo/production.md` log) to a real DNA in that list.
3. If there is **no match**, STOP and ask the user one of:
   - "I don't see a Visual DNA named <X> in your library. Do you want me to create one now (I'll need reference image(s)), use an existing DNA (<list>), or proceed without DNA using direct reference images?"
4. Only proceed once you have a real `vdna_*` id confirmed by either the list or a fresh `create_visual_dna` call you just made.

Do NOT:
- Invent a Visual DNA id or assume one exists from context.
- Use the same DNA id for a different character because "it sounded close."
- Carry a DNA id from `.kolbo/production.md` into a new generation without re-confirming it still exists (`list_visual_dnas` is cheap — call it).

When the user says "use the model אסתר" but you've only created a DNA for "זוהר", you MUST ask before generating — never silently substitute or guess.

### ⚠️ Don't re-fetch / re-list your own outputs (CRITICAL)

After a generation tool returns its URLs, those URLs are already in **Library** (right panel — This session). They enter `.kolbo/production.md` only after the user approves the actual result. Do **NOT** call `list_media`, `get_media`, `get_media_stats`, `list_visual_dnas`, or `chat_send_message` with `media_urls` just to "verify" or "fetch thumbnails":

- It burns credits and time for zero new information.
- Every such tool call streams partial output into the session, which forces Library to re-evaluate (visible flicker on the gallery tiles).
- The thumbnails returned by `list_media` / `get_media` are the SAME asset you just generated.
- A black chat generation card while `Generating` is normal — do not treat it as missing output.

**Only call list/get media tools when:**
- The user explicitly asks ("what do I have in my library?", "show me my old DNAs").
- You need details about something generated in an **earlier session** that you don't have a record of.
- You're chasing a specific user reference like "the rainy clip from yesterday" that isn't in the current chat's `.kolbo/production.md`.

For media generated this session, use the current tool result while approval is pending. After explicit output approval, write the winner's prompt, model, and URL into `.kolbo/production.md`.

### ⚠️ Presenting list results — show thumbnails (MANDATORY)

When you display the result of `list_visual_dnas`, `list_media`, `list_moodboards`, or any other tool that returns items with image/thumbnail URLs, render each item's thumbnail as a markdown image so the user can actually see what they have. The chat view auto-renders both `![](url)` markdown and bare image URLs, plus auto-injects a player below links to videos/audio.

Do NOT dump a text-only bullet list of ids + names when a thumbnail field is available in the response.

**Visual DNA listing format:**
```
Visual DNAs (6):
1. **Maya** — `vdna_abc` (character)
   ![Maya](https://cdn.kolbo.ai/.../maya-thumb.jpg)
2. **Tokyo Neon** — `vdna_xyz` (style)
   ![Tokyo Neon](https://cdn.kolbo.ai/.../tokyo-thumb.jpg)
```

**Media listing format:**
```
1. **rain-loop.mp4** — `med_abc` (video, 5s, 1080p)
   https://cdn.kolbo.ai/.../rain-loop.mp4
2. **coffee-01.png** — `med_def` (image, 1024x1024)
   ![](https://cdn.kolbo.ai/.../coffee-01.png)
```

Fields to read for the image source (use the first one present on the item): `thumbnail`, `thumbnail_url`, `preview_url`, `url`, `image`. For videos and audio, use the file `url` directly.

### ⚠️ @name Syntax — ALWAYS use it when passing visual_dna_ids (MANDATORY)

SKILL.md's `@Name` hard rule applies; here is why it binds that way:

**Wrong** (DNA `name` is `esther_model`, user wrote prompt in Hebrew):
```
prompt: "אסתר לובשת שרשרת זהב, פורטרט חצי גוף"
visual_dna_ids: ["vdna_abc"]
```
The engine sees plain text "אסתר" and has no idea it should bind to the DNA.

**Right:**
```
prompt: "@esther_model לובשת שרשרת זהב, פורטרט חצי גוף"
visual_dna_ids: ["vdna_abc"]   // esther_model
```

**Multi-DNA example:**
```
prompt: "@dana standing in @shop, picking up a product"
visual_dna_ids: ["vdna_abc",  // dana
                 "vdna_xyz"]  // shop
```

**How `@name` actually binds:** kolbo-api parses the prompt for `@<name>` mentions, queries the DB for a Visual DNA whose `name` matches (case-insensitive), and **replaces the `@name` token with that DNA's stored `systemPrompt`**. If no `@name` is in the prompt, the systemPrompt never gets injected — the `visual_dna_ids` slot is effectively wasted.

The match is **literal and case-insensitive**, so:
- The `@name` must equal the stored `name` field (e.g. if `name: "esther_model"` → write `@esther_model`, not `@Esther`, not `@אסתר`, not `@the model`).
- Any-language characters are supported — if the DNA was created with `name: "אסתר"` you write `@אסתר`. Use the EXACT stored string. Asset tags are identifiers and are exempt from English-only prompt/dialogue rules: never translate, transliterate, lowercase, strip diacritics, replace spaces, or slugify an existing name. Resolve the selected id with `get_visual_dna` if the current name is unknown; never guess from the user's language or a production-log alias.
- Mentions terminate at punctuation (`.,!?`), double-spaces, another `@`, or end of string. So `@maya, wearing...` matches `maya`.

This composes with `@image1` / `@image2` positional tags for plain reference/source images — see "Reference Tagging" below.

#### ⚠️ Naming rule for `create_visual_dna` — NO SPACES (MANDATORY)

For a NEW DNA, prefer a short single token in the user's chosen language, such as `אסתר`, `ليلى`, `小雨`, or `esther_model`. ASCII and lowercase are not required. This naming recommendation never permits rewriting an EXISTING stored name or its prompt tag.

Reason: the prompt parser stops the `@<token>` match at the first space (and at `.,!?` punctuation). So `@Sarah Johnson` matches *only* `Sarah` — if no DNA named `Sarah` exists, the mention is silently dropped and the DNA never binds. A single-token name is the only way to guarantee inline `@name` works in any sentence, in any language, without forcing the user to write awkward punctuation around it.

For new multi-word names, suggest underscores in the same language. Do not silently translate or rename a user-specified name. For existing names, preserve the full stored string and selected id, including spaces; if binding fails, report the limitation instead of inventing an alias or renaming the user's DNA.

### Reference Tagging — `@image1` / `@video1` / `@Audio1`

When a generation call passes ANY references (`reference_images`, `source_images`, `reference_videos`, `source_videos`, `reference_audio`, `elements`, OR `visual_dna_ids`), name them inside the prompt so the model knows **which asset plays which role**. Without tags, the engine guesses and the wrong reference bleeds into the wrong slot.

**Tag namespaces, used together:**

| Tag | Refers to | Order rule |
|---|---|---|
| `@image1`, `@image2`, … | Plain images in `reference_images` / `source_images` | Position in the array — `@image1` = `images[0]` |
| `@video1`, `@video2`, … | Videos in `reference_videos` / `source_videos` / video `elements` slots | Position in the array |
| `@Audio1`, `@Audio2`, … | Audio in `reference_audio` / `audio` slots (lipsync source, music style ref, voice clone, etc.) | Position in the array |
| `@<dna-name>` | A Visual DNA — use the literal `name` field | Name-based, never positional |

**Reserved**: `@Image\d+`, `@Video\d+`, `@Audio\d+` are reserved by the Kinovi Omni Reference parser — they are NOT looked up as Visual DNAs. Never name a Visual DNA `Image1` / `Video2` / etc. (kolbo-api rejects this on creation).

**How to write a tagged prompt:**

```
Place @maya at the coffee-shop counter from @image1, wearing the leather jacket from @image2.
Keep the warm window light from @image1; ignore the people in the background of @image2.
```

```
Animate @maya walking through @video1's snowy street, matching the camera move of @video1; ignore the people in @video1.
```

```
Lipsync @video1's speaker to the dialogue track @Audio1, keeping the original ambient room tone of @video1.
```

**Rules:**

1. **Order is contract.** `@imageN` / `@videoN` / `@AudioN` are bound to position N in the array you pass. Reordering silently changes what each tag points to — don't reorder mid-conversation; if you need to add a new ref, append it rather than inserting.
2. **For edits, the source is `@image1` (or `@video1`).** In `generate_image_edit`, the first entry of `source_images` is the canonical base.
3. **Visual DNA tags are name-based, not positional.** `@maya` always means the DNA you registered as `name: "maya"`, regardless of where its id sits in `visual_dna_ids`.
4. **Tag every reference you actually pass.** If you pass a reference but never mention it in the prompt, the engine often treats it as decorative — either drop it or name it explicitly.
5. **Tags carry across the production log.** When the user approves a generation and you log it, preserve the prompt tags and record the `@name → URL` / `@name → vdna_id` binding alongside.
6. **Tag even single-reference calls when a DNA, video, or audio is involved.** Single plain image with no DNA can use prose ("this image"), but as soon as the call also carries a DNA, a video ref, or an audio ref, tag every asset so the engine knows the subject vs. the modifier role.

**Failure modes the tags fix:**

| Without tags | With tags |
|---|---|
| "Combine these two images" → engine averages them | "Put the subject from @image1 into the scene of @image2" |
| "Same character, new outfit" with 2 refs → wrong face | "Keep @maya's face from the Visual DNA; apply the outfit from @image1" |
| "Edit this" with 3 source images → engine edits whichever is first | "In @image1, replace the sky with the sky from @image2" |
| "Lipsync this video to this audio" with 2 audio tracks → wrong track picked | "Lipsync @video1 to @Audio1; ignore @Audio2 (that's the music bed)" |
| "Match this video's style" with 2 video refs → blended motion | "Use @video1's camera move; use @video2's color grade" |
| "Music like this" with a reference track → engine ignores it | "Compose in the style of @Audio1, but slower and without vocals" |

### Mixing References, Visual DNAs, and Moodboards

You can combine all three reference types in a single call — they're additive, not exclusive. The system blends them; the model uses whichever it can interpret best for the prompt.

| Tool | `source_images` | `reference_images` | `visual_dna_ids` | `moodboard_id` |
|---|:-:|:-:|:-:|:-:|
| `generate_image` | — | ✅ | ✅ | ✅ |
| `generate_image_edit` | ✅ required | — (source_images plays this role) | ✅ | ✅ |
| `generate_creative_director` | — | ✅ (applied to every scene) | ✅ (locks character across scenes) | ✅ / `moodboard_ids` |
| `generate_elements` (video) | — | ✅ (also `reference_videos`, `audio_url`) | ✅ | — |

**Practical combinations:**
- *"Make her in a Tokyo street, matching this mood board, with the same face as Visual DNA Maya"* → `generate_image` with `visual_dna_ids=[maya], moodboard_id=tokyo_neon`. No `reference_images` needed.
- *"Same character, but place her like in this composition"* → `generate_image` with `visual_dna_ids=[maya], reference_images=[layout.png]`. The DNA owns the *face*; the reference owns the *pose/composition*.
- *"Edit this photo to give her the leather-jacket look from Visual DNA Maya"* → `generate_image_edit` with `source_images=[photo.png], visual_dna_ids=[maya]`. Source is what's edited; the DNA injects the wardrobe identity.
- *"4 angles of this character, brand-styled"* → `generate_creative_director` with `scene_count=4, visual_dna_ids=[maya], moodboard_id=brand_x`. DNA keeps the face; moodboard sets the look.
- *"Generate 6 product hero shots; here are 3 reference comp images and our brand moodboard"* → `generate_creative_director` with `scene_count=6, reference_images=[comp1, comp2, comp3], moodboard_id=brand_x`. No DNA needed if it's a product not a face.

**Rule of thumb:**
- Need an **identity** (face, character, specific product) to stay constant → `visual_dna_ids`.
- Need a **composition / pose / mood reference** → `reference_images`.
- Need an **overall style / palette / brand look** → `moodboard_id`.
- Need all three at once → pass all three. They compose.

### Visual DNA Limits

Read `max_visual_dna` (and `elements_max_images` for image-slot packing) from `list_models` for the chosen model, AND `supports_visual_dna` for the on/off boolean. A model can support DNA without an explicit cap, or have a non-null cap but silently ignore DNA on certain paths (e.g. `generate_video`). Typical ranges: image models (non-Kling) up to **8**, Kling image models **3**, Elements video models **3–5**, everything else up to **3**.

### ⚠️ Visual DNA Creation — Always Generate Reference Images First (MANDATORY)

**Before calling `create_visual_dna` for a character**, generate the reference stills first — a multi-angle sheet plus a close-up gives the engine far better coverage than a single photo. Route the stills through the **preset contract** (`list_presets` search → `preset_id` on `generate_image`), never a raw hand-written sheet prompt — see "Character sheet — default for production assets" below for the full flow, preset search terms, and aspect-ratio rules. Include the user's reference photo(s) alongside only if they provided one. **Skip this only if** the user explicitly says "just use my image as-is" or provides 3+ reference images already covering multiple angles.

### When to Use

- User wants the same character across multiple **images** or a campaign → `generate_image` / `generate_creative_director` with `visual_dna_ids`
- User wants to animate a character in video using **elements models** (Seedance 2, Kling O3 Reference, Grok Imagine, Veo 3.1, etc.) → `generate_elements` with `visual_dna_ids`
- User wants a consistent brand style across a campaign → `generate_creative_director` with `visual_dna_ids`
- User references "keep the same look", "same character", or "use that character"
- User provides reference photos of a person/product to maintain consistency
- User asks to put a character in a specific environment or scene → create both a character Visual DNA and an environment Visual DNA, use `@name` syntax to place them

### ⚠️ When NOT to Use Visual DNA

- **Animating an image** → `generate_video_from_image`; the source image IS the reference, don't add `visual_dna_ids`.
- **Video DNA support is limited to `generate_elements`** (Seedance 2, Kling O3 Reference, Grok Imagine). `generate_video`, `generate_video_from_image`, and `generate_first_last_frame` all ignore `visual_dna_ids` — for character-consistent video, route through `generate_elements`.

### Folders — organizing a large cast

Tools: `list_visual_dna_folders`, `create_visual_dna_folder` (`name`, optional hex `color`), `update_visual_dna_folder`, `delete_visual_dna_folder`, `move_visual_dna_to_folder`.

- Folders are user-scoped and flat; names are unique per user (409 on duplicate).
- **Personal DNAs only** — global presets must be imported first; organization DNAs cannot go in personal folders (server rejects with a clear message).
- **Deleting a folder never deletes DNAs** — contents move back to root (`items_moved_to_root` in the response). Mention this instead of asking for confirmation on non-empty folders.
- **Creating many characters for one production?** Create the folder FIRST, then `move_visual_dna_to_folder` each DNA right after `create_visual_dna` — don't leave a big cast unsorted at root.
- To list a folder's contents: `list_visual_dnas` and filter by each profile's `folder_id` (there is no server-side folder filter).

### Transfer — send DNAs to another account

When exposed by the connected MCP, use `transfer_visual_dna` for 1 to 50 owned ready DNAs, `list_visual_dna_transfers` to inspect incoming/outgoing requests, and `respond_visual_dna_transfer` to accept/decline incoming requests or cancel outgoing ones. If absent from the connected tool surface, use the authenticated Kolbo UI instead.

- Recipient must already have a Kolbo account; nothing changes until they accept (7-day expiry).
- On accept the recipient gets their OWN copy — **new ids**, returned in `copies`. Use those ids and names for the recipient's generations, never the sender's ids. A name clash becomes "Name (1)".
- `keep_sender_copy: false` is a move: the sender's originals go to trash on accept. Default keeps them.
- Only the sender's personal, ready DNAs — not global, organization, or still-generating ones. Custom cloned/designed voices stay owned by the sender.
- GATE: confirm recipient email, the DNA list and keep/move with the user before sending; confirm before accepting.
- Whole project instead (cast comes along as copies)? Use `transfer_project`.

### Character sheet — default for production assets (not a catalog preset)

Custom instructions live on the **image preset**. Resolve it silently, then generate:

1. `list_presets({ type: "image", search: "headless" | "bible" | "character sheet" | "location" | "product" })`
2. Pass the exact `id` as `preset_id` on `generate_image` (2K, never 1K; 4K only when the user asks)
3. Show the sheet → GATE → `create_visual_dna { name, images, character_sheet_url }` (or `update_visual_dna` with `character_sheet_url` when the DNA already exists)

| Search | When |
|---|---|
| `bible` | Lead or anyone with a lot of detail (wardrobe, hair, accessories, instrument) |
| `headless` | Face already locked, or clothing / instrument / body must stay independent of the face |
| `character sheet` | Simple supporting person |
| `location` / `product` | Matching DNA type |

Do **not** omit `search` (that dumps the catalog). Do not show the preset picker. `generate_character_sheet` is fallback only if no preset matches.

#### ⚠️ Aspect ratio — character sheets and bibles are LANDSCAPE

Default every character sheet, turnaround, and character/production **bible** sheet to **`3:2` or `16:9`** unless the user asks for something else. A 9:16 film does not change this: the ratio belongs to the finished video, and the sheet must pass `aspect_ratio` itself, because writing "16:9" in the prompt does not change the canvas.

These are multi-panel grids laid out side by side — front, back, left, right, plus detail callouts. A square or portrait frame forces the panels to stack, which shrinks each one and costs the engine the very facial and body detail the sheet exists to capture. Landscape gives each panel usable width.

- Character sheet / turnaround / bible sheet → `3:2` or `16:9`
- Close-up portrait reference → `1:1` (a single panel, so the grid logic doesn't apply)
- Only deviate when the user explicitly names a different ratio.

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
