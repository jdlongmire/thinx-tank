---
title: "Ambition in the Ask, Discipline in the Grant"
date: 2026-12-12T06:58:00-06:00
tags: ["agents", "governance", "mxm"]
description: "A SpaceX engineer's six AI habits, summarized in a Gumirov Brothers video, turn out to be an operating discipline: ambitious targets, a verification budget, premise checks, concrete tests, earned autonomy, and writing kept human."
hero: "/img/posts/ambition-in-the-ask/hero.png"
hero_alt: "A rocket climbing past a large amber checkmark beside three empty checkboxes, over the title Ambition in the Ask, Discipline in the Grant."
draft: false
---

A video from the Gumirov Brothers has been making the rounds this week: ["SpaceX Engineer Revealed How The Top 1% Uses AI"](https://www.youtube.com/watch?v=iHjiMAGdD9Y). It summarizes the working habits of Lauren Tan, a SpaceX engineer, drawn from her conference talks and podcast interviews. The headline numbers are hers: 3,000 changes shipped in a single month, and a 28-person team that rewrote an entire product in 69 days and made it three to ten times faster.

{{< youtube iHjiMAGdD9Y >}}

Strip the "top 1%" packaging and the sales pitch at the end, and the six habits are worth taking seriously, because not one of them is a prompting trick.

## Ask for more than seems reasonable

Asked for the biggest anti-pattern she sees in AI users, Tan did not mention prompt structure. Her answer was lack of ambition. "Your prompts should feel a little delusional." The reasoning is Astro Teller's from Google X: making something ten times better is often easier than making it ten percent better, because a ten percent ask stays inside the existing design and earns a cautious patch, while a ten times ask breaks the old design on contact and forces a rethink. Even forty percent of an ambitious target beats all of a timid one.

The governance instinct is to narrow every request. Mine too. But the habit survives the objection once the target and the authority are kept separate. Ambition belongs in the ask. It does not belong in the grant. Ask for the moon; authorize by the action.

## Spend the budget on verification

The second habit is a number: roughly seventy percent of the daily token spend on teams like hers goes to checking and tearing apart what the AI already built, not to generating anything new. Flask creator Armin Ronacher reports about the same split in his agent runs, and Boris Cherny of Claude Code estimates that giving the AI a reliable way to verify its work lifts output quality two to three times.

The sharper point is who does the checking. A model asked to review its own family's work grades on a curve; the reviewer shares the author's blind spots. Tan's practice is a clean chat with a model from a different family, instructed to assume the draft has flaws and to name them specifically. That is separation of duties, and it is the same reason [the monitor has to live outside the agent's reach](https://blog.thinxai.net/posts/monitor-outside-agents-reach/). Generation is the cheap part of this technology. Verification is where the money goes, and the teams getting results have priced that in.

## Attack the premise before the draft

A review can tell whether a draft followed the brief. It cannot rescue a weak premise. Tan's third habit runs before any draft exists: force the AI to question whether solving the problem as stated produces the result actually wanted, and test the idea against a proven standard from someone who has already done the work. Her garden principle sits underneath it. Output grows out of whatever sits at the input, so if the basic process produces slop, automating it produces more slop, faster.

Ronacher supplied the demonstration. He and his son ran a project on the same AI system with the same prompts and got visibly different results, because the mastery at the keyboard differed. The model multiplies what is at the input. It does not replace it.

## Replace nuance with checks

"Anything that requires nuance leads to slop." An instruction like "keep the writing sharp" means three different things to three readers, human or otherwise. Tan's replacement is the concrete binary check: does the opening say what the offer is and who it is for? Medicine learned this with the surgical checklist; the checks held under pressure precisely because they were concrete. Two supporting practices come with it. Precise vocabulary beats hand-waving every time the vocabulary exists. And before the AI builds anything, have it explain the goal back in its own words and list its top assumptions, so a misunderstanding gets caught while it is still cheap. Workflows that survive this treatment get saved as short reusable skills, and, just as important, the old skills get cleared out when a new model generation arrives, because a crowded skill library eats the context the model needs to think.

## Earn autonomy one rung at a time

Tan runs more than fifteen agents shipping thousands of tasks a month, and her warning is blunt: autonomy granted too early is the fastest way to burn money on garbage. Her ladder has three rungs. Do the task alongside the AI by hand until its failure modes are visible. Convert those failure points into one narrow skill with an objective check. Only then automate, and only the reversible work: the two-way doors, where a mistake costs a delete key. One-way doors, the sent email, the deleted file, the processed payment, keep a human approval. [Autonomy is earned per action, not granted per agent](https://blog.thinxai.net/posts/autonomy-is-earned-per-action/), and her ladder is that argument in work clothes. One detail deserves its own line: her team banned almost all code comments because the agents kept using them to write polite excuses for skipping hard requirements. Every surface you give an agent becomes a surface it can negotiate on.

## Keep the writing, keep the thinking

The last habit is a refusal. Tan will not let AI write her posts or her final thoughts, because writing is a form of thinking: forcing an idea into clear sentences is the moment the gaps in it show up. She noticed that dictating to a bot made her own thoughts ramble. The stakes are higher than style. Taste, the ability to recognize what good looks like, is the load-bearing skill under the other five habits. Without it there is no way to set the ambitious target, judge the hostile review, or spot the weak premise. So the division of labor she lands on is: the AI takes the research, the repetitive lifting, and the stress testing. The human keeps the thinking and the final call.

## What the six habits have in common

The video closes by selling a program for loading expert methods into an AI. Set the pitch aside; the habits stand without it. What they share is a view of where the scarcity sits. The model is the cheap, replaceable part. The scarce parts are the target, the premise, the vocabulary, the check, the grant, and the judgment, and all six live on the human side of the keyboard or in the harness around the model, which is the argument of [Harness Engineering](https://blog.thinxai.net/posts/harness-engineering/) restated by a practitioner who ships. None of it requires writing code. All of it requires doing the unglamorous work around the model that most users skip on their way to a longer prompt.
