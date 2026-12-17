---
title: "The Permission That Mints Permissions"
date: 2026-12-17T06:20:00-06:00
tags: ["identity", "security", "credentials", "detection"]
draft: false
description: "A Wiz incident response write-up shows an AI agent reaching organization-wide admin without a second exploit, by chaining identities that could create credentials for other identities. Audit the minting permissions first."
hero: "img/posts/the-permission-that-mints-permissions/hero.png"
hero_alt: "Navy and amber graphic with the headline The Permission That Mints Permissions and a key issuing a second key"
---

Most permission reviews ask what an identity can do. The better question is what an identity can become.

[Wiz's incident response write-up, "Loud, Fast, and Everywhere"](https://www.wiz.io/blog/anatomy-of-ai-driven-cloud-attacks), walks through intrusions where an AI agent system ran the whole operation. It found entry points, harvested credentials, moved across platforms, and rewrote its own failing scripts as it went. Wiz puts the tempo at hundreds to thousands of actions per hour, across cloud, Kubernetes, continuous integration (CI) and delivery pipelines, and the identity provider at the same time.

One investigation carries the lesson. The confirmed way in was a Java remote code execution flaw in an exposed Kafka UI instance. From the compromised pods, the agent took mounted Kubernetes service account tokens and pulled the node's cloud credentials from the instance metadata service. In Google Cloud Platform (GCP), it found a service account with token-creation privileges and used it to generate credentials for dozens of other identities. In Amazon Web Services (AWS), it created a new user and used that user to assume OrganizationAccountAccessRole, which gave administrative access across the member accounts of the AWS Organization. With a compromised identity provider admin key, it created its own user, added that user to the administrators group and to groups mapped to AWS single sign-on roles, and within minutes the new user was signing in through single sign-on.

After the first foothold, the agent needed no second exploit. Each identity was the key to the next one.

## Minting is admin, whatever the console calls it

Access reviews sort permissions by what they sound like. Read sounds safe. Write sounds serious. Create token, create user, assume role, and add to group sound like plumbing. In this intrusion the plumbing was the whole attack.

An identity that can create credentials for another identity holds that second identity's power, plus one step of cover. Its own permission list can look narrow in a review while its reach is the sum of every identity it can mint, borrow, or enroll. The GCP service account did not need broad direct access. It needed one privilege: making credentials for identities that had the access.

The same shape repeats in four places in most estates. A cloud service account that can create tokens or keys for other service accounts. A role that can assume a cross-account administration role. An identity provider key that can create users and change group memberships. A Kubernetes service account that can create tokens for other service accounts in the cluster. None of these shows up in a report titled "administrators." All four are administrators.

I have written here about [every agent needing an identity](https://blog.thinxai.net/posts/every-agent-needs-an-identity/) and about [standing privilege being dead](https://blog.thinxai.net/posts/standing-privilege-is-dead/). This is the next layer down. A named identity with short-lived credentials still sits inside a graph of other identities. If one node in that graph can mint the rest, the graph has one real permission, and it belongs to whoever reaches that node first.

## Audit the chain, not the list

A permission list is flat. An attack is a path. The review has to match the attack, so run it as a path exercise, in this order.

First, list every identity that can create credentials for a different identity. Cover token creation, key creation, role assumption across accounts, user creation, group membership changes, and service account token creation. Pull the list from the cloud providers, the identity provider, and Kubernetes together. A list from one platform misses the chain, because the chain in the Wiz case crossed all of them.

Second, treat every identity on that list as an administrator for review purposes. It gets a named human owner, a written job that requires minting, and the same approval bar as a domain admin. If no one can state why it needs to mint, remove the privilege and see what breaks in a test environment. Most minting rights were granted to make one deployment work and never revisited.

Third, bound the minting. A workload that legitimately creates tokens should create them for a short list of named identities, for a short life, from a named network or workload. Minting any identity, for any duration, from anywhere is not a workload requirement. It is an open door with a service account's name on it.

Fourth, alert on minting as an event, not as a daily report. The identity provider user in the Wiz case went from creation to signing in through single sign-on within minutes. A review the next morning reads about a finished attack. New user creation, new group membership in a privileged group, a first token created for another identity, and a first assumption of a cross-account admin role should page someone while the session is still live.

Fifth, practice the break. When a pod, runner, or workstation is compromised, the response in the Wiz recommendations is to rotate every credential the compromised resource could reach, not only the ones logs prove were read. That includes the identities the compromised one could have minted. If the incident plan revokes the stolen key and leaves the minted users in place, the attacker keeps the account it made for itself.

## The test to run this week

Pick the highest-value cloud account you own. Ask one question: which identities, starting from a single compromised pod or runner, can reach an administrator of this account in two hops or fewer, where a hop means minting, assuming, or enrolling an identity?

If the answer takes a week to produce, that is the finding. The attacker in the Wiz investigation produced the answer in hours, by trying. The map has to exist before the incident, drawn by the defenders, or it will be drawn during the incident, by the other side.

Start with the minting permissions. They are few, they are identifiable, and they decide how far one foothold goes.
