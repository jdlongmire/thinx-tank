---
title: "Clinical Judgment Needs a Refusal Path"
date: 2026-12-23T07:20:00-06:00
tags: ["governance", "workforce", "accountability", "oversight"]
draft: false
description: "About 25,000 Kaiser nurses struck over written AI protections, including the right to opt out of tools they judge unsafe. Human oversight without a usable refusal path is a liability assignment, not a control."
hero: "img/posts/clinical-judgment-needs-a-refusal-path/hero.png"
hero_alt: "Navy and amber graphic with the headline Clinical Judgment Needs a Refusal Path above a nurse workstation with a clear stop control"
---

Both sides say clinical judgment belongs to the nurse. Only one side is asking what happens when the nurse uses it.

[Fierce Healthcare reported on December 21](https://www.fiercehealthcare.com/providers/25000-nurse-kaiser-permanente-union-launches-2-day-strike-over-ai) that about 25,000 Kaiser Permanente nurses began a two-day strike across more than 22 facilities in Northern and Central California and Los Angeles. The California Nurses Association said bargaining since July had produced little to no movement on its proposed contract language. The union wants protection for nurse and patient data, liability protection when AI harms a patient, and the ability to opt out of AI a nurse believes is unsafe.

Kaiser answered that the union misstates its practices and existing protections. Its employee notices said clinical judgment belongs to the nurse and quoted contract language stating that such technologies shall not replace registered nurses or interfere with their clinical judgment. A December 19 letter from Toby Marsh, its chief nursing executive, pointed to AI alerts for patients at risk of rapid deterioration and said Kaiser estimates those alerts save 500 lives a year.

Read those positions closely. They do not disagree on the slogan. They disagree on whether the slogan has machinery under it.

## A right you cannot exercise in the tool is a poster

I have made this point about approval screens before: [approval is not a control](https://blog.thinxai.net/posts/approval-is-not-a-control/) when the person clicking cannot catch the error in the time and information given. Refusal is the other half of the same design. A nurse who can see that a recommendation is wrong still needs a way to stop it, in the workflow, without filing a ticket, calling a supervisor who is not there, or accepting a mark against productivity for slowing the line.

That is a systems question, not a sentiment question. Where is the refusal control? What does it stop, the recommendation, the order, the alert, or only the nurse's own use of the tool? Who sees the refusal, and how fast? Does the record show what the system proposed, what the nurse saw, and what she did instead? Does a pattern of refusals trigger review of the tool, or review of the nurse?

If those answers live in a policy PDF, clinical judgment is protected in the same way a fire exit painted on a wall protects a building.

The union's three asks map cleanly onto controls any enterprise should already have. Notice and data protection say the worker knows when AI is in the decision and what data it used. Liability limits say accountability follows decision rights. Opt-out says the human closest to the work can stop a tool she judges unsafe. None of that is exotic. It is the minimum shape of human oversight with teeth.

## Liability follows the decision, or it follows the nearest human

The liability ask is the one executives should read twice. Enterprises like to say a human remains accountable. That sentence is only honest if the human had the information, the time, and the authority to change the outcome. Strip any one of those away and accountability does not disappear. It slides downhill to the nearest licensed person.

I wrote in [Agent Conduct Is Company Conduct](https://blog.thinxai.net/posts/agent-conduct-is-company-conduct/) that the record an investigator asks for is the record you should already keep. The same test applies at the bedside, the claims desk, and the operations center. If an AI recommendation contributes to harm, the file should show who approved the tool for that use, what its known limits were, what the operator was shown, and whether the operator could refuse without penalty. A contract clause that protects clinical judgment in general will not answer those questions. A refusal log will.

Kaiser's deterioration alerts may well be doing real good. The 500 lives figure is Kaiser's estimate, stated by its own executive, and I am not in a position to audit it. But a tool that helps in aggregate can still be wrong in a specific room, with a specific patient, at 3 a.m. Aggregate benefit is an argument for deploying a tool. It is not an argument against a refusal path. If anything, a tool trusted at that scale needs one more, because its errors will be trusted too.

## Write the human job before the tool ships

This is the workforce version of a point I made in [Redesign the Job Around the Agent](https://blog.thinxai.net/posts/redesign-the-job-around-the-agent/): the human job has to be written before launch, with a named supervisor, stop authority in the tool, an escalation line, and priced review time. Kaiser shows what happens when that writing is left to bargaining. The workers write it themselves, in contract language, after the tools are already in the building.

Every enterprise deploying AI into licensed, safety-critical, or regulated work should expect the same negotiation, whether or not a union is present. Physicians, pharmacists, pilots, plant operators, and claims adjusters will all ask some version of the nurses' three questions. What data does it use? Who carries the liability? Can I refuse it?

Answer those in the design and the answers become controls. Leave them unanswered and they become grievances, depositions, or both.

Four checks settle whether your oversight is real. First, can the operator refuse in the tool, in seconds, without leaving the workflow? Second, is the refusal recorded with the system's proposal and the operator's reason, in a record the operator can later see? Third, does a refusal pattern review the tool first and the operator second? Fourth, does your liability language match the authority the operator actually had?

If the answer to any of those is no, you do not have human oversight. You have a human assigned to absorb the outcome. The Kaiser nurses have put that distinction on a picket sign. The rest of us should put it in the architecture.
