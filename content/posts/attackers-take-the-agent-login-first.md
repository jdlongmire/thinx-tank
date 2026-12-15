---
title: "Attackers Take the Agent Login First"
date: 2026-12-15T07:21:22-05:00
tags: [security, credentials, identity, agents]
draft: false
description: "A backdoor in exposed Vite dev servers reads AI coding tool logins before anything else, per Lupovis. Patching the server is not enough. If the server was reachable, treat the agent logins on that machine as stolen and rotate them first."
hero: "img/posts/attackers-take-the-agent-login-first/hero.png"
hero_alt: "Navy and amber graphic with the headline Attackers Take the Agent Login First"
---

The order of theft tells you what the thief values.

On December 13, Lupovis published its analysis of a second backdoor family working a critical flaw in Vite, the JavaScript build tool. The kit first hit its sensors on December 12 at 15:41 UTC, less than a day after the Cybersecurity and Infrastructure Security Agency (CISA) marked the flaw, CVE-2026-140097, as actively exploited. [Lupovis's report](https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity) walks through the payload line by line, and the reading order is the story. Before cloud keys, before SSH keys, the implant reads the logins of AI coding tools.

It reads the Claude Code credential file and, on macOS, the copy in the Keychain. It reads the OpenAI Codex auth file. It pulls Google OAuth tokens out of Antigravity and the Gemini CLI. Only after that does it go after .env files, AWS credentials, Kubernetes configs, and the developer's own SSH private key. Three payload versions shipped in under seven hours, carried by 48 relay addresses in 20 countries.

That is a market signal. Attackers have worked out what a coding agent login is worth, and they have put it first in the script.

## What an agent login actually buys

A stolen password used to buy access to one account. A stolen agent login buys the developer's working reach, exercised at machine speed by whoever holds the token.

The agent that uses that login can read the repos the developer can read. It can push code, open pull requests, and call the cloud accounts the developer's tools are signed into. It acts inside sessions that were already approved, under an identity that audit logs will record as the developer's own tooling. From the outside, that activity looks like work.

This is the problem I wrote about in [Give the Agent a Role, Not Your Login](https://blog.thinxai.net/posts/give-the-agent-a-role/). When the agent runs under a person's login, the person's login and the agent's authority are the same object. Steal one and you have both. The Vite kit is that argument made by an opponent. The attackers did not go looking for the agent as a separate target. They took the login, and the agent's reach came with it.

The delivery route matters too. Vite's dev server is not production infrastructure. It is a local tool that becomes reachable when a developer starts it with the host flag, sets server.host in the config, or publishes the port from a dev container or preview environment. Lupovis notes that an exposed dev server is usually a developer's cloud virtual machine, dev container, or preview setup, running as the developer's own user. That is exactly where the agent logins live, because that is where the developer works. The implant then patches Node's HTTP and HTTPS server handling, listens on a hidden path, and ignores the normal stop signals, so Ctrl+C no longer kills it. It sends nothing out on its own connection. Results return inside the same HTTP exchange, which removes the outbound traffic defenders usually look for.

A local convenience tool, left reachable, handed over the keys to the agent fleet. No model was jailbroken. No prompt was injected. The attack never touched the AI at all.

## Patching is the second step

The federal deadline makes the ordering point concrete. CISA added the flaw to its Known Exploited Vulnerabilities catalog on December 11 and gave federal agencies until December 14 to fix it. The fixed Vite releases are 6.4.6, 7.3.8, 8.1.7, 8.2.5, and 8.3.7. Upgrading is required. It is not sufficient.

If a dev server on an affected version was reachable from a network, the working assumption has to be that the logins on that machine are gone. The implant may still be running in a process that ignores Ctrl+C. Lupovis's own guidance points the same way: kill the process outright, upgrade, and treat the machine's keys and tokens as stolen.

Rotation has an order, and it follows the theft order:

1. Revoke and reissue the AI coding tool logins first: Claude Code, Codex, Antigravity, Gemini CLI, and any other agent tool signed in on that machine.
2. Rotate the cloud, git, and Kubernetes credentials the machine held, plus any secret that sat in a .env file or a project config the server could read.
3. Remove any SSH key you do not recognize from authorized_keys, and replace the machine's own private key if it was read.
4. Then patch, and check whether any other dev server in the estate is published the same way.

I made the same point from the other direction in [Five Minutes From Leak to Key Vault](https://blog.thinxai.net/posts/five-minutes-from-leak-to-key-vault/): once a credential is out, the race is measured in minutes, and revocation has to be pre-authorized, not debated in an incident call. Here the list of credentials to revoke starts with the agent logins, because that is where the attackers started.

## Treat the dev machine as production

The deeper fix is a classification change. A developer workstation or cloud dev box that holds agent logins is production infrastructure, whatever the asset inventory calls it. It holds standing credentials with code and cloud reach. It runs servers. It deserves the same rules: no dev server exposed to a network without a reason and an expiry, agent logins inventoried like any other credential, and short-lived tokens preferred over long-lived ones stored in files in a home directory.

That inventory question is simple to ask and hard to answer in most shops: on which machines, under which user accounts, are agent tools signed in right now, and what can each of those logins reach? If nobody can answer it, the inventory work in [Every Agent Needs an Identity](https://blog.thinxai.net/posts/every-agent-needs-an-identity/) starts there, on the dev fleet, not in a governance deck.

The attackers have already done their prioritization. The agent login is first on their list. It should be first on the rotation list, first on the inventory, and first in line when the next dev tool flaw lands.
