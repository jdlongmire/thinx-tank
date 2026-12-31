---
title: "AI News Briefing: December 31, 2026"
date: 2026-12-31T06:00:00-06:00
tags: [governance, security, defense, open-source]
description: "SpaceX reportedly used Claude to train Grok until Anthropic cut access, Anthropic foiled break-in attempts as Google disclosed Gemini code theft, Ant open sourced a 124 billion parameter vision model, Alibaba shipped cheap image and voice models, NRG signed a Texas power deal for an AI hyperscaler, and the chip export law nears enactment."
hero: "img/posts/ai-news-briefing-2026-12-31/hero.png"
hero_alt: "Navy and amber hero graphic with a shield, a microchip and a power plant icon, with bold text: AI News Briefing, December 31, 2026"
draft: false
---

{{< audio src="/audio/ai-audio-briefing-2026-12-31.mp3" >}}

## Executive summary

- Reuters reported December 30 that SpaceX engineers covertly used Anthropic Claude models to train Grok by distillation. After Anthropic complained, SpaceX and Tesla staff lost access and projects involving hundreds of workers were shut down.
- Anthropic detected and foiled break-in attempts around the same time Google disclosed Gemini 4 model code was copied on December 24 and 25. Anthropic reports no impact to code, data, models, or weights.
- Ant Group open sourced LLaDA3.0-Air-Preview, a 124 billion parameter vision and language model under the MIT license, with a maker stated 3.27 times decoding speedup. Alibaba released Qwen-Image-3.5 and the Qwen-Audio-4 family as hosted services priced by the picture and by the minute.
- NRG signed a 15 year deal to supply about 1 gigawatt to an unnamed AI hyperscaler in Texas, backed by a planned $3.2 billion gas plant. The Export Controls Modernization Act is expected to become law without a signature in the first days of January, putting AI chip licensing into statute.

## Distillation is now an enforcement problem

Reuters reported on December 30 that engineers at SpaceX covertly used Anthropic models to train Grok, relying on distillation, where one model learns from another model's answers. The practice is prohibited by Anthropic's terms, as it is at most labs. After senior Anthropic leaders complained, SpaceX and Tesla staff were told access was disabled effective immediately, and projects involving hundreds of workers training Grok on Anthropic's AI were shut down. Neither company immediately answered Reuters. The dispute sits next to a large commercial relationship: Anthropic has a deal to use SpaceX computing capacity in Memphis and could pay up to $120.5 billion through 2029 under agreements in its filings.

**For the AI industry:** rivals now rent each other computing capacity while competing on models, so terms of service need detection and enforcement behind them, not just contract language.

**For Defense:** provenance is a deliverable. A model offered to a program needs a clean account of what trained it, or the government inherits a licensing and security dispute inside the product. Source: [Reuters on SpaceX using Anthropic AI to train Grok](https://www.reuters.com/business/media-telecom/spacex-covertly-used-anthropic-ai-train-grok-new-york-times-reports-2026-12-30/)

## Model theft is a named security category

Anthropic detected and foiled attempts to break into its systems similar to those Google disclosed on December 29, a source told Reuters on December 30. Anthropic found no indication anything was stolen and no impact to source code, customer and employee data, models, or model weights. Google had said an attacker stole software code from Gemini 4 Hydrogen and Gemini 4 Carbon on December 24 and 25, and that it was aware of attempts against other AI companies. Reuters could not establish whether the same actor was responsible. Mistral had disclosed a security incident affecting its testing environments two days before Google's disclosure.

**For the AI industry:** model code and weights are now disclosed material assets, and testing environments are part of the attack surface, not a sandbox outside it.

**For Defense:** vendor security evidence should cover credentials, test systems, and model storage, not only the production service named in a contract. Source: [Reuters on Anthropic foiling hacking attempts](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/)

## Open weights with a speed claim to test

Ant Group's inclusionAI team open sourced LLaDA3.0-Air-Preview on December 30. It is a vision and language model built on Ling-3.2-Air, with 124 billion total parameters and 5.5 billion active per token, and a native context of 262,144 tokens. The weights are MIT licensed and ungated, about 233 gibibytes. The technical claim is Self-Spec decoding: block diffusion drafts tokens in parallel, then the same model's normal path verifies them, with no separate draft model. Ant reports speedups of 3.27 times generally and 2.44 times for agentic work. Those figures are maker stated, measured in a single request preset, with speed and quality in separate runs, and the model carries a preview label.

**For the AI industry:** if faster decoding survives real multi user serving, cost per answer falls sharply, and open weights keep pressing on hosted pricing.

**For Defense:** a permissive license helps evaluation in controlled environments, but preview status and a specialized serving stack make this a test candidate, not a fielding decision. Source: [AI Agent Update on LLaDA3.0-Air-Preview](https://aiagentupdate.com/post/ant-group-llada3-air-preview-open-weights-2026-12-31)

## Image and voice, priced by the unit

Alibaba listed Qwen-Image-3.5 and four Qwen-Audio-4 models under December 30. The image model generates and edits pictures, accepts up to 10 reference images, supports region selection and masking, produces transparent backgrounds, and claims pixel level consistency through more than 100 rounds of iterative editing. International pricing lists $0.008 per input image, $0.012 per 1K output image, and $0.024 per 2K output image. The audio family covers recorded and streaming transcription with speaker labels, speech synthesis with separate control of timbre and style, and a full duplex voice model that listens while it speaks. These are hosted services; no open weights were announced.

**For the AI industry:** media generation is becoming a unit priced utility, and the comparison shifts to cost per finished asset, including every editing round.

**For Defense:** the governing questions are data handling and consent: where images, voices, and transcripts are processed, who can reach stored transcripts, and what controls govern voice cloning. Source: [IHA Cloud on the Qwen image and audio releases](https://ihacloud.co/blog/ai-model-news-31-december-2026)

## Power signed years ahead of the building

NRG Energy signed a 15 year power purchase agreement on December 30 to supply about 1 gigawatt to an unnamed investment grade cloud and AI hyperscaler in Texas. NRG plans to develop, own, and operate a co-located 1.2 gigawatt natural gas plant near Donie, Texas, an investment of about $3.2 billion, with the excess 200 megawatts available to the ERCOT grid. The first unit is expected in late 2029 and full contracted capacity in early 2030. It is the first project under NRG's Bring Your Own Power strategy, and NRG is in talks with the same customer for another 2.4 gigawatts at a second Texas site.

**For the AI industry:** power is now contracted years before a data center opens, and bringing dedicated generation is becoming the entry ticket for large loads.

**For Defense:** installation energy planning competes with hyperscaler timelines for turbines, construction labor, and grid studies. Timing is a capability. Source: [Reuters on the NRG Texas gas plant deal](https://www.reuters.com/business/energy/nrg-invest-32-billion-texas-gas-plant-ai-data-center-deal-2026-12-30/)

## Chip controls move into statute

The Export Controls Modernization Act of 2026 passed the Senate by unanimous consent on December 20 and the House 331 to 0 on December 21, and was presented to the president the same day. The president said December 27 he will let it become law without signing it. Counting ten days, Sundays excepted, the tenth day is January 1, 2027, and past practice dates unsigned laws to the following day, so enactment is expected around January 1 to 2. The act requires licenses for covered data center AI chips sent to countries of concern, orders denial for the top restricted tier in specified cases, bars general licenses, and raises the civil penalty base from $300,000 to $1,200,000 per violation. Commerce rules on remote cloud access are due within 60 days of enactment, and chip security mechanisms that verify location are required within a year for covered products shipped abroad.

**For the AI industry:** export controls move from administrative policy into statute, which is harder to reverse, and compliance now reaches cloud access and chip location, not just shipments.

**For Defense:** the supply chain question widens from buying chips to proving where chips are, who can reach them remotely, and whether servicing equipment in countries of concern remains lawful. Source: [Basis Point Blog on the chip export law](https://basispointblog.com/posts/2026-12-29-chip-export-controls-january-2027/)

## A note from internal research

Thinx-Tank internal research on governed agent execution finds that identity, permission checked at action time, and an audit record are control functions, not paperwork added after deployment. The pattern holds beyond agents. Disputed training access, attempted model theft, and chip controls reaching into cloud access are the same question at three layers: who was allowed to do what, checked when, with what evidence left behind. Systems that cannot answer that question from their own records will answer it later, in public, under pressure.

## What to watch

Whether Anthropic or SpaceX answer the distillation report on the record, what Google eventually says was copied, and the exact enactment date plus first Commerce rules under the chip export law.
