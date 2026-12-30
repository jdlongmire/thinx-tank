---
title: "Turning Memory Off Is Not Deleting It"
date: 2026-12-30T07:20:00-06:00
tags: [agents, governance, security, permissions]
description: "South Korea's privacy regulator published agent guidance on December 28 that draws three lines enterprise teams keep blurring: access is not permission to use, approval does not transfer the duty, and turning memory off does not delete what is already stored."
hero: "img/posts/memory-off-is-not-deleted/hero.png"
hero_alt: "Navy and amber hero graphic with bold text: Turning Memory Off Is Not Deleting It"
draft: false
---

South Korea's Personal Information Protection Commission (PIPC) published its guide for personal information processing by agentic AI on December 28. The guide runs 71 pages, and it creates no new law. It explains how the existing Personal Information Protection Act already applies when an agent books the room, reads the inbox, or remembers what you told it last month.

That last part is why enterprise teams outside Korea should read it. A regulator with no new statute to hide behind had to answer the operating questions directly. Three of its answers cut against habits I see in agent deployments everywhere.

## Access is not permission to use

The guide puts the limit at the scope of the processing purpose, not the scope the permissions can reach. Full access to email does not mean the agent may use everything in it. A request to organize this week's meetings grounds checking this week's calendar. A request for the lowest price does not ground pulling a detailed home address into the task.

Most agent grants I review are written the other way around. The connector gets mailbox access, calendar access, drive access. The prompt says be helpful. Nobody writes down which data each task class may touch, so the permission becomes the policy by default. I made that argument in [The Permission Is the Policy](https://blog.thinxai.net/posts/permission-is-the-policy/), and the Korean guide adds the missing half: even where the grant is broad, the use still has to stay inside the purpose the user actually set. The grant is a ceiling. It is not a work order.

The guide also says sub-agents should receive work only within the permissions of the agent above them. Delegation narrows. It never widens. If your orchestration layer cannot prove that in a log, you do not have delegation. You have distribution.

## Approval does not transfer the duty

The second line is sharper. An agent is a technical tool, not a legal person. The business that develops, provides, or adopts it carries the duties that match its actual control, even when the agent acted on its own judgment. And a user's approval click does not excuse the business from its protective duties. Approval steps must not become a formality that shifts responsibility to the user.

That matches what I wrote in [Approval Is Not a Control](https://blog.thinxai.net/posts/approval-is-not-a-control/). A tap on a phone screen is evidence that a person saw a prompt. It is not evidence that the access was narrow, the recipient was right, or the data sent was the minimum the task needed. The guide still expects confirmation before hard-to-reverse actions such as payments and deletions, and it allows payments to run without a fresh prompt inside limits approved in advance: target, amount, and count. That is the right shape. Approve the envelope once, in writing, with numbers. Confirm again when the agent steps outside it. Inside the envelope, the operator still owns the design.

Notice what this does to consent prompts as a product strategy. The guide allows booking details to move to a hotel without fresh consent when the legal conditions for additional provision are met, while unrelated chat history and memory stay blocked. Fewer prompts, stricter purpose limits. Vendors who respond to privacy pressure by adding more pop-ups are solving the wrong problem. The prompt count is not the control. The purpose boundary is.

## Off is not deleted

The third line is the one in the title. Turning memory off suspends future storage and use. It does not erase what is already stored. A deletion request has to reach the original conversation, the summaries, the search indexes built from embeddings, and the caches. Users should be shown what the agent remembers and be able to view, correct, and delete it. Chat history storage, long-term personalization, and use for model training are three separate things, and the guide wants them disclosed separately.

Every agent platform I have looked at has a memory toggle. Far fewer can answer a plain question: after I delete this, where else does a copy live? The summary the agent wrote for itself is a copy. The embedding in the vector index is a copy. The cached context in a session store is a copy. Deleting the visible chat while the summary still steers the next answer is not deletion. It is tidying the display.

This is also where memory governance stops being a taxonomy exercise. Kinds of memory matter less than admission, retention, and removal, which was my point in [A Taxonomy Is Not a Governance](https://blog.thinxai.net/posts/taxonomy-is-not-governance/). The Korean guide turns that into a testable duty: if a person asks for removal, the record and its derivatives go.

## Four checks worth running this week

First, plant a canary. Put a distinctive, harmless fact in front of the agent, let it save memory, then delete it through the normal user path. Start a fresh task that would naturally surface the fact. Search the summaries and the index if you have access. If the fact comes back, your deletion is a display setting.

Second, read one execution log end to end. Pick a completed task and list every data type the agent touched and every external tool that received any of it. Compare that list against the purpose the user set. Anything on the log that the purpose cannot explain is access doing the work that policy should have done. The guide expects logs that record data types, locations, and methods rather than raw content, which also keeps the log itself from becoming a second copy of the data, a failure I covered in [The Log Is Also the Breach](https://blog.thinxai.net/posts/the-log-is-also-the-breach/).

Third, write the approval envelope down. For each action class that can run without a fresh prompt, name the target, the amount or scope limit, and the count. If nobody can produce that page, the standing permission is whatever the connector defaulted to.

Fourth, settle the training question for every external model and tool in the chain. Under the guide, a provider that only generates a response can sit in the processor seat. A provider that trains on what it receives needs a separate legal basis. That distinction belongs in the tool inventory, decided once per tool, not argued after an incident.

None of this requires Korean law to apply to you. It requires admitting that a toggle, a prompt, and a broad connector grant are three different things from deletion, duty, and purpose. The PIPC wrote that down on December 28. The rest of us can stop pretending the distinction is subtle.

Sources: [McPY's account of the PIPC guide](https://mcpy.kr/en/blog/pipc-agentic-ai-guide) and [Tech Times' December 29 report on the guidance](https://www.techtimes.com/articles/333102/20261229/south-korea-says-ai-agents-can-skip-some-consent-prompts-privacy-blame-stays-firms.htm).
