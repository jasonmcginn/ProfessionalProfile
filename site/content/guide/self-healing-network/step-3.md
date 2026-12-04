---
title: "Review findings, incidents and proposals"
step: 3
weight: 4
time: "10 min"
goal: "Open a record and read it: what was seen, the evidence behind it, and what it is linked to."
visibility: "public"
---

<!-- Draft. Example wording, for Jason to reword. -->

These three tabs follow one problem as it moves through Core:

| Tab | Who writes it | What it is |
|---|---|---|
| Findings | Red and Blue | Something that was seen |
| Incidents | Blue Triage | Findings joined up and rated for severity |
| Proposals | Yellow | A fix for an incident, with its undo, not yet run |

A quiet demo network may have little in these tabs. To give yourself something to read, use one of the alerts in [Make it raise an alert](/projects/self-healing-network/#make-it-raise-an-alert) on the project page, then wait a minute or two.

### 1. Open a finding

Under **Respond**, choose **Findings**, then click a row. The record page shows:

- **Details:** when, who raised it, how severe, and what it says.
- **Evidence:** the numbers behind it, so you can check the agent's work.
- **Linked records:** the incident and proposal that came from it.
- **Raw record:** the record exactly as it was stored, with its hash.

### 2. Follow the links

From **Linked records**, open the incident, then the proposal. Each one points back to where it came from.

### 3. Read a proposal

A proposal lists its steps. Every step that changes something has a **run** and an **undo**. Under the steps are **Approve**, **Reject** and **Mark run**. You don't have to decide anything now: reading is enough for this guide.

## You should see

One problem, traced from the first finding to the proposed fix, every record linked to the next.

## What it means

Nothing in Core is a black box. Every conclusion carries its evidence, and every fix carries its undo, before a person is asked to decide.
