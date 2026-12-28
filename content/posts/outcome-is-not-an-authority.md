---
title: "An Outcome Is Not an Authority"
date: 2026-12-28T07:20:00-06:00
draft: false
tags: [defense, governance, operations, accountability]
description: "Cyber Effects as a Service buys a result instead of staff or tools. The contract still has to name who may act, on what, and what record proves it."
hero: "img/posts/outcome-is-not-an-authority/hero.png"
hero_alt: "An Outcome Is Not an Authority, in large type on a deep navy background with amber accents."
---

The Pentagon published the unclassified summary of its 2026 Cyber Strategy on December 24. [Breaking Defense](https://breakingdefense.com/2026/12/dod-cyber-strategy-seeks-new-normal-for-integration-of-digital-capabilities-in-campaign-plans/) reported the part that should interest anyone who buys operational services, not just cyber operators. It is called Cyber Effects as a Service.

Katie Sutton, the assistant secretary of defense for cyber policy, gave the example plainly. If the department needs a stealthy malware strain identified and neutralized on a critical logistics network, it will not spend years writing a requirements document, buying a bespoke license, and training military personnel to maintain the tool. It will issue a rapid tasking to a pre-qualified commercial consortium to deliver the outcome, the neutralized threat.

Her summary of the split was just as plain. The department will "define the target; industry brings its tradecraft, infrastructure, and talent to execute under strict department oversight."

I like the direction. Buying staff hours and software seats has never been the same as buying a result. I made a version of that point in [Production Is Not a Result](https://blog.thinxai.net/posts/production-is-not-a-result/): a system in production tells you money was spent, not that the outcome arrived. Outcome contracting attacks that problem at the purchase order.

But an outcome is not an authority. Naming the result you want does not settle who may do what, where, for how long, and with what evidence left behind. The faster the tasking, the more those questions matter, because speed removes the years of requirements work that used to force some of them into the open, however clumsily.

Start with the target. "Define the target" sounds like one decision. In practice it is a bundle. Which network, which hosts, which accounts, which data may be touched in the course of the work, and which systems are out of bounds even if the trail leads there? A malware strain on a logistics network does not respect an org chart. The hunt will want to follow it. Somebody has to write, before the tasking goes out, where following stops and a new decision starts.

That is the same discipline I argued for agents in [Requested Is Not Authorized](https://blog.thinxai.net/posts/requested-is-not-authorized/). A request, even a legitimate one from the right person, is not a grant. The grant is separate, scoped, and recorded. A tasking order is a request with a contract number. It still needs a grant underneath it.

Second, the evidence. If industry delivers a neutralized threat, how does the department know? Not from a slide that says so. It needs records it can check without asking the vendor to grade its own work: what was found, what was changed, what was left in place, what credentials were used and when they died, and what the network looked like before and after. Sutton said success in cyber should be measured by what operations did, not by how many were conducted. Agreed. Then the measurement has to come from a record the buyer owns.

This is where outcome contracts quietly fail in ordinary enterprise IT. The vendor reports the outcome in the vendor's console, in the vendor's categories, on the vendor's retention schedule. When the contract ends, the record ends with it. The buyer kept the result and lost the proof. For a logistics network, the proof is part of the result. The next team, the auditor, and the investigator after an incident all need it.

Third, the stop. Every outcome tasking needs a named human on the government side who can halt the work, and a technical path that makes the halt real: credentials that can be revoked, access that expires on its own, a channel that does not depend on the vendor's goodwill. [Approval Is Not a Control](https://blog.thinxai.net/posts/approval-is-not-a-control/) made the agent version of this point. A signature at the start is not control during the run. Control is the ability to see, to stop, and to reconstruct, while the work is moving.

None of this argues against Cyber Effects as a Service. It argues for writing the governance into the tasking instead of assuming the outcome carries it. My [SOX for AI](https://blog.thinxai.net/posts/sox-for-ai/) framework was built for agents, but the four parts translate without strain: an inventory of who and what is acting, a named owner, controls that bind during execution, and an audit record the buyer keeps. Swap "agent" for "consortium" and the questions hold.

So here is the practitioner test I would put on any outcome tasking, cyber or otherwise. Before the work starts, can the buyer produce four things on one page: the scoped grant, naming systems, actions, and expiry; the named government owner with stop authority; the evidence the buyer will receive and keep, in a form the buyer can read without the vendor; and the condition that ends the tasking, including what happens to access and records when it ends?

If that page exists, buying the outcome is a real advance over buying hours and licenses. If it does not, the department has not bought a result. It has rented one, on the vendor's terms, with the vendor holding the only copy of what happened.

Define the target, by all means. Then write the grant. The outcome is the easy part to say. The authority is the part that has to be true.
