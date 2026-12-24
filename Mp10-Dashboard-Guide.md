---
title: "Mp10 Dashboard — User's Guide"
subtitle: "The cards on the Billing and Patients main windows, and what to do about what they show"
author: "Structured Systems · www.structuredsystems.com"
lang: en
toc: true
toc-depth: 3
numbersections: true
geometry: margin=1in
colorlinks: true
linkcolor: blue
urlcolor: blue
header-includes: |
  \usepackage{titlesec}
  \newcommand{\sectionbreak}{\clearpage}
  \usepackage{newunicodechar}
  \newunicodechar{→}{\ensuremath{\rightarrow}}
  \newunicodechar{−}{\ensuremath{-}}
  \newunicodechar{…}{\ldots}
---

# About this guide

The Billing module (PrBill10 or MpBill10) and the Patients module (Patients10)
open on a **dashboard**: a set of cards drawn on the main window that tell you,
at a glance, what needs your attention today. Claims a check has flagged,
encounters that were never billed, rejections waiting to be worked, a backup
that did not run — each of these used to be something you had to go looking
for. The dashboard puts them in front of you as soon as you sign in.

This guide is for the people who use those modules every day: billers, front
desk and admissions staff, and the record room. It explains what each card
means, which lines you can click, and what to do about what they show.

Two parts deserve particular attention, and each has its own chapter:

- **Claims with error tags** — how to open a flagged claim and find out exactly
  why it was flagged. The chapter after it, **The claim checks**, lists every
  check and the tag it places.
- **Unbilled encounters** — what they are, why they matter, and how to clear the
  ones that will never be billed because the patient did not show up.
- **Unpaid refusals** — claim lines a payer refused and never paid, often on
  claims that otherwise read paid, and how to record what was done about
  each one.

# Using the dashboard

## When it appears

The dashboard shows whenever **no grid and no option window is open** on the
main window. Open the Patients grid, the Claims grid, or any other window, and
the cards step aside; close it, and they come back.

You do not have to close your work to see the dashboard. Press the
**Dashboard** button on the toolbar (or choose **Dashboard** from the menu).
Every open grid is hidden — not closed — and the cards appear. Each grid comes
back exactly as you left it when you press its own toolbar button again.

## Which cards you see

Each card reads certain tables. If your user account is not allowed to read
one of them, that card (or that line of a card) is simply left out. Two people
at the same site can therefore see different dashboards; that is expected and
is not a fault. If you believe you should be seeing a card you do not, ask your
administrator to review your permissions.

Some lines also depend on what your site uses. The HL7 line appears only at a
site that runs an HL7 interface, the modality worklist line only where the
worklist is installed, and so on.

## How fresh the numbers are

The numbers are gathered in the background, so the dashboard never slows down
the window you are working in. They refresh:

- about every **five minutes** while the dashboard is showing, and
- every time you **come back** to the dashboard after working in a grid, so
  what you just changed is reflected.

When you first sign in, a card may say **Loading…** for a few seconds.

If a card's bottom line turns orange and reads **"Numbers as of hh:mm:ss · the
refresh has stopped"**, the numbers on screen are old. Close and reopen the
module. If it keeps happening, tell your administrator.

A card that shows a **red message** instead of numbers could not read its data.
The other cards are not affected. Report the message text to your
administrator.

## Colours

The colours follow one rule throughout:

| Colour | Meaning |
|---|---|
| **Grey** | Zero, or nothing to do |
| **Green** | All clear, or good news (paid claims, nothing outstanding) |
| **Amber** | Something is waiting for someone |
| **Red** | Something has gone wrong and needs action |

## Clicking

There are two kinds of click:

- **Click anywhere on a card** to open the grid it is about — for example the
  Encounters grid from the *Needs attention* card.
- **Click an underlined line** to open the list behind that one number. When
  the mouse is over such a line the pointer turns into a pointing finger. A
  line is underlined only when its count is above zero: there is nothing to
  open behind a zero.

A list opened from a line (for example *Claims with error tags*) belongs to the
dashboard. It hides when you open a grid and comes back, where you left it,
when you return to the dashboard.

# The Billing dashboard

The Billing module shows up to four cards, followed by two charts when there is
room on the screen.

![The Billing dashboard in PrBill10: Today, Needs attention, Billing and System health, with the billed-versus-collected and encounters-per-month charts](images/billing-dashboard.png)

## Today

The number of encounters dated today, one line per site, and at the bottom how
many of today's encounters are still unsigned and how many orders were placed.

On a day with no encounters yet — early morning, a weekend — the card says so
and shows the last day that had activity instead, so you are never looking at a
bare zero wondering whether something is broken.

Clicking the card opens the Encounters grid.

## Needs attention

The big number is the count of **encounters in the last 7 days that have no
patient signature**. It is amber while anything is outstanding and green at
zero. The bottom line shows the date of the oldest one still waiting.

Below it, depending on your permissions, up to three more lines:

- **Possible duplicate patients · new in 90 days.** Groups of patient records
  that look like the same person (same last name, first name, birth date and
  city) where at least one record was created in the last 90 days. Click the
  line to see the list. Nothing is merged or changed from that list; it tells
  you who to look at.
- **Claims with error tags · last 7 days.** See the next chapter.
- **Auto-created claims to review.** The claims Auto-claim created when **you**
  ran it, that nobody has reviewed yet. Click the line to open *Auto-claims to
  review* on just those claims (its title adds *created by* and your user
  name). At zero the line is plain and does nothing. The *Patients, Billing
  and Payments* guide, section *Auto-claims to review*, explains how to review
  them.

Clicking the card itself opens the Encounters grid.

## Billing

This card covers the **last 90 days** of active encounters:

- **Unbilled encounters** (amber) — encounters with no claim. Click the line to
  open the Unbilled Encounters grid on those same 90 days. See the chapter
  *Unbilled encounters*.
- **Unbilled encounters within 7 days of the filing limit** (red) — unbilled
  active encounters, of **any date**, whose payer's filing deadline is 7 days
  away or less: the encounter's date plus the payer's **Days to file claims**
  (Insurance screen). Payers with Days to file claims at 0 have no deadline
  set and are never counted. Click the line to open the Unbilled Encounters
  grid from the oldest of these encounters to today; they are the rows painted
  pink. The same count shows on the status bar at the bottom of the window,
  in red, and clicking it does the same. At zero the line is grey and the
  status-bar item is gone.
- **Claims rejected in the last 90 days** (red) — claims whose most recent
  status is a rejection, counted by the date the rejection was recorded, not
  by the encounter's date. A rejection that arrives this week on a claim from
  an older encounter is work to do this week, so it is counted. Click the line
  to open the list.
- **Unpaid refusals · $X pending** (amber) — claim lines a payer refused on
  a remittance and has not paid since, often on claims that otherwise read
  paid. Click the line to open the list. See the chapter *Unpaid refusals*.
  Professional billing (PrBill10) only.
- **Paid claims** (green).
- **Claims with no status · served in the last 90 days** — primary claims
  with no response recorded yet, counted by the claim's own date of service
  (any encounter, active or not). Secondary claims are not counted here. Click
  the line to open the Claims grid with its filter already set to exactly
  these claims: *Missing Flag*, *Primary claims only* and *Srv From / Srv
  Thru* on the same 90 days.
- **Claims with the patient's share counted twice** (red) — claims that bill
  the patient for a share and also assign the same share to the
  complementary payer, so the insurance balance reads below zero by that
  amount. Counted by the date the claim's status was set. Posting no longer
  does this; the line finds claims made that way before. Click the line to
  open the Claims grid on exactly these claims.
- **of N encounters · last 90 days** — the total the unbilled and paid
  figures are counted from. The rejected and no-status figures have their own
  basis, above.
- **Upcoming encounters pre-created** — encounters already entered for future
  dates. They are shown for information and are **not** counted as unbilled.

The bottom line gives the oldest unbilled encounter, the oldest rejection
still unworked (by the date it was rejected) and the oldest claim with no
status. Those dates are the ones to watch: an old date
here is money at risk of passing the payer's filing deadline.

### The rejected claims list

The list shows each rejected claim with the patient's record number, the
patient, service date, insurance, charges, the date it was rejected, where
the rejection came from and **the reason**. When the rejection came from the clearinghouse or the payer, the
reason is their own wording. When the claim was denied on a remittance (an
835), the reason is built from the adjustment and remark codes on that
remittance.

Double-click a row to open the claim, correct it, and resubmit; double-click
the *MedRec* column instead to open the patient's record, when the fix is
there (an insurance card, a date of birth). **Refresh**
re-reads the list after you have worked a few; **Print** gives you a paper
copy to work from.

## System health

One line per background service your site uses. A green dot means all is well,
amber means "look at this", red means it has stopped or failed.

- **HL7 interface** — whether the interface is listening, when the last message
  arrived, and how many messages are waiting to be processed. Red if the
  listener has not been heard from, or if no message has arrived since the last
  day the clinic was busy.
- **Modality worklist** — how many entries are scheduled, whether the worklist
  server is up, and when a scanner last asked for its list.
- **AutoTasks** — when the background service last ran a cycle and when the
  last backup was taken. Red if AutoTasks has stopped reporting or the last
  backup **FAILED**; amber if the last good backup is more than two days old.
  AutoTasks also keeps the CMS reference data current and emails what it
  fetched — see **The reference data keeps itself current** in the claim
  checks chapter.
- **Received today** — remittance files, claim statuses and eligibility
  responses that arrived today.

Any red line here should be reported to whoever looks after your server the
same day. A failed backup in particular must not wait.

## The charts

When the window is wide enough, two bar charts follow the cards:

- **Billed vs collected · last 12 months** — what was billed and what was
  collected, month by month.
- **Encounters per month · last 12 months.**

On a smaller screen the charts may not fit; maximise the main window to see
them.

# Claims with error tags

## What the line counts

When a claim is saved, Mp10 runs a set of checks on it — diagnosis codes and
modifiers that do not agree, a payer the patient does not have on file, a date
of birth the insurer reports differently, codes this payer has refused before,
and others. A check that finds a problem puts a **tag** on the claim: a short
coloured label with the name of the problem, such as *Wrong Side ICD10* or
*Insurance DOB Mismatch*.

The **Claims with error tags · last 7 days** line on the *Needs attention* card
counts the primary claims that carry at least one of these tags and were saved
in the last seven days. Secondary claims are not counted or listed: Mp10
creates them from the primary after its payment, and the problem a tag names
is fixed on the primary. Claims already fully paid (green flag) or overpaid
are left out as well: a tag on them can no longer prevent a rejection. Tags
that a user added by hand are not counted. Every check,
and the tag each one places, is described in the next chapter, *The claim
checks*.

The count, and the list behind it, cover the tags a check places for an error
in the claim: the diagnosis, modifier, NCCI and payer tags. Some tags are left
out on purpose:

- *Denied Before* and *Refused For This Patient*. They report the payer's
  history, not an error to fix, so they would hide the real errors in the
  list. They still show on the claim window, and the weekly status e-mail
  leaves them out too.
- *Unattached Patient Payments*, which is not an error in the claim.
- Any tag a user added by hand.

Each of those claims is likely to be rejected or denied if it goes out as it
is. Working this line before the claims are sent is far cheaper than working
the rejections afterwards.

## Opening the list

Click the line. A list opens with one row per claim, newest first:

| Column | Shows |
|---|---|
| Claim | The claim number, with the claim's status flag in front of it — the same flags the Claims grid shows (green paid, red rejected, and so on). No flag means the claim has not been sent |
| MedRec | The patient's record number. **Double-click it to open the patient** |
| Patient | Last name, first name |
| Service date | The claim's date of service |
| Insurance | The payer, with the 271 icon when the payer has answered an eligibility request for this patient (see below) |
| Tags | Every tag on the claim, separated by semicolons |
| Saved by | The user who last saved the claim |
| Saved | When it was last saved |

The list title says how many claims it holds.

**The 271 icon** in the *Insurance* column is the same one the Claims grid
shows. It reflects the payer's latest eligibility answer (271) for this patient,
the same answer the *Insurance Sex Mismatch* and *Insurance DOB Mismatch*
checks read:

| Icon | The payer's answer |
|---|---|
| Green | Valid |
| Red | Not valid |
| Yellow | The payer has a different sex or date of birth for the patient |

**Click the icon** to see what the payer answered. The patient's eligibility
responses open on top of the list, positioned on that answer. They are listed
for the patient, not only for this claim, because the answer is often from
another visit. Fix the patient's demographics or insurance card from what the
payer says, then save the claim again so its tags are checked again. No icon
means the payer has not answered an eligibility request for this patient.

## Opening a claim and finding out why

**Double-click the claim number** (or any column other than *MedRec*) to open
that claim, just as it opens from the Claims grid.

**Double-click the MedRec column** to open the patient's record instead, just
as it opens from the Claims grid. Several tags point at the patient rather
than the claim — *Insurance Sex Mismatch*, *Insurance DOB Mismatch*, *Payer
Not On Patient* — and the fix is made on the patient's demographics or
insurance tab. Opening the patient from here means the biller does not have to
leave the list, look the patient up in the Patients grid, and come back. A
patient already open in the Claims grid is brought to the front rather than
opened twice.

The claim's tags are shown along the tag strip of the claim window. Each tag is
only a name; to see what the check actually found:

- **Hover** the mouse over a tag. A tooltip shows the first finding in one
  short line — for example which line's modifier disagrees with which
  diagnosis. When there is more to say, the tooltip ends with
  **"(click for more)"**.
- **Click** the tag. A window lists **every** finding for that tag, in full.

The explanation is worked out from the claim **as it is now**, not as it was
when the tag was added. So:

- If you have already corrected the problem, the explanation says the check
  finds nothing on the claim any more, and **the tag clears the next time the
  claim is saved**.
- If the explanation still describes a problem, the claim still has it.

## Checking all the diagnoses at once

The claim's **ICD10** tab has a small blue **?** button. Click it at any time,
saved or not, with or without a row selected: it runs every diagnosis check on
the claim as it stands and shows the result in one window.

- **A diagnosis with a problem** comes under its own heading, with every
  finding about it below: the name of the tag, then the same sentence the tag
  itself gives.
- **When nothing is wrong** it says so in plain words:

  > No problems found.
  >
  > Diagnosis codes checked: I10, E78.5.
  > None of them fails a claim check, and no CMS coverage rule restricts them
  > for the procedures on this claim.
  >
  > A payer can still refuse a claim for reasons these checks do not cover.

- **A diagnosis no procedure line points at** is named: *No procedure line
  points at: ...*. Such a diagnosis is sent on the claim but justifies no line.
- **When a CMS list is not loaded** the window says which one, and that those
  rules were not checked. See **The reference data keeps itself current**
  below for how the lists get loaded.

The button changes nothing on the claim. It is the quickest way to check a
diagnosis you have just typed, before saving.

## Clearing a tag

1. Read the explanation (hover or click the tag).
2. Correct the claim — the diagnosis, modifier, payer, patient's insurance
   record, or whatever the explanation points to. When the problem is on the
   patient's record, double-click the *MedRec* column to open it from the
   list.
3. **Save** the claim. The checks run again; a tag whose problem is gone is
   removed.

Some tags call for judgement rather than a correction. *Denied Before*, for
instance, says this payer has often refused these codes; the claim may be
perfectly right and simply need supporting documentation. In that case the tag
can stay: it is a warning, and the claim can still be sent.

Press **Refresh** on the list after working a few claims to see what is left.
The count on the dashboard updates on its next refresh.

# The claim checks

This chapter lists every check Mp10 runs on a claim, the tag each one places,
what the tag means and what to do about it.

## How a tag is placed

- **The checks run every time a claim is saved** in the claim window. The
  diagnosis-side checks also run as you edit the procedure lines and
  diagnoses, so their tags can appear before you save.
- **Each check starts by removing its own tags** and adds a tag back only if it
  still finds the problem. The tags on a saved claim therefore always describe
  the claim as it was last saved. Fix the problem, save, and the tag is gone.
- **A tag never stops a claim from being saved or sent.** Each is a warning.
  The coder or biller decides, because the claim may be correct and the rule
  may not apply to it.
- **A check places a tag once per claim**, however many lines have the
  problem. Hover over the tag or click it to see every line it is about.
- **Three checks also offer a correction** when you save: the date-of-birth,
  sex and payer-on-file checks. Each asks first and changes nothing unless you
  answer **Yes**.
- **Tags you add by hand are different.** No check removes them. They stay
  until you remove them, and clicking one says it was added by a user.
- **Some checks need reference data**: the ICD-10 code set, the CMS fee
  schedule, the NCCI tables, the CMS diagnosis lists, and the denial history.
  The first four keep themselves current -- AutoTasks downloads each new release from CMS and
  imports it (see **The reference data keeps itself current** below). The
  denial history is built from your own remittances: each posted remittance
  adds to it, and the administration module's **Update Data Dictionary**
  rebuilds it when a newer version of Mp10 learns something the history on
  file does not have yet, and skips it otherwise. **File → Rebuild → Rebuild
  Denial History** always rebuilds, and takes a few minutes. Where data is missing,
  the check does nothing and places no tag. A missing tag is not proof that
  a claim is clean.
- **After a rebuild, old Denied Before and Refused For This Patient tags are
  checked again.** Both tags are saved with the claim, so a change in the
  rules would otherwise reach a tagged claim only when someone saves it. When
  a rebuild finishes, every claim carrying either tag is checked again and
  the tag is removed where the check no longer finds anything, as saving the
  claim would. No tag is added and no other tag is touched. If the rebuild is
  cancelled or does not finish, the tags are not checked. The rebuild's
  closing message says how many claims were checked and how many tags were
  removed. If such a claim also carries an error tag, the dashboard's
  error-tag count includes it that week, as if it had been saved again.

Secondary claims that Mp10 creates automatically after a primary payment are
checked when someone opens and saves them.

## Summary

| Tag | The claim has… |
|---|---|
| Missing ICD10s | No diagnosis codes |
| ICD10 Relation | A line pointing at a diagnosis that is not on the claim |
| Wrong Side ICD10 | RT with a left-side diagnosis, or LT with a right-side one |
| ICD10 Side Unspecified | RT or LT with a diagnosis that leaves the side unspecified |
| Bilateral CPT, One-Side ICD10 | A surgical code with modifier 50 and diagnoses for one side only |
| ICD10 Excludes1 Conflict | Two diagnoses ICD-10-CM says are never coded together |
| ICD10 Sequence | Diagnoses in an order a "code first" instruction contradicts |
| ICD10 Not Found | A diagnosis that is not an ICD-10-CM code at all |
| ICD10 Not On NCD List | A mammogram or bone density line whose diagnoses are not on the CMS coverage list for that study |
| ICD10 Not Valid As Primary | A line whose only diagnoses are ones Medicare does not accept as the first diagnosis |
| Modifier 50 Not Allowed | Modifier 50 on a code the fee schedule does not allow it on |
| Modifier 50, Units Over 1 | Modifier 50 on a line with more than one unit |
| Modifier 50 With RT/LT | Modifier 50 and RT or LT on the same line |
| RT/LT On Bilateral CPT | RT or LT on a code that already means both sides |
| NCCI Pair, Never Together | Two codes NCCI never pays together |
| NCCI Pair Needs Modifier | Two codes NCCI bundles unless a modifier shows they were separate |
| Units Over MUE | More units of a code than the CMS limit allows |
| Payer Not On Patient | A payer that is not on the patient's insurance record |
| Insurance DOB Mismatch | A date of birth different from the one the payer reported |
| Insurance Sex Mismatch | A sex different from the one the payer reported, or none at all |
| Sex Conflict | A diagnosis or a procedure that belongs to one sex, on a patient recorded as the other |
| Medicare Part B Inactive | A claim to Medicare Part B for a patient whose last Medicare eligibility says Part B is not active |
| Denied Before | Codes this payer has refused often and recently, or a diagnosis it refused and never paid |
| Missing Performing Physician | No performing physician, to a payer that has refused claims sent without one |
| Refused For This Patient | A code this payer refused for this same patient, with nothing paid for it since |
| Prior Auth Missing | A code your rules say this payer wants a prior authorization for, and no authorization on the claim |
| Physical Status Missing | An anesthesia-code line with no P1-P6 modifier, for a payer that usually bills one |
| POA Missing | An inpatient claim with a diagnosis that has no POA answer |

## Diagnosis codes

### Missing ICD10s

The claim has no diagnosis codes at all. Payers reject a claim without them.
Add the diagnoses and save.

### ICD10 Relation

A procedure line's diagnosis pointer names a diagnosis that is not on the
claim. For example, the line points at diagnosis 3 but the claim has only two.
Correct the pointer on the line, or add the missing diagnosis.

### Wrong Side ICD10

A line carries modifier **RT** (right) and its diagnosis is for the **left**
side, or **LT** with a right-side diagnosis. The modifier and the diagnosis
contradict each other, and payers reject the line. Correct whichever of the
two is wrong.

The check reads the **first** diagnosis the line points at. Diagnoses that
have no side at all are never questioned.

### ICD10 Side Unspecified

A line carries RT or LT, but its diagnosis is the "unspecified side" code of a
family that has right and left codes. The modifier says which side; the
diagnosis should too. Replace it with the side-specific code.

### Bilateral CPT, One-Side ICD10

A **surgical** procedure (codes 10000 to 69999) carries modifier **50**
(bilateral), and every diagnosis the line points at is for one side only.

The bilateral procedure is supported, and no tag is placed, when:

- the line points at a **bilateral** diagnosis, or
- it points at both a right and a left diagnosis, or
- the claim carries the **same diagnosis for the other side** (or its
  bilateral form) anywhere in its diagnosis list, even if the line does not
  point at it.

Diagnostic procedures such as imaging are not checked. On those, a one-sided
finding on a bilateral exam is correct coding.

An administrator can exempt whole diagnosis families from the three side
checks with the **BILLING / ICD10-LATERALITY-EXCLUDE** setting in the System
Registry: a comma-separated list of code prefixes. It is empty by default.
The claim window reads it; the MpWeb overnight re-tag does not, so an
exempted family can still be tagged there.

### ICD10 Excludes1 Conflict

Two diagnoses on the claim are a pair that ICD-10-CM marks **Excludes1**:
conditions that should never be reported together. The classic example is
type 2 diabetes (E11.9) together with type 1 diabetes (E10.9). An Excludes1
note on a category or chapter applies to every code beneath it.

Clicking the tag names the two codes and the note that forbids them. Since
2017 the guidelines allow such a pair when the two conditions are genuinely
unrelated, so this is the coder's decision. Remove the code that does not
belong, or leave both if they are unrelated.

The coder sees the same pair earlier, in the *Warnings* column of the encounter's
**Coding** screen: see the Patients and Billing guide.

### ICD10 Sequence

A diagnosis carries a **"code first"** instruction naming another diagnosis
that is on the claim, but the claim lists them the other way round. For
example, a rib fracture listed before the associated spinal cord injury, which
should come first.

Clicking the tag says which code should come first. Reorder the diagnoses and
save. The order on the claim is the order sent to the payer.

### ICD10 Not Found

A diagnosis on the claim is not in the ICD-10-CM table under any spelling:
a number typed into the code cell, a code with a character too many, or an
old ICD-9 code. Dots do not count, because the claim is sent without them:
`M545` is the real M54.5 and is not tagged.

The tag does not stop the claim from being sent. Correct the diagnosis on the
claim's ICD10 tab and save. The tag is checked each time the claim is saved,
in the claim window and in MpWeb. Claims saved before this check existed are
not tagged until they are saved again.

### ICD10 Not On NCD List

For some studies CMS publishes the complete list of diagnoses that justify
them, in a **National Coverage Determination** (NCD). Medicare refuses a line
whose diagnosis is not on the list, and Medicare Advantage plans follow the
same lists. Mp10 holds the lists for these procedures:

| Procedure codes | CMS list |
|---|---|
| 77065, 77066, G0279 (diagnostic mammography) | NCD 220.4, the diagnostic part |
| 77067 (screening mammography) | NCD 220.4, the screening part: the diagnosis must be Z12.31 |
| 77080, 77081, 77085, 77078, 76977, G0130 (bone density) | NCD 150.3 |

The tag is placed when a line with one of those codes points at diagnoses and
**none of them** is on the list for that study. A line that points at no
diagnosis is left to *ICD10 Relation* and *Missing ICD10s*.

Most of the time the diagnosis is right and the **pointer** is wrong. On a
claim with a mammogram and a bone density study, the mammogram line points at
the bone diagnosis, or the other way round. The explanation says so when it
sees it:

> Line 1, 77066 points at M85.89. CMS NCD 220.4 (diagnostic mammography) lists
> none of its codes. M85.89 is on NCD 150.3, the list for 77080 on line 2:
> check the line's pointer.

Correct the line's *Diag* pointer, or the diagnosis, and save. For a screening
mammogram the explanation names the code the line needs: *A screening
mammogram needs Z12.31*.

The check runs for every payer, each time the claim is saved, in the claim
window, on claims Mp10 creates automatically, and in MpWeb. **Analyze 837**
prints the same sentences. It needs the CMS lists loaded (see **The reference
data keeps itself current**); without them it places no tag.

### ICD10 Not Valid As Primary

Medicare's claim editor keeps a list of diagnoses it does not accept as the
**first** diagnosis of a service: codes that describe a circumstance or a
consequence rather than the illness or injury itself, and so are expected
after another diagnosis. A line that points only at such codes is refused.

The tag is placed when a line points at one or more diagnoses, **every one of
them** is on that list, and the first is not a Z code. Z codes are left alone:
many of them are the correct first diagnosis for a screening or a follow-up
visit.

> Line 1, 72040 points only at M40.12. Medicare's code editor does not accept
> M40.12 as the first diagnosis. Add or point at the condition that was
> examined first.

Add the diagnosis for the condition that was examined, or point the line at
it if it is already on the claim, and save. As soon as the line points at one
diagnosis that is not on the list, the tag clears.

The check runs for every payer and every procedure, in the same places as
*ICD10 Not On NCD List*, and needs its CMS list loaded.

## Modifiers and the CMS fee schedule

These checks compare a line's modifiers with the **bilateral surgery
indicator** in the CMS Medicare Physician Fee Schedule. AutoTasks imports
each quarter's file automatically; the MpAdmin menu remains for loading one
by hand. A code the fee schedule does not list is not checked, and neither
is indicator 3, on which payers disagree.

### Modifier 50 Not Allowed

Modifier 50 is on a code whose indicator is **0**, **2** or **9**. On those
codes the payer does not accept a bilateral adjustment:

- **0:** the procedure cannot be billed as bilateral.
- **2:** the code already covers both sides.
- **9:** the concept does not apply.

Remove modifier 50. If the procedure was really done on both sides of a code
with indicator 0, bill each side as the payer requires.

### Modifier 50, Units Over 1

A line with modifier 50 carries more than one unit. A bilateral procedure is
one line with one unit. Set the units to 1.

### Modifier 50 With RT/LT

Modifier 50 and RT or LT are on the same line. They are never used together:
use either modifier 50 on one line, or one RT line and one LT line.

This check and the previous one need no fee schedule data, so they work at
every site.

### RT/LT On Bilateral CPT

A line carries RT or LT on a code whose indicator is **2**, meaning the code
itself already describes both sides. Remove the side modifier.

## NCCI edits

The National Correct Coding Initiative (NCCI) publishes which codes cannot be
billed together and how many units of a code are plausible. AutoTasks imports
each quarter's tables automatically; the MpAdmin menus remain for loading
them by hand. Each payer is checked against either the professional or the
facility table, depending on whether the payer is set up as professional.

### NCCI Pair, Never Together

Two codes on the claim form a pair that NCCI never pays together on the same
day, **whatever modifier** is used. One of them should not be on the claim.
Clicking the tag names the pair.

### NCCI Pair Needs Modifier

Two codes on the claim form a pair that NCCI bundles together, unless the
second code is marked as a separate service. No tag is placed when the second
code's line carries one of these modifiers:

```
24  25  27  57  58  59  78  79  91  XE  XS  XP  XU
```

No tag is placed either when one line is RT and the other LT.

If the two services really were separate, add the modifier that documents why.
If they were not, remove the bundled code.

**Both pair checks run only for payers that ask for them.** An administrator
turns them on per payer by ticking **Check NCCI PTP pairs** on the X12 tab of
the insurance company's record. Payers without the tick are never checked for
pairs.

### Units Over MUE

A code carries more units than its Medically Unlikely Edit (MUE), the CMS
limit for one patient on one day. Depending on the code, the limit applies to
each line or to the claim's total for that code. This check runs for every
payer.

Bilateral billing is allowed for: one RT line and one LT line of the code, or
2 units of a code whose fee-schedule indicator says it may be billed
bilaterally. Correct the units, or check whether the service was entered
twice.

**Facility payers add up per code and revenue code.** Where the limit applies
to the claim's total, a claim to a payer checked against the facility table
(one not set up as professional) counts the units of each code **on each
revenue code** separately. A surgery billed once on 490 for the operating room
and once on 272 for the materials is not tagged; the same code twice on 490
still is. The tag's explanation then gives the revenue code, for example
*47562 rev 490 (units 2, MUE 1, MAI 2)*. A professional payer's claims add up
per code, whatever the revenue code.

## Payer and patient

### Payer Not On Patient

The claim's insurance, or its secondary insurance, is a payer that does not
appear on the patient's insurance record. A payer counts as on file when the
name matches, or when it has the same payer ID as one the patient has. Claims
like this are rejected far more often than others.

When you save, Mp10 names the payers the patient does have and asks whether to
**add the claim's payer to the patient's insurances**, carrying over the
claim's policy number:

- Answer **Yes** if the patient's record is out of date. Then check the member
  number and effective date on the patient's record.
- Answer **No** if the claim is wrong. Use the magnifier beside the claim's
  insurance to pick one of the payers the patient has.

### Insurance DOB Mismatch

The date of birth the claim will send differs from the date the payer reported
in the patient's latest **eligibility response**. Mp10 prefers a response from
the claim's own payer and says so when the response came from a different one.

When you save, Mp10 shows both dates and asks whether to use the payer's date.
If you answer **Yes**, the date is written to the patient's **insurance record
for that payer**, which is the date claims to that payer send. The patient's
own date of birth on the patient record is **not** changed: the payer's file
can be the wrong one, and the clinical record must stay as it is.

### Insurance Sex Mismatch

The patient's sex on the patient record differs from what the payer reported
in the latest eligibility response, **or the patient record has no sex at
all**. A blank is a real problem: the claim then sends "unknown", and the
eligibility request leaves out the patient's date of birth too.

When you save, Mp10 asks whether to use the payer's answer. If you answer
**Yes**, the patient record is updated, because both claims and eligibility
requests take the sex from there.

### Sex Conflict

A diagnosis or a procedure on the claim belongs to one sex, and the patient's
record says the other. Payers refuse these outright. The check compares the
patient's record with the codes on the claim, so it needs no eligibility
response:

- **A diagnosis.** A line points at a diagnosis that CMS lists as female-only
  (3,431 codes) or male-only (529 codes).
- **A procedure.** The line's procedure code belongs to one sex, whatever
  diagnosis it points at, and even when it points at none:

| Procedure codes | Belongs to |
|---|---|
| 54000-55899 (male genital system) | Male |
| 56405-58999 (female genital system) | Female |
| 59000-59899 (maternity care) | Female |
| 76801-76828, 76830, 76831 (obstetric or transvaginal ultrasound) | Female |
| 77067, 77063 (screening mammography) | Female |

> Line 1, 76856 points at N83.201, a female-only diagnosis, and the patient is
> recorded as male. Check the patient's sex and the diagnosis.

> Line 1, 77067 is a female-only procedure (screening mammography), and the
> patient is recorded as male. Check the patient's sex and the procedure.

Nearly always the **patient's record** is what is wrong. Double-click the
*MedRec* column to open the patient, correct the sex, and save the claim
again. Otherwise the diagnosis or the procedure was entered on the wrong
patient.

This is not the same check as *Insurance Sex Mismatch*, which compares the
patient's record with what the payer reported. On save Mp10 asks that question
first; if you accept the payer's answer, *Sex Conflict* is judged with the
corrected sex. A patient whose record has no sex is left to *Insurance Sex
Mismatch*.

The diagnosis half needs the CMS lists loaded; the procedure half does not.

### Medicare Part B Inactive

The claim goes to **Medicare Part B**, and the patient's latest Medicare
eligibility response says Part B is **not active**. Medicare refuses such a
claim with reason 27 and remark MA01, "expenses incurred after coverage
terminated". It usually happens to a patient who has Medicare Part A only
and is covered by another plan: a Medicare Advantage, Platino or
government plan. That other plan is the one that pays.

Clicking the tag gives the date of that eligibility response and names the
patient's other insurance. Change the claim's payer to it and save; the tag
clears. If the patient has started Part B since then, check Medicare
eligibility again and save the claim.

- Only the newest Medicare response counts. A newer answer that says Part B
  is active removes the tag.
- A patient with no Medicare eligibility response on file is never tagged.
- Which plans are Medicare Part B: those whose payer id is in
  **BILLING / MEDICARE-PARTB-PAYERIDS**, a comma list, `00973` unless your
  site changes it. Medicare Advantage plans carry their own payer ids and are
  never tagged.
- It runs on every claim save and on Auto-claim, and counts in the dashboard's
  claims with error tags.

### Denied Before

This payer has refused these codes before, **often and recently**. Mp10 learns
this from remittances that paid nothing for a line, and from payer rejections.
Clicking the tag names the code, the diagnosis, how often it was refused and
the payer's own reason.

To avoid crying wolf, the tag is placed only when all of these are true:

| Rule | Default |
|---|---|
| Refusals of the same payer, code and diagnosis | 2 |
| Refusals on at least this many different check dates | 3 |
| Refusals as a share of all this payer's remittance lines for the code | 20% |
| The most recent refusal is no older than | 6 months |
| Refusals counted from the last | 24 months |

Refusals that are not really a refusal of the service are ignored: patient
responsibility, duplicates, coordination of benefits, contractual
adjustments and reporting-only codes. Remark codes never count on their own.

A refused line that was charged one cent is ignored too. Quality-reporting
codes are billed at $0.01 and come back unpaid by design, so they are not a
refusal of a service. Mp10 learns nothing from them, and a claim that carries
one is not tagged for it.

**A diagnosis the payer refused and has never paid.** Some codes are paid
almost every time and refused only with the wrong diagnosis. Their refusal
rate is far below 20%, so the rules above never place the tag. For refusals
about the diagnosis there is a second, narrower rule. The tag is placed when a
line points at a diagnosis that this payer:

- has refused that code with, for a reason about the diagnosis, and
- has **never paid** that code with, in the last 24 months.

One such refusal is enough, and the code's overall refusal rate does not
matter. Clicking the tag says so: the line ends with *has not paid 77066 with
this diagnosis in the last 24 months*. As soon as the payer pays the code with
that diagnosis, this rule stops applying to it. The line must point at the
diagnosis: a line with no diagnosis pointer never places the tag this way.

**Correcting the diagnosis can clear the tag.** A payer that refuses a code
because of the diagnosis has usually paid the same code with other diagnoses.
Mp10 remembers those as well: each paid remittance line is recorded with the
payer, the code and the diagnosis its claim line pointed at.

When the payer's reason was about the diagnosis, the tag is not placed on a
claim whose lines for that code point **only at diagnoses this payer has paid
that code with**. So when you correct the diagnosis on a tagged claim, point
the line at it and save, the tag goes away if the payer has paid the code with
the new diagnosis.

The reasons that count as being about the diagnosis are denial reason codes
**11** (the diagnosis is inconsistent with the procedure), **50** (not
medically necessary) and **167** (the diagnosis is not covered).

The tag stays when:

- the payer refused the code for another reason, such as the fee, a modifier,
  a prior authorization or eligibility. Changing the diagnosis cannot fix
  those;
- a line with that code has no diagnosis pointer, or also points at a
  diagnosis the payer has not paid the code with in the last 24 months. A
  diagnosis the payer has never seen is not evidence either way;
- the payer has refused the code with the very diagnosis the line points at
  and has never paid it with that diagnosis.

**The history remembers the claim as the payer saw it.** When you correct a
refused claim, the refusal stays recorded against the diagnosis and the code
that were refused, not against the corrected ones. The same holds for
payments: each is recorded with the diagnosis the claim carried when it was
paid.

A payment counts from the moment its remittance is posted. One case teaches
nothing: a code billed on two lines of the same claim that point at different
diagnoses, because the remittance does not say which line it paid.

This tag is evidence, not a rule. The claim may be entirely right this time.
Check that the diagnosis supports the procedure, attach documentation if the
payer usually asks for it, and send the claim.

The thresholds are System Registry settings under **BILLING**, named
**DENIAL-MIN-COUNT**, **DENIAL-MIN-DATES**, **DENIAL-MIN-RATE**,
**DENIAL-RECENT-MONTHS**, **DENIAL-MONTHS** and **DENIAL-IGNORE-CODES**.
**DENIAL-REASONCODES** narrows the warning to a list of denial reason codes;
empty, the default, counts every reason. **DENIAL-DX-REASONS** lists the
reason codes that are about the diagnosis (`11,50,167` by default); stored
empty, a paid diagnosis no longer clears anything. **DENIAL-PAID-MIN** is how
many paid lines a diagnosis needs before it counts (1 by default).
**DENIAL-DX-MIN** is how many refusals of a diagnosis the payer never paid
place the tag (1 by default; 0 turns that rule off). A site that has not built
its denial history never sees this tag.

### Missing Performing Physician

The claim has no **performing physician**, and this payer has refused claims
sent without one. Without it the claim goes out with no rendering provider,
and whether that is accepted is up to the payer: many pay such claims, some
refuse every one. So a blank field alone places no tag. Mp10 learns which
payers refuse from the remittances you post: a claim with no performing
physician that paid nothing with reason **206** (National Provider
Identifier missing) or remark **N290** (missing rendering provider
identifier).

The tag is placed when the payer has refused at least **DENIAL-MIN-COUNT**
such claims (2 by default) in the last **DENIAL-MONTHS** (24). Clicking it
names the payer, how many claims it refused, the last one, and the reason.
Fill in the performing physician and save; the tag clears.

Auto-created claims never have a performing physician, so they carry this tag
whenever their payer is one of these.

### Prior Auth Missing

Your own rules say this payer wants a prior authorization for a code on the
claim, on its date of service, and the claim has none. Clicking the tag names
the payer, the code and the date the rule starts. Enter the number on the
encounter or on the claim and save; the tag clears.

The rules are a table you keep, **Prior Auth Rules**, under **Tables** and on the
ribbon in Billing, and under **File** in Admin. The *Patients, Billing and Payments*
guide, chapter *Prior authorizations*, shows how to keep it. It works like Insurance Companies: the
browser on top, the highlighted rule's details below it, and you can leave it open while
you work elsewhere. Each row is a payer, a range of codes, and optional first
and last dates of service. For one code, enter it in both code fields. Modifiers
do not matter: a rule for 72148 also covers 72148 TC.

- The table starts empty, and **with no rows this tag is never placed**.
- Supervisors and administrators can change it. Anyone who can open it can read it.
- Leave **Insurance** blank for a code range every payer requires an authorization for.
- Mp10 does not work these rules out for you. Add one when a payer says it requires
  an authorization. Refusals for a missing authorization often do not say so: the
  reason may name something else entirely.
- A value starting **ACC:** in the claim's authorization field is not sent as an
  authorization, so it counts as none.
- The tag warns and never blocks. It can sit beside *Denied Before* on the same claim.

A claim only gets the tag when it is next saved, so adding a rule changes nothing on
claims already saved. **Show Matching Claims** on the rules screen lists the claims a
rule matches that have no authorization and are still worth acting on, and writes
nothing. It opens beside the rules window, and it hides and comes back with it when you
go to another browser and return, as do the claims and patients you open from it. Fully
paid and overpaid claims are left out unless you tick **Include paid claims**. In Billing, double-click a
line or press **Open Claim** to work on the claim, and double-click the record number to
open the patient. Claims that get their number drop off the list. **Print** previews the
list as a report, by code, with a total.

**BILLING / DENIAL-PERFPHYS-CODES** lists the reasons that count
(**206,N290**); empty switches the check off. A claim refused for this and
later corrected by filling in the physician no longer counts, so the payers
are learned from the claims still left blank. A site that has not built its
denial history never sees this tag.

### POA Missing

Institutional only. The claim is inpatient (its type of bill starts with 11)
and at least one diagnosis of the encounter has no POA (present on admission)
answer. Clicking the tag names the
codes.

The coder answers them on the encounter's **Coding** screen in Patients10
(Icd10s tab, *POA* column): Y, N, U, W, or 1 for a code that is exempt from
POA reporting. Then open the claim and press **Save**; the tag clears.

Mp10 does not guess. A blank answer is sent to the payer as nothing at all,
which the payer accepts only for exempt codes, so a claim still carrying this
tag is likely to be refused.

### Physical Status Missing

An anesthesia-code line (00100-01999) has no physical status modifier, P1 to P6,
and this payer carries one on at least **20%** of its anesthesia-code lines in
the claim history. Clicking the tag names the line and the payer's share. Add
the modifier and save; the tag clears.

- It runs on every claim save, at every site, whether the claim was made by hand
  or by Auto-claim. Neither guesses the physical status from history. Where the
  encounter's **Anesthesia** tab records it (setting **BILLING /
  ANESTHESIA-TIME**), an anesthesia line added afterwards, by hand or by
  Auto-claim, gets it and the tag does not appear; the tag's explanation then
  adds *Record it on the encounter's Anesthesia tab: anesthesia lines added
  after that get it.* Lines already on the claim are not changed when the
  status is recorded later: add the modifier yourself. Without a recorded
  status, Auto-claim's anesthesia claims carry this tag until a biller adds it.
- A site whose payers never bill P1-P6 never sees it, and there is no table to keep.
- It counts in the dashboard's claims with error tags.

### Refused For This Patient

This payer has already refused one of the claim's codes **for this same
patient**, and has not paid that code for the patient since. Clicking the
tag names the code, the date of the refusal, and the payer's own reason —
both halves of it: the adjustment code and the remark that says what was
wrong, such as missing credentialing data or a modifier the payer expects.

This is the strongest warning Mp10 gives about a payer's behaviour. Measured
on real data, a code the payer refused for a patient is refused again about
two times out of three; once the payer has paid it, a later refusal is rare.
That is why a payment clears the tag: if the payer paid the code for this
patient after refusing it, nothing is shown.

Fix what the reason names before sending: an authorization, the provider's
credentialing with that payer, a modifier, or a frequency limit. If the
claim is right as it is, send it — the tag is a warning, as always.

The same check runs **when an order is placed** on an encounter, and a
message names the refused code when the encounter is saved. The
**Mp10 Orders** guide describes it, with the duplicate-order warning that
runs at the same time.

It looks back as far as **BILLING / DENIAL-MONTHS** (24 months by default)
and ignores the same reasons **BILLING / DENIAL-IGNORE-CODES** lists, the
settings Denied Before uses. A refused line that was charged one cent never
counts, as for Denied Before.

## The reference data keeps itself current

AutoTasks, the background service, checks the CMS website once a day. When
CMS publishes a new quarter of the fee schedule or the NCCI tables, AutoTasks
downloads and imports it. When CMS publishes the yearly ICD-10-CM code set,
effective each October 1st, AutoTasks downloads and imports that too, and
writes a report of every code that changed next to the downloaded files.
Nobody has to remember a quarter or a year again; the MpAdmin import menus
remain for loading a file by hand.

The **CMS diagnosis lists** behind *ICD10 Not On NCD List*, *ICD10 Not Valid
As Primary* and *Sex Conflict* are kept the same way, and are loaded for the
first time by the administration module itself: **Update Data Dictionary**
downloads them from CMS at its end whenever one of them is empty, and says
what it loaded. If the CMS website cannot be reached at that moment,
AutoTasks loads them at its next nightly check, and **File → Code Sets →
Download CMS Diagnosis Lists from CMS** loads them on request. After that
AutoTasks picks up each revision CMS publishes: the coverage lists a few
times a year, the Medicare list every autumn.

CMS rearranges its web pages from time to time. If a page AutoTasks reads
stops answering for a week, or no longer shows what it used to, AutoTasks
says so in the same e-mail instead of quietly finding "nothing new". The
lists already loaded stay in use, and a newer one can be loaded by hand from
the same menu. The AutoTasks guide lists these warnings.

After any check that imported, downloaded or failed something, AutoTasks
sends an **email** saying exactly what it did -- a new ICD-10 year arriving
included. A quiet check, when CMS has published nothing new, never sends
mail.

The System Registry entries behind this:

| Entry | Default | Meaning |
|---|---|---|
| AUTOTASKS / FETCH_CMS | YES | NO switches the daily CMS check off entirely |
| AUTOTASKS / CMSFETCH_CHECK_HOURS | 24 | Hours between checks |
| AUTOTASKS / CMSFETCH_PATH | a cms folder beside AutoTasks.exe | Where the downloaded files and the ICD-10 change reports land |
| CMSFETCH / NOTIFY_EMAIL | empty | Who gets the result email; commas between addresses |

With **CMSFETCH / NOTIFY_EMAIL** empty, the email goes to **ERRORREPORTS /
NOTIFY_EMAIL** instead. With both empty, no email is sent and the AutoTasks
log still records everything. AutoTasks must have its outgoing mail (SMTP)
settings configured, as for backup notices.

## Switching a check off, or narrowing it

Most checks have no off switch: they warn, they never block, and a tag costs
nothing when the claim is right. Where a site can turn one off or narrow it:

| Check | How |
|---|---|
| NCCI Pair, Never Together / Needs Modifier | Per payer, **off by default**: tick **Check NCCI PTP pairs** on the X12 tab of the insurance company's record |
| Units Over MUE, the modifier-50 checks | No switch once the tables are loaded. **AUTOTASKS / FETCH_CMS = NO** stops future quarters from loading |
| The three side checks | **BILLING / ICD10-LATERALITY-EXCLUDE**: diagnosis-code prefixes to leave alone (claim window only) |
| Denied Before | The **BILLING / DENIAL-...** thresholds above; a very high DENIAL-MIN-DATES silences it, DENIAL-REASONCODES narrows it, an empty DENIAL-DX-REASONS stops paid diagnoses from clearing it, DENIAL-DX-MIN 0 stops a refused, never-paid diagnosis from placing it |
| Refused For This Patient | No switch. **BILLING / DENIAL-MONTHS** shortens how far back it looks; **DENIAL-IGNORE-CODES** names reasons that never count |
| Missing Performing Physician | **BILLING / DENIAL-PERFPHYS-CODES** empty switches it off; DENIAL-MIN-COUNT and DENIAL-MONTHS set how many refusals it takes |
| Prior Auth Missing | Only what your **Prior Auth Rules** table says: no rows, no tag |
| Physical Status Missing | No switch. It only speaks for a payer whose anesthesia lines carry P1-P6 at least 20% of the time |
| ICD10 Not On NCD List, ICD10 Not Valid As Primary, Sex Conflict | No switch. Each needs its CMS list loaded: where a list is not loaded that check places no tag, and the **?** button on the ICD10 tab says which list is missing. The procedure half of Sex Conflict needs no list |
| Medicare Part B Inactive | **BILLING / MEDICARE-PARTB-PAYERIDS** names the Medicare Part B payer ids (default 00973); empty switches it off. It only speaks when a Medicare eligibility response exists |
| Everything else | Always on. The DOB and sex checks only speak when an eligibility response exists to compare against |

## Tags you may see on older claims

Earlier versions placed **Missing Right ICD10** and **Missing Left ICD10**.
Those checks were replaced by the side checks above. The old tags are removed
automatically the next time such a claim is saved.

# Unbilled encounters

## What an unbilled encounter is

An **unbilled encounter** is an active encounter dated in the last 90 days that
has **no claim**. Every one of them is one of two things:

- a visit that happened and has **not been billed yet** — revenue the practice
  has earned and not asked for; or
- an encounter that should **not** be billed at all, most often because the
  patient **did not show up** after the encounter had been created.

Encounters created ahead of time for future dates are not counted; the card
lists them separately as *upcoming encounters pre-created*.

## Why it matters

- **Filing deadlines.** Every payer gives a limited time after the date of
  service to submit a claim. An encounter left unbilled past that limit is
  revenue that can no longer be collected. The **"Oldest unbilled since"** date
  at the bottom of the Billing card tells you how close the oldest one is.
- **A clean count is a useful count.** If no-shows are left in the list, the
  number grows with encounters nobody will ever bill, and the real unbilled
  visits hide among them. A billing team that trusts the number to mean
  "visits still to bill" can work it to zero every week.
- **Reports and statistics.** Encounters that never took place inflate visit
  counts, productivity figures and census reports until they are marked
  inactive.

Aim to keep the number low and the oldest date recent. Look at it daily; work
it at least weekly.

## Working the list

Click **unbilled encounters** on the Billing card. The Unbilled Encounters grid
opens on the same 90 days the card counted. Its **Ordered** column says what
each patient came for, from the encounter's orders; the orders icon beside
the date opens them, to check or to add orders while billing. An encounter
with nothing in Ordered had no orders entered, and has to be billed from the
paperwork. The **Mp10 Orders** guide explains why entering orders at
registration speeds billing up. For each encounter:

- **If the visit took place**, bill it as usual. Once it has a claim it leaves
  the list.
- **If the patient did not show up**, or the encounter was created by mistake,
  mark it **inactive** as described below.

### Days left to file

The grid's **DaysLeft** column, after the date, is how many days remain to
file the claim with the payer: the encounter's date plus the payer's **Days
to file claims** (Insurance screen), less today. **0** is the last day. It is
blank when the encounter already has a claim or the payer has no deadline set
(Days to file claims at 0). Click the column's header to sort by it: the most
urgent first, blanks last.

- **Pink rows** have 7 days or fewer left. Bill these first.
- **Rose rows** (a deeper pink) are **past** the deadline (a negative number).
  The payer may refuse them as late.

Inactive encounters are never painted.

## Inactivating a no-show encounter

1. In the Unbilled Encounters grid (or the Encounters grid in the Patients
   module), **double-click the encounter** to open it.
2. On the first tab of the encounter window, tick **Inactive encounter**. In
   the institutional Patients module the box is worded *Inactivate the
   encounter*; it is the same setting.
3. **Save** the encounter.

Inactivating is the only way to take a visit out of the lists: encounters
are never deleted, so their history, signature and any payment stay on
file.

What happens to an inactive encounter:

- It **leaves the unbilled count** and the dashboard's other encounter counts
  on the next refresh.
- It is **kept**, not deleted. Its history, notes and documents remain, and it
  still appears in the patient's record — shown in **grey** in encounter
  lists.
- It is left out of reports that count active encounters.
- **No charges can be posted** to it. If you later find the patient was in fact
  seen, open the encounter, clear **Inactive encounter**, save, and bill it as
  usual.

To see inactive encounters in the Unbilled Encounters grid, tick **Show
Inactive Encounters** in the grid's side panel.

Inactivate only encounters that genuinely will not be billed. An encounter that
is merely late in being billed belongs in the list until it is billed; marking
it inactive would hide revenue the practice is owed.

# Unpaid refusals

## What an unpaid refusal is

A payer often refuses **one line** of a claim and pays the rest. The
remittance (the 835) pays that line nothing and gives reason codes: an
authorization was missing, the diagnosis does not support the procedure, the
service is not covered. Once the other lines are paid and the remainder is
adjusted or charged to the patient, the claim reads *Fully Paid*, and the
refused line no longer shows anywhere. The *rejected claims* list does not
include it either, because that list is about the claim's last status, and
the claim's last status is paid.

Some of those lines can still be collected: by calling the payer, sending a
corrected claim, or appealing. Others cannot, and someone should decide that
on purpose rather than by forgetting about them.

The **Unpaid refusals** list shows every claim line a payer refused on a
remittance in the last 12 months that has **not been paid since**, either by
a later remittance or by a payment entered by hand on that procedure code.
Each line stays on the list until a biller records what was done about it.

A line is a claim and a 5-character procedure code. Modifiers are ignored,
because remittances, payments and claim lines often spell them differently.
As a result, two lines with the same code on one claim (an RT and an LT, for
example) are one line on the list, and if either is paid, the list treats
both as paid.

The list is part of the professional Billing module (PrBill10). It appears
once your administrator has run the *Update Data Dictionary* step for this
version.

## What the list leaves out

The list is meant to be finished, not just looked at, so it leaves out
refusals that need no work:

- **Reasons that are not refusals.** Reason codes 1, 2 and 3 (deductible,
  coinsurance, copay) are the patient's share, not a refusal. 18 is a
  duplicate of a claim already sent; work the original. 22 means another
  payer is primary; that work is done on the complementary claim. 246 is a
  code reported for information only. A line refused for one of these **and**
  another reason stays on the list. Remark codes (those starting with M, N or
  MA) never take a line off the list.
- **Lines charged one cent.** Quality-reporting codes are billed at $0.01 and
  come back unpaid by design.
- **Claims with nothing left for the insurance.** When the claim's insurance
  balance is $0.01 or less, its refusals leave the list. That balance is
  worked out the same way as in the ageing report. It reaches zero when the
  amount was assigned to the patient, moved to the complementary insurance,
  adjusted off, or paid under another code. A claim charged $0.00 is never
  treated as settled.
- **Refusals older than the window**, 12 months by default.
- **Lines already answered**, as described under *Recording an outcome*.

A payment entered by hand on the claim as a whole (with no procedure code, or
with a code that is not on the claim) does **not** clear a refused line. If
that payment does settle the refusal, record an outcome on the line.

## On the dashboard

The Billing card shows a line under the rejected claims:

> **N unpaid refusals · $X pending · oldest mm/dd/yy**

*Pending* is what the payers still owe on those lines (see below). *Oldest* is
the check date of the oldest refusal still waiting. The line is amber, and
clicking it opens the list. At zero it is plain and does nothing.

You see the line if your user can read remittances, payments, claim lines,
patients and the refusal outcomes. If it is missing and you work refusals,
ask your administrator.

## The list

The title gives the totals, for example:

> Unpaid refusals - 184 lines, $21,980 pending of $23,410 billed (12
> unpriced), 12 reasons - refused in the last 12 months - mark several lines
> to answer them at once

| Column | What it shows |
|---|---|
| Claim, MedRec, Patient, Service date, Insurance | The claim, as in the other dashboard lists |
| Code | The refused procedure code. *(not on claim)* means the code is no longer one of the claim's lines: it was replaced or removed after the refusal |
| Billed | The line's charge on the claim. Blank for a code no longer on the claim |
| Pending | What the payer still owes on the line: the claim's insurance balance, up to this line's charge. The lines of one claim share that balance, so together they never add up to more than the claim owes |
| Reason | The reason and remark codes from the remittance, with their wording, for example *[197] Precertification/authorization absent · [M62] Missing/incomplete/invalid treatment authorization code* |
| Refused on | The check date of the remittance that refused the line |
| Last outcome | Empty, or the last outcome recorded, for example *Resubmitted 12/02/2026 by JDOE, follow up 01/01/2027*, when the line came back |

The rows are sorted by reason, then newest refusal first, so lines refused
for the same reason sit together. Click a column heading to sort by it,
and type to search, as in the other lists.

- **Double-click** a row to open the claim, or double-click the *MedRec*
  column to open the patient.
- **Refresh** reads the list again; **Print...** gives you a paper copy.

### Codes no longer on the claim

When a refused code was replaced on the claim (one procedure code changed to
another) or removed, the line stays on the list marked *(not on claim)*,
with no amount. Deleting a refused line from a claim is not a decision about
it. Answer those lines, usually with *No action needed* and a note naming
the code that replaced it, or with *Written off*.

## Recording an outcome

When you have worked a line, or decided not to, record what was done.

1. **Mark the line(s).** Click a row to mark it. Ctrl-click marks several
   rows; Shift-click marks a range. Only the marked (filled) rows are
   answered.
2. Click **Record outcome...** or press **Enter**.
3. Pick the **Outcome**, fill in the **Follow up on** date when it asks for
   one, add a **Note**, and click **Save**.

| Outcome | Use it when | The line |
|---|---|---|
| Resubmitted | You sent a corrected claim | Leaves the list until the follow-up date |
| Appealed | You sent an appeal or a reconsideration | Leaves the list until the follow-up date |
| Called payer | You called and are waiting on the payer | Leaves the list until the follow-up date |
| Written off | The amount will not be collected | Leaves the list. A note saying why is required |
| Patient responsibility | The amount is the patient's to pay | Leaves the list |
| No action needed | Nothing is owed: replaced code, bundled service, refusal already resolved | Leaves the list |

The follow-up date must be after today. It starts at 30 days from today.
Notes can be up to 200 characters.

With **one line** marked, the window also lists that line's earlier
outcomes, newest first, with who recorded them. With **several lines**
marked, the same outcome, follow-up date and note go on each of them; each
line keeps its own refusal date and reason. That is the quick way to answer
a batch refused for one reason.

Recording an outcome does not post anything. A write-off is still entered as
an adjustment through payment entry in the usual way; the outcome records the
decision and who made it.

If **Record outcome...** is greyed out, your user can see the list but cannot
record outcomes; ask your administrator.

### When a line comes back

- **The follow-up date arrives** and the line is still unpaid: it returns to
  the list showing its last outcome. Work it again and record what happened.
- **The payer refuses it again** after your outcome, even one that took it
  off the list for good: it returns at once, because the new refusal is a new
  decision by the payer.
- **The payer pays it**: it leaves the list for good.

### Outcomes are a permanent record

Outcomes are never changed or deleted. Billing users can add them, not edit or
remove them, so the history always shows who decided what, and when. The
newest outcome is the one that counts.

To correct a mistaken outcome, tick **Show answered lines** beside *Record
outcome...*. The lines an outcome took off the list come back in grey, and
the title adds how many are answered. Mark the line and record the right
outcome; it replaces the old one, which stays in the history. Untick the box
to go back to the lines still waiting. The dashboard count never includes
answered lines.

## Settings

Your administrator can change three settings in the System Registry, section
**BILLING**:

| Entry | Default | Meaning |
|---|---|---|
| REFUSAL-SKIP-REASONS | 1,2,3,18,22,246 | Reason codes that need no work |
| REFUSAL-MONTHS | 12 | How far back refusals are listed, by check date |
| REFUSAL-FOLLOWUP-DAYS | 30 | The starting follow-up date for in-progress outcomes |

# The Patients dashboard

Patients10 shows a dashboard for admissions and the record room. All counts
cover **active encounters in the last 90 days** unless the card says otherwise.

## Encounters by Source

The number of encounters in the last 90 days, one line per source, largest
first; smaller sources are grouped as *other*. Clicking the card opens the
Encounters grid.

## Encounters missing something

Of the encounters in the last 90 days, how many have:

- **no ICD-10 coded**,
- **no patient signature**,
- **no insurance**, and
- **no eligibility** — insured encounters for which no eligibility response is
  on file. This line appears only at sites that run eligibility checks.

Each is a gap that will hold up the claim later. The card reads "Nothing
outstanding." when all four are zero. Clicking it opens the Encounters grid.

## Patient records

Of the patients seen in the last 90 days, how many have:

- **no HIPAA signature** on file, and
- **incomplete demographics** — no birth date, a missing address, city or ZIP
  code, or no usable telephone number at all.

The third line, **possible duplicate patients**, counts groups of records that
look like the same person across **all** patients on file. Click it to open the
list. Clicking elsewhere on the card opens the Patients grid.

## Incomplete records

The number of open incomplete records, broken down by how long ago the
encounter took place: 0–7 days, 8–30 days, 31–90 days, and over 90 days (in
red). This card has no 90-day limit — an old incomplete matters more than a new
one.

## Incompletes by physician

The five physicians with the most open incomplete records.

Clicking either incompletes card opens the Incompletes grid, for users who have
access to it.

# Quick reference

| You see | Do this |
|---|---|
| Claims with error tags above zero | Click the line, double-click each claim, hover or click each tag, correct, save |
| A diagnosis you are not sure about | On the claim's ICD10 tab, click the blue **?**: it checks every diagnosis on the claim |
| Unbilled encounters above zero | Click the line; bill the visits that happened, inactivate the no-shows |
| Old "Oldest unbilled since" date | Work that encounter first: its filing deadline is closest |
| Rejected claims above zero | Click the line, read the reason, double-click to correct and resubmit |
| Unpaid refusals above zero | Click the line, work each refusal (call, correct, appeal), then mark it and record the outcome |
| An outcome recorded by mistake | Tick **Show answered lines**, mark the grey line, record the right outcome |
| Claims with no status above zero | Click the line; check the oldest first, and resubmit any claim the payer never received |
| Possible duplicate patients | Click the line and review the records with whoever maintains patient records |
| Unsigned encounters | Collect the signature before the claim goes out |
| Red line in System health | Tell your server administrator the same day |
| "The refresh has stopped" | Close and reopen the module; report it if it recurs |
| A card you expected is missing | Ask your administrator to check your permissions |
