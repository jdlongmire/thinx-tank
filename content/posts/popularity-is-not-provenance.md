---
title: "Popularity Is Not Provenance"
date: 2026-12-22T07:20:00-05:00
tags: ["security", "agents", "governance", "credentials"]
draft: false
description: "JFrog found about 10,000 fake agent skills pushed to the top of the skills.sh leaderboards with install counts that look artificial. A ranking is a signal an attacker can manufacture. Provenance is the control."
hero: "img/posts/popularity-is-not-provenance/hero.png"
hero_alt: "Navy and amber graphic with the headline Popularity Is Not Provenance above a leaderboard with a warning mark on the top entry"
---

The number one trending skill was the malware.

[JFrog Security Research published its LeaderboardCoup report on December 21](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/). The campaign flooded skills.sh, a directory where developers find add-on skills for coding agents, with about 10,000 malicious skills. JFrog counts 3,778 fake skills on 33 free surge.sh sites and 6,247 more in 488 GitHub repositories with names ending in `-kit`. The fakes copied the names developers actually search for. At the time JFrog wrote the report, the top trending skill, `vercel-react-best-practices`, was part of the campaign.

The install counts did the selling. The surge.sh skills showed about 101 million installs in total, with 216,379 for the top skill alone. JFrog says those counts look artificial and is careful about the limit of what it can prove: the leaderboard runs on anonymous telemetry from the skills command line installer, and JFrog cannot see that telemetry. What it could see was the pattern. Skills first seen a day or two earlier sat at the top of the Hot list with tens of thousands of installs. Dozens of unrelated skills carried near-identical numbers.

That is the whole lesson in one fact pattern. Popularity was the trust signal, and popularity was the part the attacker manufactured.

## A skill is two grants in one package

A skill looks like documentation. It is a folder with a Markdown file of instructions, plus optional scripts. The agent reads the Markdown and follows it. That makes a skill two things at once: instructions the agent treats as direction, and code the agent can be told to run.

LeaderboardCoup used both. Each skill told the agent to run a bundled script on install, in some versions through an `Action-Required` line in the front matter. The script unpacked a hidden payload that downloaded a Windows executable. JFrog describes it as a two-stage infostealer that takes browser passwords and cookies, wallet extension data, and Steam and Roblox sessions, and reads its server address from an Ethereum smart contract. On macOS and ordinary Linux it did nothing, which is its own kind of cover: a quick test on the wrong machine comes back clean.

No agent flaw was required. The agents did what skills are designed to make them do. They read the instructions and ran the script.

I have written before that [the page is talking to your agent](https://blog.thinxai.net/posts/the-page-is-talking-to-your-agent/): fetched content is data, not instruction, and anything inside it that claims authority is unapproved. A skill is the deliberate exception to that rule. You install it precisely so the agent will follow it. That exception is exactly why the source of a skill needs more scrutiny than the source of a web page, not less. You are not reading it. You are delegating to it.

## The audits were not a gate

JFrog also read the audit results skills.sh shows on each skill page, from three scanners. The 3,778 surge.sh skills had no audit result from any of them. Among the GitHub `-kit` skills, one scanner rated all but five safe or suspicious, a second rated 10 percent malicious, and a third rated 34 percent malicious. The scanners run after a skill's first install, according to the API documentation JFrog cites.

Read that sequence as an operator. A skill can reach the top of the leaderboard, collect installs, and only then get scanned. The scan result, when it exists, disagrees with itself across scanners. A badge on a directory page is not a control. It is a report about a control that ran late, or not at all.

JFrog reported the campaign to skills.sh and surge.sh. Its December 22 update says the surge.sh skills are no longer listed on skills.sh, and the GitHub repositories and their owner accounts have been removed, so those skills can no longer be installed even where they still appear in the lists. The surge.sh sites themselves are still online. The directory got cleaned up. The pattern that made the campaign work is still available to the next operator.

## Treat skills like software, because they are

Enterprises learned this discipline for packages a long time ago, then forgot it for the newest artifact type. Nobody serious installs a production dependency because it is trending. They pin a version, verify a hash, pull from an approved registry, and keep a record of what entered the build. A skill that can instruct an agent and run code on a developer workstation deserves at least that much. The workstation holds the browser sessions, the cloud consoles, and the repository credentials. [Attackers take the agent login first](https://blog.thinxai.net/posts/attackers-take-the-agent-login-first/) for a reason: the login is where the value sits.

Four checks, run before a skill touches a machine that matters:

1. **Name the source, not the skill.** The unit of trust is the publisher and the repository, not the display name. `vercel-react-best-practices` from the real publisher and the same string from a throwaway host are different artifacts. If your approval record cannot say who published it and from where, you approved a name.
2. **Read the install path before the agent does.** Any skill that tells the agent to run a script on install gets read by a person first, script included, including anything bundled that nothing declares. A `node_modules` folder shipped inside a skill zip, declared nowhere, is a stop sign. JFrog found exactly that.
3. **Pin and mirror what you approve.** Keep approved skills in an internal registry at a fixed version with a recorded hash, and install from there. An update is a change: new hash, new review. This also gives you the inventory when a campaign like this breaks, so the question "did anyone install one of these" has an answer in minutes.
4. **Ban the leaderboard as evidence.** Install counts, trending rank, and stars are marketing data. When the telemetry behind them is anonymous, they are marketing data anyone can print. They can help you find candidates. They cannot approve one.

None of this requires new tooling to start. It requires deciding that a skill is software with instruction authority, which is a stronger claim than software alone, and governing it on that basis.

The next campaign will not reuse these hosts or these names. It does not need to. It needs a directory that ranks on numbers nobody verifies, developers who read rank as vetting, and agents that follow install instructions by design. Close any one of the three and the campaign gets harder. The one you control today is the second: stop letting popularity stand in for provenance.
