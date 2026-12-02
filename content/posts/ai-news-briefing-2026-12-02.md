---
title: "AI News Briefing: December 2, 2026"
date: 2026-12-02T06:05:00-06:00
tags: [agents, governance, defense, open-source]
description: "Amazon released Ergo, its first open weight frontier model, with policy gating for agents. Anthropic's supply chain risk designation took effect and the fight moved to court, OpenAI put GPT-6 Cyber on Bedrock behind vetting, and the EU AI Act ban and marking rules took effect today."
hero: "img/posts/ai-news-briefing-2026-12-02/hero.png"
hero_alt: "Navy and amber hero graphic with bold text: AI News Briefing, December 2, 2026"
draft: false
---

{{< audio src="/audio/ai-audio-briefing-2026-12-02.mp3" >}}

## Executive summary

- Amazon released Ergo, its first open weight frontier model for coding and agent work, at one dollar per million input tokens on Bedrock, and added Greenlight, which gates agent actions with rules compiled from written policy, outside the model.
- Anthropic's supply chain risk designation took effect. The company sued the Defense Department and other agencies and asked for a temporary restraining order, and more than thirty OpenAI and Google researchers filed a supporting brief.
- OpenAI put GPT-6 Cyber on Amazon Bedrock behind Daybreak vetting, with up to 25 million dollars in AWS credits for essential services customers.
- Two EU AI Act changes took effect today: a ban on systems that generate non consensual intimate imagery or child abuse material, and machine readable marking for generative systems placed on the market before August.
- Cerebras and NVIDIA split inference across two kinds of silicon for agents, and DeepMind released CellGemma, an open cell response model that runs on one workstation graphics card.

## Amazon releases Ergo, its first open weight frontier model

[Amazon's December 1 announcement at re:Invent](https://www.pymnts.com/news/artificial-intelligence/2026/amazon-releases-open-weight-ergo-model-for-autonomous-business-tasks/) introduces Ergo, a mixture of experts model with 1.1 trillion total parameters and 55 billion active per token, built for software engineering and long, multi step agent tasks. The weights are downloadable under the Amazon Ergo Open-Weights License, free of charge, with run, fine tune, modify, and redistribute rights under an acceptable use policy. On Bedrock, Ergo costs one dollar per million input tokens and three dollars per million output tokens. The same keynote added AWS Greenlight, which compiles written policies into deterministic rules that gate agent actions outside the model, and a Bedrock Gateway with spending limits per user, group, or role.

What it means for the AI industry: a hyperscaler now sells frontier open weights at a price that resets the floor for self hosted coding agents. The control layer shipped in the same keynote is the other half of the story: policy and budgets enforced by the platform, not requested from the model.

What it means for Defense: downloadable weights plus policy gating outside the model fits controlled and disconnected networks, where a hosted model cannot go and the model cannot be its own referee.

Source: [PYMNTS, Amazon Releases Open-Weight Ergo Model for Autonomous Business Tasks](https://www.pymnts.com/news/artificial-intelligence/2026/amazon-releases-open-weight-ergo-model-for-autonomous-business-tasks/), published December 2, 2026, covering the December 1 announcement.

## Anthropic designation takes effect and the fight moves to court

[The December 2 digest at Bitdoze](https://www.bitdoze.com/news/2026-12-02/), citing WIRED and Anthropic's own statement, reports that the sanction limiting Anthropic's work with military contractors went into effect on December 1 after negotiations with the Pentagon fell apart. Anthropic sued the Defense Department and other federal agencies and is seeking a temporary restraining order to keep serving military partners while the case proceeds. Hours later, more than thirty employees of OpenAI and Google, including DeepMind chief scientist Jeff Dean, filed an amicus brief in their personal capacity. The brief argues that developer imposed red lines, no mass domestic surveillance and no autonomous lethal weapons, are the safeguards that prevent catastrophic misuse, and that blacklisting one lab chills professional debate across the industry.

What it means for the AI industry: vendor terms are no longer static contract language. A lab's use restrictions, a designation, and a court case now move together, and procurement teams have to price that in.

What it means for Defense: primes and subcontractors must certify where Claude sits in their workflows for department work. Vendor risk review just gained a live court case, and any program built on a single lab's model carries a new kind of supply risk.

Source: [Bitdoze, AI and Tech News Digest, December 2, 2026](https://www.bitdoze.com/news/2026-12-02/), item dated December 1, 2026.

## OpenAI puts GPT-6 Cyber on Bedrock behind Daybreak vetting

[OpenAI and Amazon announced on December 1](https://gptonline.ai/openai-gpt-6-cyber-amazon-bedrock/) that eligible AWS customers can use GPT-6 Cyber through Daybreak Red, the program for advanced authorized security testing, while GPT-6 Sol and GPT-6 Luna are available through Daybreak Blue for defensive work such as secure code review, malware analysis, and patch validation. GPT-6.2 Cyber is listed as coming soon. AWS Continuum, its code vulnerability service, is now integrated with Daybreak, so findings from Codex driven scans are scored against the customer's own environment before fixes come back. OpenAI is offering up to 25 million dollars in AWS credits, fifty thousand dollars per eligible essential services customer, expiring March 31, 2027.

What it means for the AI industry: offensive grade capability is sold as an access controlled product, not released as weights. Vetting is the product boundary.

What it means for Defense: expect the gated route to become the auditable default for penetration testing support in regulated environments, with eligibility records standing in for capability arguments.

Source: [GPTOnline, OpenAI Brings GPT-6 Cyber to Amazon Bedrock](https://gptonline.ai/openai-gpt-6-cyber-amazon-bedrock/), covering the December 1, 2026 announcement; primary sources listed there as About Amazon and OpenAI, both December 1, 2026.

## EU AI Act ban and marking rules take effect today

[Matheson's analysis](https://www.matheson.com/insights/the-eu-ai-act-new-prohibited-practices-and-transparency-deadline/) covers two changes that take effect today, December 2. Article 5 now bans AI systems that generate or manipulate non consensual intimate imagery of an identifiable person, and systems that generate child sexual abuse material. The ban reaches providers whose systems make such output a reasonably foreseeable and reproducible result without adequate safeguards, not only systems built for that purpose. Separately, providers of generative systems placed on the European market before August 2, 2026 reach their deadline today under Article 50(2): outputs must be marked in machine readable format and detectable as artificially generated. Breaches of the ban can bring fines up to 35 million euros or seven percent of worldwide annual turnover; marking breaches up to 15 million euros or three percent.

What it means for the AI industry: content marking is a shipping requirement in Europe as of this morning. Providers also have to show their safeguards work under foreseeable misuse, not just that a filter exists.

What it means for Defense: vendors selling into Europe carry the marking machinery anyway, which makes provenance features easier to demand in American contracts. Dual use suppliers now run one compliance line for both markets.

Source: [Matheson, The EU AI Act: new prohibited practices and transparency deadline](https://www.matheson.com/insights/the-eu-ai-act-new-prohibited-practices-and-transparency-deadline/), written for the December 2, 2026 effective date.

## Cerebras and NVIDIA split agentic inference across two architectures

[NVIDIA's December 1 press release](https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference) announces a multiyear collaboration with Cerebras. The first deployment pairs NVIDIA GB300 NVL72 racks for prompt processing with Cerebras CS-3 wafer scale systems for ultrafast token generation, coordinated by NVIDIA Dynamo. Splitting prompt processing from token generation is meant to give agents long context and low latency at better throughput per megawatt. The design ships in Cerebras Cloud this year, customer data center deployments have begun, and the 2027 roadmap extends it to Vera Rubin NVL72 and Cerebras CS-4 and CS-5 systems.

What it means for the AI industry: inference is disaggregating, and two rival architectures now ship inside one system. The orchestration layer, Dynamo, is where the two meet.

What it means for Defense: throughput per megawatt is the binding constraint in most government data centers and at deployed sites. A design that buys agent speed with power efficiency speaks directly to that limit.

Source: [NVIDIA Newsroom, Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference](https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference), dated December 1, 2026.

## DeepMind releases CellGemma, an open model of cell response

[DeepMind released CellGemma on December 1](https://www.marktechpost.com/2026/12/01/google-deepmind-cellgemma-open-model-cell-response/), an open foundation model that predicts how a human cell's gene activity shifts under a drug, a cytokine, a CRISPR edit, or a treatment drawn from patient tumor data. It is built on Gemma 4 E4B, has 4.5 billion effective parameters, was trained on more than 564 million cell states, and runs on a single workstation graphics card. The weights are out under Apache 2.0. In a project with the University of Pennsylvania, a virtual screen of more than one million simulations shortlisted drugs that raised the GPNMB protein on resistant thyroid cancer cells, and lab tests confirmed that pretreated cells were then eliminated by CAR T cells targeting that protein. The model card limits the model to research use, not patient care.

What it means for the AI industry: an open specialist model with wet lab confirmation sets a higher bar than benchmark claims alone. The result is a cell line proof of concept, and the reporting should stay at that size.

What it means for Defense: the direct read is limited today. The pattern matters for military medical research: small open models, local compute, and results a lab can check.

Source: [MarkTechPost, Google DeepMind Releases CellGemma](https://www.marktechpost.com/2026/12/01/google-deepmind-cellgemma-open-model-cell-response/), published December 2, 2026, covering the December 1 release.

## An observation from my own work

I have argued in my own work on agentic systems that policy belongs in a control plane outside the model: a policy broker and an execution broker that an agent cannot talk its way around, because a model that grades its own homework will eventually pass itself. Greenlight is that argument arriving as a hyperscaler product. Policies compiled into deterministic rules, enforced before an action runs, with budgets attached to an identity. When the platform vendors build the control layer, the buyer's question shifts from whether to govern agents to whose rules the governor runs, and whether those rules can be audited. That is the right question, and it is now a procurement question, not a research one.

## What to watch

The court's first ruling on Anthropic's restraining order request, and whether Europe's marking deadline produces visible enforcement in its first week.
