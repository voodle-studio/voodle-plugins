---
name: credits
description: Show the user's Voodle plan, its limits, credit balance, usage and recent credit history. Use when the user runs the credits command (/voodle:credits) or asks how many Voodle credits they have, what their plan includes, or where their credits went.
---

# Voodle credits

1. Call `get_account` and report the plan name, the available credits (and any
   reserved for videos in progress) and this period's usage. Mention the plan
   limits that matter for what the user wants to do: scenes per video, video
   length, export resolution, simultaneous jobs, and whether their next video
   carries the "Made with voodle.studio" badge (`limits.watermark`; always on
   the Free plan, and a paid plan can switch it off on the Voodle website).
2. If the user asks where credits went, call `get_credit_history` and
   summarize the recent grants, purchases, video and export charges and
   refunds, newest first. Each video's charges are grouped into one entry; use
   `offset` to page further back.
3. Explain costs from what the tools return: `get_account` states the price
   list and how many scenes the balance makes, and `estimate_cost` quotes a
   specific new video. A video is charged only for the scenes that get made,
   never more than the maximum the user confirmed. Exports are free.
4. Buying credits and changing plans happen on the Voodle website, never in
   chat. Share only the links `get_account` returns; do not offer to purchase
   anything.
