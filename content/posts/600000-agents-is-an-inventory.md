---
title: "600,000 Agents Is an Inventory, Not a Result"
date: 2026-12-24T07:20:00-06:00
tags: ["agents", "governance", "defense", "operations"]
draft: false
description: "GenAI.mil users built more than 600,000 agents in year one. That count is the start of an inventory problem, not proof of a result, and a rotating workforce makes ownership the hard part."
hero: "img/posts/600000-agents-is-an-inventory/hero.png"
hero_alt: "Navy and amber graphic with the headline 600,000 Agents Is an Inventory above rows of agent registry cards"
---

More than 600,000 agents got built on GenAI.mil in its first year. Treat that number as a warning label, not a trophy.

[Google Cloud reported on December 9](https://gixtools.net/2026/12/one-year-of-gemini-on-genai-mil/) that GenAI.mil has more than 1.7 million active users, nearly 300 million queries, and over 600,000 Gemini agents built, on a platform available to roughly 3 million civilian and military personnel for unclassified work. [The Factum's December 22 report](https://www.thefactum.ai/articles/56ff9e68-4eed-444f-be3c-caa95c9d0919) on the Pentagon's own year-in-review put the wider platform at nearly 376 million prompts from about 2 million users, with research, writing, and planning as the largest use categories. It also noted the review offered little evidence of improved services to go with those counts.

I have made this point about the commercial side already: [production is not a result](https://blog.thinxai.net/posts/production-is-not-a-result/). A prompt count tells you people showed up. It does not tell you a staff process got faster, a backlog shrank, or a decision got better. The Pentagon numbers are bigger. The measurement problem is the same.

But the agent count raises a second problem the prompt count does not. A prompt ends. An agent persists. Six hundred thousand persistent things now sit inside the department's unclassified enterprise, each one built by somebody, for some task, against some data. That is not an adoption statistic. That is an inventory, and inventories need owners.

## The builder rotates out

Here is where defense differs from a bank or a retailer. The workforce rotates on orders. The sergeant who built a handy agent for a recurring staff product gets reassigned. The civilian analyst who tuned one for a monthly report retires or moves to another agency. The contractor's period of performance ends.

The agent does not rotate. It stays, with its instructions, its data connections, and whatever access its builder gave it. Six months later nobody in the office knows who built it, what it reads, or whether its output still matches current policy. People keep using it because it is there and it sounds right. That is how a convenience becomes an unowned production dependency.

I wrote earlier that [nobody can fire an agent](https://blog.thinxai.net/posts/nobody-can-fire-an-agent/) in most enterprises, because no owner, kill criteria, or shutdown runbook exists. I also wrote that [dormant is not decommissioned](https://blog.thinxai.net/posts/dormant-is-not-decommissioned/), because an agent nobody runs can still hold live credentials and triggers. A rotating workforce manufactures both conditions on a schedule. Every change of station is a small orphaning event, repeated thousands of times a year.

## What the registry has to hold

The fix is not to slow down agent building. Agent Designer-style tools put a working capability in the hands of the people who know the task, and that is worth keeping. The fix is to register the agent at creation, the way the department registers anything else it intends to keep.

Four fields do most of the work. First, an owner that is a billet or an office, not a person. People rotate; the operations section does not. Second, the data the agent touches, named plainly enough that a successor can tell whether the access still fits the job. Third, a last-run and last-reviewed date, so dormancy shows up as a fact instead of a guess. Fourth, a retirement condition: the date or event after which the agent stops until somebody re-approves it.

That fourth field matters most. Default expiry turns the rotation problem around. Instead of an agent living forever because nobody remembered to kill it, the agent pauses on schedule and the current owner has to say, in the record, that it still earns its access. Re-approval by the successor is also the moment the successor actually learns what the thing does. The handover happens because the system forces it, not because two busy people remembered a turnover binder.

None of this needs new technology. It needs the registry to be part of the platform, filled in as a condition of saving the agent, not as paperwork somebody files later. This is the inventory leg of the framework I laid out in [We Need SOX for AI](https://blog.thinxai.net/posts/sox-for-ai/): you cannot govern what you cannot list, and you cannot list it after the builder has left.

## Count outcomes next

Year two reporting should change what it counts. Keep the user and prompt numbers; they show reach. Then add the numbers that show value and control: how many of the 600,000 agents ran in the last 90 days, how many have a current owner on record, how many were retired, and which staff processes measurably improved against a baseline somebody wrote down before the agent went live.

If those numbers cannot be produced, that is the finding. It means the department built an agent estate faster than it built the means to account for one, which is the same position most large enterprises are in, just at larger scale and with a workforce that turns over by design.

Six hundred thousand agents is a real achievement in distribution. It is also 600,000 line items somebody now owns, whether the registry says so or not. Write the registry before the builders rotate, or spend year two discovering what year one left behind.
