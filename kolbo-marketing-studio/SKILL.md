---
version: 0.9.60
name: kolbo-marketing-studio
description: |
  Generate branded ad VIDEO — UGC, unboxing, tutorial, product review, TV spot,
  product showcase, virtual try-on, wild card. 9 modes, each with the right
  Kolbo MCP routing and defaults (UGC defaults to 9:16, sound off, no captions,
  no watermarks).

  Use when: "UGC ad", "make me a TikTok / Reels / Shorts", "creator video",
  "unboxing video", "product review", "TV ad", "commercial", "branded video",
  "ad spot", "talking head", "selfie video", "virtual try on", "fashion shoot",
  "vlogger", "for social", "Instagram video", "YouTube short".

  Chain: pair with kolbo-visual-dna (presenter face), kolbo-product-photoshoot
  (product photos to upload as references), or kolbo-music (separate music gen
  to layer in post). Brand-kit lookup auto-reads .kolbo/brand-kits/SLUG.md
  if a previous brand-research turn persisted one.

  NOT for: brand product IMAGES (use kolbo-product-photoshoot), marketplace
  cards (use kolbo-marketplace-cards), composed ad images (use kolbo-dtc-ads),
  generic single image / video (use kolbo-generate).
argument-hint: "[mode] [brief] [--visual-dna-id <id>] [--product-image <path>]"
allowed-tools: Bash, Read, Write, Edit
---

<!-- AUTO-GENERATED from kolbo-code packages/opencode/skills/kolbo — DO NOT EDIT.
     Edit the canonical skill and let .github/workflows/sync-skill-to-plugin.yml regenerate this. -->

# Kolbo Marketing Studio — UGC & Campaign Assets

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

## Marketing Studio — UGC, Ads & Branded Video

Load this file when the user wants **branded ad video** — UGC, unboxing, product showcase, TV spot, virtual try-on, or any "make me an ad / commercial / creator video" request.

For ad **images** (Pinterest pin, hero banner, ad creative pack) see `workflows/product-photoshoot.md`.
For **marketplace listings** (Amazon main + secondary + A+ content) see `workflows/marketplace-cards.md`.
For the **DTC ads engine flow** (brand kit + ad format + avatar + product) see `workflows/dtc-ads.md`.

### The 9 Marketing Modes

| Mode | What it's for | Hook/Setting allowed? |
|---|---|:-:|
| `ugc` | **Default.** Casual, organic-feel content from a presenter | ✅ |
| `ugc_how_to` | Tutorial / explainer — "here's how to use this" | ✅ |
| `ugc_unboxing` | Unboxing reveal — "just got this in the mail" | ✅ |
| `product_showcase` | Clean product highlight, polished | ❌ |
| `product_review` | Presenter giving an opinion on the product | ✅ |
| `tv_spot` | Broadcast-style commercial, higher production | ❌ |
| `wild_card` | Experimental — model picks the vibe | ❌ |
| `ugc_virtual_try_on` | Person trying on clothing / accessories — UGC vibe | ✅ |
| `virtual_try_on` | Same but polished, model-driven | ❌ |

**"Hook/Setting allowed"** = whether reusable opening hook prompts and scene-setting prompts can be prepended to the user prompt. Polished modes (`product_showcase`, `tv_spot`, `wild_card`, `virtual_try_on`) ignore hooks/settings.

**Default when the user doesn't specify a mode:** `ugc`.

### Picking the Mode

| User phrasing | Mode |
|---|---|
| "UGC", "creator video", "talking head", "phone-shot", "selfie video", "vlogger" | `ugc` |
| "tutorial", "how to use", "demonstrate", "walkthrough", "explainer" | `ugc_how_to` |
| "unboxing", "just got this", "reveal", "first impression" | `ugc_unboxing` |
| "product showcase", "highlight reel", "showroom" | `product_showcase` |
| "review", "my take on", "comparing X to Y", "honest opinion" | `product_review` |
| "TV ad", "commercial", "broadcast", "polished ad spot" | `tv_spot` |
| "surprise me", "something different", "experimental" | `wild_card` |
| "try on" / "wearing the X" + organic vibe | `ugc_virtual_try_on` |
| "fashion shoot", "lookbook", polished try-on | `virtual_try_on` |

If the user mentions a product / brand but no mode word, default to `ugc`. If they say "ad" without "TV ad" / "commercial" / "broadcast", default to `ugc` (most modern ads are UGC-shaped).

### Mode → Kolbo MCP Routing

The mode determines which Kolbo MCP tool to call, what defaults to set, and what's forbidden.

| Mode | Primary tool |
|---|---|
| `ugc`, `ugc_how_to`, `ugc_unboxing`, `ugc_virtual_try_on`, `product_review` | `generate_elements` (presenter + product Visual DNA → video); `generate_video_from_image` only for a still the user supplied |
| `product_showcase` | `generate_creative_director` with `workflow_type: "video"` (for multi-shot) OR `generate_video` (single) |
| `tv_spot` | `generate_creative_director` with `workflow_type: "video"` (3–6 shots for a beat structure) |
| `virtual_try_on` | `generate_elements` with character Visual DNA + product as `reference_images` |
| `wild_card` | User's chosen model with broader prompt latitude (no mode-specific defaults) |

Aspect / duration / sound / captions defaults for the `ugc*` family live in "UGC Family Defaults" below.

**Pick the actual model** with `list_models({ type: "..." })` and validate caps before firing — see `references/cost-and-validation.md`.

### The Look Itself — read `workflows/ugc-smartphone.md`

The modes and defaults below decide WHAT gets made. The physics that make it read as a
real phone capture — deep depth of field, computational HDR, named available light,
imperfect framing — live in `workflows/ugc-smartphone.md`. Read it before writing any
UGC prompt: **"smartphone" on its own does not produce a smartphone look**, and that file
is also where the still-image cases live (a user's product photo re-shot as a customer
snapshot, the to-camera vs observational subject dial).

### UGC Family Defaults (CRITICAL)

When ANY `ugc*` mode is selected, snap to these unless the user explicitly overrides:

| Setting | UGC default | Why |
|---|---|---|
| `aspect_ratio` | `9:16` | TikTok / Reels / Shorts are vertical-first |
| Visual aesthetic | Phone-shot, handheld, natural lighting | UGC works because it doesn't look produced |
| Camera language | Slight handheld sway, selfie-arm framing, key light from window/screen | NOT slow dollies, NOT crane moves, NOT studio key |
| Energy | "Talking to a friend" — casual, direct-to-camera, occasional gestures | Not theatrical, not staged |
| **Captions / subtitles / text overlays** | **NEVER add** unless explicitly requested | Users add captions in CapCut / native editor; baked-in captions limit reuse |
| **Brand watermarks / lower-thirds / banners** | **NEVER add** unless explicitly requested | Same reason |
| Music / SFX | OFF by default unless asked | They'll layer their own audio in post |
| Length | Model's `default_duration` (typically 5–8s) | Shorter = more usable for the algorithm |

**Phrases that activate UGC defaults:** "UGC", "user-generated", "creator video", "TikTok", "Reels", "Shorts", "POV", "selfie video", "phone-shot", "vlogger", "talking head" (when context implies social media), "for social", "Instagram video", "YouTube short".

**Phrases that OVERRIDE UGC defaults** (use them as-given, not as UGC): "commercial", "ad spot" (without UGC), "cinematic", "broadcast", "TV ad", "horizontal", "16:9", "landscape", "billboard". When the user uses one of these, switch to `product_showcase` or `tv_spot` mode.

### Hooks & Settings (concept)

Hooks and settings are **reusable opening angles / scene contexts** that get prepended to the user's prompt. Kolbo does not yet expose these as first-class MCP primitives, but the concept is portable:

- **Hook** = the opening line / angle of the ad (the first 1–2 seconds that earn the scroll). Example hooks: "POV: you just discovered X", "Why I stopped buying Y", "3 reasons this X is worth it", "Watch this before you buy a Y".
- **Setting** = the scene/environment context. Example settings: "in a bright minimalist kitchen", "walking in a busy city street", "on a yoga mat at golden hour".

**When the user asks for an ad and doesn't specify the opening**, offer 2–3 hook options (one-liner each) in a labeled-question style — never freeform "what hook?" Same for setting if the brief is location-agnostic.

**Whitelist rule:** hooks/settings only make sense for `ugc`, `ugc_how_to`, `ugc_unboxing`, `product_review`, `ugc_virtual_try_on`. For `product_showcase`, `tv_spot`, `wild_card`, `virtual_try_on` — skip hooks/settings; those modes are concept-driven not hook-driven.

**Mutually exclusive with ad references** (next section). Pick one path per generation.

### Ad References (modeling new ads after existing ones)

Sometimes the user has a reference ad they want to model the new ad after — their own previous winning ad, a competitor's ad, or a viral video. Kolbo path:

1. **Upload the reference video** via `upload_media` (returns CDN URL).
2. **Pass it as `reference_videos`** to `generate_elements`, OR as `source_video` to `generate_video_from_video` (if you want to actually restyle / re-shoot the reference).
3. **Describe in the prompt** what to preserve from the reference (`@video1`'s pacing / camera move / lighting / cut rhythm) and what to change (subject / product / setting).
4. **Tag with `@video1`** per `workflows/visual-dna.md` reference-tagging rules.

**Mutually exclusive with hooks/settings** — pick one composition path per generation. Either reference-driven (use `@video1`) or composed-from-blocks (hook + setting + product). Mixing produces muddled output.

### Avatars (= Visual DNA characters)

What other platforms call "preset avatars" or "custom avatars" Kolbo calls **Visual DNA characters**. Two ways to get one:

- **Existing character** — use `list_visual_dnas` to find one the user has already created.
- **New character** — create with `create_visual_dna({ type: "character", name, images: [...] })`. See `workflows/visual-dna.md` for the full creation flow (pre-flight, naming rule, generate-reference-images-first).

**For UGC modes:** an avatar is optional if the brief clearly mentions a person (the model can synthesize one). Pass `visual_dna_ids` when the user wants a *specific* presenter — their face, the brand founder, a previously trained character.

**Always use `@<dna-name>` in the prompt** when passing `visual_dna_ids` — see `workflows/visual-dna.md` `@name` rules.

### Products (image upload + reference)

For ads that feature a specific product:

1. **Upload product photo** via `upload_media` → Kolbo CDN URL.
2. **Pass as `reference_images`** to `generate_creative_director` / `generate_elements` / `generate_video_from_image`.
3. **Tag with `@image1`** in the prompt.
4. **After the user approves the product asset, log it in `.kolbo/production.md`** under `### Products` so future ads reuse the same CDN URL. Pending variants stay out.

If the user gives a **product URL** instead of a photo, see `workflows/research-first.md` — scrape, extract images, re-host via `upload_media`, persist as a brand kit at `.kolbo/brand-kits/<slug>.md`.

<!-- SKILL-ONLY: no server parity — UGC output routes through the creative-director / veo / seedance enhancers, so any server-side rule lives in those parity files, not here. -->

### Multi-Slot Board Method (structured shot specs + character consistency)

For any multi-shot UGC / review / how-to where the SAME presenter must stay identical across shots, compose the prompt as explicit **slots** and lock identity with Visual DNA. This is a prompt-only convention — no special MCP mode; every slot is a `generate_elements` call with the same DNAs.

#### 1. Structured input slots

Define each shot as one row. Fill every column before generating — blanks are where identity/quality drift creeps in.

| Slot | Arc role | POV / framing | Presenter action | Product visibility | Aspect | Audio |
|---|---|---|---|:-:|:-:|:-:|
| 1 | hook | selfie arm, chest-up, eye contact | states the problem / grabs attention | held up to camera | 9:16 | monologue seg 1 |
| 2 | demo | slightly wider, hands in frame | uses / demonstrates the product | in active use | 9:16 | monologue seg 2 |
| 3 | payoff | back to selfie framing | reaction + soft CTA | resting in hand / on surface | 9:16 | monologue seg 3 |

Scale to 2–6 slots. Keep `hook → demo → payoff` as the minimum arc; add `tension` / `proof` slots between demo and payoff for longer reviews.

#### 2. Rendering rules (hard invariants — apply to EVERY slot)

- One aspect ratio across all slots (UGC = `9:16`). Never mix.
- **Identity lock**: same presenter, same wardrobe, same lighting environment across all slots — bind identity by tagging `@<dna-name>` in every slot description (identity binds via the DNA; the phrase "same character throughout all shots" is FORBIDDEN — see `models/seedance.md`).
- Hands and product must read cleanly — no deformed hands, no floating / clipping product, product logo legible when held.
- Phone-shot aesthetic (handheld sway, window/screen key) unless the mode is polished (`tv_spot`, `product_showcase`).

#### 3. Identity consistency (Visual DNA on Elements)

Lock the presenter and the product as Visual DNAs, then render every slot with `generate_elements`, passing the same `visual_dna_ids` and one written prompt per slot (hook pose, product demo, reaction). The DNA carries face and wardrobe across clips. Never make a board image or per-slot stills to animate (founder rule, 2026-11-08).

#### 4. Structured parameters (what to carry per generation)

Track these so each slot's call is reproducible and the arc stays coherent:

| Param | Meaning | Maps to |
|---|---|---|
| `arc_role` | hook / tension / demo / proof / payoff | prompt framing + shot order |
| `character_media_id` / `visual_dna_id` | presenter identity | `visual_dna_ids` (`@<dna-name>`) |
| `product_media_id` / product `visual_dna_id` | product identity | `visual_dna_ids` |
| `input_tier` | `draft` (fast preview) vs `hero` (final) | model + resolution choice |
| `monologue_segment` | the spoken line for this slot | prompt audio/dialogue line |
| `aspect_ratio` / `duration` / `sound_enabled` | per UGC Family Defaults above | MCP call args |

#### 5. Worked example (brief → slots → clips)

Brief: *"15s UGC review of a skincare serum, tech-savvy woman creator."*

1. Ensure/create presenter Visual DNA (tech-savvy woman) → `visual_dna_id`.
2. Product DNA from the user's product photo.
3. Slots (each `9:16`, ~5s, sound OFF), `generate_elements` with both DNAs, `@<dna-name>` tagged in every prompt:
   - Slot 1 (hook): "Before this serum my routine was five products…" holding it to camera.
   - Slot 2 (demo): hands applying, product in active use.
   - Slot 3 (payoff): reaction + "…now it's just one step." soft CTA.
4. Deliver as a structured message (setup + monologue + media), humanized refs (names/thumbnails, not raw IDs).

### UX Rules

1. **Always pick a mode explicitly.** Don't auto-pick from one ambiguous word. If the user said "make me an ad" with no other signal, offer labeled options: `[UGC / TV Spot / Product Showcase / Surprise me]`.
2. **Always confirm aspect ratio + duration + sound** before firing — these materially change output and cost. One question, labeled options.
3. **Retries:** one retry only when `failure.retryable === true` or the generation completed with empty URLs (SKILL.md "⚠️ Generation lifecycle"); otherwise surface the reason and let the user adjust prompt or product.
4. **Show results without dumping URLs** — see SKILL.md "Generated URLs in chat".

### Prompt Template Seed for UGC

```
UGC selfie video, vertical 9:16, handheld phone aesthetic.
{presenter description or @<dna-name>} in {everyday setting},
{energy level: relaxed | enthusiastic | curious | reactive}.
They {natural action with the product/subject},
talking directly to camera.
Phone-shot lighting (window/screen key light),
slight handheld sway, no cinematic moves.
Style: authentic creator content, NOT polished commercial.
Sound: ambient room tone only, no music, no SFX overlay.
```

### Prompt Template Seed for TV Spot

```
3-shot broadcast commercial, cinematic 16:9.

Shot 1 [0–5s] — {establishing hook}: {wide angle subject + camera move}, {lighting}, {tone setter}.
Shot 2 [5–15s] — {product reveal / demo}: {medium shot with product in focus}, {practical action}, {emotional beat}.
Shot 3 [15–25s] — {payoff + CTA}: {close-up or pull-back}, {brand line in dialogue or SFX}, {final hold}.

Style: {brand mood — e.g., warm + premium / clean + modern / bold + youthful}.
Audio: full mix — dialogue + score + SFX. Music: {genre/tempo}.
```

(Run via `generate_creative_director` with `workflow_type: "video"`, `scene_count: 3`.)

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
