---
version: 0.9.60
name: kolbo-transcription
description: |
  Transcribe audio/video into text + SRT subtitles + word-by-word SRT, and route
  multimodal audio/video analysis to the right tool (transcribe vs upload-to-chat
  vs hybrid path).

  Use when: "transcribe this", "give me an SRT", "I need word-by-word timing",
  "make subtitles", "what did they say about X?", "summarize this meeting",
  "find the part where they mention Y", "analyze this video", "what's in this audio?",
  "process this podcast / interview / lecture".

  Chain: transcription output (text, SRT URL) can feed kolbo-html-artifacts
  (caption decks), kolbo-generate (Veo videos with synced dialogue), or stay
  standalone as the deliverable.

  NOT for: live audio capture (Kolbo is file-based), translation (transcribe in
  source language; translate downstream with chat), image analysis (use native
  vision — Read the image directly).
argument-hint: "[file-path-or-url] [--deliverable srt|text|word-by-word|analysis]"
allowed-tools: Bash, Read, Write, Edit
---

<!-- AUTO-GENERATED from kolbo-code packages/opencode/skills/kolbo — DO NOT EDIT.
     Edit the canonical skill and let .github/workflows/sync-skill-to-plugin.yml regenerate this. -->

# Kolbo Transcription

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

## Transcription & Video/Audio Analysis

Load this file when the user wants to transcribe audio/video, get SRT subtitles, or analyze video/audio content. For image analysis, use native vision (no tool needed) — see "Image analysis" at bottom.

### Decision Tree

Pick the route from the question and coverage needed. For long recordings or iterative evidence review, first read `video-investigation.md`.

```
Image (jpg/png/webp)?                         → Read directly (native vision, up to 10 per pass)
Long recording / cuts / verified content or audiovisual investigation? → prepare_video_inspection → inspect_video → targeted evidence analysis/ASR
One-off short video or YouTube question?      → analyze_video
Question about an audio track or a video's sound (music, mood, effects, timing)? → analyze_audio
User wants the transcript/SRT as deliverable? → transcribe_audio, return the URLs
Precise answer about one specific frame?      → inspect_video kind=frame at a source timestamp
File is only reachable locally and >100MB?    → split with ffmpeg, or HYBRID below
```

### `analyze_video` — one-off video understanding

Agentic Gemini can navigate selected frames/audio/transcript. It remains bounded by provider limits, timeout and model behavior; do not assume it reviewed an entire recording. For long-form investigation use the prepared-source evidence workflow so the agent controls coverage and can verify or revise findings.

- `video_url` (public https, e.g. the URL returned by `upload_media` / `list_media`) **or** `youtube_url`.
- `prompt`: the question. Ask directly — "At what timestamp does the logo appear?", "How many people speak, and who says X?", "List every product shown with its time". Omit for a full description + verbatim transcript.
- `quality`: `standard` (default) or `hq` (short clips where precision matters; ~2.5x the token price).
- Sync — returns `analysis`, `model`, `usage`, `credits_used`. Billed by real token usage; long videos are still cheap under agentic navigation.
- Local file → `create_upload_ticket` / `upload_media` / `media_upload_widget` first, then pass the URL.
- It does not return SRT files. For subtitles or word timings use `transcribe_audio`.

### `analyze_audio`: understand a track or a video's sound

For questions about sound rather than picture: speech, music, sound effects, mood and timing
("When does the music change mood?", "Is there a voice under the music?").

- `audio_url` (public https audio) **or** `video_url` (its sound is analyzed), plus an optional
  `prompt` with the question. Omit `prompt` for a full analysis. Pass `project_id` like any
  billed call.
- Billed by the analyzer's real usage. YouTube links are not supported: use `analyze_video`.
- A transcript or subtitle file is `transcribe_audio`, not this.
- Local file → `create_upload_ticket` / `media_upload_widget` first, then pass the URL.

### Why `upload_media` → chat is **not** the default for video questions (use `analyze_video`)

Gemini-via-chat processes frames + motion + audio in one pass and is the simplest route when it works. But it has three known failure surfaces — recognize them and pivot to the hybrid path:

1. **>100MB upload cap.** Hard limit; the upload won't succeed. No option but to split with ffmpeg or go hybrid.
2. **Long-form decay** (rough threshold: 15–20 min). Even when it fits, attention degrades — shallow or hallucinated answers on the back half of the file.
3. **Transcription-dense laziness.** Lectures, interviews, podcasts, anything where speech is the substance: chat models summarize aggressively, paraphrase quotes wrong, or silently skip stretches. Always transcribe these first to get the actual words, then add visuals only if they matter.

### The hybrid path (workaround for all three failures)

```
1. transcribe_audio({ source }) → text, srt_url, word_by_word_srt_url, duration
2. Read the transcript text from the tool output directly
3. Pick 3–8 timestamps from the SRT where visuals actually matter
4. ffmpeg -ss <ts> -i <file> -frames:v 1 <frame.jpg>   (one extract per timestamp)
5. Read each frame with native vision (up to ~10 frames per analysis pass)
6. Synthesize from transcript + frames + the user's question
```

This is usually **cheaper** than chat for long files — transcription is per-minute, ffmpeg + Read are free — and produces stronger answers on dialogue-heavy material because you have the complete text, not a model's summary of it.

For media >30 min (past the transcription cap), split with ffmpeg into ~25-min chunks, transcribe each, concatenate.

### Transcribe-as-deliverable vs transcribe-as-input

| Request pattern | Action |
|---|---|
| "Transcribe this" / "give me an SRT" / "I need word-by-word timing" / "make subtitles" | Run `transcribe_audio`, return the URL(s). The transcript IS the deliverable. |
| "What did they say about X?" / "Summarize this meeting" / "Find the part where they mention Y" | Run `transcribe_audio` to *get* the text → **you** read/summarize/search. Transcript is a means, not the answer. |

### `transcribe_audio` — tool details

- `source`: URL or absolute local path.
- **Audio**: mp3, wav, m4a, flac, aac. **Video** (audio track extracted): mp4, mov, webm, mkv, avi, m4v.
- **30-minute hard cap.** Longer → split with ffmpeg first.
- Returns:
  - `text` — full transcript, plain.
  - `srt_url` — grouped SRT (~12 words per line, up to 2 lines per subtitle). Use this for normal subtitle delivery.
  - `word_by_word_srt_url` — one word per cue with millisecond-precise start/end (ElevenLabs Scribe v3). Use **only** when downstream is animation (Remotion captions, after-effects karaoke, precise speech-aligned cuts). Noise for normal subtitle workflows.
  - `txt_url` — plain text file.
  - `duration` — seconds.
- Cost: per-minute (`model.credit × duration_minutes`). Run `check_credits` before transcribing very long files.
- Read-only / discovery — does NOT trigger the `.kolbo/production.md` log nudge. If the user wants the transcript saved as a durable artifact, `Write` it to a workspace file, not the production log.

### `upload_media` → `chat_send_message` — tool details

- `upload_media({ source: "/absolute/local/path/file.mp4" })` → returns `{ url, thumbnail_url, ... }`. **Use `url`** (the CDN URL); ignore `thumbnail_url` (preview JPG only).
- `chat_send_message({ message, media_urls: [url] })`:
  - `media_urls` is **mandatory** — the model only sees the file if you pass the CDN URL here. Always an array.
  - **Omit `model`** — Smart Select auto-routes to Gemini when media is detected.
  - Sessions do NOT remember media between messages. On retry: reuse the same CDN URL (no re-upload), but always pass `media_urls` again.
  - Batch / many short videos cost-sensitively: `list_models` for the cheapest Gemini, pass it explicitly.

### Image analysis — never via chat

You have native vision. **Always `Read` images directly** (you handle up to 10 per pass). Do not `upload_media` + chat for images unless the user explicitly names a specific Kolbo chat model. Don't extract frames from images either — they're already viewable.

**NEVER ask the user which path to use — diagnose from the file profile and pick.**

### ⚠️ Batching Media in Chat Messages (CRITICAL)

**Send ALL media in ONE `chat_send_message` call.** `media_urls` accepts up to **10 URLs**. Each separate chat call counts toward rate limits — splitting trips "Too many generation requests."

```
# Step 1: parallel uploads (one response)
upload_media({ source: "video1.mp4" }) → url1
... (up to 10)

# Step 2: ONE chat call with all URLs
chat_send_message({ message: "Analyze all 5 videos...", media_urls: [url1, url2, ...] })
```

On 429: wait 60s, retry the same chat call — reuse the CDN URLs, do not re-upload.

**Never:** pass a local path in `media_urls` (CDN URLs only); use a transcription `.txt` URL as a video URL; construct a CDN URL yourself; split media across multiple chat calls.

### Analyzing the source before a chained generation — when it's worth it

Before feeding a media asset into another generation tool (`generate_image_edit`, `image_tools`, `generate_video_from_image`, `generate_first_last_frame`, `generate_video_from_video`, `video_tools`, `generate_elements`, `generate_lipsync`), think about whether you actually *know* what's in the source. If you don't, analyze it first so the next prompt can reference concrete details instead of generic adjectives.

**Analyze first when:**

- The source is **old** — more than a few turns back, or pulled via `list_media` / `get_media` from earlier in the project. Context has drifted; you likely don't remember the specifics.
- The source was **user-provided without a description** — they pasted a URL or uploaded a file but didn't say what it shows.
- The previous prompt was **vague** ("make something pretty", "a cool shot") — the output details matter and you don't know them.
- The chain step needs to **preserve specific details** the original prompt didn't pin down (exact pose, color of a prop, lighting direction, audio room tone, etc.).
- Source is a **video or audio** going into elements / video-from-video / lipsync — motion direction, pacing, voice characteristics, and ambient bed drive the next prompt and can't be guessed from a URL.

**Skip analysis when:**

- You **just generated** the asset in the same conversation with a precise prompt — that prompt *is* the spec. Re-analyzing wastes credits.
- The edit is **mechanical** — "remove background", "brighten 10%", "loop to 5 seconds", "crop to 1:1". The source content doesn't matter.
- The user already **described what's in it** in this turn.

Default to skipping unless one of the "analyze first" cases applies — an analysis-per-step habit on long chains burns credits and latency without adding signal.

**How to analyze (pick by media type):**

| Source media | How |
|---|---|
| Image (URL or local) | Your native vision — view it directly. No `chat_send_message` round-trip needed. |
| Video | `analyze_video({ video_url, prompt })`: ask for the details listed below. |
| Audio | `analyze_audio({ audio_url, prompt })` |
| Many short clips at once | One `chat_send_message` with up to 10 `media_urls` (see batching rule above); omit `model`. |

**What the analysis should extract** (use whatever is relevant for the next step's prompt):

- **Subject** — pose, expression, framing (head-and-shoulders / full body / wide).
- **Wardrobe & props** — exact colors, materials, distinguishing items.
- **Scene & environment** — location, time of day, weather, background depth.
- **Lighting & color palette** — dominant temperature, key/fill direction, contrast, color grade.
- **Camera** — angle, focal length feel (wide / portrait), depth-of-field.
- **Motion** (videos only) — direction, speed, camera move (push-in, pan, locked), what changes between first and last frame.
- **Audio** (videos/audio only) — voice characteristics, ambient bed, speech pace, music tempo/mood.
- **Anything that already looks wrong** — artifacts, blurred faces, wrong fingers, blown highlights, audio glitches — note these so the next prompt either fixes them (edit) or doesn't preserve them (elements/video).

**Then write the next prompt with concrete references**, not generic adjectives. Example for an image-to-video chain:

Bad — generic, no analysis:
```
prompt: "Animate this image with a slow push-in"
image_url: <generated still>
```

Good — analyzed first, prompt names the specifics:
```
prompt: "Slow 4-second dolly-in toward @maya's face from the medium shot;
         the warm golden-hour rim light on her left shoulder stays
         consistent; the wind moves the leaves behind her gently to the
         right. Camera locked, no shake. Subject does not turn — she keeps
         the half-smile and direct eye contact from the still."
image_url: <generated still>
visual_dna_ids: ["vdna_8f2c"]   // maya
```

The point is **not** to dump an essay into the prompt — it's to make sure every concrete detail the next model needs to preserve (or change) is named, so the chain doesn't lose continuity across steps.

**Production-log tie-in:** only if the still/clip is already user-approved and present in `.kolbo/production.md`, add a one-line analysis beside its URL. Never create an entry for an unapproved asset merely because it was analyzed.

### Image Analysis Detail (when the user uploads images)

When the user shares an image and asks about it:

- **Analyze thoroughly**: describe composition, subjects, colors, lighting, style, text/signage, setting, mood, visible objects, and any embedded information (charts, diagrams, screenshots).
- **Reference specific regions** when helpful: "top-left corner", "in the foreground", "the figure on the right".
- **Extract text verbatim** when asked (OCR-style requests are fine).
- **Cannot identify real people.** Describe hair, clothing, pose, expression, and apparent role — but never name a specific individual, even a well-known public figure. If the user insists, decline and offer to describe instead.
- **Copyrighted content**: summarize and reference, don't reproduce verbatim large chunks.
- If the user wants an **edit** based on the analysis, hand off to `generate_image_edit` (visual edit) or `generate_video_from_image` (motion).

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
