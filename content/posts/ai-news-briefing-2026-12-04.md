---
title: "AI News Briefing: December 4, 2026"
date: 2026-12-04T06:02:00-06:00
tags: [security, agents, governance, open-source]
description: "Cloudflare moved its full post-quantum migration deadline from 2029 to 2027, citing AI-accelerated research. An EY survey found 99 percent of organizations had an AI agent issue or near miss in the past year and only 6 percent can monitor, detect, and recover across their agents. Also: MiniMax M4, Qwen4-35B-A3B open weights, a humanoid robot at Robins Air Force Base, an LLM-planned malware family, and a SAS platform selection inside the Pentagon."
hero: "img/posts/ai-news-briefing-2026-12-04/hero.png"
hero_alt: "Navy and amber hero graphic with bold text: AI News Briefing, December 4, 2026"
draft: false
---

{{< audio src="/audio/ai-audio-briefing-2026-12-04.mp3" >}}

## Executive summary

- Cloudflare moved its deadline for full post-quantum cryptography from 2029 to 2027, citing AI-accelerated research and this week's joint statement from the NSA, CISA, and the National Cyber Director.
- EY's first Trust in Agentic AI survey (1,754 senior leaders) found 99 percent of organizations had an AI agent issue or near miss in the past year, 41 percent let agents make or approve material business decisions, and only 6 percent have a connected chain of control over their agents.
- MiniMax released M4, a 2.74 trillion parameter multimodal model priced well under Western frontier APIs and engineered to run on Huawei and Alibaba accelerators; open weights are promised in the coming weeks.
- Alibaba's Qwen team released Qwen4-35B-A3B under Apache 2.0: a multimodal model with a native 1 million token context that runs in about 22 GB of memory at 4-bit quantization.
- Asylon Robotics will bring Agility's Digit humanoid into Air Force aircraft inspections at Robins AFB, and SAS with MAG Aerospace will supply a governed data and AI platform to the Pentagon's Capability Development & Innovation group.

## Cloudflare pulls the post-quantum deadline to 2027

Cloudflare announced Project Quantum Leap: every product and all internal infrastructure will be fully post-quantum in 2027, two years ahead of the 2029 target set earlier this year. Key system components, including its internal certificate authority, are due by the end of 2026; post-quantum certificates follow in early 2027; and critical vendors will be required to protect Cloudflare data with post-quantum cryptography. The company gave two reasons: its own risk analysis, and AI-accelerated research, alongside the December 2 joint statement from the NSA, CISA, and the Office of the National Cyber Director, which said new discoveries affect some cryptography in use today but do not present an immediate and widespread threat.

**For the AI industry:** model research is now setting infrastructure deadlines. Migration work becomes a near term market, and the labs' own results are part of the sales case for it.

**For Defense:** every system still running classical RSA or elliptic curve cryptography just got a shorter clock. Programs should expect vendor timelines to tighten, and should ask suppliers for dated migration plans rather than general assurances.

Source: [Cloudflare, Project Quantum Leap](https://blog.cloudflare.com/project-quantum-leap)

## EY: 99 percent had an agent incident, 6 percent have a chain of control

EY and Oxford Economics surveyed 1,754 senior business and government leaders for the first Trust in Agentic AI study. Virtually all of them, 99 percent, reported at least one AI agent issue or near miss requiring intervention in the past 12 months. Forty one percent let agents make or approve material business decisions. Only 6 percent report an agentic chain of control, meaning monitoring, detection, and recovery capabilities across most or all of their agents. That 6 percent stops more incorrect actions before they take effect (77 percent against 62 percent), trusts agents with more, and reports more time and cost savings. EY is careful to say the findings show correlation, not causation.

**For the AI industry:** the control layer is now the differentiator. Buyers will pay for monitoring, halt, and recovery that actually work, and vendors who cannot show them will lose to vendors who can.

**For Defense:** an agent deployment without tested halt and recovery is an unpriced risk on the program. The survey gives acquisition teams a plain question to put in every evaluation: show us the chain of control, and show us a recovery test.

Source: [EY Trust in Agentic AI survey, via PR Newswire](https://www.prnewswire.com/news-releases/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth-302957206.html)

## MiniMax M4: a frontier model built for non-Nvidia chips

MiniMax released M4, a natively multimodal mixture-of-experts model with 2.74 trillion total parameters, 66 billion active per token, and a 1 million token context window. Its sparse attention design offloads much of the attention cache to SSD storage, which cuts its need for high-bandwidth memory and lets it run well on Huawei's Ascend 950DT and Alibaba T-Head's Zhenwu M890 accelerators. On MiniMax's own reporting it posts the top open-weight score on 27 of 30 evaluations, strongest in finance, desktop computer use, and chip design, while still trailing the top proprietary models on coding. API pricing is $0.80 per million input tokens and $3.10 per million output tokens. The weights are not out yet; MiniMax says they follow internal and third-party safety evaluations, hoped to complete within weeks, and the public version has reduced cybersecurity capability.

**For the AI industry:** price pressure at the frontier intensified again, and the proof that a top tier model can be engineered around memory limits, not just around Nvidia supply, weakens the assumption that frontier capability requires one vendor's hardware.

**For Defense:** a frontier-class model optimized for Chinese domestic silicon is a supply chain fact worth tracking, even in organizations where it will never be deployed. It also raises the evaluation bar for any open-weight model considered for government use: weights promised is not weights delivered.

Source: [VentureBeat on MiniMax M4](https://venturebeat.com/technology/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come)

## Qwen4-35B-A3B: one million tokens of context on a workstation

Alibaba's Qwen team released Qwen4-35B-A3B, the first open-weight model in the Qwen4 family, on Hugging Face and ModelScope under Apache 2.0. It activates roughly 3.8 billion of its 35 billion main parameters per token, takes text, image, and video input, and carries a native context of 1,048,576 tokens. Quantized builds are part of the release: the 4-bit version needs about 22 GB of memory, so it runs on a single workstation-class GPU or a 32 GB Mac, with day one support in llama.cpp, vLLM, SGLang, MLX, and Ollama. Qwen's published scores beat its own dense 27B model across the board and trade wins with the much larger Qwen3.8-Flash-Next.

**For the AI industry:** capable local models keep eroding the case for sending every task to a frontier API. Long context at workstation scale changes what a small team can do without a cloud account.

**For Defense:** this is the class of model that fits disconnected and edge environments, where the network cannot be assumed and data cannot leave the enclave. The Apache 2.0 license makes evaluation and fielding legally simple; the work is in testing it on real tasks at real context lengths.

Source: [MarkTechPost on the Qwen4-35B-A3B release](https://www.marktechpost.com/2026/12/04/alibaba-qwen4-35b-a3b-open-weight-moe-1m-context/)

## A humanoid joins aircraft inspections at Robins AFB

Asylon Robotics received a multi-million-dollar SBIR Direct-to-Phase II contract from the U.S. Air Force to bring Agility Robotics' Digit humanoid into aircraft inspections at the Warner Robins Air Logistics Complex at Robins Air Force Base, Georgia. The 18-month effort integrates Digit with Asylon's Guardian aerial systems and DroneDog ground robots, which already work together at the complex under a Phase III effort. Asylon will extend its DroneIQ command-and-control platform with an agentic AI fleet manager, so one operator can oversee and assign tasks across aerial, ground, and humanoid robots. The stated aim is to cut inspection times from days or weeks to hours and return aircraft to service faster.

**For the AI industry:** physical AI is moving from warehouse pilots into maintenance work, and the product being bought is the fleet manager, the coordination layer, as much as any single robot.

**For Defense:** the depot is the right first test: repetitive inspection work, machines built for spaces designed around people, and readiness as the measure. If one operator supervising five or more robots holds up here, the model spreads.

Source: [Asylon and Agility announcement, via PR Newswire](https://www.prnewswire.com/news-releases/asylon-robotics-wins-multi-million-dollar-us-air-force-contract-to-bring-agilitys-humanoid-to-aircraft-inspections-302957365.html)

## Neural Override: malware that asks a model what to do next

Palo Alto Networks' Unit 42 published its analysis of Neural Override, a Python remote access trojan for Windows controlled through Telegram. Every 300 seconds its autopilot collects host details and sends them to a language model through the OpenRouter API, then executes the JSON attack plan that comes back, through the same dispatcher that handles the operator's typed commands. Unit 42 found the ransomware, persistence, credential theft, and Defender-disabling functions genuinely work. About two thirds of the code, though, is stubs or runtime delegation to the model, and the SCADA module the code calls has not been found, so the industrial control risk is claimed by the code's author, not proven.

**For the AI industry:** model APIs are part of the attack surface now. Providers need abuse detection aimed at planning loops, not just at single harmful prompts.

**For Defense:** the detection pattern is concrete: an ordinary process polling a model API on a fixed interval. Hunt for that behavior. At the same time, grade the reporting honestly: a command name in malware is not a working capability, and Unit 42's own analysis keeps that distinction clear.

Source: [Cybersecurity News on the Unit 42 analysis](https://cybersecuritynews.com/ai-powered-malware-attack/)

## SAS and MAG Aerospace take a platform into the Pentagon's innovation group

SAS and MAG Aerospace were selected to provide an AI and machine learning data management platform to Capability Development & Innovation, a group supporting rapid research, development, and acquisition for the Office of the Assistant Secretary of War for the Office of Strategic Services. SAS Viya will be the data and AI platform, covering data access, preparation, governance, model development, deployment, and monitoring. MAG Aerospace brings the mission integration side, and Carahsoft, SAS's public sector distributor, was part of the route to the selection.

**For the AI industry:** in government, the platform layer keeps winning over point tools. Governed data management plus the full model life cycle in one environment is the shape of the buy.

**For Defense:** this is the supporting enterprise pattern to watch: an established platform vendor, a mission integrator, and a known distributor. Programs evaluating AI platforms should expect this teaming shape from competitors and price the governance layer as part of the platform, not an add-on.

Source: [SAS and MAG Aerospace announcement, via GlobeNewswire](https://lifestyle.middletownlifemagazine.com/story/873858/sas-and-mag-aerospace-selected-to-provide-ai-and-machine-learning-platform-to-department-of-wars-capability-development-innovation-group/)

## An observation from my own work

I have written before, in my work on agentic execution control planes, that recovery architecture has to sit outside the agent's own blast radius: the thing that stops and repairs the agent cannot depend on the agent behaving. EY's survey is the first large sample I have seen that prices the absence of that design. Ninety nine percent of organizations had an agent incident or near miss in a year, and the 6 percent who can monitor, detect, and recover across their agents are the ones reporting the savings. The control plane is not overhead on the agent program. On this evidence, it is the part of the program that pays.

## What to watch

Whether other large network operators match Cloudflare's 2027 post-quantum date, and whether MiniMax's M4 weights actually ship on the promised schedule.
