---
title: "Sign in and find your way around"
step: 0
weight: 1
time: "5 min"
goal: "Signed in to the console, and you know where each part of it lives."
visibility: "public"
---

<!-- Draft. Example wording, for Jason to reword. -->

### 1. Open the console

Open **http://127.0.0.1:8080** in your browser. The console only answers on your own computer; nothing else on your network can reach it.

### 2. Sign in

On a first run the page says **Demo mode** and fills in the user name (`CoreAdmin`) and a password made for your machine. Choose **Sign in**.

To set your own sign-in later and turn demo mode off:

{{< cmd >}}.\scripts\Deploy-Core.ps1 -Action Login{{< /cmd >}}

### 3. Look at the tabs

The tabs are in five groups:

| Group | Tabs | What's there |
|---|---|---|
| Respond | Proposals, Incidents, Findings, Baseline | What needs a person's attention |
| Network | Containers, Firewall | What is running and what crossed the firewall |
| Records | Audit log, Deploy history | The permanent record |
| Project | Open items, Coming next | What's built and what's planned |
| Assistant | Talk to Core, Reviews and training | Ask questions; see your past reviews |

A small number on a tab means something there is waiting for you.

## You should see

The top bar shows **live** with a time that updates every few seconds, and your user name. The summary under it counts containers and incidents and shows the last deploy.

## What it means

The console is your whole view of Core. It reads the live state and passes on your decisions, but it never changes a machine itself.
