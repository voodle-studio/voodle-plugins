# Quote as ceiling: letting an AI model spend a user's money safely over MCP

When we put [Voodle Studio](https://voodle.studio) behind an MCP server, the hard part was not video generation. It was money. A tool call that makes a video spends the user's credits, and the caller is a language model that can retry, loop, misread a number or be talked into something by a document it was asked to summarize.

This is the protocol we ended up with. We call it **quote as ceiling**, and it fits any MCP server whose tools cost the user something: image and video generation, paid API calls, cloud resources, outbound messages.

## The problem with "estimates"

The obvious design is an `estimate_cost` tool and a `create` tool. The model estimates, tells the user, and creates. That breaks in three ways:

1. **The estimate and the charge drift apart.** The user agreed to "about 60 credits". The job runs long, regenerates a scene, and charges 90. Nobody agreed to 90.
2. **The confirmation is not bound to the call.** The model asked about one video, then called `create` with different arguments (another resolution, more scenes). The price the user saw is not the price of what was made.
3. **Retries double-charge.** The create call times out on the client. The model, trying to be helpful, calls it again. Now there are two videos.

## The protocol

```
get_generation_options      what can be made, and what the plan allows
        │
estimate_cost(args)  ──►  { credits: 60, lines: [...], available: 340 }
        │
   model tells the user "at most 60 credits", user says yes
        │
create_video(args, max_credits: 60)
        │
server: quote(args) again ─► 60 <= max_credits ?  ─ no ─► refuse: "The maximum is now N, confirm N"
        │ yes
   balance check, daily cap, idempotency claim, start
        │
settle = min(quote, price of what was delivered)
```

Four rules make it hold.

### 1. The quote is the most it can cost, not a guess

`estimate_cost` prices exactly what was asked for, from a fixed price list (a slide is 10 credits, a film scene 30, a PDF page 5). It is the **ceiling**: the charge after the job is the price of what was actually delivered, capped at the quote. If three of six scenes fail, the user pays for three. There is no path where the charge goes above the quote.

Pricing by units of output, not by tokens or provider cost, is what makes this possible. A token bill cannot be known before the job runs; a slide count can.

### 2. The confirmed number travels with the call

`create_video` requires `max_credits`. The tool description tells the model to pass the amount the user confirmed. The server quotes the request again, on the server, from the same arguments, and refuses when the new quote is above `max_credits`:

> The maximum is now 70 credits, above the max_credits you passed (60). Confirm 70 with the user and call create_video again with max_credits 70.

So if the model changed the arguments, or prices moved between the quote and the call, nothing is spent and the model is told exactly what to ask the user. The confirmation is bound to the call, not to a conversation the server never sees.

`max_credits: 0` is a useful variant for the smaller tools (`add_scene`, `set_scene_narration`, `generate_picture`): it answers the exact price and does nothing, so the model can quote and create with one tool.

### 3. Retries are idempotent, and in-flight work refuses a second start

Each create call is fingerprinted (tool, arguments, attachment hash) and claimed in Postgres before anything starts. A retry of the same request while the first is running is refused with "a video with these settings is already being made", and the tool description says: never call create again after an unclear error; check `get_job_status` or `list_projects` first. A finished duplicate returns the first job instead of making a second.

### 4. A per-connection daily cap catches loops

Each OAuth grant or API key has a daily credit cap, set above the largest single quote any plan can produce and far below what a runaway loop would spend. A model that loops on `create_video` hits a `limit` error long before it drains an account.

## What the model sees

The rules live in three places, because models read all three:

- **Server instructions** (the MCP `instructions` field): "Call estimate_cost with the planned arguments and tell the user the maximum. Get their confirmation before creating anything."
- **Tool descriptions:** `create_video` says what `max_credits` means and that it is required.
- **Errors written as next steps:** every refusal says what to do next in one sentence the model can relay to the user.

Buying credits and changing plans are deliberately not tools. The model can tell the user their balance and where to top up; it cannot spend money beyond credits the user already holds.

## Why it matters beyond video

Any MCP tool with a cost has the same shape: a model acting for a user, a price the user should agree to, and a network that drops responses. Quote as ceiling gives you:

- a number the user agreed to that can never be exceeded,
- a confirmation that is checked by the server, not trusted from the model,
- retries that cannot double-charge,
- a hard stop for loops.

You can try it with any MCP client: connect `https://mcp.voodle.studio/mcp` (free plan, no card) and ask for a short whiteboard video. Setup for Claude, ChatGPT, Codex and Cursor is in the [README](../README.md).
