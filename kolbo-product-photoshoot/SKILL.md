---
version: 0.9.60
name: kolbo-product-photoshoot
description: |
  Generate brand-quality product images across 10 specialized modes:
  product_shot (clean studio), lifestyle_scene, closeup_product_with_person,
  moodboard_pin (Pinterest), hero_banner, social_carousel, ad_creative_pack,
  virtual_model_tryout, conceptual_product (surreal/CGI), restyle.

  Use when: "product photo", "studio shot", "lifestyle image", "Pinterest pin",
  "hero/banner", "carousel", "ad creative", "Meta ads", "virtual try-on",
  "model wearing", "person holding product", "closeup with hands",
  "CGI/surreal product", "restyle", or any product/brand/paid-social creative.

  Chain: optional brand-kit lookup (.kolbo/brand-kits/SLUG.md), pair with
  kolbo-visual-dna for character locks (virtual_model_tryout, closeup with face),
  multi-output modes (social_carousel, ad_creative_pack) auto-route to
  kolbo-creative-director.

  NOT for: no-product text-to-image (use kolbo-generate), branded ad VIDEO
  (use kolbo-marketing-studio), marketplace listing cards (use
  kolbo-marketplace-cards).
argument-hint: "[mode] [brief] [--image <product-photo>] [--count N]"
allowed-tools: Bash, Read, Write, Edit
---

<!-- AUTO-GENERATED from kolbo-code packages/opencode/skills/kolbo — DO NOT EDIT.
     Edit the canonical skill and let .github/workflows/sync-skill-to-plugin.yml regenerate this. -->

# Kolbo Product Photoshoot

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

## Product Photoshoot — Brand Product Imagery

Load this file when the user wants **brand-quality product images** — studio shots, lifestyle scenes, Pinterest pins, hero banners, social carousels, ad packs, virtual try-ons, conceptual / CGI product shots, or seasonal restyles.

For ad **video** see `workflows/marketing-studio.md`. For composed brand ads (brand kit + ad format + avatar) see `workflows/dtc-ads.md`. For marketplace listings (Amazon main + secondary + A+ content) see `workflows/marketplace-cards.md`.

### The 10 Modes

Pick by intent, not surface keyword. When two modes could apply, prefer the more specific one.

| Mode | When user wants… |
|---|---|
| `product_shot` | Product on neutral / studio / catalog background (Shopify, white-bg) |
| `lifestyle_scene` | Product in a real environment — hands, action, atmosphere (kitchen, gym, outdoor) |
| `closeup_product_with_person` | Tight crop with hands or partial face — beauty application, demonstrating, holding |
| `moodboard_pin` | Vertical 2:3 Pinterest-native pin, moodboard feel |
| `hero_banner` | Wide-format website / email / campaign header |
| `social_carousel` | 3–10 connected slides for IG / LinkedIn / Facebook |
| `ad_creative_pack` | Coordinated pack of static ad variants for Meta / TikTok / Pinterest / Google Ads |
| `virtual_model_tryout` | Product worn or used by an AI-rendered model (fashion, accessories) |
| `conceptual_product` | Surreal / CGI / levitating / splash / sculptural product |
| `restyle` | Transform an EXISTING image's aesthetic, mood, or seasonal context (without changing the subject) |

#### Picking the Mode

| User phrasing | Mode |
|---|---|
| neutral / clean / white / studio / catalog / Shopify | `product_shot` |
| scene / in use / kitchen / outdoor / cafe / gym | `lifestyle_scene` |
| hands holding / face with product / beauty application / demonstrating | `closeup_product_with_person` |
| Pinterest / pin / vertical pin | `moodboard_pin` |
| hero / banner / website header / landing page / email header / wide format | `hero_banner` |
| carousel / slide post / multi-slide / swipeable | `social_carousel` |
| ads / ad pack / paid social / Meta / TikTok / Pinterest ads / Google ads | `ad_creative_pack` |
| model wearing / virtual try-on / on body / fashion shoot / lookbook | `virtual_model_tryout` |
| levitating / floating / splash / frozen motion / surreal / CGI / sculptural | `conceptual_product` |
| modify EXISTING image's aesthetic / mood / season — without changing subject | `restyle` |

**Tie-breakers:**
- "Pinterest pin of my product on a kitchen counter" → `moodboard_pin` (Pinterest is the platform)
- "Hero banner showing my product in use" → `hero_banner` (banner format wins)
- "Carousel of my product in different scenes" → `social_carousel` (multi-slide wins)
- "Closeup of person applying my serum" → `closeup_product_with_person` (specific genre wins)

### Mode → Kolbo MCP Routing

The mode determines which Kolbo MCP tool to call and what defaults to use.

| Mode | Primary tool | Model preference | aspect_ratio | Count default |
|---|---|---|---|---|
| `product_shot` | `generate_image` | GPT Image 2.6 Sunburst (clean studio look + dense label text; `background: "transparent"` for a cutout) | `1:1` | 1 or `num_images: 3` for variants |
| `lifestyle_scene` | `generate_image` | Nano Banana 3 (best lifestyle realism) | `1:1` or `4:5` | 1 or `num_images: 3` |
| `closeup_product_with_person` | `generate_image` | Nano Banana 3 | `1:1` or `4:5` | 1 |
| `moodboard_pin` | `generate_image` | Nano Banana 3 | **`2:3`** (Pinterest native) | 1 or `num_images: 3` |
| `hero_banner` | `generate_image` | GPT Image 2.6 Sunburst (large format + brand text) | `16:9` or `3:1` | 1 |
| `social_carousel` | **`generate_creative_director`** with `scene_count: 3–8` per call, a second call for slides 9 and 10 | Nano Banana 3 | `1:1` (IG) or `4:5` | `scene_count` |
| `ad_creative_pack` | **`generate_creative_director`** with `scene_count: 4–8` | GPT Image 2.6 or Nano Banana 3 | Mixed per ad placement (`1:1`, `9:16`, `1.91:1`) — fire one director call per aspect | `scene_count` |
| `virtual_model_tryout` | `generate_image_edit` with character Visual DNA + product source | Nano Banana Pro (identity-sensitive edits) | `1:1`, `4:5`, or `9:16` | 1–3 |
| `conceptual_product` | `generate_image` | Nano Banana 3 or GPT Image 2.6 | `1:1` or `2:3` | 1–4 |
| `restyle` | `generate_image_edit` with `source_images: [existing]` | Same model that produced the original (or Nano Banana 3 for safe re-render) | Inherit from source | 1–3 |

**For multi-output modes** (`social_carousel`, `ad_creative_pack`): one open brief → `generate_creative_director`. Slides or ads whose text or prompts are already written → one `generate_image` call with `prompts` (up to 8). Both make at most 8 per call: for more, make a second call with the same references, Visual DNA and style wording. Never one call per image. See `models/creative-director.md`.

**Always validate** `aspect_ratio` and `resolution` against the chosen model's `supported_aspect_ratios` / `supported_resolutions` via `list_models` — see `references/cost-and-validation.md`.

### Pre-Generation Interview (CRITICAL)

Ask **at most 4 short questions** before submitting, always with **labeled options, never open-ended**. Skip a question whose answer is obvious from context (uploaded image, prior turn, brand memory in `.kolbo/brand-kits/`).

Pick the question stack based on user state:

#### Type A — Uploaded a product photo, said "make me images / photoshoots"

1. **How many?** `[1 / 3 / 5]`
2. **What style/mood?** `[Clean studio / Lifestyle / Conceptual / With a model / Other]`
3. **Where will you use them?** `[Shopify / Instagram / Pinterest / Paid ads / Website hero]`
4. **Brand colors to match?** (skip if a brand kit exists at `.kolbo/brand-kits/<slug>.md`)

#### Type B — Uploaded a product photo + named a use case

E.g. "make ads for my product", "make a Pinterest pin", "make a hero banner". Mode is obvious. Ask only the gaps:

1. **How many?** (only if multi-output mode)
2. **What's the offer / mood / hook?**
3. **Anything in particular to emphasize?**

#### Type C — Text only, no product photo

1. **Can you upload a product photo?** (preferred — much higher fidelity)
2. **If not, describe the product** — category, packaging, color, distinctive features
3. **What style?** `[Clean studio / Lifestyle / Conceptual / With a model / Other]`
4. **Where will you use it?** `[Shopify / Instagram / Pinterest / Paid ads / Website hero]`

#### Type D — Uploaded existing image, "redo / change vibe / different version"

→ Mode: `restyle`

1. **What aesthetic?** `[Clean girl / Cottagecore / Quiet luxury / Dark academia / Y2K / Other]`
2. **Seasonal context?** `[Christmas / Valentine's / Halloween / Black Friday / None]`
3. **What to preserve, what to change?** (only if ambiguous)

#### Type E — Model wearing a product (fashion, accessories)

→ Mode: `virtual_model_tryout`

1. **Model archetype?** (suggest 2–3 based on brand audience — don't open-end)
2. **Environment?** `[Studio clean / Outdoor natural / Street style / Editorial / Home cozy]`
3. **Framing?** `[Full body / Three-quarter / Waist up / Closeup on product area]`

#### Type F — Vague request, unclear subject

E.g. "make me something cool for my brand".

1. **What product or topic?**
2. **Goal?** `[Sell on a marketplace / Build awareness / Run paid ads / Update website]`
3. **Upload a reference image?**

After answers → return to the relevant Type A–E.

### Brand Kit Integration

Before any generation, check if `.kolbo/brand-kits/<slug>.md` exists for the brand:

- **Exists** → Read it. Pull `primary_color`, `accent_color`, `fonts`, `logo_url`. Bake hex codes + named fonts into the prompt. Pass the logo as `reference_images[0]` if relevant.
- **Doesn't exist** but user gave a brand URL → Run `workflows/research-first.md` first to build one.
- **Doesn't exist** and user gave no URL → Proceed without; ask in Type A's question 4 if relevant.

### Multi-Variant Strategy

For `count > 1` on a single-output mode (`product_shot`, `lifestyle_scene`, `closeup_product_with_person`, `moodboard_pin`, `hero_banner`, `conceptual_product`):

- Use `num_images: N` on `generate_image` — same prompt, different seeds, fast.
- Variations come from the model's randomness, not intentional direction.

For `social_carousel` / `ad_creative_pack` (multi-output by design):

- One open brief: `generate_creative_director` with `scene_count: N` (3–8 per call, a second call for more). Prompts already written: `prompts` on `generate_image`.
- Each scene gets its **own intentional prompt** (different angle / framing / mood / palette) — not paraphrased copies of one scene.
- Pass the same `visual_dna_ids` and `reference_images` across all scenes to lock product identity.

### Output Discipline

- Call the chosen MCP tool — single command, no preamble.
- For multi-output: the call returns N URLs; share them as individual lines (do NOT build an HTML grid artifact — the canvas already shows the gallery).
- For single-output: one image URL.
- After the user approves a result, log only that URL + model + resolution + mode into `.kolbo/production.md` under `### <Mode>`.

### UX Rules

1. **Pick the mode by intent**, not surface keyword. The user saying "Pinterest" → `moodboard_pin` regardless of what's IN the image.
2. **Ask at most 4 labeled-option questions** before generating. Skip any question whose answer is obvious.
3. **Always confirm aspect ratio + resolution + count** before firing — they materially change output and cost.
4. **Reuse brand kits** — Read `.kolbo/brand-kits/<slug>.md` before generating.
5. **Strict NO uninvited additions** — "NO captions, NO subtitles, NO watermarks, NO extra text beyond what's specified" in every prompt.
6. **No auto-retry on failure** — surface and let the user adjust.

### Prompt Template Seeds

#### `product_shot`
```
Clean studio product photograph of @image1 (the product),
centered on a {neutral white | seamless gradient | catalog beige} background.
Soft front-fill + subtle rim light, no harsh shadows, no reflections.
Tack-sharp focus on the product, slight depth-of-field falloff on the background.
{Brand palette: primary #..., accent #...}
NO captions, NO watermarks, NO extra text.
```

#### `lifestyle_scene`
```
@image1 (the product) in a {real-world scene description},
natural {time-of-day} light, {natural action involving the product}.
Photographic, editorial style, {iPhone | 35mm film | medium format} feel.
<!-- "iPhone feel" is not a look on its own — for a genuine phone-shot / UGC product
     photo (deep focus, computational HDR, named available light, real clutter, and the
     rules for keeping label identity intact) read workflows/ugc-smartphone.md. -->
{Optional: include hands, partial face — never identifiable people}.
{Brand palette baked into props/clothing}.
NO captions, NO watermarks.
```

#### `moodboard_pin`
```
Vertical 2:3 Pinterest pin, moodboard aesthetic.
@image1 (the product) integrated into a {seasonal/aesthetic theme} flatlay or scene.
{Aesthetic anchor: cottagecore / quiet luxury / Y2K / clean girl / dark academia}.
Soft natural light, low-saturation editorial palette,
optional textural overlay (paper, linen, marble).
Centered hero composition, generous negative space at top for pin overlay.
NO captions, NO text.
```

#### `restyle`
```
@image1 — preserve {subject / composition / camera angle / framing} exactly.
Change ONLY the {aesthetic / season / mood} to {target aesthetic description}.
Keep product geometry, label legibility, and identifying details unchanged.
{Specific change list, e.g.: "swap warm tones for cool blue/silver, add subtle snowflake bokeh,
shift wood prop to ceramic, keep everything else identical"}.
```

(More seeds belong here as we learn from real Kolbo generations — append, don't replace.)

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
