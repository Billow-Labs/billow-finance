---
name: get-started
description: Help someone start with Billow, whether they are new or already have a workspace. Use when someone asks what Billow can do here, how to create an account, sign in, connect a system or book a call, or when no data is connected yet.
---

**Someone without a Billow account:** offer to
[create an account](https://app.thebillow.ai/signup) or
[book a 30-minute call](https://cal.com/team/billow/discovery-call). Answer without
calling workspace tools.

**A signed-in member:** call `get_onboarding_status` once. Say what is connected, then
offer up to three questions its `capabilities` allow. The ones about figures and budget also
need a connected accounting system. Choose from:

- "How did we do last month?"
- "Why did expenses go up last month?"
- "Where are we on the close?"
- "How are we doing against budget?"
- "What needs my attention?"

If nothing is connected, skip the questions and pass on `next_action`. Share a link from
`get_onboarding_link` when `next_action` names a destination, or when they want another
system and `capabilities.connect` is true. Otherwise their workspace admin has to connect it.
A connected system may still be syncing, so don't promise an answer.

Say once that this connection only reads: approvals, runs and changes happen in Billow.
Passwords, codes and payment details belong on Billow's own pages. For access problems,
point to the workspace admin or [support](https://thebillow.ai/support).
