---
title: "Turning “almost hired” into a talent marketplace"
date: 2026-11-27T15:00:00+01:00
draft: false
series: ["Talent marketplace"]
tags: ["ai", "recruitment", "anonymisation", "power-automate", "sharepoint"]
summary: "How we are turning strong candidates who narrowly missed a placement into anonymous, approvable profiles for employers, and what that taught us about running AI in a real business process."
ShowToc: true
---

*Part 1 of a series. The project is still running; this is where it stands today.*

## The asset nobody was using

Every recruitment agency has them: strong candidates who passed a full assessment, then lost the final round to someone else. Their interviews, references and consultant notes sit in the ATS while employers keep asking for exactly these people.

We set out to turn them into an anonymous talent marketplace. Employers browse and filter specific, convincing profiles; the name is released only when a consultant decides. The real challenge: **specific enough to sell, anonymous enough to protect.**

## How it works

![Data flow: Recru ATS → consent check → AI extract → AI anonymise → consultant review, all inside a restricted SharePoint site; only approved profiles leave as a snapshot to the employer portal](data-flow.png)
*Data flow: two AI steps, one human gate.*

Everything before the approval gate runs on our own restricted SharePoint. Consultants review and edit every profile in a SharePoint list, and what they see there is exactly what goes public. Twice a day the portal receives a snapshot of the approved profiles; a profile missing from it disappears, so the portal decides nothing on its own.

## Six hard problems, six design decisions

| Challenge | What we did | Result so far |
|---|---|---|
| **Re-identification.** In a small market, role + sector + city + one signature number can point to a single person. | A combination test on every field; money banded ("EUR 2m+"), no career years, gender-neutral wording; the AI flags its own residual risk. | Pilot batch: no names, employers, years or contact details in any client-facing text. |
| **Trusting AI output.** Models occasionally return broken or misplaced data. | Two steps: a lossless internal extraction, then anonymisation. Every profile is reviewed and approved by a consultant before it goes live. | Silent faults found in testing (empty files while the status said Done, one block in the wrong place) never reached a client. |
| **Messy human input.** Consultants record salary expectations as free text: ranges, minimums, "upon agreement". | The AI extracts the numbers; the review list converts them to a monthly EUR figure at the ECB rate, so consultants approve the exact salary line clients will see. | Clients sort by salary across currencies; no fragile salary filter to build. |
| **Platform limits.** The workflow tool cuts any call at 120 seconds. | Measured where the time went: over half the extraction output was the model's internal reasoning, so we switched it off for that step. | Output per CV 10,537 → 5,799 tokens; extraction in 28 s. |
| **Consent.** No processing without valid GDPR consent. | A deterministic date check in the workflow, before any AI call. | Caught an expired consent in the first live test. |
| **Change without releases.** Prompts change more often than code. | Prompts and model settings live in a versioned list; each output records the prompt version and model. | The business tunes content; every profile is traceable. |

## What the first test taught us

![Bar chart: out of 23 AI-drafted profiles, none leaked a name, contact or employer name; gendered pronouns appeared in 12, exact signature figures in about 8, public or statutory roles in about 5, rare skill combinations in about 3, small-town locations in 3, hints of the hiring client in 2](first-test.png)
*Internal evaluation of 23 AI-drafted profiles, October 2026.*

We tested on 23 real profiles before writing a single anonymisation rule. Names were never the problem; the giveaways were pronouns, signature numbers and roles that only one person in the market holds.

## What carries over to any AI initiative

- **Design for the failure, not the demo.** In about two of eight early runs the model returned malformed data. The workflow names the problem in plain language and a rerun fixes it; schema-enforced output is next.
- **Keep people where the risk is.** The AI drafts and flags; a consultant approves. Throughput goes to the machine, accountability stays with people.
- **Show the approver exactly what goes out.** We first converted salaries only at publishing time, then moved the conversion into the review list: an approval is only worth something if it covers the final text.
- **The mechanics got cheap; deciding didn't.** Adding 43 review columns took minutes through the API instead of hours by hand. The effort moved to agreeing what to build, and to approving changes before they touch a live system.
- **Build on what you already run.** ATS, SharePoint, Power Automate and one AI API: no new platform to buy or maintain.

## Next

Consultants review every pilot profile, the publishing step goes live, and the portal launches with the web agency. The deep dives in this series will follow as those pieces land.
