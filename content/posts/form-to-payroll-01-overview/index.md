---
title: "From a candidate's form to payroll, without retyping"
date: 2026-11-28T21:10:00+01:00
draft: false
series: ["From form to payroll"]
tags: ["automation", "power-automate", "sharepoint", "microsoft-forms", "hr", "payroll"]
summary: "How a staffing agency stops retyping new hires' personal data: one form per client, a shared list with a human check, and a payroll import file built from it, plus what went wrong on the way."
ShowToc: true
---

*Part 1 of a series. The project is still running; this is where it stands today.*

## The data everyone typed again

At a staffing agency, every person who starts an assignment hands over the details a contract and payroll need: name, national ID number, address, bank account, tax relief. Those details were collected once and then typed again further down the line. In one branch, the ATS generates a Word "employee card" that goes to an external payroll firm, which enters it into payroll by hand.

Since August 2026 I have been building the alternative: collect the details once, in a structured form, and turn them into a file the payroll system imports. **The tension: automated enough to end the retyping, checked enough that payroll can trust every row.**

## How it works

{{< svg "data-flow.svg" >}}
*Data flow: form to payroll import, one human check.*

The design principle: the automation prepares, a person decides. The flow fills the row and looks the candidate up in the ATS, and when it can't settle a case (no project, several projects, only finished ones) it writes a warning instead of guessing. A coordinator checks and corrects the row in the list, and the export takes only rows marked ready.

## Six hard problems, six design decisions

| Challenge | What we did | Result so far |
|---|---|---|
| **The ATS form builder couldn't do the job.** Its questionnaires can't make a question required or offer multi-select. | Finished the database route end to end, then dropped it for Microsoft Forms. | Required fields and multi-select from day one; the ATS is now used only to look people up. |
| **Failures without errors.** A two-character typo in a field ID or a renamed column left cells empty, with no error. | Read raw outputs instead of guessing, pick fields from the live picker, prefer designs that fail loudly. | Three live tests of the ATS lookup found three different root causes; all fixed, and it now handles all four match cases. |
| **Real use didn't match the data model.** Recruiters log the end of an assignment in advance, with a future date. | Find the candidate's project by the start stage's own date, not by the latest stage. | Projects are found again for people with a future end date (first test passed). |
| **Forms change without warning.** A colleague added three questions; the answers were dropped silently, because Forms has no lock. | Every form's structure versioned in git, plus a check that every question is saved by its flow. | The check flagged exactly the three dropped questions on its first run; they are now saved. |
| **People edit the data, and can break it.** Coordinators correct rows by hand in the list. | Rules in the list itself: no "Done" without an export marker, assigned personal numbers locked, export waits until Excel has saved. | Edits that would corrupt an export are refused at save. |
| **Payroll has its own format.** The new-hire import has 75 fields, code lists and split house numbers. | Map from form, ATS and per-client constants; code lists kept as SharePoint lists; fields split in the flow. | First import files loaded into payroll successfully (October 2026); the vendor ruled 5 fields out of this import. |

## What the mapping taught us

{{< svg "field-coverage.svg" >}}
*Field-by-field mapping of the payroll new-hire import (75 fields), September 2026. ≈ = judged counts.*

The part that was retyped, the person's own details, is the part automation covers almost entirely. The rest describes the job, not the person: contract type, pay, hours. That sits with per-client settings and the client order, and the payroll vendor later ruled 5 fields out of this import because they belong to the employment, not the person. The win is ending the retyping of personal data, not a fully automatic hire.

## What carries over to any automation project

- **Test the product before the plumbing.** The ATS route worked end to end, technically. It failed on two limits of its form editor that checking the editor first would have shown.
- **Design for loud failure, and follow how people really use a system.** Most bugs here raised no error, they just left cells empty; raw outputs found them, assumptions did not. And recruiters log end dates in advance, so the logic had to match their habit, not the data model on paper.
- **Make the human check part of the design.** The flow does the lookups and flags what it can't resolve (no project, several projects, only finished ones); a coordinator decides, and only rows marked ready are exported.
- **Enforce rules where people edit.** Validation in the list guards the status and the personal number, so a manual correction can't quietly break the payroll file.
- **Test every path before real data arrives.** Four test submissions covering every branch of the forms showed that one whole group of candidates, home-country citizens, failed outright, two days before go-live. Every automated check had passed.

## Next

The pilot with real candidates starts on 30 November 2026, with production personal numbers; the next part is what it shows. A second branch, with a different payroll system and no XML import for personnel records, reuses the same form-and-list logic and is next in line.
