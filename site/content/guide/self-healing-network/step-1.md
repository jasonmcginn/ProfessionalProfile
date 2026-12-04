---
title: "Accept a baseline"
step: 1
weight: 2
time: "5 min"
goal: "Tell Core what normal looks like for each machine, so it can tell you when something changes."
visibility: "public"
---

<!-- Draft. Example wording, for Jason to reword. -->

Red, the baseline watcher, checks the two demo machines every 30 seconds and notes which ports each one has open. Until you accept that as normal, Core has nothing to compare against.

### 1. Open the Baseline tab

Under **Respond**, choose **Baseline**. Give Red a minute after start-up if the table is empty.

Each row is one machine:

| Column | Meaning |
|---|---|
| Host | The machine. Click it to see everything about it. |
| Status | **no baseline**, **as expected**, or **drift** |
| Exposes now | The ports Red sees open right now |
| Baseline | The ports you accepted, and who accepted them |

### 2. Check what each machine exposes

Before you accept, read **Exposes now**. You are saying "this is how it should be," so make sure it is.

- **net-server** should show **22, 80**: SSH and the web server.
- **net-client** should show **none**: a user's machine shouldn't be offering services.

### 3. Accept

Choose **Accept baseline** on each row.

## You should see

The button greys out and reads **Processing...**, and the row shows **processing**. Your decision is already recorded; Red applies it on its next check, within about 30 seconds. Then the row changes to **as expected**, and the **Baseline** column shows the ports with your user name next to them.

## What it means

From now on, any port that opens or closes on either machine shows as **drift**, and Red raises a finding. Your acceptance is written to the audit log, so there is always a record of who decided what normal was, and when. If a change is meant to be there, **Accept as new baseline** records that decision the same way.
