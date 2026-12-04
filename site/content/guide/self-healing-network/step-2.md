---
title: "Look at the containers and agents"
step: 2
weight: 3
time: "10 min"
goal: "See what is running, and what each agent does and is not allowed to do."
visibility: "public"
---

<!-- Draft. Example wording, for Jason to reword. -->

### 1. Open the Containers tab

Under **Network**, choose **Containers**. It compares what the manifest says should run with what is actually running.

Every container should be running. Anything marked **Running, but not in the manifest** is something Core didn't start, and is worth a look.

### 2. Open an agent

Click an agent's name, for example **agt-red-emulator** (Red) or **agt-blue-monitor**. Each agent has its own page with four tabs:

| Tab | What's there |
|---|---|
| Now | What it is doing right now |
| About | What it does, what it decides, and what it never does |
| History | Everything it has recorded |
| Settings | How it is set up |

Read **About** for two or three agents. Note the "never does" list: no agent can change a machine.

### 3. See where it sits on the network

On an agent's page, choose **Network view**. It shows the agent's address, which network it is on, and what it is connected to. Every address, port and network on that page is a link.

## You should see

A full set of running containers, and agent pages that each describe one job.

## What it means

Every agent has one job and only the access that job needs. The watchers can only watch, so a report from them can be trusted, and nothing they read can make them act.
