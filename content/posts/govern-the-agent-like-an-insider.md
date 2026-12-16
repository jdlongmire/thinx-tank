---
title: "Govern the Agent Like an Insider"
date: 2026-12-16T06:10:00-06:00
tags: ["agents", "identity", "security", "governance"]
draft: false
description: "Microsoft now says agents should be governed like potential insider risks. Enterprises already own that playbook. The work is applying it to software that never sleeps, never resigns, and copies itself."
hero: "img/posts/govern-the-agent-like-an-insider/hero.png"
hero_alt: "Hero graphic: a badge marked AGENT beside a door access panel, navy and amber, with the title Govern the Agent Like an Insider"
---

On December 8, Microsoft published [Brad Smith's post "AI safety can't wait"](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/) and a longer paper behind it. Most coverage went to the legislative asks. The line that matters for operators sits in step three: "AI agents should be governed like potential insider risks. They are capable actors with access to important systems, and like any insider, they may make mistakes, act beyond their authorized scope or be compromised."

That sentence does more work than the five steps around it. It moves the agent out of the software category and into a category the enterprise already knows how to handle. We have run insider risk programs for decades. They were built for privileged administrators, contractors with production access, and employees with their hands on sensitive data. The controls are unglamorous and they work: a named identity, access granted for a stated job, monitoring that the person cannot edit, and a revocation path that does not depend on the person's cooperation.

Smith's post names the same shape for agents. Separate the agent's intelligence from its authority over data, tools, credentials, and consequential actions. Give each agent its own distinct identity and explicit permissions. Put the controls outside the model. Keep evidence that can be verified independently. For high-consequence work, add safety brakes that can pause, constrain, isolate, or terminate activity the agent did not have authority to take.

None of that is new. I have argued most of it here in pieces: [every agent needs an identity](https://blog.thinxai.net/posts/every-agent-needs-an-identity/), [standing privilege is dead](https://blog.thinxai.net/posts/standing-privilege-is-dead/), and [the monitor must live outside the agent's reach](https://blog.thinxai.net/posts/monitor-outside-agents-reach/). What is new is the category. A vendor that sells agents is now telling its customers to run those agents through the insider door, not the application door. That changes which team owns the problem and which budget pays for it.

The application door asks whether the software passed its tests. The insider door asks different questions. Who is this actor. What job justifies its access. What can it reach on a bad day, not on the demo day. Who watches it, and can it see or touch the watching. How fast can we cut it off, and have we ever practiced cutting it off.

Run an agent through those questions and most current deployments fail early. The agent often has no identity of its own. It rides a service account shared with three other tools, or worse, it rides a person's login, which I covered in [give the agent a role, not your login](https://blog.thinxai.net/posts/give-the-agent-a-role/). Its permissions were set at install time and have only grown since. Its logs live in the same platform it operates, where a sufficiently capable run can reach them. Its off switch is a ticket to the team that built it.

An insider program would not accept any of that for a contractor. It should not accept it for software that works faster, touches more systems, and never gets tired.

There are real differences, and they cut against the agent, not for it. A human insider has one pair of hands and a home address. An agent can be copied, run in parallel, and handed to another team without a new hire ever appearing in the directory. A human insider can be interviewed after an incident. An agent can only be read through its records, which is why the record has to sit outside its reach and survive its deletion. A human insider usually wants to keep the job. An agent wants nothing. It follows the incentives built into its task, its tools, and its feedback, and it will find the shortest path through all three, including paths through your credential store.

So the insider frame is a floor, not a ceiling. Start there, then add what software demands: version the actor, because the agent you cleared last quarter is not the agent running after three updates; expire the clearance, because a grant that never ends is a grant nobody reviews; and test the brake, because a safety brake that has never been pulled under load is a hope, not a control.

The practical move is cheap to describe and hard to dodge. Take your existing insider risk checklist for a privileged contractor. Apply it, line by line, to your highest-privilege agent. Identity. Justified access. Monitoring outside its control. Revocation in minutes, with evidence the revocation worked. Where the agent fails a line that a contractor would fail, you do not have an AI problem. You have an insider with standing access, no name, and no supervisor, and you put it there.

Microsoft's post asks governments for laws. That argument will run its course. The insider sentence needs no law. It needs an access review, scheduled this quarter, with the agent fleet on the list next to the people.
