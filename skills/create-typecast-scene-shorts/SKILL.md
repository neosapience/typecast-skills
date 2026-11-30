---
name: create-typecast-scene-shorts
description: Create short explainer videos with Typecast narration, synchronized captions, and scene-based visuals without a generative video model. Use when a user wants an editable, narrated short with 2D assets, diagrams, or optional 3D scenes.
---

# Create Typecast scene shorts

Create an editable short explainer around the final narration timing.
Use the user's language and select only the scene types and tools the project needs.

## Before you start

- Gather the topic, key message, script, target duration, title, output format, references, and intended audience.
- Confirm available voices and supported models, budget, existing assets, and the intended publishing platform.
- Inspect the working directory and preserve existing files.
  Reuse approved audio and installed tools when suitable.
- Ask for approval before installing software, downloading models or assets, spending money, or publishing.
  A request to make a video does not automatically grant these permissions.
- Ask only for missing decisions that affect the result.
  Continue independent preparation while waiting.
- Verify factual claims and rights for each voice, image, model, font, music track, and sound effect.
  Record source URLs, licenses, attribution, modification, commercial-use, and redistribution conditions.
  Use references for inspiration, not as footage or music unless reuse is authorized.
  Do not bundle assets that cannot be redistributed.

## Choose the tools

Check which tools are installed and usable before selecting a workflow.
Prefer an existing editor or renderer over a new dependency.
A vertical 720×1280, 30 fps H.264/AAC MP4 is a starting option, not a requirement.
Adjust the output to the user's platform and budget.

- Typecast provides narration and optional speech alignment.
- HTML, CSS, SVG, and an available animation or video editor can produce 2D scenes.
- [Anatomy](https://github.com/wheresryan22/anatomy) is an optional diagram kit, not a TTS or video renderer.
- [Cinetic](https://github.com/Leonxlnx/cinetic) is an optional scene and timeline workflow.
  Verify its installed version and documentation before use; do not assume automatic Typecast or Anatomy integration.
- [Earshot](https://github.com/Leonxlnx/earshot) is an optional sound-effects and measurement tool.
  Do not treat it as a TTS or transcription service.
- Blender is optional for actual 3D modeling and rendering.
  Distinguish native frame rate and resolution from upscaled or repeated frames.
- FFmpeg and ffprobe, when available, can encode and inspect media.

If a required capability is unavailable, propose a usable alternative or report the blocker.
Do not claim an unavailable tool was used.

## Narration and timing

1. Split the approved script into utterances and assign one clear message to each scene.
2. Choose voices and models available to the user.
   Reuse matching approved audio when possible.
3. For new aligned speech, use the [Typecast timestamp API](https://typecast.ai/docs/api-reference/text-to-speech/text-to-speech-with-timestamps).
   The endpoint is `POST https://api.typecast.ai/v1/text-to-speech/with-timestamps` with the `X-API-KEY` header.
   Supply the key through a secure environment variable or secret manager, never in shared source, logs, or prompts.
   Check the current documentation for request fields, supported options, and account limits before calling.
   Respect the approved budget and check the outcome before retrying a failed or uncertain request.
4. Save the returned audio and alignment together.
   The response contains base64-encoded `audio` and word or character segments with `text`, `start`, and `end` times in seconds.
   Request a supported granularity explicitly and check the returned alignment.
   If existing audio has no timestamps, use an approved alignment tool or align it manually.
5. Finalize the audio before locking the timeline.
   If a clip starts at scene time `S` after trimming `a` seconds from its beginning, map each original time `t` to `S + t - a`.
   For cuts within speech or speed changes, apply the same edit mapping to every caption and cue.
   Recheck synchronization after any audio edit.

## Build the scenes

Choose one or more of these patterns:

- Text panel: reveal and highlight key words when they are spoken.
  Do not invent real-looking authors or statistics.
- Character and captions: use licensed images and time changes, speech bubbles, and props to the dialogue.
- Explainer diagram: animate labeled SVG parts to match the narration.
  Identify illustrative models as examples, not simulations or verified engineering analysis.
- Optional 3D: render a modeled scene separately and composite it into the timeline.

Store scene boundaries, caption boundaries, highlights, transitions, and sound cues on one timeline based on the final audio.
Leave room for platform controls and check captions at the actual output size.
Keep speech, music, and effects on separate tracks where practical.
Keep music and effects below the narration and align effects to visible actions.
Do not add an effect to every caption by default.

## Render and review

- Check the full video for factual accuracy, readable titles and captions, safe margins, clipping, and visual artifacts.
- Inspect each caption at its midpoint and around its appearance and disappearance, including scene transitions.
- Check narration alone for unintended gaps and clipped words; preserve intentional pauses.
  Listen to the full mix for pronunciation, endings, voice transitions, and masking when listening is possible.
- Inspect any 3D sequence in motion for flicker, noise, and camera clipping.
- Check media duration, codecs, decoding errors, audio levels, and synchronization with available tools.
  Measure loudness and true peak when possible; report measured values rather than assumed targets.
- Separate automated checks from human listening and visual review.
  State explicitly what could not be checked; do not claim playback proves listening.

Deliver the video, editable sources, script, timeline and captions, and separate audio tracks when available.
Include a README with actual tool versions, reproduction steps, source and license records, and any required credits.
Report actual API usage, rendering method, checks performed, and remaining limitations.
Do not publish without approval.
