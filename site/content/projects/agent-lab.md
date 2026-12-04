---
title: "Self Healing Network Example using AI Agents"
slug: "self-healing-network"
aliases: ["/projects/agent-lab/"]
summary: "NetState Core: an offline set of Docker containers that watch a network, rate what they find, and propose reversible fixes, while a person decides and runs each one."
hook: "A network that heals itself, but only on a person's say-so. Agents watch, rate what they find, and propose a fix with its undo. Nothing changes a machine on its own: a person decides, and the whole chain is on the record."
layers: ["X3", "X4"]
topics: []
status: "planned"
quiet: true
visibility: "public"
repo: "https://github.com/jasonmcginn/AgentOrchestrationManager"
builds_on: []
related: []
weight: 20
gallery:
  - {file: "01-sign-in.png", title: "Sign in", caption: "The first run creates a sign-in for that machine and fills it in. Setting your own turns demo mode off."}
  - {file: "02-console.png", title: "The console", caption: "A live summary across the top, and the tabs in five groups: Respond, Network, Records, Project and Assistant."}
  - {file: "03-baseline-pending.png", title: "No baseline yet", caption: "Red has checked each machine and lists the ports it has open. Read them before you accept: you are saying this is normal."}
  - {file: "04-baseline-accepted.png", title: "Baseline accepted", caption: "Both machines now show as expected, with your name on the decision. From here any change shows as drift."}
  - {file: "05-containers.png", title: "Containers", caption: "What the manifest says should run, next to what is running. Anything Core did not start is flagged."}
  - {file: "06-agent.png", title: "An agent's page", caption: "One job per agent: what it does, what it decides, and what it never does. No agent can change a machine."}
  - {file: "07-finding.png", title: "A finding", caption: "What was seen, who raised it, the evidence behind it, and the incident and proposal it led to."}
  - {file: "08-proposal.png", title: "A proposal", caption: "A fix with every step's undo, checked against policy. A person approves or rejects it, runs it by hand, and marks it run."}
  - {file: "09-firewall-log.png", title: "The firewall log", caption: "Every connection the firewall allowed or dropped. Each address, port and rule is a link to dig into."}
  - {file: "10-audit-log.png", title: "The audit log", caption: "Every finding, incident and decision in one hash-chained record. The console checks the chain and shows whether it holds."}
evidence:
  - {title: "The loop runs end to end", desc: "A seeded problem detected, rated, a fix proposed with its undo, checked against policy, and run by hand, with the audit trail that records it.", file: ""}
  - {title: "Read-only, proven", desc: "A watching agent tries to change something and is refused, showing its access is limited to watching, even when a log line tries to tell it to act.", file: ""}
  - {title: "Ask it what happened", desc: "The local model answering a question from the live state of the network, with no data leaving the system.", file: ""}
  - {title: "The management console", desc: "The console at a decision: the incident, the proposed fix with its undo, the brief, and the Approve, Reject and Mark-run controls.", file: ""}
phases:
  - {name: "The loop", desc: "Detect, rate, propose a reversible fix, check it against policy, brief the decision, then a person decides and runs it by hand. Recorded tamper-evidently at every step.", status: "running"}
  - {name: "The agents", desc: "A starting set split by team: Red probes, Blue watches and rates, Yellow checks health and proposes fixes, White gates, briefs and keeps the record.", status: "wave 1 built"}
  - {name: "The manager", desc: "A local AI model on top that you can ask what is going on, answering from the live state of the network. Built into the image, so it works offline with no download.", status: "built"}
  - {name: "Hosted model gateway", desc: "An optional, single controlled door to a stronger hosted model: off by default, signature-checked, redacted and audited.", status: "built, first full run pending"}
  - {name: "Build, validate, deploy out", desc: "Use Core as a place to prove out services and rules (firewall, policy, runbooks) under the same watched, rated, recorded loop, then push the validated ones to a real network.", status: "planned"}
pdf: ""
links: []
---

<!-- Written for technical recruiters (2026-12-03). Stack and claims checked against the CoreDemo build (manifest v16): README, Deploy-Core.md, compose file, firewall rules, agent code, runbooks.
The Core repo is still private (GitHub 404 for the public), so "Run it yourself" is framed as "when it is published".
NOT YET RUN on a live Core: the two "raise an alert" scenarios were derived from the code. Run both on CoreDemo before the repo goes public.
Screenshots: save each in site/assets/images/self-healing-network/ under the name in its gallery `file:`. Only slides with a file are shown, and the whole "See it work" section stays hidden until at least one exists. Take them from CoreDemo; keep the password field empty. -->

## What it does

NetState Core is a self-healing network that runs on one computer. It is a locked-down set of Docker containers with a small network of its own to look after: a firewall that logs every packet, a user machine, a server, and a team of agents. The agents watch that network, notice when something changes or behaves badly, rate how serious it is, and propose a fix that comes with its own undo. Each fix is checked against policy and briefed in plain language, then a person decides and runs it by hand. Nothing changes a machine on its own, and every step lands in one tamper-evident record.

It runs fully offline: the management side has no route out, and that is enforced by the network, not trusted. Plain scripts and rules do the detecting, because they are fast and there is nothing in them to trick. A small local AI model sits on top as a manager you can ask what is going on. Its tools are read-only, so it can explain and draft but never act.

```text
  detect  ->  rate  ->  propose  ->  gate  ->  brief  ->  decide  ->  run
  (watch)   (how bad)  (fix+undo)  (policy)  (the view)  (a person)  (by hand)
                                                              |
                                                     recorded at every step
```

## At a glance

| | |
|---|---|
| **Status** | Built and running on my own hardware. The source code is being prepared for public release under the MIT license. |
| **Stack** | Docker and Docker Compose, iptables firewall (default deny, every packet logged), Python (FastAPI, Jinja2), PowerShell 5.1 and 7 with a Bash wrapper for Linux and macOS, Ollama running Qwen2.5 1.5B, optional LiteLLM gateway with Sigstore cosign verification, nmap |
| **The agents** | Eight single-purpose agents in four teams (Red probes, Blue watches and rates, Yellow checks health and proposes fixes, White gates, briefs and keeps the record), plus a local AI manager on top |
| **What it shows** | Network segmentation and firewall policy, least-privilege containers, infrastructure as code (one manifest generates the networks, the firewall rules and the containers), tamper-evident logging, and AI used safely: read-only tools and a person in the loop |

## How it's built

<div class="cards2">
<div><p class="k">Offline by construction</p>The management side has no way out. Core depends on nothing outside itself, and any path to the outside is explicit, logged, and controlled.</div>
<div><p class="k">Least privilege</p>Every container drops all its rights and gets back only what its job needs. The watchers watch and cannot change anything.</div>
<div><p class="k">Agents propose, a person acts</p>An approved fix is run by a person, by hand, and recorded. Autonomy is a deliberate future decision, not a default.</div>
<div><p class="k">Scripts before AI</p>Script, then rule, then a small local model, then a larger one, and only as a last resort anything external, gated and logged.</div>
<div><p class="k">Swappable, not locked in</p>The model and the engine behind the manager are replaced through small, defined seams. No single vendor or part is load-bearing.</div>
<div><p class="k">Tamper-evident record</p>Decisions are written to a hash-chained log, so the history of what was approved and run can be trusted.</div>
</div>

{{< gallery >}}The console is the person's whole view of Core. These screens follow the user guide: sign in, accept a baseline, then review what Core records. Press play to step through them, or use the arrows.{{< /gallery >}}

## User guide

A basic walk through the console in five short steps: sign in, accept a baseline, look at the agents, review findings, incidents and proposals, and check the logs.

<div class="actions"><a class="btn primary" href="/guide/self-healing-network/">open the user guide &#8594;</a></div>

## Run it yourself

The source code is being prepared for public release. Once it is published, this is all it takes to run Core on your own computer.

You need Docker Desktop (Docker Engine on Linux), Git, and about 10 GB of memory free for Docker (3 GB if you leave the AI model off). No GPU and no cloud account. The commands are for Windows PowerShell; Linux and macOS use `./core.sh` with the same steps.

<p class="cmd-label">1. Get the code</p>
{{< cmd >}}git clone https://github.com/jasonmcginn/AgentOrchestrationManager.git{{< /cmd >}}
{{< cmd >}}cd AgentOrchestrationManager{{< /cmd >}}

<p class="cmd-label">2. Allow scripts in this window only</p>
{{< cmd >}}Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass{{< /cmd >}}

<p class="cmd-label">3. Set it up</p>
{{< cmd >}}.\scripts\Deploy-Core.ps1 -Action Init{{< /cmd >}}

<p class="cmd-label">4. Start it</p>
{{< cmd >}}.\scripts\Deploy-Core.ps1 -Action Up{{< /cmd >}}

<p class="cmd-label">5. Prove the network</p>
{{< cmd >}}.\scripts\Test-CoreNetwork.ps1{{< /cmd >}}

**What these do.** `Init` asks a few questions (press Enter to take each default) and writes `core-manifest.yaml`, the one file that describes the whole of Core. `Up` reads that file and builds everything from it: it checks the manifest against Core's rules, generates the firewall rules and the container set, builds the images, creates the isolated network segments, starts every container, and prints a sign-in for the console. The first `Up` builds every image, so it takes a while. `Test-CoreNetwork` then starts short-lived test machines and proves the network does exactly what the manifest says: what should pass, passes, and everything else is dropped and logged.

Then open **http://127.0.0.1:8080** and choose **Sign in**. The console is only reachable from your own computer. When you are done, `.\scripts\Deploy-Core.ps1 -Action Down` stops Core and keeps its data.

## Make it raise an alert

Core's demo network is quiet until something happens. These two tests make something happen. Both work the same in PowerShell and in a Linux or macOS shell.

### 1. A port opens that nobody approved

Red, the baseline watcher, probes the managed machines every 30 seconds and compares what it sees with the baseline you accepted. First, in the console, open **Baseline** and choose **Accept baseline** for **net-client**. Then open a listener on port 4444, a port often used for remote shells:

{{< cmd >}}docker exec -d net-client nc -lk 4444{{< /cmd >}}

**What it does:** starts netcat in the background on net-client, the demo user machine, listening on TCP port 4444. Nothing else changes.

**What you should see,** within a minute or two: Red raises a high-severity finding, because 4444 is not in the baseline and is on its list of risky services. Blue rates it as an exposure. Yellow proposes the *close an exposed port* fix with its undo, White checks it against policy and writes the brief, and it waits under **Proposals** for you. Approve it, then run the fix by hand, which here is `docker restart net-client`, and mark it run. On its next pass Red sees the port is gone.

*Try it on net-server too, and nothing happens.* The firewall only lets the user network reach the server on ports 22 and 80, so a new port there can't be reached, and Red can't see it either. That is the firewall doing its job.

### 2. A machine nobody registered starts probing

{{< cmd >}}docker run -d --name rogue-device --network net-lan --ip 10.50.10.66 --cap-drop ALL --cap-add NET_ADMIN -e "CORE_ROUTES=10.50.0.0/24 via 10.50.10.1;10.50.20.0/24 via 10.50.10.1" $(docker inspect net-client --format '{{.Config.Image}}'){{< /cmd >}}
{{< cmd >}}docker exec rogue-device nmap -Pn -n -sT -T4 --max-retries 1 -p 22,80,443,3389,8000,8080 10.50.0.50-60{{< /cmd >}}

**What it does:** the first command plugs a new machine into the user network at 10.50.10.66. It uses the same image as net-client, but it is not in the manifest, so as far as Core is concerned it should not exist. Like any machine there, its only path to other networks is through the firewall. The second command has it knock on six ports across eleven addresses on the management network, where Core's own agents live. No rule allows the user network in there, so the firewall drops and logs every attempt.

**What you should see:** a run of dropped lines from 10.50.10.66 in the **Firewall** log. Blue's Monitor flags a port scan and a host sweep from that address, and Triage joins them into one reconnaissance incident. Yellow proposes the *contain a scanning source* fix: an explicit, logged block on the firewall, with the command to remove it again. Open any of the dropped lines and choose **Investigate** for a report on that traffic, then mark it denied with a note. Your review is recorded, and collected under **Reviews and training**.

### Clean up

{{< cmd >}}docker restart net-client{{< /cmd >}}
{{< cmd >}}docker rm -f rogue-device{{< /cmd >}}

The first stops the listener from test 1, the second removes the unregistered machine from test 2. Everything Core recorded about both stays in the audit trail.

<!--after-pieces-->

## Planned

[planned] Hook Core into real event and log sources, so it watches and heals a real network, not only its own demo one.

[planned] Sit inline as a device's firewall and gateway on a separate, logged path, while the management side stays offline.

[planned] Use the audit log as a training signal: score the agents against seeded scenarios, tune the rules from real decisions, and improve the local model from the operator's own calls.
