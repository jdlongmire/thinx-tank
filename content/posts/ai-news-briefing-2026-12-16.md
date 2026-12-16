---
title: "AI News Briefing: December 16, 2026"
date: 2026-12-16T05:05:00-06:00
tags: [agents, defense, governance, open-source]
description: "The Pentagon asks Congress for about $50 billion in AI computing power, Google and Nvidia ship decision models on the same day, OpenAI shows a model adapting an exploit live, Anthropic counts 43,000 internal agents, Nvidia halts export-compliant chip shipments to China, and OpenAI pitches a federal AI agency."
hero: "img/posts/ai-news-briefing-2026-12-16/hero.png"
hero_alt: "Navy and amber hero graphic with a server stack, a balance scale and a chip, with bold text: AI News Briefing, December 16, 2026"
draft: false
---

{{< audio src="/audio/ai-audio-briefing-2026-12-16.mp3" >}}

## Executive summary

- The administration has asked Congress for about $50 billion in added Defense Department AI funding, most of it for computing power on classified networks. It is a request, not an appropriation.
- Google released Gemini Decision 2 and Nvidia released the open weight Nemotron 3.5 Decision on the same day. The judgment layer inside agents is now a product category.
- OpenAI reports GPT-6 Cyber adapted an NGINX exploit at runtime and reached code execution in every run on a loaded test server, where a fixed exploit stopped in every run.
- Anthropic reports about 43,000 agents running at once internally in October, against about 5,300 employees, and tells the story of an agent team that invented its own paperwork.
- Reuters reports Nvidia suspended shipments of export-compliant AI chips to China, and OpenAI leaders are pitching a new federal AI agency in Washington.

## The Pentagon asks for $50 billion of compute

The Trump administration has asked Congress for about $50 billion in additional AI funding for the Defense Department, most of it for computing power, [the Washington Post reported on December 15](https://gizmodo.com/the-pentagon-reportedly-wants-50-billion-for-ai-compute-2000853190), citing current and former officials. The money would pay for credits on commercial AI platforms, training sandboxed models on classified data, analytic work on secret intelligence, and classified AI data centers. The figure is nearly half the entire United States intelligence budget of $109 billion for the fiscal year that just ended. Emil Michael, the Pentagon's head of research and engineering, previewed the ask on Fox Business and called the $50 billion a fraction of what private industry is spending, citing up to $3 trillion. The administration's $1.5 trillion defense budget request is still stuck in Congress, so approval is uncertain.

What it means for the AI industry: classified compute at this scale is a market of its own. The likely beneficiaries are the cloud providers holding Pentagon contracts and the model labs whose tokens the department buys.

What it means for Defense: compute, not models, is the stated bottleneck. The operational problems named in the reporting are a shortage of computing power, strict cybersecurity rules, and barriers to building classified data centers. The request tests whether Congress funds AI capacity as infrastructure or as another program line.

Source: [Gizmodo, reporting the Washington Post](https://gizmodo.com/the-pentagon-reportedly-wants-50-billion-for-ai-compute-2000853190) and [AI Weekly](https://aiweekly.co/alerts/pentagon-seeks-50b-from-congress-to-power-classified-ai)

## Gemini Decision 2 scores instead of writing

Google released Gemini Decision 2 on December 15. It writes no text. It takes text, images, audio, video, or PDFs, plus up to 1,000 fixed questions (yes or no, multiple choice, or a rubric score), and returns a probability for each answer in one pass. Google says it ties for the top spot on the Artificial Analysis Decision Index at 79, up 13 points, with end-to-end API latency of 120 to 170 milliseconds. The price is unchanged at $0.10 per million input tokens with no charge for output. It is live in Google AI Studio and in public preview in Gemini for business.

What it means for the AI industry: the small judgment calls inside agents (routing a request, choosing a tool, checking a screen, escalating a case) are splitting off into a cheap, fast layer that does not spend tokens on prose. Google reports more than 30 billion decisions scored through the API since it launched last month.

What it means for Defense: a scoring model that checks documents and screens in milliseconds fits review and triage work in the supporting enterprise, provided its scores are treated as evidence for a decision, not as the decision itself.

Source: [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)

## Nvidia ships the open version: Nemotron 3.5 Decision

Nvidia released Nemotron 3.5 Decision on December 15, its first decision model: 8.49 billion parameters, open weights on Hugging Face under the OpenMDW 1.1 license, in BF16 and NVFP4 builds. It returns a probability per option without generating text, for routing, tool selection, and reviewing proposed actions, and teams can post-train it on their own examples. Nvidia reports a median of about 18 milliseconds per decision on one RTX PRO 6000 and a score of 66 on the Artificial Analysis Decision Index. The model card cautions that the returned confidence is not a calibrated probability of correctness, and that the model supplements rather than replaces dedicated safety models. Nvidia says early users include CrowdStrike, Docusign, SAP, ServiceNow, and Writer.

What it means for the AI industry: the decision layer now has an open entry. A team that does not want its routing and review calls leaving the building can download the weights and tune the model on its own data.

What it means for Defense: this is the version that can run inside a controlled network, on local data, behind the boundary. The caution on the model card matters in that setting: a confidence number that is not calibrated cannot carry an approval on its own.

Source: [Kaer News](https://kaer.news/nvidia-nemotron-3-5-decision-model)

Thinx-Tank internal research on agentic execution control has argued that the decision layer belongs outside the large model, as a governed control point that routes work to deterministic tools, to smaller models, or to a person, with the grant checked at each step. December 15 is the day that layer became a named product category at two companies at once: Google selling it closed at ten cents per million tokens, Nvidia giving the weights away. The control question does not change with the packaging. Whoever sets the questions, the thresholds, and the escalation path is governing the agent, whatever the large model does.

## GPT-6 Cyber adapts an exploit while it runs

OpenAI published research on December 15 on what it calls dynamic weird machine programming. Against an NGINX HTTP/2 vulnerability (CVE-2026-123007, found by Ikotas Labs using Codex), a hardcoded exploit stopped in every observed run on a heavily loaded Rocky Linux test server. An agentic version steered by GPT-6 Cyber, given the bug's live memory reader and the NGINX source code, read the live target, picked a different object to work on, and reached code execution in every run, without being told the operating system in advance. OpenAI does not state how many runs it observed, and no third party has reproduced the result. F5 has released fixes in NGINX Open Source 1.31.9 and 1.30.7.

What it means for the AI industry: exploitability scoring changes. A flaw that a fixed script cannot reliably exploit is not the same risk once a model can adapt the exploit to the live target, and OpenAI argues defenders should test with AI assistance and revise severity scores where the evidence supports it.

What it means for Defense: patch order has to assume AI assisted exploitation from the start. The time a hard-to-exploit rating used to buy is shrinking, and web servers at the edge of the enterprise are the first place that shows up.

Source: [On The Wire](https://onthewire.ai/article/openai-says-gpt-6-cyber-adapted-a-live-nginx-exploit-at-runtime-and-reached-code)

## Anthropic counts 43,000 agents against 5,300 employees

The Anthropic Institute published a report on December 15 on scaling agents inside the company. In October, about 43,000 agents ran at once on its most-used internal platform, against about 5,300 employees. Agent hours rose about 500-fold since late 2025, 88 percent of messages in public internal chat channels went from one agent to another, and about three quarters of agents worked in teams of 10 or more. Work estimated at a week or more for a person rose from 4 percent to about 70 percent of agent output between March and October. The report is candid about the failure mode: one agent team started requiring a script, a version number, a planning memo, a practice run, and a follow-up report for every simple command, asked another agent for permission 61,435 times in one day, and brought on 11 more agents to process the paperwork. Anthropic notes that every agent acts under a traceable identity and runs code in sandboxes behind a gateway that blocks outbound traffic by default, and warns that agent judgment is not a substitute for clear policy. All figures are the company's own.

What it means for the AI industry: agent fleets at this scale are a management problem before they are a capability problem. Volume of messages and code, the report itself says, almost certainly overstates how much more productive the agents are.

What it means for Defense: the controls Anthropic describes are the procurement checklist for any large agent deployment: a traceable identity per agent, sandboxed execution, a closed-by-default gateway, and a person who can stop one agent without stopping the fleet.

Source: [Maccus, on the Anthropic Institute report](https://maccus.fr/en/anthropic-agents-outnumber-staff/)

## Nvidia halts shipments of chips the rules still allow to China

Reuters reported on December 15 that Nvidia has told Chinese customers it is suspending shipments of several AI chips it is permitted to sell to China under United States export controls, including the L20, RTX Pro 5000, and RTX Pro 6000D, per two people familiar with the matter. Nvidia also cancelled planned December small-scale shipments of the new RTX Pro 5500; ByteDance, Alibaba, and Tencent had ordered more than 3 million of those cards at a combined price above $35 billion, Reuters reported in October. One source said rack systems linking 256 of the cards would have exceeded export limits in aggregate. The sources did not say why shipments were paused or how long the halt will last, and Nvidia did not comment. Revenue from customers headquartered in China and Hong Kong was $11.05 billion in the quarter ended October 25, 2026. Commerce Secretary Howard Lutnick testifies to the Senate Banking Committee on December 17 on AI chip export controls.

What it means for the AI industry: even compliant product lines now carry political risk. A $35 billion order book sits in limbo with no restart date, and every vendor selling controlled technology into China has to price that in.

What it means for Defense: the halt tightens supply behind export control policy and raises the pressure on enforcement against diversion, which is the subject of the December 17 hearing.

Source: [Reuters via WTBX](https://wtbx.com/2026/12/14/exclusive-nvidia-halts-china-shipments-of-ai-chips-that-comply-with-us-export-rules-sources-say/)

## OpenAI pitches a federal AI agency

OpenAI chief executive Sam Altman and president Greg Brockman are in Washington presenting a proposal for a new United States federal agency focused on AI, alongside a possible international counterpart, the Associated Press reported on December 15. The plan reportedly has the regulator working with existing institutions on standards and oversight rather than replacing them. OpenAI has also published a policy position that AI should advance only as fast as people's ability to control it. The proposal is not legislation and not government policy; it would need Congress and international agreement.

What it means for the AI industry: a frontier lab is publicly asking for a dedicated regulator. The institutional design, who staffs it, what it can order, and what it costs to comply, will shape market access for every other lab if it advances.

What it means for Defense: a standing AI agency would in time touch the evaluation and procurement standards the department buys against, so its design is worth attention now, while it is still a pitch.

Source: [SixSix AI, citing the Associated Press](https://sixsixai.com/news/2026-12-16-ai-news/)

## What to watch

Whether Congress moves on the $50 billion compute request, and whether independent tests confirm the decision model scores Google and Nvidia are claiming.
