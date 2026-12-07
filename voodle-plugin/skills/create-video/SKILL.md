---
name: create-video
description: Walk the user through creating a Voodle explainer video (whiteboard, photo, mixed, cinematic or documentary) step by step, from the source and settings to the confirmed credit cost and the finished video link. Use when the user runs the create-video command (/voodle:create-video) or asks for a guided, step-by-step video setup.
---

# Create a Voodle video

Guide the user through one video. Anything they typed after the command (shown
as ARGUMENTS when present) is the topic, script or link to start from.

1. **Source.** If no source was given, ask for one: a topic or short brief
   (`idea`), a narration script to use as written (`script`), or a public https
   link (`file_url`) to a PDF, a Word or PowerPoint file, or a web page with an
   article. A PDF, Word or PowerPoint file attached in ChatGPT is passed as
   `file`. In Claude, pass the text of an attached document as `idea` or
   `script`. With a file or a link, `idea` is what the video should cover. Only when
   `get_generation_options` shows `sources.pictures.open`, the user's own
   pictures can be the start: public https links in `pictures.urls` (one scene
   each, `use` as_is or redraw, an optional caption each), with an `idea` or a
   `script` for the story.
2. **Options.** Call `get_generation_options` first: it lists every option and
   marks the ones the user's plan locks with the plan that opens them. Offer
   only what the plan has; mention a locked option only if the user asks for it.
3. **Settings.** Ask in one short message, offering sensible defaults:
   - number of scenes (`slide_count`; `get_generation_options` lists the range
     the plan allows and whether `"auto"` is available);
   - slide length (`slide_length`), how long each scene's narration runs:
     short (about 8 seconds, for Reels and Shorts), standard (about 15, the
     default) or long (about 25); `get_generation_options` lists the seconds.
     Not for the cinematic or docuseries looks, which are cut in scenes of
     their own;
   - aspect ratio: 16:9 (default), 9:16, 4:5, 5:4 or 1:1;
   - resolution (`resolution`): 720p (default), 1080p, 1440p or 4k, up to the
     plan; the video is priced, made and exported at it;
   - quality (`quality`): balanced (default) or high, sharper pictures and
     stronger writing for twice the credits;
   - look: whiteboard (default), photo, cinematic, docuseries (a documentary
     film) or mixed;
   - film style (`cinematic_preset`), only for the cinematic look and only when
     `get_generation_options` reports `cinematic.layered: true`: auto
     (default), archival, documentary (natural: true-to-life colour, clean and
     modern), noir, vintage or painterly. For a documentary use
     `look: docuseries`, not `cinematic_preset: documentary`: the documentary
     look takes no film style, its style (true crime, history, explainer or
     nature) is chosen from the story. Layered film scenes, cinematic and
     documentary alike, are made at 16:9 and 9:16;
   - visual style (`style_id`), for whiteboard and mixed: one of the styles in
     `get_generation_options` (default 30, Color Realistic);
   - colours (`color_theme`), only when the user mentions brand colours or a
     palette: 1 to 6 hex colours, the first is the primary, with an optional
     palette `name`, `brand` (tone and look only) and `mood` words. A preset
     from `get_generation_options` (`colorThemes.presets`) is passed with its
     colours exactly and no brand or mood. Default: the style's own colours;
   - story layout: offer to show `list_templates`, or let Voodle compose every
     scene itself (the default). Browsing layouts never spends credits;
   - voice: Voodle picks the plan's default voice. To choose one, use
     `list_voices` (filter by language or gender; search `premium` for the
     ElevenLabs voices, Pro and up, 10 credits more a scene) and pass its
     `voiceId` as `voice_id`. Narration and background music are on unless the
     user turns them off;
   - narration energy (`narration_energy`): energetic (default), balanced or
     calm;
   - captions (`captions`), the spoken words on screen: `off`, or a look
     (`subtitle`, `outline`, `spoken`, `box`, `marker`). Named none, a 9:16,
     4:5, 5:4 or 1:1 video gets `subtitle` and a 16:9 video gets none. Not for
     the cinematic or docuseries looks, or a video without narration.
4. **Quote.** Call `estimate_cost` with exactly those arguments. State the
   maximum in credits and the available balance, say it is the most the video
   can cost (scenes that fail are not charged), and pass on any warning.
5. **Confirm.** Ask the user to confirm the maximum. Wait for a clear yes.
6. **Create.** Call `create_video` with the same arguments and `max_credits`
   set to the confirmed maximum.
7. **Follow.** Poll `get_job_status` every 5 seconds or slower (hosts that
   show the Voodle video card poll it for you) until the phase is `ready`,
   `video_failed`, `failed` or `no_video`. A short video takes roughly 5 to 15
   minutes; give brief progress updates rather than one per poll.
8. **Finish.** Share the video link and the editor link. Remind the user that
   the link is unlisted (anyone with it can watch). Offer the scene tools for a
   whiteboard, photo or mixed video (`add_scene`, `set_scene_narration`,
   `generate_picture`, then `export_video`); anything else is edited in the
   Voodle editor. After `video_failed`, offer `export_video`; exports are free.

To make a finished whiteboard, photo or mixed video again in another shape,
style or voice, skip steps 1 to 4: pass `version_of` (its project id) with only
the `aspect_ratio`, `style_id` or `voice_id` that should differ to
`estimate_cost`, confirm the maximum (what a new video of its scenes costs),
then pass the same arguments and `max_credits` to `create_video`.

If anything fails with an unclear outcome, do **not** call `create_video`
again: check `get_job_status` or `list_projects` first.
