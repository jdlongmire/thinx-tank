---
title: "AI News Briefing: December 30, 2026"
date: 2026-12-30T06:03:09-06:00
tags: [agents, governance, security, defense]
description: "Google confirms Gemini 4 model code was copied through an employee credential, Congress calls five frontier chief executives to testify on February 9, Entrust buys runtime authorization for agents, AWS runs the Codex loop inside Bedrock, OpenBMB opens MiniCPM-o 5.5 weights, Oracle reportedly borrows to buy OpenAI chips, and a Pentagon no-bid SpaceX prototype could reach $2.84 billion."
hero: "img/posts/ai-news-briefing-2026-12-30/hero.png"
hero_alt: "Navy and amber hero graphic with a shield, a gavel and an agent icon, with bold text: AI News Briefing, December 30, 2026"
draft: false
---

{{< audio src="/audio/ai-audio-briefing-2026-12-30.mp3" >}}

## Executive summary

- Google confirmed on December 29 that an attacker entered a standalone cloud testing environment on December 24 and 25 and copied code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon, using a vulnerability involving an employee credential. Alphabet filed a material cybersecurity incident report. Google reports no signs of tampering or access to customer or training data, and has not said whether model weights were taken.
- The chief executives of Anthropic, Google, Meta, OpenAI, and SpaceX will testify together before the House Energy and Commerce Committee on February 9. There is still no comprehensive federal AI law and no bill text.
- Entrust acquired PlainID, a runtime authorization platform securing more than 35 million identities. AWS opened a preview that runs the Codex agent loop inside Bedrock while commands execute on customer compute under cloud identity roles.
- OpenBMB released MiniCPM-o 5.5 weights under Apache 2.0. Oracle reportedly arranged up to $15.7 billion in Broadcom financing to buy OpenAI Jalapeno chips. A Pentagon AI office no-bid SpaceX prototype committed $20 million and could reach $2.84 billion with options.

## Model code copied over Christmas

Google confirmed on December 29 that an attacker broke into a standalone cloud testing environment on December 24 and 25 and copied code from versions of two widely available models, Gemini 4 Hydrogen and Gemini 4 Carbon. Entry used a vulnerability involving an employee credential. Alphabet filed a Form 8-K under the material cybersecurity incident item the same day. Google says there are no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data, and it is working with law enforcement. It has not said how much code was taken or whether the files included model weights.

**For the AI industry:** model code is now a named material asset, and the testing environment is part of the attack surface, not a sandbox outside it.

**For Defense:** vendor model security belongs in source selection and contract terms. A copied model cannot be recalled, and the credential path is the control to audit. Source: [The Mac Observer on the Gemini 4 code theft](https://www.macobserver.com/news/google-confirms-hackers-stole-gemini-4-ai-code-in-christmas-cyberattack/)

## Five chief executives, one hearing room

Incoming House Energy and Commerce chairman Frank Pallone announced on December 29 that Dario Amodei, Sundar Pichai, Mark Zuckerberg, Sam Altman, and Elon Musk will testify on February 9, 2027. Pallone and current chairman Brett Guthrie said jointly on December 14 that they want a national AI law in 2027. There is no bill text yet, and Congress has passed no comprehensive AI legislation. Senator Bernie Sanders separately invited the same five, plus Microsoft chief executive Satya Nadella, to a Senate hearing with no date set.

**For the AI industry:** the stated goal is moving from voluntary commitments to enforceable guardrails, with the witnesses asked on the record which rules they will accept.

**For Defense:** a federal rule set could settle incident reporting, evaluation, and disclosure questions that programs now answer contract by contract. Source: [ITdaily on the February 9 hearing](https://itdaily.com/news/business/ai-regulation-hearing-us-congress/)

## Identity is not authorization

Entrust announced on December 29 that it has acquired PlainID, a runtime authorization vendor founded in 2014. PlainID secures more than 35 million identities and processes billions of authorization decisions a day across people, machines, and AI agents. Its platform enforces policy in real time with zero standing privileges at the point of execution. Entrust chief executive Tony Ball put the line plainly: identity establishes who an agent is, but authorization determines, moment by moment, what each agent is allowed to do. Terms were not disclosed, and the combined agentic trust layer is still in development.

**For the AI industry:** the agent control layer is consolidating into identity vendors with enterprise scale and existing customer contracts.

**For Defense:** runtime authorization is the shape accreditors will ask for when agents touch mission systems: scoped permission, checked at action time, with an audit record. Source: [PlainID on the Entrust acquisition](https://www.plainid.com/news/entrust-acquires-plainid-to-build-the-agentic-trust-layer/)

## The loop moves into the cloud, execution stays home

Amazon Web Services opened a preview of Bedrock Managed Agents for OpenAI, announced December 28. Bedrock runs the Codex agent loop and keeps session state, while commands and local tools run in an execution environment the customer supplies, reached by an outbound connection with no inbound ports open. Requests are signed with cloud identity roles instead of an OpenAI key, and the service refuses user and root credentials. Sessions persist, every step is stored for audit, and AWS warns that documents are untrusted input that can carry hidden instructions. There is no separate preview charge and no general availability date.

**For the AI industry:** the agent loop is where sessions, logs, and permissions accumulate, so hosting the loop is the commercial position, not just serving the model.

**For Defense:** the split is the point. Thinking in the cloud, execution inside the boundary, audit by default. That is an accreditable shape if the identity model holds. Source: [AI Insiders on Bedrock Managed Agents](https://aiinsiders.net/article/aws-now-runs-openais-codex-agent-loop-on-bedrock-in-preview)

## An open omni model with a clean license

OpenBMB released the weights of MiniCPM-o 5.5 on December 29 under the Apache 2.0 license for both weights and code. It is a mixture of experts model, about 35 billion parameters with roughly 3 billion active, that listens and watches while it speaks, reasons, and calls tools. OpenBMB claims leading scores among omni models under 100 billion parameters; all figures are maker reported. The local deployment guide recommends 32 gigabytes of memory on a Mac and says to disable tool calls on that machine, because a live tool session runs slower than real time.

**For the AI industry:** a permissive license with no territory exclusions is a clean open release, in contrast to recent restricted weight licenses.

**For Defense:** a conversational agent that can run locally is attractive for disconnected work, but the tool calling cost is the real specification, not the demo. Source: [Neural Brew on MiniCPM-o 5.5](https://neuralbrew.ai/en/articles/2026/12/openbmb-minicpm-o-5-5-open-weights-apache-local-deployment/)

## Vendor financing buys the chips

Reuters reported on December 29 that Oracle has arranged to borrow nearly $16 billion from Broadcom to purchase OpenAI custom Jalapeno inference chips, the first financing arrangement of its kind for OpenAI. Broadcom reportedly agreed to a loan of up to $15.7 billion, under which Oracle could own the chips outright and lease them back to OpenAI. Oracle disclosed a loan of that size in a filing this month without naming the supplier, and Broadcom disclosed a matching customer loan without naming the customer. Reuters could not verify the report, and none of the three companies confirmed it.

**For the AI industry:** chip supply now runs on vendor financing loops, where the supplier is also the creditor and the buyer may become the landlord.

**For Defense:** compute capacity tied to debt financed private deals is a supply chain fact to track in capacity planning, not a background detail. Source: [Reuters via KRRO on the Oracle chip financing](https://krro.com/2026/12/29/oracle-borrowing-up-to-16-billion-to-buy-openais-jalapeno-chips-the-information-reports/)

## A one-line description for a possible $2.84 billion

The Pentagon artificial intelligence office committed $20 million to SpaceX without competition for a prototype that could be worth $2.84 billion if all options are exercised, according to a December 29 review of federal records. The September agreement describes the work in one line as experimental purchases, under a law that allows skipping bidding for quantities needed for testing. Of 61 other transaction agreements the office signed from May 2024 to September 2026, five went ahead without competition, and SpaceX won two. The filing lists completion in April 2028, options through April 2031, and no statement of how success will be judged.

**For the AI industry:** large experimental awards are concentrating with a small set of suppliers, on descriptions too thin to evaluate from outside.

**For Defense:** experimental authority is a legitimate tool, but the evaluation criteria belong in the record before options multiply the money. Source: [Porch Herald on the Pentagon SpaceX award](https://www.porchherald.com/us-pentagon-spacex-ai-experimental-purchase/)

## One observation

Thinx-Tank internal research on agentic execution control has argued that identity alone is not a control, and that permission must be checked at the moment of action, outside the model, with a named owner and stop authority. Today's stories line up with that finding. A credential opened a model testing environment. An identity vendor bought runtime authorization because knowing who an agent is does not settle what it may do. And a cloud provider made role based access, with user and root credentials refused, the front door to its agent loop. The boundary is the product, whether the system is a frontier model, an enterprise agent, or a prototype contract.

**What to watch:** whether Google says if model weights were taken, whether bill text follows the February 9 hearing, and how the Pentagon judges the SpaceX experiment before exercising options.
