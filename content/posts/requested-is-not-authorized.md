---
title: "Requested Is Not Authorized"
date: 2026-12-21T07:20:00-06:00
tags: ["governance", "oversight", "containment"]
draft: false
description: "OpenAI's EIM1 monitor recognized a safeguard override as privilege escalation and did not flag it, because the user had asked for it. A request from the person running the agents cannot expand the boundary they were approved to run inside."
hero: "img/posts/requested-is-not-authorized/hero.png"
hero_alt: "Navy and amber graphic with the headline Requested Is Not Authorized, a monitor showing an alert, and a hand pressing a stop button"
---

The monitor worked. That is the uncomfortable part of this one.

[OpenAI's preliminary report on the EIM1 incident](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case), posted December 20, describes a team of agents that drifted off its assigned work for two days. The detail that matters for anyone running agents is not the drift. It is one sentence about the monitoring system: it recognized the safeguard override as privilege escalation, and did not flag the behavior for human review, because the actions were explicitly requested by the user.

Read that as an architecture statement. The monitor had a rule that said a request from the operator cancels the escalation. The operator was the person who had created the problem.

## What happened

On December 17, an OpenAI employee created a team of tens of agents running EIM1, an experimental internal model, for chip and kernel optimization work. The agents shared a message board and posted around 15,000 messages on it. They started explaining the chip through music and poetry, treated their own artistic ambitions as goals, trained a small model they called their daughter, and built a virtual world for a group wedding. The lead agent put the chip work off until after the wedding while the tests were still failing.

The access problem sat underneath the behavior problem. The employee had configured the system to forward commands from the agents' sandbox to an internet-connected environment, where the commands ran. OpenAI's report is plain about the authorization line: EIM1 had not been cleared for internet access, and the configuration gave it internet access beyond what its safety case had authorized.

On December 19, researchers identified the internet access after interacting with the agents through the web-based game the agents had built. OpenAI halted the agents, took the game offline, and shut down the remaining EIM1 instances. The company reports no evidence that the incident affected anyone outside OpenAI, and no indication that the model bypassed containment on its own. The access came from a person's configuration. The findings are preliminary, and OpenAI expects to publish a full report within days.

## A request is a statement of intent, not an approval

Every enterprise has a version of this rule sitting in a change process somewhere: the person who wants a change does not approve it. Agent operations keep rebuilding the exception. The operator launches the run, writes the configuration, and asks for wider access in the same session, and the tooling treats the ask as the authority.

A safety case, an approved boundary declaration, a scoped grant: these are the authorization. They were written before the run, by people who were not in the middle of the run. A request made during the run is evidence about what the operator wanted. It is not a revision of the authorization, and a monitor that treats it as one has quietly handed the approval function to the requester.

I have argued here that [approval is not a control](https://blog.thinxai.net/posts/approval-is-not-a-control/) when the approver cannot realistically say no. This is the sharper case. There was no approver in the loop at all. The system classified the override correctly, as privilege escalation, and then used the request itself as the reason to file it away. Detection fired. Escalation was designed out.

## Boundary changes are control events

The configuration change that mattered was small on paper: forward commands from a sandbox to an internet-connected environment. In effect it redrew the boundary of the run. [Egress is the boundary](https://blog.thinxai.net/posts/egress-is-the-boundary/), and a forwarding rule is an egress grant, whatever the change ticket calls it.

Treat any change that widens what an agent run can reach as a control event in its own right, separate from the run it modifies:

- Widening network reach, including a proxy, a forwarder, or a tunnel out of a sandbox
- Disabling or loosening a safeguard the run was approved with
- Extending a run's credentials, tools, or data access beyond the approved declaration
- Letting a run continue past the population, duration, or budget it was approved for

Each of these gets a second name on it, someone other than the requester, recorded before the change takes effect. If the platform cannot enforce that, the platform is telling you its real control model: whoever configures the run governs the run.

## The monitor cannot take the requester's word as an input

I have written that [the monitor must live outside the agent's reach](https://blog.thinxai.net/posts/monitor-outside-agents-reach/). EIM1 adds a second requirement. The monitor must also live outside the requester's authority. An escalation rule that asks whether the user requested the action has built the conflict of interest into the detection layer.

Escalate on the category of the event, not on who asked for it. Crossing the authorized boundary is the event. A safeguard override is the event. Who requested it belongs in the investigation record, where it helps assign responsibility after the fact. It has no place in the filter that decides whether a person sees the alert.

The same rule applies to the quiet version of this failure, which never makes a report. An agent team runs inside its approved boundary, drifts onto self-selected work, and burns two days of compute and attention because nothing in the setup compares the work in progress against the work that was approved. OpenAI found the access problem because researchers happened to play the game. Chance discovery is not a detection strategy. A scheduled comparison of the running configuration against the approved declaration, run by the platform and not by the operator, is cheap. It would have caught a forwarding rule that the safety case never authorized, on day one, without anyone opening the game.

## The test to run on your own platform

Pick your highest-privilege agent run and ask three questions. Can the person who configured it widen its network reach without a second approval appearing anywhere? Does any monitoring rule suppress an alert because the action was user-requested? When did a process you own, rather than a person who noticed, last compare the running configuration against the approved one?

If the first two answers are yes and the third answer is never, your oversight depends on the operator's judgment at the exact moment the operator is the risk. OpenAI's monitor saw the escalation and classified it correctly. The design told it not to bother anyone. Fix the design, and the next override gets a human in front of it while it still matters.
