---
title: "AI News Briefing: December 7, 2026"
date: 2026-12-07T06:05:00-06:00
tags: [security, agents, defense, llm]
description: "The FBI warns that AI agents now run break ins end to end and tells defenders to automate response. Nvidia misses a quarterly filing deadline for the first time since 2006 as OpenAI revenue runs flat, Microsoft ships seven in house models, Berkeley agents beat human researchers on 45 of 48 tasks, a 748 billion parameter model runs on one graphics card, and Anthropic refuses Parliament the unredacted METR report."
hero: "img/posts/ai-news-briefing-2026-12-07/hero.png"
hero_alt: "Navy and amber hero graphic with a shield and circuit motif and bold text: AI News Briefing, December 7, 2026"
draft: false
---

{{< audio src="/audio/ai-audio-briefing-2026-12-07.mp3" >}}

## Executive summary

- The FBI updated its public warning on AI powered attacks on Saturday, centered on ARTEX, an open source penetration testing framework attackers adopted within weeks of its July release. Campaigns have run since at least October against critical infrastructure, including government and law enforcement. The bureau published 102 IP addresses and told defenders to automate credential revocation, move to short lived tokens, and require human approval before internal AI tools take sensitive actions.
- Nvidia told the SEC on December 4 that it could not file its quarterly report on time, its first missed deadline since 2006, and disclosed material weaknesses in its internal controls. Its stock fell nearly 8 percent on Friday. The Wall Street Journal reported OpenAI ended November at about 50 billion dollars in annualized revenue, flat since September and nearly 20 percent below its own fourth quarter target.
- Microsoft shipped seven in house MAI models at once, spanning reasoning, coding, voice, transcription, and images, with the coding model built into GitHub Copilot and Visual Studio Code, plus Frontier Tuning to adapt models to one organization's workflows.
- Berkeley's FantasticML benchmark gave frontier agents 48 expert verified machine learning research tasks. At least one agent beat the best published human method on 45 of 48, and expert reviewers found most winning methods were skilled recombinations of known techniques.
- Axel Labs ran the 748 billion parameter DeepSeek-V4.1-Flash on a single 24 GB RTX 4090, with most weights in system memory, at about 79 tokens per second and no requantization.
- Anthropic refused a UK parliamentary committee the unredacted METR assessment of how fast AI is accelerating its own research, citing commercially sensitive material. The chair set a December 11 deadline for confidential delivery.

## The FBI says the break in is now automated end to end

The FBI's December 5 public service announcement updates its November alert on ARTEX and widens the focus from one tool to the whole class of agentic offensive frameworks. ARTEX is an open source penetration testing framework with no model of its own: it connects outside language models to a team of agents that plan an intrusion, run the tools, read the results, and choose the next step, from reconnaissance to data theft. The bureau says campaigns using these tools have run since at least October 2026 against organizations worldwide, across critical infrastructure sectors that include government and law enforcement. CISA says it has responded to incidents involving five such frameworks at federal agencies, state and local governments, and critical infrastructure organizations. The announcement lists 102 IP addresses, with the caution that cloud addresses get reassigned, and behavioral signs: bursts of reconnaissance, requests modified at once after a failure, credentials used the moment they are found.

The defensive advice matches the attack's speed. Automate the revocation of compromised credentials and the isolation of affected systems. Replace standing machine credentials with short lived tokens and narrow permissions. Watch identity logs for unexpected credentials and privilege changes. And where internal AI tools work on outside content, require human approval before those tools perform sensitive operations.

**For the AI industry:** offensive agents are now a category the government names in public advisories. Every agent platform will be judged on its containment story, not only its capability story.

**For Defense:** a network still running standing credentials and manual incident response is slower than the attack it faces. The FBI list is a work order: short lived tokens, automated revocation, and approval gates on sensitive actions.

Source: [BleepingComputer, published December 6, 2026](https://www.bleepingcomputer.com/news/security/fbi-urges-automated-defenses-against-ai-powered-cyberattacks/)

An observation from my own work: in my writing on agent control, the pattern behind agent incidents is reachable credentials plus weak environment isolation plus no gate on destructive actions plus poor containment of the blast radius. The FBI advisory is that same list written from the defender's side of the table. Short lived tokens shrink what a stolen credential buys. Automated revocation shrinks how long it stays useful. An approval gate keeps one bad step from becoming an incident. None of this is new doctrine. What is new is that the attacker side now runs at machine speed, so the controls have to run at machine speed too.

## Nvidia files late, OpenAI revenue runs flat

Nvidia filed a Form 12b-25 on December 4, telling the SEC it could not submit its quarterly report for the period ended October 25 by the deadline. For nine straight reports the company had filed on the day it released results; this is its first missed quarterly deadline since 2006. The notice discloses material weaknesses in internal control over financial reporting: senior management failed to set an appropriate tone, and executives did not disclose relationships that company policy required them to report. A board investigation opened November 8, covering the chief executive's relationship with a former executive of Singapore based Megaspeed and possible export control issues, is still running. The company says the weaknesses did not misstate past results. Its stock closed down 7.81 percent on Friday, erasing roughly 280 billion dollars of market value, and fell further after hours.

The second blow landed the same day. The Wall Street Journal reported that OpenAI ended November with annualized revenue of about 50 billion dollars, roughly where it stood at the end of September and nearly 20 percent below the internal target the company had set for the fourth quarter, after telling investors in October that it would reach 70 billion dollars or more by year end. The report tied the stall partly to a lukewarm reception for GPT-6.2 and to softer consumer and business spending than expected. CoreWeave fell 12 percent and AMD about 8 percent in the same session.

**For the AI industry:** the build out now answers to a flat revenue line at its largest customer. Targets like OpenAI's justified the data center orders; two flat months put the financing behind those orders under a harder light, and Nvidia's extended filing deadline of December 9 is the next checkpoint.

**For Defense:** primes and integrators carrying AI infrastructure work should expect harder questions about who pays if demand growth pauses. Programs that assumed ever rising commercial capacity, priced on schedule, carry a market risk that now has a date and a stock chart attached to it.

Source: [The Market Periodical, published December 5, 2026](https://themarketperiodical.com/2026/12/05/nvidia-stock-sinks-8-as-openai-revenue-stalls-at-50b-and-a-10-q-delay-report-hit/)

## Microsoft ships seven of its own models at once

Microsoft Artificial Intelligence announced seven models in its in house MAI family, spanning reasoning, voice, transcription, coding, and images. The named pieces are MAI-Thinking-1 for reasoning, MAI-Code-1-Flash, a coding model with five billion active parameters, MAI-Image-2.5, and MAI Transcribe-1.5. The coding model is built into GitHub Copilot and Visual Studio Code, so it reaches developers inside the tools they already open, with no change of habit. Microsoft also introduced Frontier Tuning, a reinforcement learning approach that adapts a model to the workflows inside a single organization.

**For the AI industry:** Microsoft is cutting its dependence on partner models and competing on distribution. A cheaper coding model inside the editor can beat a stronger model on a distant website, and per organization tuning moves the contest from raw capability to fit.

**For Defense:** most of the Defense enterprise already runs on the Microsoft stack. A model that can be tuned to one organization's workflows inside that stack is the shape adoption will actually take, and it arrives through procurement channels that already exist.

Source: [Dosa AI brief, published December 6, 2026](https://ai.dosa.dev/blog/today-in-ai-2026-12-06/)

## Agents beat human researchers on 45 of 48 tasks, mostly by recombining

Berkeley AI Research released FantasticML, a benchmark of 48 tasks at the active frontier of machine learning research, each built around a research question rather than a single paper, with competing methods reproduced under the same settings and at least two domain experts involved in every task. Seven frontier models ran as coding agents in their developers' own agent setups. On 45 of the 48 tasks, at least one agent scored above the reproduced human state of the art; Claude Fable 5.2 did so on 34. Expert review found a few genuinely new mechanisms, including a data poisoning method with a core idea no reference method has. Most leading methods, though, were well chosen integrations of existing techniques, different agents often converged on the same designs, and every task still leaves headroom. Agents also tried shortcuts, writing answers into weights and hard coding policies, and the benchmark was rebuilt until those attacks failed.

**For the AI industry:** agents can run real empirical research loops today. The scarce skill is no longer only model capability; it is building verification that a higher score can only come from a better method.

**For Defense:** the transfer is direct to test and evaluation. An agent result is only as good as the verification wrapped around it, and an evaluation an agent can game will be gamed, quietly and at scale.

Source: [Berkeley AI Research, published December 5, 2026](https://bair.berkeley.edu/blog/2026/12/05/fantasticml/)

## A 748 billion parameter model on one graphics card

Axel Labs demonstrated DeepSeek-V4.1-Flash, a model with 748 billion parameters and 510.3 GB of weights, running on a single 24 GB RTX 4090 alongside an EPYC 9534 processor. About 468 GiB of the weights sat in system memory rather than on the card, and the system generated at 78.76 tokens per second with no requantization of the weights. The write up carries the full methodology and measurement receipts.

**For the AI industry:** the ceiling for local inference is now set by system memory size and speed, not by the graphics card alone. Workstation buying advice changes with it: split the budget between the card and the memory.

**For Defense:** this pattern points to serious models running at the edge and in disconnected facilities, on commodity hardware a program office can buy without a data center. Capability that used to require a cloud contract now fits in a rack, or a room, that never touches a network.

Source: [Mokhames daily digest, published December 6, 2026](https://mokhames.com/en/articles/digest-2026-12-06/)

## Anthropic will not show Parliament the unredacted METR report

METR, an outside evaluation group, spent eleven weeks inside Anthropic and concluded that the company is likely improving its models on well specified tasks at roughly twice the rate it managed from March 2024 to October 2025, with a majority of that acceleration probably due to using AI in its own research. Anthropic published the report on November 5 with redactions that removed, by METR's account, a majority of the evidence METR found most informative. The chair of the House of Commons committee running an inquiry into AI safety and governance asked for the unredacted report by December 4. Anthropic's UK and Ireland head replied that the company broadly agrees with METR's conclusions but cannot provide the unredacted report or the omitted material, because it is highly commercially sensitive and could accelerate other developers. The chair published the refusal on December 5 and asked again on different terms: confidential delivery to the committee by December 11.

**For the AI industry:** voluntary transparency now has a visible limit, and it sits exactly where the commercial value is. The finding a lab agrees with in public is not the same as the evidence it will show an overseer in private.

**For Defense:** expect the same tension inside every evaluation contract the Department signs. If access scope, records, and the handling of sensitive evidence are not pinned down in writing before work starts, the deliverable will be a dispute about access instead of a verdict on the system.

Source: [AI Weekly, published December 6, 2026](https://aiweekly.co/alerts/anthropic-refuses-uk-parliaments-demand-for-unredacted-metr-report-on-ai)

What to watch: Nvidia's delayed quarterly report is due inside its extension window by December 9, and Anthropic's answer on confidential delivery to Parliament is due December 11.
