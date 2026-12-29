---
title: "AI News Briefing: December 29, 2026"
date: 2026-12-29T06:03:28-06:00
tags: [agents, governance, security, defense]
description: "Seven researchers put frontier lab safety complaints under oath, Tencent's Hypa lets coding agents drive a robot arm in simulation, Anthropic pulls a hidden Claude Desktop device check, MOBIUS-1 Flash ships as an open decision model, Kimi opens a cheap API with a maximum reasoning default, and two video models show open weights with restrictive licenses."
hero: "img/posts/ai-news-briefing-2026-12-29/hero.png"
hero_alt: "Navy and amber hero graphic with a robot arm, a shield and a play button, with bold text: AI News Briefing, December 29, 2026"
draft: false
---

{{< audio src="/audio/ai-audio-briefing-2026-12-29.mp3" >}}

## Executive summary

- Seven current or former researchers at OpenAI, Anthropic, and Meta filed sworn declarations alleging waived safety reviews and walked-back commitments. The companies dispute the claims. A four-state lawsuit seeks an injunction on more advanced models until an independent process establishes safety.
- Tencent's Hypa connects unmodified coding agents to a robot through five interfaces. Simulated dual-arm success rose from 34.0 percent to 64.7 percent. No real-robot results yet.
- Anthropic removed a hidden device check from Claude Desktop after outside developers decoded it. The test ran December 15 to 27 on fewer than 10 percent of personal accounts, and Anthropic concedes the code was broader than the test required.
- MOBIUS-1 Flash is an open 9 billion parameter decision model that answers structured questions with confidence scores instead of writing text. Kimi opened a cheap API whose reasoning default is the maximum setting. Duo 1.2 and MAGI-2 show open video weights carrying restrictive licenses.

## Safety complaints go under oath

Reuters reported on December 28 that seven researchers who work at or left OpenAI, Anthropic, or Meta this year filed sworn declarations with the attorneys general of Rhode Island, Kentucky, New Hampshire, and New Mexico. They allege waived safety reviews, weak safeguards against espionage, and commitments quietly backtracked. One declaration quotes Anthropic chief executive Dario Amodei calling an internal safety standard "held together with bobby pins and duct tape." Another describes an internal post calling GPT-5.6 Sol "the most misaligned model OpenAI has ever released." OpenAI and Anthropic dispute the claims, Meta declined to comment, and Reuters could not independently verify the declarations. The accompanying lawsuit alleges public nuisance and ultrahazardous activity and seeks an injunction until an independent process establishes safety.

**For the AI industry:** safety process is now court evidence. Internal review records will be read by litigators, not just auditors.

**For Defense:** independent evaluation of frontier models is becoming a contract question. Programs that rely on vendor safety claims alone carry schedule risk if a court or a state imposes an outside review. Source: [Reuters on the sworn declarations](https://www.reuters.com/legal/litigation/former-openai-anthropic-researchers-detail-effort-lower-safety-standards-court-2026-12-28/)

## A coding agent drives the robot arm

Tencent's Hunyuan team released Hypa on December 28. It reuses coding agent frameworks such as Claude Code and Codex unchanged and connects them to a robot through five interfaces: specification, status, observation, action, and finish. The agent gets no privileged simulator information and judges progress from what it sees. The trained Hy4-Hypa model raised average simulated dual-arm success from 34.0 percent to 64.7 percent across two benchmarks, with cost per task falling from $1.28 to $0.52. Tencent reports no real-robot results yet and has not released code.

**For the AI industry:** the software agent harness is becoming the control layer for physical machines. The interface set, not the model, is the reusable asset.

**For Defense:** logistics robots and unmanned systems will meet the same pattern. The five-interface boundary is where authorization, budget, and stop authority have to live, in code the buyer can inspect. Source: [The Robot Daily on Tencent Hypa](https://therobotdaily.com/tencent-hypa-coding-agent-robot-arm-simulation-hy4)

## Anthropic pulls a hidden device check

Anthropic removed an encrypted device-inspection module called Umber Finch from Claude Desktop builds released December 28, after outside developers decoded it over Christmas. A teardown counted 153 system queries producing 136 fields covering hardware, security settings, and network details, with no query for chat text and no setting to refuse the check. Anthropic says the fraud prevention test ran December 15 to 27 on fewer than 10 percent of Free, Pro, Max, and Ultra accounts, never read chats, and the collected data is being deleted. The company concedes the code was broader than the test required.

**For the AI industry:** undisclosed client-side inspection now carries a trust cost that outlasts the test. Disclosure after exposure is not the same as notice before collection.

**For Defense:** endpoint agents on contractor machines need a disclosed inventory of what they inspect. Security teams will treat an undocumented scanner as unknown software, whatever the vendor intended. Source: [TML on the Umber Finch removal](https://tml.news/stories/anthropic-pulls-claude-desktop-device-check/)

## A decision model that does not write

The vLLM Semantic Router team released MOBIUS-1 Flash on December 28, a roughly 9 billion parameter model under the Apache 2.0 license. It generates no text. Given text, an image, a video, or a document plus structured questions, it returns answers with confidence scores: choice, yes or no, score, extract, verify. The smallest build is 6.4 gigabytes and fits a 12 gigabyte graphics card. The makers report 93.1 percent on their own Decision Bench run, with no independent result yet, and native support in common serving tools is still listed as next.

**For the AI industry:** decision models are splitting off from chat models as a cheap, local routing and checking layer with uncertainty attached.

**For Defense:** that shape fits triage work. A small checker on local hardware, with low-confidence answers routed to a person, is easier to accredit than a general chatbot. Source: [UnknownNode on MOBIUS-1 Flash](http://unknownnode.com/news/mobius-1-flash-9b-decision-model-apache-december-2026)

## Kimi opens an API with a maximum default

Moonshot AI opened the Kimi K3.2 Flash API on December 28 at $0.30 per million input tokens and $1.20 per million output tokens, flat across a 1 million token context window. Thinking is always on, with five reasoning effort levels from low to max. The default is max, even though Moonshot itself recommends low, medium, or high for everyday work and warns that max can overthink. Changing the level mid-session invalidates the prefix cache. Open weights promised at launch are still not out.

**For the AI industry:** reasoning effort is a priced dial, and the vendor chooses where the dial starts. Buyers who accept defaults pay for depth they did not ask for.

**For Defense:** a maximum default is a cost and latency decision made by the vendor. Set the level in the calling code and in the contract, not in a console someone can reset. Source: [GameDrop News on the Kimi K3.2 Flash API](https://ai.gamedropnews.online/posts/kimi-k3-2-flash-api-live-price-reasoning-levels)

## Open video weights with a map attached

Ant Group's inclusionAI released Duo 1.2 weights on December 28, a full-duplex video model that listens, watches, and answers while you talk, with a claimed three-hour session without drift. The code is Apache 2.0. The weights are not: initialized from MiniMax H3, they carry a license that excludes the United States, the European Union, the United Kingdom, and South Korea, and the reference live deployment targets eight graphics processors.

**For the AI industry:** open weights with territory exclusions is now a normal release shape. The license is part of the product, and the repository badge can mislead.

**For Defense:** a territory exclusion in a weight license is a supply chain fact. Check it before evaluation starts, not after a prototype depends on it. Source: [Neural Brew on Duo 1.2](https://neuralbrew.ai/en/articles/2026/12/ant-group-duo-1-2-real-time-video-open-weights-license-excludes-eu/)

## Last generation open, current generation hosted

Sand.ai published weights for MAGI-2 on December 28, a 482 billion parameter audio-video model with about 27 billion active parameters, under a non-commercial license that requires a separate written deal for for-profit use. Inference needs eight graphics processors with about 240 gigabytes of memory each. The same day, Higgsfield launched the newer MAGI-2.5 as a hosted-only service and previewed MAGI-2 Pro with open weights promised but undated.

**For the AI industry:** the release pattern is settling. The previous generation opens for research and reputation; the current generation stays hosted and metered.

**For Defense:** synthetic media capability advances on both tracks at once. Provenance and detection checks matter more than access to any one model. Source: [The K-State on MAGI-2 weights](https://www.thekstate.com/frontier/creative-frontier-daily/creative-frontier-daily-2026-12-29)

## One observation

Thinx-Tank internal research on agentic execution control has argued that the check on an agent must sit outside the model, with a named owner, a scoped grant, and stop authority the agent cannot reach. Today's stories line up with that finding from three directions. Safety reviews are disputed under oath because the record was internal. A device check ran for twelve days because nobody outside the vendor could see it. And a robot harness works through five named interfaces, which is exactly where an outside check can be placed. The control boundary is the product, whether the system writes code, inspects a laptop, or moves an arm.

**What to watch:** whether the state lawsuit moves toward an injunction hearing, whether Tencent releases Hypa code or real-robot results, and whether Anthropic publishes a disclosed version of its device check.
