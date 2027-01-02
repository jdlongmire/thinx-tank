---
title: "AI Weekly Roundup: December 28 to January 1, 2027"
date: 2027-01-02T07:01:09-05:00
tags: [agents, governance, security, control-plane]
description: "The week of December 28, 2026 to January 1, 2027 in AI, across four daily editions: a draft AI law in China, cryptanalysis closed by policy, safety complaints under oath, model code copied, distillation alleged, and chip controls moving into statute. In many of the week's most consequential stories, who was allowed to do what, and what record proved it, was the question."
hero: "img/posts/ai-weekly-roundup-2027-01-02/hero.png"
hero_alt: "Navy and amber hero graphic with a shield, a key and a sealed document, with bold text: AI Weekly Roundup, December 28 to January 1, 2027"
draft: false
---

{{< audio src="/audio/ai-weekly-roundup-2027-01-02.mp3" >}}

## Executive summary

- Four daily editions ran this week, Monday December 28 through Thursday December 31. There was no Friday edition on January 1, New Year's Day, so this roundup covers those four editions.
- One question connects many of them: who was allowed to do what, checked when, and with what evidence left behind. It was asked by a draft statute, by vendor policy, in sworn declarations, and after break-ins. Days below refer to the edition that carried each story, not always the day it happened.
- Monday put permission into a draft law and vendor policy at once. China sent an 81-article draft AI law to first review, and as of December 28 all three frontier labs refuse requests to break widely used cryptography, with no working exemption.
- Wednesday and Thursday showed the failure side. Google model code was copied using a vulnerability involving an employee credential, and distillation was alleged against SpaceX. One defense held: a source told Reuters that Anthropic foiled break-in attempts similar to those Google disclosed.
- The week closed with chip controls expected to move into statute around January 1 to 2, with future requirements reaching past shipments into remote cloud access and chip location.

## The through-line: permission, checked at the boundary

Across the four editions, many of the most consequential stories turned on permission or on the record behind it. Whether a state may tier AI systems by law and attach liability to unmet safety obligations. Whether requests to break widely used cryptography stay open to a customer of a frontier lab. Whether safety reviews happened, and whether anyone outside the vendor could see the record. Whether access to a testing environment, to another lab's models, or to advanced chips was authorized.

Model releases kept arriving, open weights included. They were not the fight. The fight was the layer around the model: the statute, the refusal, the sworn record, the authorization check, the license. In several of this week's stories, the control at issue sat outside the model. Some held, and at least one, the access path into Google's testing environment, did not.

## Monday, December 28: permission in a draft law and in vendor policy

The [December 28 edition](https://blog.thinxai.net/posts/ai-news-briefing-2026-12-28/) led with China submitting an 81-article draft Artificial Intelligence Law for a first review, covering tiered and classified governance, special provisions for critical AI, and legal liability for failure to meet safety obligations. The text is not public, critical AI is not defined, and no timetable was given, so the compliance cost is still unwritten. Google DeepMind joined Anthropic and OpenAI in refusing requests to break widely used cryptography on frontier models. Post-quantum migration, security reviews, textbook study, and proof generation stay allowed, and as of December 28 no lab offers a working exemption for cryptanalysis. Singapore said recent breaches used agentic offensive frameworks, particularly ARTEX, against basic weaknesses: exposed credentials, misconfiguration, and poorly secured internet-facing applications. Ant Group opened Ling-3.3-flash under the MIT license, GitHub began blocking Anthropic tokens at push by default where push protection is enabled, and SK hynix started HBM4E mass production for qualification units.

For the AI industry, a proposed foundational statute in China, if enacted, and the cryptanalysis refusal at every frontier lab both put permission in rules set above the individual request, and customers will meet the product filter first. For Defense, the critical AI definition is where dual-use models, data, and compute controls will land, and cryptographic review work needs a refusal path that routes to a human queue.

## Tuesday, December 29: the record goes under oath

The [December 29 edition](https://blog.thinxai.net/posts/ai-news-briefing-2026-12-29/) led with seven current or former researchers at OpenAI, Anthropic, and Meta filing sworn declarations alleging waived safety reviews and walked-back commitments. Reuters reported the declarations and could not independently verify them. OpenAI and Anthropic dispute the claims and Meta declined to comment. A four-state lawsuit seeks an injunction on more advanced models until an independent process establishes safety. Anthropic removed a hidden device check from Claude Desktop after outside developers decoded it; the test ran December 15 to 27 on fewer than 10 percent of personal accounts, and Anthropic conceded the code was broader than the test required. Tencent connected unmodified coding agents to a robot through five named interfaces. Separately, Tencent reports its trained Hy4-Hypa model raised average simulated dual-arm success from 34.0 to 64.7 percent across two benchmarks, with no real-robot results yet. An open decision model arrived under Apache 2.0, along with two open-weight video models carrying restrictive licenses.

For the AI industry, safety process is now a litigated record, not a blog post, and an undisclosed check on a customer's machine carries a trust cost. For Defense, independent process and disclosed inspection belong in the contract, because vendor self-reporting is exactly what is being disputed.

## Wednesday, December 30: identity is not authorization

The [December 30 edition](https://blog.thinxai.net/posts/ai-news-briefing-2026-12-30/) led with Google confirming that an attacker entered a standalone cloud testing environment on December 24 and 25 and copied code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon, using a vulnerability involving an employee credential. Google reported no signs of tampering or access to customer or training data, and had not said whether model weights were taken. The chief executives of Anthropic, Google, Meta, OpenAI, and SpaceX will testify together before the House Energy and Commerce Committee on February 9, with still no comprehensive federal AI law and no bill text. Entrust acquired PlainID, a runtime authorization platform securing more than 35 million identities, and AWS opened a preview that runs the Codex agent loop inside Bedrock while commands execute on customer compute under cloud identity roles. A December 29 review of federal records showed that the Pentagon's AI office committed $20 million to SpaceX in September, without competition, for a prototype that could reach $2.84 billion if all options are exercised.

For the AI industry, knowing who an agent or an employee is does not settle what either may do; authorization checked at action time is the product being bought. For Defense, a vulnerability involving an employee credential that opens a model testing environment is the practical risk, and prototype options of that size need a judging record before they are exercised.

## Thursday, December 31: training access, theft, and statute

The [December 31 edition](https://blog.thinxai.net/posts/ai-news-briefing-2026-12-31/) led with Reuters reporting that SpaceX engineers covertly used Anthropic Claude models to train Grok by distillation. After Anthropic complained, SpaceX and Tesla staff lost access and projects involving hundreds of workers were shut down. Separately, a source told Reuters that Anthropic detected and foiled break-in attempts similar to those Google disclosed on December 29, and found no impact to code, data, models, or weights. Ant Group open sourced LLaDA3.0-Air-Preview, a 124 billion parameter vision and language model under the MIT license, and Alibaba released Qwen-Image-3.5 and Qwen-Audio-4 as hosted services priced by the picture and by the minute. NRG signed a 15 year deal to supply about 1 gigawatt to an unnamed AI hyperscaler in Texas. As of the December 31 edition, the Export Controls Modernization Act was expected to become law without a signature around January 1 to 2, putting AI chip licensing into statute. Commerce rules on remote cloud access would be due within 60 days of enactment, and location verification would be required within a year for covered products shipped abroad.

For the AI industry, distillation turned a terms-of-service question into an enforcement action with projects shut down, and export controls in statute are harder to reverse than administrative policy. For Defense, the supply chain question widens from buying chips to proving where chips are and who can reach them remotely.

## The week's observation

Thinx-Tank internal research on governed agent execution finds that identity, permission checked at action time, and an audit record are control functions, not paperwork added after deployment. This week's stories are consistent with that finding, in our reading, beyond agents as well. A refusal boundary in front of cryptanalysis and a block in front of the commit in the Monday edition. Safety allegations made under oath and disputed by OpenAI and Anthropic, and a device check that was not disclosed to users until outside developers decoded it, in the Tuesday edition. A vulnerability involving an employee credential that opened a testing environment, and an identity vendor buying runtime authorization, in the Wednesday edition. Disputed training access, attempted break-ins, and chip controls reaching toward cloud access in the Thursday edition. In the examples above, the control in question sat outside the model, at the boundary where an action was allowed or denied. Systems that cannot answer who was allowed to do what, checked when, from their own records may have to answer it later, in public, under pressure.

## What to watch next week

Whether Anthropic or SpaceX answer the distillation report on the record, what Google eventually says was copied, whether China publishes the draft AI law text, and the exact enactment date plus first Commerce rules under the chip export law.
