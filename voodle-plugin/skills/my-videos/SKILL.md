---
name: my-videos
description: List and manage the user's Voodle video projects, including videos still being made, answer questions about a project's narration script, and add or change scenes. Use when the user runs the my-videos command (/voodle:my-videos) or asks to see, find, watch, change, rename, export or delete their Voodle videos.
---

# My Voodle videos

1. Call `list_projects`. If the user typed words after the command (shown as
   ARGUMENTS when present), pass them as `query` to match titles. Use `page`
   for more results.
2. Summarize the result briefly: title, status, length and whether a video is
   ready. Include videos still being made. Where the host shows the Voodle
   projects card, do not repeat every entry.
3. Offer what the user can do next:
   - **Watch**: share the project's latest video link (unlisted: anyone with
     the link can watch) or its editor link (sign-in required).
   - **Check progress** of a video still being made with `get_job_status`,
     no more often than every 5 seconds.
   - **Read the script**: `get_project_script` returns the narration scene by
     scene; continue with `from_scene` set to `nextFromScene`.
   - **Another shape, style or voice** (whiteboard, photo and mixed videos):
     `estimate_cost` then `create_video` with `version_of` set to the project
     id and only the `aspect_ratio`, `style_id` or `voice_id` that should
     differ. It is a new video with the same scenes and words, at the price of
     a new video; the first one is kept.
   - **Change scenes** (whiteboard, photo and mixed videos): `add_scene`
     (a new scene from a description, after `after_scene`; follow its `job_id`
     with `get_job_status`), `set_scene_narration` (`text` spoken as written, or
     a `prompt` Voodle writes from; the drawing is re-timed to the new voice)
     and `generate_picture` (a picture the hand draws, put on `scene`). Each
     spends a few credits: call it with `max_credits: 0` for the exact price,
     confirm it, then call again with that amount. Then **export again** for a
     new link. Other edits, and cinematic or documentary videos, are changed
     in the Voodle editor.
   - **Rename**: `rename_project` with the new `title`. Existing video links
     keep working.
   - **Export again** (after a failed render, after editing, or at a higher
     resolution): `get_project` lists the resolutions the plan and the video
     allow. Call `export_video` with the one the user wants. Exports are free.
     On a paid plan, `badge: false` removes the "Made with voodle.studio"
     badge and saves that choice.
   - **Delete**: confirm with the user first, then call `delete_project` with
     the project's exact current title as `confirm_title`. Deleting removes
     every exported video, its links stop working, and no credits are
     refunded.

Rename, export, delete and the scene tools are refused while a video is being
made for the project; wait until `get_job_status` says it has finished.
