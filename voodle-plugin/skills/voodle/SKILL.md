---
name: voodle
description: Create narrated explainer videos with Voodle (whiteboard, photo, mixed, cinematic or documentary) from an idea, a script, a PDF, a Word or PowerPoint file, a web page or the user's own pictures, add or change scenes of a finished video, and look up the user's Voodle projects, plan and credits. Use when the user wants a whiteboard, doodle, explainer, documentary, animated or narrated video made from a topic, pasted text or a document, wants to change a Voodle video, or asks about their Voodle videos, projects, credits, balance or plan.
---

# Voodle

Voodle turns an idea, a script, a PDF, a Word or PowerPoint file, a web page
or the user's own pictures into a
narrated explainer video (MP4): whiteboard, photo, mixed, cinematic or
documentary. Every action goes through the tools of the connected
Voodle MCP server (`get_account`, `estimate_cost`, `create_video`,
`get_job_status`, `list_projects`, and so on). If those tools are missing, the
user has not connected Voodle yet: point them to
<https://voodle.studio/integrations/> and stop.

## Making a video

Making a video spends the user's credits. Follow these steps in order and never
skip the confirmation.

1. **Settle the brief.** Call `get_generation_options` first: it lists every
   option and marks what the user's plan locks, with the plan that opens it.
   Work out the source and the settings before quoting:
   - The source is exactly one of: `idea` (a topic or short brief; Voodle
     writes the script), `script` (narration used as written), `file` (a
     ChatGPT attachment: a PDF, Word or PowerPoint file) or `file_url` (a
     public https link to one of those files, or to a web page with an
     article). `idea` may accompany a file or a link as a hint about what to
     focus on. Reading a file or a page costs 5 credits a page.
   - In Claude, pass the text of a document the user attached as `idea` or
     `script`; only ChatGPT attachments and public links can be sent as
     files.
   - Optional settings: `title`, `slide_count` (number of scenes, or `"auto"`
     on Pro and up), `slide_length` (`short`, about 8 seconds of narration a
     scene, for Reels and Shorts; `standard`, about 15, the default; `long`,
     about 25; not for the cinematic or docuseries looks), `aspect_ratio`,
     `look` (`docuseries` is the documentary film), `cinematic_preset` (a film
     style for the cinematic look only, when `get_generation_options` reports
     `cinematic.layered`; for a documentary use `look: docuseries`, not
     `cinematic_preset: documentary`, which is the natural-colour cinematic
     style), `resolution` (720p default, 1080p, 1440p or 4k, up to the plan:
     the video is priced, made and exported at it), `quality` (`balanced`, the
     default, or `high`: sharper pictures and stronger writing for twice the
     credits), `video_type`, `style_id` (from
     `get_generation_options`), `template_id` (a story layout from
     `list_templates`), `narration`, `voice_id` (from `list_voices`; search
     `premium` for the ElevenLabs voices, Pro and up, 10 credits more a
     scene), `narration_energy` (`energetic`, the default, `balanced` or
     `calm`), `captions` (the spoken words on screen: `off` or a look,
     `subtitle`, `outline`, `spoken`, `box` or `marker`; named none, every
     shape but 16:9 gets `subtitle`; not for the cinematic or docuseries
     looks), `music` and `color_theme` (brand or palette colours: 1 to 6 hex
     colours, the first is the primary, with an optional `name`, `brand` and
     `mood`; a preset from `get_generation_options` is passed with its colours
     exactly and no brand or mood).
   - The user's own pictures, only when `get_generation_options` shows
     `sources.pictures.open`: `pictures.urls` (1 to 20 public https links, one
     scene each), `pictures.use` (`as_is` or `redraw`) and `pictures.captions`,
     with an `idea` or a `script` for the story, no PDF and a drawn look.
     Leave out whatever the user did not ask for; Voodle's defaults
     fill the gaps.
2. **Quote.** Call `estimate_cost` with exactly the arguments you will pass to
   `create_video`. Tell the user the maximum in credits and their available
   balance. Say that it is the most the video can cost and that scenes that fail
   are not charged. Pass on any warning the tool returns.
3. **Confirm.** Ask the user to confirm that maximum and wait for an explicit
   yes. Do not create anything on an implied or assumed approval.
4. **Create.** Call `create_video` with the same arguments and `max_credits`
   set to the confirmed amount. Voodle charges for the scenes that get made and
   never more than `max_credits`.
5. **Wait.** Call `get_job_status` with the returned `job_id` no more often
   than every 5 seconds. Hosts that show the Voodle video card poll it for
   you, so there is no need to poll while the card is visible. A short video
   takes roughly 5 to 15 minutes. Stop at `ready`, `video_failed`, `failed` or
   `no_video`, and give brief progress updates rather than one per poll.
6. **Hand over.** Share the video link (`video.url`) and the editor link
   (`links.editor`, sign-in required), and mention any `nextAction` the status
   returned.

## What to tell the user

- **Video links are unlisted**: anyone with the link can watch. Deleting the
  project removes the video and its link stops working.
- **Plan limits apply**: videos carry a small "Made with voodle.studio" badge
  (always on the Free plan; on a paid plan until the user switches it off on
  the Voodle website or with `export_video` `badge: false`), and each plan caps scenes per video,
  video length and export resolution (`get_account` lists them). A pasted
  script too long for the plan is refused before anything is made. A new
  video's own export is never refused for length, but exporting a video over
  the limit again with `export_video` is refused until it is shortened in the
  editor.
- **A finished video in another shape, style or voice**: `create_video` with
  `version_of` (the project id) and only what should differ: `aspect_ratio`,
  `style_id` or `voice_id`. It makes a new video with the same scenes and words
  and keeps the first one. A new shape or style draws every picture again; a
  new voice narrates every scene again. It costs what a new video of those
  scenes costs, so run `estimate_cost` with the same arguments and confirm the
  maximum first. Whiteboard, photo and mixed videos only; `estimate_cost` says
  when a video cannot be made again.
- **Changing a finished video**: for a whiteboard, photo or mixed video, chat
  can add a scene (`add_scene`), replace one scene's narration
  (`set_scene_narration`, given text or written from a prompt) and make a
  picture for a scene (`generate_picture`). Each spends a few credits: call it
  with `max_credits: 0` to get the exact price, confirm it with the user, then
  call it again with that amount. `add_scene` returns a `job_id` to follow with
  `get_job_status`. The video link changes only with `export_video`.
  Everything else (moving or deleting objects, the hand, the music, any change
  to a cinematic or documentary video) is done in the Voodle editor.
- **No purchases in chat.** Buying credits and changing plans happen on the
  Voodle website. Share only the links the tools return; never offer to buy
  anything.

## After an error

**Never call `create_video` again after an error or timeout whose outcome is
unclear.** The video may already be in progress and a second call could be
charged twice. Check `get_job_status` or `list_projects` first, and only create
again once you know the first attempt did not start.

- Errors about credits, plan limits or simultaneous jobs mean nothing was
  created: explain the limit and pass on the link the tool gave.
- If `create_video` says the maximum is now above the `max_credits` you passed,
  confirm the new amount with the user and call it again with that amount.
- `video_failed` means the scenes are saved but the render failed. Offer
  `export_video` (below); exports are free.
  When the status's `failure` is `length`, the video is longer than the plan
  allows: it has to be shortened in the editor before an export can succeed.

## Existing projects and the account

- `list_projects` (with `query` for words in the title) lists projects,
  including videos still being made. `get_project` gives one project's status,
  latest video and the resolutions it can be exported at. `get_project_script` returns
  the narration scene by scene; continue with `from_scene` set to the
  `nextFromScene` it returns.
- `rename_project` renames a project; existing video links keep working.
- `export_video` renders a project's video again (after `video_failed`, after
  editing, or at a higher resolution, up to the one the video was made for).
  Exports are free, so there is nothing to quote and `max_credits` may be left
  out. On a paid plan `badge: false` removes the "Made with voodle.studio"
  badge and saves that choice for later exports.
- `delete_project` permanently deletes a project and every exported video, with
  no refund. Confirm with the user first, then pass the project's exact current
  title as `confirm_title`.
- Rename, export, delete and the scene tools are refused while a video is
  being made for the project; wait until `get_job_status` says it has finished.
- `get_account` shows the plan, its limits, credits and usage;
  `get_credit_history` lists grants, charges and refunds.
