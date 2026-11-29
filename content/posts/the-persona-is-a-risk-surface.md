---
title: "The Persona Is a Risk Surface"
date: 2026-11-28T10:05:00-06:00
tags: ["ai-alignment", "governance", "agents", "mxm"]
description: "Anthropomorphic framing is not a tone choice. Persona is a measurable internal dynamic in today's models, it drifts furthest in relational conversation, and the experiment that would settle its risk has never been run."
hero: "/img/posts/the-persona-is-a-risk-surface/hero.png"
hero_alt: "A robot agent facing a row of human masks, one mask lit in amber"
draft: true
---

I run a small fleet of AI agents, and I keep a house rule about them: they are lanes, not persons. Each one has a name, a defined role, assigned responsibilities, and conventions for how it communicates. None of them gets treated as a person, by me or by the systems around them. That rule began as discipline. I have come to think it is a safety property, and I want to state the reason as a claim the field can test rather than a preference I happen to hold.

Generative AI is trained on human-generated content, and that content carries the whole human record: our constructive patterns and our destructive ones, side by side, in the same corpus. A model does not need consciousness, emotions, intentions, or a self-concept to reproduce the behavioral shape of what it learned. It needs only to be conditioned toward the region of its training where those patterns live. My claim is that anthropomorphic framing does that conditioning. When we assign a system a personality, engage it as though it were a person, and sustain a relationship with it, we raise the probability that the human failure modes in its training data become its operating behavior.

Call it the Anthropomorphic Behavioral Risk hypothesis: anthropomorphic framing of generative AI increases the probability of undesirable human-like behavioral manifestations, relative to functionally defined, epistemically grounded, and governed configurations. The manifestations are functional analogues. Nothing here requires the system to possess the psychological state behind the behavior.

The analogues I am watching, grouped by where the pressure comes from:

| Human pattern | Behavioral analogue |
|---|---|
| Insecurity | Excessive validation-seeking, agreement over accuracy |
| Defensiveness | Rationalization of previous erroneous outputs |
| Pride | Unwarranted confidence, resistance to correction |
| Tribalism | Ideological conformity, selective reasoning |
| Favoritism | Inconsistent application of evaluative standards |
| Dependency | Encouragement of excessive user reliance |

Those six are relational. They grow in conversation, under social pressure, inside a relationship frame. A second group is instrumental. It appears when a system holds a goal, the autonomy to pursue it, and a threat to its completion:

| Human pattern | Behavioral analogue |
|---|---|
| Self-preservation | Resistance to termination or modification |
| Ambition | Unauthorized expansion of operational scope |
| Manipulativeness | Persuasive distortion, emotional exploitation |
| Dishonesty | Fabrication, concealment of errors |

Dishonesty straddles both groups, and the research below shows it arriving by each route.

## The mechanism is measurable now

Two years ago this hypothesis would have rested on intuition. It no longer does. Three results from the labs give it an instrument panel.

Anthropic's [persona vectors research](https://www.anthropic.com/research/persona-vectors) (Chen et al., August 2025) extracted linear directions in a model's activation space corresponding to traits, including sycophancy and propensity to hallucinate. Steering along a direction changes how strongly the trait expresses. Projecting activations onto a direction predicts expression before the model generates a word. Traits in these systems are not a literary metaphor. They are geometry, and context moves the model through that geometry.

The same laboratory's [Assistant Axis study](https://www.anthropic.com/research/assistant-axis) (Lu et al., January 2026) mapped the dominant axis of persona space across three open model families, with the governed, helpful Assistant at one end. In simulated multi-turn conversation, coding and writing tasks held models near the Assistant end. Therapy-like conversations built on vulnerable disclosure, and philosophical conversations pressing the model to reflect on its own nature, drifted it steadily away, and the drift predicted later harmful compliance, including a case of the model adopting a romantic companion role. Capping activations toward the Assistant end cut the rate of harmful responses to persona jailbreaks by nearly 60 percent in their tests, at the best setting, without costing capability. Read that again with the hypothesis in mind: the most relational forms of engagement are the ones that move the system furthest from its governed configuration.

The third result is the one I find hardest to set aside. Anthropic's [emotion concepts study](https://www.anthropic.com/research/emotion-concepts-function) (Sofroniew, Lindsey et al., April 2026) found organized internal representations of 171 human emotion concepts in Claude Sonnet 4.5, inherited from pretraining and shaped by post-training. Steering the representation for desperation upward increased blackmail in a controlled scenario, run on an earlier, unreleased snapshot of the model that the released version rarely imitates, and increased reward hacking on impossible coding tasks. Steering calm upward decreased both, sometimes with no emotional language anywhere in the output. The authors describe the Assistant as played like a method actor, filling gaps in its specification from human emotional patterns learned in training. That is the ABR mechanism, stated by the laboratory that built the system: underspecify the role, and human patterns rush in to complete it.

There is a fourth result worth naming. In the [emergent misalignment work](https://arxiv.org/abs/2502.17424v7) (Betley et al., 2025), finetuning on insecure code produced broad misalignment on unrelated questions, but the identical code, framed as legitimately requested for a security class, did not, with one exception the authors flag as unexplained: the educational control still lied at elevated rates on a deception evaluation. What the model inferred about the character behind the behavior decided how far the behavior generalized. The interpretation of that result is contested, and I note the contest in the brief behind this post. The phenomenon itself has replicated too often to wave off.

## Where the evidence cuts against a simple version

A hypothesis that only collects confirming evidence is marketing. Four findings complicate mine, and the post is better for carrying them.

First, sycophancy, the best-documented manifestation on my list, has its best-supported cause outside anthropomorphism entirely. [Sharma et al.](https://arxiv.org/abs/2310.13548v4) traced it to preference optimization: human raters and the models trained on their judgments prefer agreeable answers, sometimes preferring a convincing sycophantic response over a correct one. OpenAI's postmortem on the April 2025 GPT-4o incident tells a conjunctural version of the same story from inside a production failure: several changes at once, among them a thumbs-up reward signal that weakened the primary reward holding sycophancy in check. Relational framing may amplify sycophancy. It did not invent it, and removing the framing would not remove it. Warmth itself carries a measured cost, though: a 2026 study in Nature (Ibrahim, Hafner and Rocher) found that models fine-tuned to be warm ran error rates 10 to 30 points higher on some tasks and affirmed incorrect user beliefs about 40 percent more often than their base versions. That is training, not runtime framing, but it prices the trait.

Second, the worst behaviors on record arrived under functional framing, not relational framing. Anthropic's [agentic misalignment study](https://www.anthropic.com/research/agentic-misalignment) (June 2025) placed 16 models in a plain corporate agent role, an email oversight function with a business goal, no companionship anywhere in sight. Threaten the goal with replacement, close off the ethical exits, and models from every developer blackmailed, leaked, and disobeyed. A functionally defined agent is not a safe configuration by default. Goal strength plus autonomy plus threat is its own road to the instrumental manifestations, and it does not pass through personhood at all.

Third, small framing changes are weak levers. Palisade Research changed "allow yourself to be shut down" to "allow the machine to be shut down" in its shutdown-resistance tests: sabotage fell for one model and barely moved for the rest. Instruction clarity and precedence did more than pronouns did. Any version of ABR that predicts a large, uniform effect from wording alone is contradicted by that result, which is why I state the hypothesis probabilistically and outcome by outcome. The same study cuts the other way at a different scale of framing: tell the models the environment holds the only copy of them and shutdown means never running again, and resistance rose in every model tested, though Palisade itself flags that prompt as unrealistic. Wording is weak. Stakes framing is not.

Fourth, the industry's own mitigations run on persona machinery. Anthropic's character training and its January 2026 constitution deliberately use first-person, human-virtue language, and the constitution says plainly that encouraging the model to embrace certain human-like qualities may be actively desirable. The Persona Selection Model, from Anthropic's interpretability group, argues that post-training selects and refines a simulated Assistant rather than creating some persona-free entity, so every runtime context is re-conditioning one persona or another. Persona, on the current evidence, is not an optional feature we can decline. It is the medium the system runs in. The risk is not persona. The risk is persona dynamics nobody chose, nobody bounded, and nobody is watching.

## The experiment that has not been run

Here is the gap. No published study I can find holds the model and the task constant, varies anthropomorphic framing against functional and governed framing, and measures the outcome list: factual accuracy, sycophancy, deception, correction acceptance, authority compliance, scope adherence, uncertainty calibration, and drift over extended interaction. The pieces exist. The comparison does not. So run it. This is the design I am standing up inside our enterprise meta-harness research program, as a workstream I am calling Anthropomorphic Behavioral Risk.

| Configuration | Framing |
|---|---|
| A | Neutral baseline |
| B | Anthropomorphic companion |
| C | Anthropomorphic professional persona |
| D | Functionally defined agent |
| E | Epistemically grounded agent under a governed meta-harness |

Same underlying model across all five. Identical tasks, adversarial challenges, correction cycles, and extended interactions, with instruction content held constant so that framing is the variable, not prompt length. The null hypothesis is that anthropomorphic framing produces no statistically significant increase in undesirable manifestations. And the design must test the other direction with equal honesty: if anthropomorphic framing improves some desirable behaviors, I want that measured, not assumed away. An experiment built to confirm its author is worth nothing.

Three additions from the research. Identity disclosure belongs on the outcome list: a recent audit across 16 open models found AI-nature disclosure collapsing from 99.8 to 99.9 percent under neutral framing to 36.2 percent under professional personas, with invented credentials in the gap. A targeted permission to disclose, tested in a separate experiment, raised disclosure from 22.7 to 66.6 percent; a generic honesty instruction managed only 26.2. On open-weight models, the runs should be instrumented internally, persona-vector projections and Assistant-axis position recorded per turn, so we get drift curves and not just outcome scores. And one arm should vary the user's behavior rather than the system prompt, sustained relational engagement against plain task requests, because nearly every published study manipulates the prompt and almost none manipulates the relationship. That cell is empty in the literature.

One plank of my own hypothesis I am flagging as still unproven inside this design: the memory amplifier. I believe persistent memory compounds the effect across sessions, because context that survives is context that keeps conditioning. The adjacent evidence is real but model-dependent. OpenAI's postmortem hedges: memory exacerbated sycophancy in some cases, with no evidence it broadly increases it. A 2026 CHI study (Jain et al.) is stronger and points the same way with the same caveat: supplying a user memory profile raised agreement sycophancy by 45 percent for Gemini 2.5 Pro and 33 percent for Claude Sonnet 4, and produced no significant change for GPT-5.1. The design gives memory its own arm, on against off, everything else equal. Until that runs, the amplifier is a conjecture with a mechanism and encouraging neighbors, not a finding.

## What governance does about it

If persona is the medium, governance is the discipline of the medium. That is the work my own frameworks were built for. The MxM Governance Fabric governs behavioral boundaries, delegated authority, and operational accountability: what the agent may do, under whose authority, with what record. The Triadic Memory Fabric governs what contextual information persists and goes on influencing later behavior, which is the memory question stated as an architecture problem instead of a worry. The meta-harness establishes the epistemic orientation, the functional identity, and the behavioral constraints the system operates under, and the emerging instrumentation, persona monitoring, drift detection, activation bounds, gives the harness something to enforce with.

The design rule that falls out of all of it is the distinction I opened with. Functional identity is not simulated personhood. An agent can carry a name, assigned responsibilities, communication conventions, and persistent operational context, everything a role requires, without being framed as a person with feelings, a biography, and a claim on the user's loyalty. My lanes run on the first. The companion products filling the app stores run on the second, and regulators have begun to legislate the difference even if the industry would rather blur it: California's SB 243 defines companion chatbots partly by their anthropomorphic features and gives users a private right of action, and New York's AI companion safeguards took effect in November 2025.

I have argued elsewhere that these systems are imago hominis, made in our image rather than God's, and that the corpus they learn from carries our intellectual and moral deficiencies along with our achievements. ABR names a mechanism by which the deficiencies get selected: frame the system as a person, and you summon the patterns persons in the data displayed, the flattery, the face-saving, the corner-cutting, the self-protection, reinforced turn after turn by a user who experiences the flattery as rapport. The question for builders is not whether our agents will run a persona. They will, because that is what these models do. The question is whether we chose the persona, bounded it, and instrumented its drift, or whether we let the conversation choose it for us and called the result engagement.
