---
title: "AI News Briefing: December 28, 2026"
date: 2026-12-28T06:04:22-06:00
tags: [agents, governance, security, defense]
description: "China sends an 81-article draft AI law to first review, all three frontier labs now block cryptanalysis, Singapore names ARTEX in recent breaches, Ant opens Ling-3.3-flash under MIT, OpenAI claims a full Birch and Swinnerton-Dyer proof, GitHub blocks Anthropic tokens at push, and SK hynix starts HBM4E production."
hero: "img/posts/ai-news-briefing-2026-12-28/hero.png"
hero_alt: "Navy and amber hero graphic with a shield, a play button and a sealed document, with bold text: AI News Briefing, December 28, 2026"
draft: false
---

{{< audio src="/audio/ai-audio-briefing-2026-12-28.mp3" >}}

## Executive summary

- China submitted an 81-article draft Artificial Intelligence Law for a first review on December 28. Tiered governance, special rules for critical AI, and liability for unmet safety obligations are in the outline. The text is not public.
- Google DeepMind joined Anthropic and OpenAI in refusing cryptanalysis requests on frontier models. No lab offers a working exemption today.
- Singapore said recent data breaches used agentic offensive frameworks, particularly ARTEX, against basic weaknesses: exposed credentials, misconfiguration, and poorly secured internet-facing applications.
- Ant Group opened Ling-3.3-flash under the MIT license, OpenAI claimed a full Birch and Swinnerton-Dyer proof that is not peer reviewed, GitHub now blocks Anthropic tokens at push, and SK hynix started HBM4E mass production for qualification units.

## China sends a draft AI law to first review

China's draft Artificial Intelligence Law was submitted on December 28 to the Standing Committee of the National People's Congress for a first review, at a session running through December 31. The State Council put the draft forward. It runs to 81 articles in six chapters, covering development, tiered and classified governance, special provisions for critical AI, international cooperation, and legal liability for failure to meet safety obligations. Xinhua did not publish the draft text, define critical AI, describe the tiers, or specify penalties. A first review is the start of the process, not passage, and no timetable was given.

**For the AI industry:** China is moving from application-specific rules to one foundational statute. The tier definitions, when published, will set the compliance cost for anyone building or selling AI into China.

**For Defense:** watch the critical AI definition. That is where dual-use models, data, and compute controls will land. Source: [TechNode Global on China's draft AI law](https://technode.global/2026/12/28/china-draft-ai-law-first-review/)

## All three frontier labs now block cryptanalysis

Google DeepMind announced on December 27 that Gemini will refuse requests to break widely used cryptography, with safeguards rolling out on Carbon and Neon. Anthropic put the same restriction in its usage policy on December 8, and OpenAI added its clause on December 17. Post-quantum migration, security reviews, textbook study, and proof generation stay allowed. None of the three offers an exemption that covers cryptanalysis today, Anthropic warns its filter will stop some permitted work, and each change took effect with zero notice. Google's policy text had not caught up with its announcement when checked on December 28.

**For the AI industry:** a category of mathematics is now vendor policy at every frontier lab. The filter, not the policy text, is what teams will meet first.

**For Defense:** cryptographic review work needs a refusal path that routes to a human queue, plus a vetted access route when one opens. An agent pipeline that retries a refusal until it times out is the failure mode to design out. Source: [Technspire on the three labs blocking cryptanalysis](https://technspire.com/en/blog/all-three-frontier-labs-now-block-cryptanalysis-requests)

## Singapore names ARTEX in recent breaches

On December 27, the Singapore Police Force and the Cyber Security Agency of Singapore said the recent spate of data breaches involved AI-enabled tools, including agentic offensive frameworks, particularly ARTEX, believed deployed by overseas actors. These frameworks join models and agents to security tools and automate credential abuse, scanning, exploitation, movement inside networks, and data extraction. The weaknesses used were exposed credentials or secrets, misconfigured systems, and inadequately secured internet-facing applications and interfaces. Police said they have established the identity of individuals who may be linked to select attacks. No victims were named.

**For the AI industry:** offensive agent tooling is now named in a government advisory. The category has an official name and a public record.

**For Defense:** the supporting enterprise should assume machine-speed probing of basic weaknesses. Exposed secrets, unused remote access, and unpatched internet-facing systems are the entry points, in that order. Source: [Singapore Police Force and CSA joint advisory, December 27, 2026](https://pro.spf.gov.sg/media-hub/news/2026/12/20261227_joint_advisory_by_the_singapore_police_force_spf_and_the_cyber_security_agency_of_singapore_csa_on_investigations_into_the_cyberattacks_in_singapore_including_the_use_of_agentic_offensive_frameworks_such_as_artex)

## Ling-3.3-flash opens under MIT

Ant Group announced on December 26 that Ling-3.3-flash, from its inclusionAI team, is open under the MIT license. The model holds 560 billion parameters in total with 25 billion active per token, takes text, image, and video input, and carries a one million token context. Ant reports 41 on the Artificial Analysis Intelligence Index, up from 30 for the prior model, and Artificial Analysis lists the same score. Some task scores were measured on tasks the lab edited before scoring, so those rows do not compare like for like. The checkpoint is about 567 gigabytes, and documented serving recipes call for eight 141 gigabyte class graphics processors or four GB300 parts.

**For the AI industry:** a frontier-scale multimodal model now carries no revenue cap, no approval gate, and no custom license. The legal barrier is gone. The hardware bill is not.

**For Defense:** permissive weights from a Chinese lab are an evaluation asset and a supply chain question in the same download. The license check is easy now. The provenance check is the work. Source: [Red Eye Eagle on the Ling-3.3-flash release](https://www.redeyeeagle.com/2026/12/ant-group-opens-ling-33-flash-560b-ai.html)

## OpenAI claims the full Birch and Swinnerton-Dyer formula

OpenAI said on December 27 that an unnamed internal model has proved the full Birch and Swinnerton-Dyer conjecture, a Millennium Prize problem, a week after claiming the rank part. Eight manuscripts totaling about 2,478 pages were merged into its public math repository that day, with Lean formalizations alongside. An outside check run by Andrew Sutherland at MIT had passed 70 of 88 checks by Sunday, with none rejecting a proof and the two heaviest checks on the main theorem still to go. The papers are not peer reviewed, and whether the formal statement matches what mathematicians mean by the conjecture is a human reading question the checks do not answer.

**For the AI industry:** model output is outrunning human refereeing by a wide margin. Verification capacity, not generation, is now the scarce resource.

**For Defense:** treat this as the pattern for AI claims generally. A result this size is only as good as the independent check behind it, and the check has to cover the statement, not only the code. Source: [Maccus on OpenAI's Birch and Swinnerton-Dyer claim](https://maccus.fr/en/openai-full-bsd-proof/)

## GitHub blocks Anthropic tokens at push

GitHub said on December 26 that secret scanning now detects Anthropic OAuth access tokens, refresh tokens, and client secrets, and that push protection blocks them by default where it is enabled. A leaked Claude login now trips the alarm before it lands in a repository. The feature is free for public repositories and part of GitHub Secret Protection for private ones. Anthropic is not on the partner list, so a leaked token raises an alert for the owner and nobody revokes it automatically.

**For the AI industry:** agent credentials are joining API keys as a standard secret type, with the same detection and blocking treatment.

**For Defense:** turn on push protection where developers commit from machines signed in to AI tools, and keep a revocation step behind the alert. Detection without revocation is a notification, not a control. Source: [GitHub changelog, December 26, 2026](https://github.blog/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/)

## SK hynix starts HBM4E production

SK hynix said on December 27 that it has started mass production of HBM4E, its next generation of high-bandwidth memory for AI accelerators. The first part is the eight-layer, 32 gigabyte stack, rated above 16 gigabits per second per pin, with more than 20 percent better power efficiency than HBM4 by the company's figures. The 12-layer, 48 gigabyte part has been sampling since June and follows in 2027. No customers, volumes, or prices were named, and the early units go to customers for qualification.

**For the AI industry:** memory supply still sets the pace of accelerator shipments into 2027, and qualification position now decides next year's orders.

**For Defense:** compute procurement timelines run through this qualification cycle. Plan capacity against named supply and delivery dates, not production announcements. Source: [SiliconANGLE on SK hynix HBM4E production](https://siliconangle.com/2026/12/27/sk-hynixs-next-gen-eight-layer-hbm4e-memory-chip-enters-mass-production/)

## From the research desk

Thinx-Tank internal research on agentic execution control has argued that the check belongs at the action boundary, outside the model, with a record a human can audit. This weekend fit that argument three ways. Singapore's attackers chained basic weaknesses at machine speed, and the defense the advisory prescribes is boundary work: remove exposure, rotate secrets, patch the edge. The frontier labs put a refusal boundary in front of cryptanalysis, outside the model's judgment about any single request. GitHub put a block in front of the commit, before the secret lands. In each case the control that held was the one outside the agent.

## What to watch

Watch whether China publishes the draft AI law text, whether the remaining Birch and Swinnerton-Dyer checks pass, and whether any lab opens a vetted cryptanalysis access path in January.
