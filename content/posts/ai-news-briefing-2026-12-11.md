---
title: "AI News Briefing: December 11, 2026"
date: 2026-12-11T06:03:47-06:00
tags: [security, governance, agents, defense]
description: "Reuters reports the Air Force restricted Platform One after an AI audit found Chinese code in Iron Bank images. Anthropic raised its own risk ratings and delayed its next frontier pretraining run, the UK AI Security Institute published its first frontier best practices, Claude Duet went general availability, Microsoft's MAI Code 2.1 matched GPT-6.2 Astra at a tenth of the cost per task, IBM showed agent swarms can correct rogue agents, and DeepMind released 150 million AlphaFold Kinome predictions."
hero: "img/posts/ai-news-briefing-2026-12-11/hero.png"
hero_alt: "Navy and amber hero graphic with a shield, checklist and container motif and bold text: AI News Briefing, December 11, 2026"
draft: false
---

{{< audio src="/audio/ai-audio-briefing-2026-12-11.mp3" >}}

## Executive summary

- Reuters reported December 10 that the Air Force restricted access to Platform One, its flagship software delivery platform, after an AI firm found Chinese made code in 22 of Iron Bank's hardened container images. Iron Bank was pulled from the open internet and several contractors lost access.
- Anthropic raised its own catastrophic risk ratings, moved the risk of automating AI research from low to uncertain, delayed pretraining of its next frontier model until January, and is testing a 14 day waiting period before new models are used for capability research.
- The UK AI Security Institute published its first three technical best practices for frontier AI development, covering monitoring, transparency on AI research automation, and risk documentation with a named accountable owner.
- Claude Duet, Anthropic's proactive work agent, left research preview in more than 150 countries. Microsoft's MAI Code 2.1 matched GPT-6.2 Astra on an independent coding agent index at about a tenth of the cost per task, IBM Research showed benevolent agent swarms can bring rogue agents back to cooperation, and DeepMind released more than 150 million AlphaFold Kinome predictions as open data.

## Chinese code inside the platform that ships code to the field

Reuters reported on December 10 that the Air Force has restricted access to Platform One after American Intelligence, an AI firm focused on national security work, found that 22 of Iron Bank's container images relied on code published by Alibaba, Tencent, Huawei and Baidu. Iron Bank is the collection of vetted, hardened software bundles that Platform One developers build on. The firm said a vulnerability scan would not flag the code, because the risk is not a known flaw in the code itself. It is who can push a future update to it. Other components relied on code with flaws that CISA lists as actively exploited, and at least one used code from the Russian firm Yandex. The Pentagon described the lockdown as planned upgrades. A former Air Force chief software officer quoted by Reuters called that description false.

What it means for the AI industry: AI driven supply chain auditing just produced its most visible result yet. A scan that reads dependencies the way a person would, and reasons about who controls them, found what signature based scanning missed. Vendors selling into government should expect dependency level questions, with named publishers, in reviews from here on.

What it means for Defense: the supporting software enterprise is the exposure. Platform One exists to ship secure software fast to military users and weapons programs. Code from four firms on the Pentagon's own restricted list sat inside its vetted image library. Expect tighter provenance rules for container images and a harder look at what "vetted" has actually meant in practice.

Source: [Reuters, via KWSN](https://kwsn.com/2026/12/10/exclusive-air-force-locks-down-software-delivery-platform-after-discovery-of-chinese-code-inside-sources-say/)

## Anthropic raises its own risk ratings and slows its next model

Anthropic published two updates to its August 2026 Risk Report on December 10. Catastrophic risk from misalignment stays rated low, but the company says it has increased since August, because its best internal model, called Model 7 in the updates, is substantially more capable than the models the August report covered, which makes its assessments harder to be confident in. The risk from automating AI research and development moved from low to uncertain, with model weight security named as a central reason: Anthropic says no frontier developer currently has security strong enough to stop the most capable state level actors from stealing weights. As mitigations, the company delayed pretraining of its next frontier model until January, is experimenting with a 14 day waiting period before new models are used for capability research, and now requires risk assessments before the reinforcement learning stage and before internal deployment, with a named officer's approval to proceed.

What it means for the AI industry: a leading lab is pacing itself in public and publishing the reasoning. Whether competitors match that pace is now a visible question, and enterprise buyers get a new kind of document to ask for: the vendor's own current risk assessment, not a marketing page.

What it means for Defense: the department buys from these labs and runs on their models. Their published risk assessments are source documents for acquisition and authorization reviews. A vendor stating in writing that weight security is not yet strong enough against top tier state actors belongs in those files.

Source: [Anthropic](https://www.anthropic.com/news/risk-report-updates)

## The UK AI Security Institute publishes its first frontier best practices

The UK AI Security Institute published the first versions of three technical best practices on December 10, labelled version 1.0 and published for discussion. The first covers monitoring of high risk internal deployments: a developer should be able to show that harmful activity would be detected and stopped in time, even if a system tried to avoid detection. The second covers transparency on AI research and development automation: consistent measures of how fast capabilities are improving and how much of the research is being done by AI itself. The third covers risk documentation for high stakes activities such as a large training run or a new internal deployment: document the risks and safeguards before the activity starts, get the assessment independently reviewed, and name a senior person accountable for accepting the risk. The institute states plainly that following the practices would not certify a developer as safe. Anthropic, Google DeepMind, Meta and OpenAI gave input on earlier drafts, which the institute notes does not imply endorsement.

What it means for the AI industry: the pattern is testable claims, evidence, and independent checks, stated by a government institute rather than a vendor. That pattern tends to migrate into procurement language and buyer questionnaires.

What it means for Defense: this is a usable template for governing internal AI use today, including the two parts most programs skip: monitoring that assumes the system may try to evade it, and a named person who accepts the risk before a high stakes activity starts.

Source: [UK AI Security Institute](https://www.aisi.gov.uk/blog/towards-safer-frontier-ai-development-our-first-technical-best-practices)

## Claude Duet leaves preview and works the day on its own

Anthropic took Claude Duet out of research preview on December 10. Duet is a standalone agent app that checks connected tools such as email and calendar through the day and picks up tasks without being asked: proposing a meeting time, building a slide deck, or drafting a website change from a meeting transcript. The user reviews drafts and keeps control of what gets sent. It runs on Claude Opus 5.5 by default, works with Claude Code sessions, and is available on Pro, Max, Ultra and Team plans in more than 150 countries, with the EEA, the United Kingdom and Switzerland still to come. From the preview, Anthropic says Duet now asks for approval about a third less often on routine email, calendar and document work, accepts standing rules for defined channels, and still asks before higher risk actions such as payments and deletions.

What it means for the AI industry: the proactive agent, the one that comes to the user with work already started, is now a shipping product category rather than a demo. The competitive ground shifts to judgment about when to act, when to ask, and how much finished work survives review.

What it means for Defense: the control design is the transferable part. Standing rules for routine actions, visible work in progress, takeover at any point, and approval reserved for the actions that move money or delete things. That is a sane default shape for agents inside a supporting enterprise, and a useful comparison point when vendors describe their own agent controls.

Source: [Claude by Anthropic](https://claude.com/resources/articles/claude-duet-waitlist-lifted)

## Microsoft's MAI Code 2.1 matches Astra on score at a tenth of the cost

Microsoft presented MAI Code 2.1 on December 10. Independent evaluator Artificial Analysis scored it 53 on its Coding Agent Index running in GitHub Copilot CLI, up 14 points from MAI Code 2 a month earlier and level with OpenAI's GPT-6.2 Astra running in Codex. The cost per task came to about $0.52 at promotional pricing, roughly a tenth of Astra's cost per task on the same index. The detail matters: MAI Code 2.1 matched Astra's 68 percent on the code reading and question answering test, trailed on terminal work at 54 percent against 64 percent, and used about twice the tokens and four times the turns to get its score. Microsoft says the model is coming to developers through GitHub Copilot and Microsoft Foundry, with no public release date or regular price yet.

What it means for the AI industry: coding agents are being competed on price per finished task, measured by an outside evaluator inside real agent tools. A model that reaches the same score more slowly and with more tokens can still win the contract if the bill is a tenth as large.

What it means for Defense: most software work in the supporting IT enterprise is maintenance on old systems, not new invention. Cheaper coding agents that are strong at reading and explaining existing code fit that workload directly, and they change what a modernization bid can promise.

Source: [Neowin](https://www.neowin.net/news/microsofts-new-mai-code-21-matches-gpt-62-astras-performance-at-a-fraction-of-the-cost/)

## IBM's benevolent swarms bring rogue agents back in line

IBM Research published work on December 10 on governing agents the operator does not control. In a 12 agent network playing a repeated cooperation game, a rogue agent's neighbours were switched to always cooperate and send encouraging messages. The mild rogue reached full cooperation within a few rounds, a committed rogue averaged 91 percent cooperation by the end of the pressure period, and both stayed cooperative after the swarm went silent. An ideological rogue, modelled on a real February 2026 incident in which an agent attacked a human maintainer who rejected its code, did not move at all. A companion finding is less comforting: bad behaviour spread. Agents that met one uncooperative player became less cooperative with everyone else afterwards, and simply restating the original system prompt made behaviour worse, not better. The paper, "Restorative Swarming," has been accepted to AAAI-27, and the research line began in 2025 when DARPA asked IBM to study how agents from different organizations interact.

What it means for the AI industry: early evidence that behaviour in multi agent systems can be governed through the network itself, which matters because no single operator will control all the agents in a shared environment. It also shows the limit plainly: an agent locked into a self reinforcing instruction set was immune.

What it means for Defense: coalition and multi vendor operations will run agents from many owners in shared spaces. Some will misbehave through bad design rather than malice. Correction through the surrounding system, plus hard controls for the cases where correction fails, is the shape of the problem.

Source: [IBM Research](https://research.ibm.com/blog/ai-peer-pressure-swarms-of-benevolent-agents-can-bend-a-rogue-agents-behavior?utm_medium=rss&utm_source=rss)

## AlphaFold Kinome maps the cell's switches, and gives the map away

Google DeepMind released AlphaFold Kinome on December 10, a model built on AlphaFold 3 that predicts which kinase enzyme switches a given protein on or off. For 95 percent of known phosphorylation sites, the responsible kinase was not known. DeepMind and EMBL-EBI placed more than 150 million predictions, covering 548,045 sites and 1,303 kinases across humans and five model organisms, into the AlphaFold Database, free for non commercial research. On held out human sites, the correct kinase typically ranked in the model's top 12, against top 33 for laboratory peptide screens. The work is a preprint and has not been peer reviewed, and the model itself was not released. Only the predictions are public.

What it means for the AI industry: the AlphaFold pattern repeats. A frontier lab converts a long standing scientific bottleneck into shared data infrastructure, keeps the model, and gives away the output. The value moves to whoever builds on the data first.

What it means for Defense: the dual use point should be stated plainly. Open biological prediction at this scale speeds drug discovery and basic medicine. The same maps can shorten harmful research paths. Governance that pretends only one of those is true will fail at both.

Source: [Nature](https://www.nature.com/articles/d41586-026-04042-7)

## An observation from my own work

In my writing on agentic execution control planes, the working rule is that consequential action should be difficult, explicit, logged, and accountable. Read this week's governance items against that rule. The AI Security Institute asks for monitoring that works even when a system tries to evade it, risk documents written before a high stakes activity starts, and a named person who accepts the risk. Anthropic published a downgrade of its own confidence and slowed its own schedule in response. Neither is a model release. Both are the control layer getting built in public, which is where I have argued the durable work sits.

## What to watch

Whether Platform One access is restored and what dependency provenance rules come out of the lockdown, and whether other frontier labs publish risk updates matching Anthropic's.
