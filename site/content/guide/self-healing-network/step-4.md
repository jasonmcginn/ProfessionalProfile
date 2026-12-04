---
title: "Check the firewall log and the audit log"
step: 4
weight: 5
time: "10 min"
goal: "Read what crossed the firewall, and confirm Core's record hasn't been changed."
visibility: "public"
---

<!-- Draft. Example wording, for Jason to reword. -->

### 1. Open the firewall log

Under **Network**, choose **Firewall**, then **Full history, report and raw log**. Every line is one connection the firewall allowed or dropped. Nothing crosses between Core's networks without a line here.

Use the filters at the top to narrow it down, for example **Not yet looked at**. Click a line to see the rule that allowed or dropped it.

### 2. Open the audit log

Under **Records**, choose **Audit log**, then **Full history, report and raw log**. This is every finding, incident and decision, in order. Your baseline acceptance from step 1 is in here, with your name on it.

### 3. Check the chain

Each audit entry carries the hash of the entry before it, so the entries are chained together. Look at **Integrity** on the log page: it says whether the chain holds. If anything had been changed, removed or cut off, the console would say so and show where.

## You should see

A firewall log full of allowed traffic from the demo machines, and an audit log whose chain holds.

## What it means

The audit log is the one record that can be trusted after the fact. That's why every decision you make in the console goes into it, and why the console checks it every time.

**That's the basics.** From here, try the alerts on the [project page](/projects/self-healing-network/#make-it-raise-an-alert) and follow one from finding to fix.
