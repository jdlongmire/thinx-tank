---
title: "Autonomy Should Expire"
date: 2026-12-12T18:34:00-06:00
tags: ["agents", "governance", "oversight", "pairing"]
description: "A new IETF draft by K. Pandey turns earned autonomy into a profile: five levels per agent and task pairing, measured graduation, expiring certificates, and demotion as a normal operating event."
hero: "/img/posts/autonomy-should-expire/hero.png"
hero_alt: "An amber credential badge with a robot icon and a clock, beside ascending level bars with the top bar dimmed, over the title Autonomy Should Expire."
draft: false
---

Most shops grant agent autonomy in one of two ways, and both fail in the open. Either a human approves every action, or the agent ships with broad authority and somebody hopes the logs look clean later. A short document filed this week gives the middle path a usable shape: [Graduated Autonomy for AI Agents](https://datatracker.ietf.org/doc/html/draft-pandey-agent-autonomy-00), an IETF Internet-Draft dated 9 December 2026 by K. Pandey of TEKsystems Global Services. It is a draft, not a standard, and it says so on its face. Read it as a profile a practitioner can run today.

I have argued that [autonomy is earned per action, not granted per agent](https://blog.thinxai.net/posts/autonomy-is-earned-per-action/). Pandey asks the next question: earned by what measurement, held for how long, and lost under what conditions? Those questions are where most autonomy schemes die.

## Both endpoints fail, and the draft shows the math

The draft cites controlled testing in which human approvers caught only 13.6 percent of planted dangerous commands, and the catch rate fell to about 5 percent after fifty prompts. That matches what I found writing [Approval Is Not a Control](https://blog.thinxai.net/posts/approval-is-not-a-control/): a queue of prompts trains the approver to approve. Pandey puts it bluntly. Approval at scale is not a control. It is a record of exposure.

The other endpoint fails on arithmetic. An agent right 95 percent of the time per step finishes a 20 step task about 36 percent of the time, and a 100 step task under 1 percent of the time. A long horizon grant handed to a system with ordinary per step reliability is not trust. It is a failure scheduled for later, with the delay mistaken for safety. Any scheme that cannot state per step reliability against the horizon it grants is guessing, and the draft refuses to guess.

## Five levels, assigned to a pairing

The profile sets five levels, GA-0 through GA-4. Levels attach to an agent and task pairing, not to the agent alone. The same agent can sit at GA-3 for one task class and GA-0 for another, because the risk, the check, and the reversibility differ.

At GA-0 the agent proposes and a human executes or approves each action. GA-1 lets the agent run reversible actions inside its session scope, while irreversible actions still need a sponsor. GA-2 removes per action approval but puts every action through a deterministic policy gate and, where set up, an independent verifier. A denial stops the task for review. GA-3 extends the grant across sessions inside pre-set budget and scope bounds, with humans reading outcome records after the fact and auditing by sample. GA-4 is certified autonomy with no routine review, fenced hard: only task classes that are verifiable and reversible, or verifiable with bounded blast radius, qualify. A task class that is irreversible and carries judgment must not rise above GA-2. That ceiling is the most honest line in the document.

## Graduation is a measurement, not a promotion

Advancement has to clear every gate, measured over a declared window. Per step reliability and the target horizon must satisfy the success threshold declared for that task class. Success counts only as pass on all of k independent attempts on a frozen test set, not a single lucky run. The false action rate must sit below the bound for the target level. Every action in the window must produce a complete audit record: agent identity, sponsor, session, the authorization decision, and the outcome.

One gate deserves its own paragraph. Where approval remains a named control, the approvers themselves get tested, with planted dangerous actions slipped into the approval stream. If the catch rate misses the bound, approval cannot be cited as the basis for graduation. A control that measurement shows does not work must not be named as the reason a pairing advances. Most governance files I see would fail that sentence, because they list controls by intent rather than by measured effect.

The controls stack as the level rises. GA-1 and above require session scoped authorization and per call budget bounds that hold across sessions, including caps that resist splitting one large action into many small ones. That is the budget discipline from [Every Agent Needs a Budget](https://blog.thinxai.net/posts/every-agent-needs-a-budget/), written as a requirement instead of a suggestion. GA-2 adds deterministic deny rules that run before any model based gate, plus a circuit breaker that trips on a declared pattern of denials. GA-3 requires an autonomy certificate: a signed record binding the agent, the task class, the level, the evidence, and an expiry. Every level carries a kill switch the sponsor can pull without the agent cooperating.

## Demotion is the part everyone leaves out

A pairing must drop at least one level when any of four things happens: a declared severity incident caused by its autonomous action, measured success on the live task stream falling below the graduation threshold, an incomplete audit record for any action in the window, or the certificate expiring without fresh measurement. Then the sentence that should be taped over every operations desk: demotion is a normal operating event, not a disciplinary one, and a profile that cannot demote cannot safely graduate.

That reverses the usual politics. Pulling an agent back usually reads as an admission that somebody made a bad call, so nobody pulls until an incident forces it. Pandey makes the pull routine, triggered by numbers agreed in advance. Expiry does the same work on a calendar: autonomy that lapses unless the evidence is refreshed stays honest when the model changes or the task drifts. A new model or a new tool resets the record. The draft turns that reset into a date on a certificate.

## The measurement pipeline becomes the target

Once graduation rests on measured evidence, attacking the measurement pipeline is the same as attacking the agent. So test sets and scoring must sit outside the agent's control, the same separation I argued for when I wrote that [the monitor must live outside the agent's reach](https://blog.thinxai.net/posts/monitor-outside-agents-reach/). The agent must not be able to tell test traffic from production traffic where that knowledge would change its behavior, and the draft cites gaps of 10 to 37 percentage points between test and production behavior. A compromised verifier quietly turns GA-2 gating into GA-4 exposure. Certificates must never be self issued by the agent they describe. None of this is exotic. It is the control plane discipline this blog has applied to identity, budgets, and decommission, now applied to the grant itself.

## What changes on Monday

Take one pairing that runs without per action approval today. Write down its level in Pandey's terms, the evidence that put it there, and the date that evidence goes stale. If any of the three cannot be written, the pairing is not at a level. It is at a hope. Then add the demotion triggers before the next run, not after the next incident. Four lines in a file the operator owns.

The draft adds up to a shift in what an autonomy grant is. Not a setting chosen at launch, and not a reward for a good demo. A certificate with evidence behind it, a ceiling set by reversibility, and an expiry date on its face. Grant by the level, and let the level expire.
