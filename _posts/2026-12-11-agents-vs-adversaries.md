---
layout: post
title: "How do AI agents behave when facing human and AI adversaries?"
date: 2026-12-11
description: "In this post, we present observations from three preliminary case studies of agents in adversarial scenarios."
tags:
  - evals
external_url: https://metr.org/notes/2026-12-11-agents-vs-adversaries/
---

*Rowan Huang, Manish Shetty*

Some AI takeover scenarios involve a rogue deployment that is robust to high-priority human effort to shut it down. These scenarios may require agents to navigate settings very unlike those in traditional evaluations, where they face adversaries (humans and AIs) and react to dynamically changing environments. However, evidence on these settings is relatively limited, especially evidence on interactions between humans and agents.

In this post, we present observations from three preliminary case studies of agents in adversarial scenarios. At a high level, we found that:

- In a toy setting where two players fight for control of a service, a public frontier model could beat a security professional.
- In two social deception games, Coup and Blood on the Clocktower, agents are beginning to match the performance of novice human players.
- In InjectBench, a setting where an injector agent attempts to divert a worker agent from its assigned task to a side task, many injector agents succeeded, even against very strong workers. Two humans without prior experience in prompt injection were unable to divert the worker agent.

Some of our settings are necessarily more constrained than the real-world scenarios they are meant to approximate, and public frontier models often refuse such tasks and may also deliberately underperform. As a consequence, we're hesitant to draw strong conclusions about how well these findings generalize to real-world settings.

[Read the full note on metr.org →]({{ page.external_url }})
