---
title: "Mp10 Appointments Calendar (MpXtrmCal10) — User's Guide"
subtitle: "Booking, moving and confirming appointments, shared live between every workstation"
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

**MpXtrmCal10** is the Mp10 appointment calendar. It shows a practice's
appointments as a day, week or month calendar, with one column for each
schedule (a room, a machine, a physician), and lets the front desk book,
move, confirm and cancel them with the mouse.

The calendar is a shared view of one table in the Mp10 database, called an
**appointment book**. Every workstation that opens the same book sees the
same appointments, and a change made at one workstation appears on all the
others within a few seconds, without anyone pressing anything. Chapter
[Working with other people at the same time] explains how.

This guide has two audiences:

- **Front desk and scheduling staff**: chapters 2 to 8 cover everyday use.
- **The administrator or IT person** who installs the calendar and decides
  which book each workstation opens: chapter 9 onwards.

# The calendar window

When the calendar opens it asks for your Mp10 user name and password, then
opens maximized on today's date in day view. The title bar names the book it
is showing, for example `Mp Appointments [appntmnts]`.

![MpXtrmCal10 in day view: two schedules side by side, the date picker on the left and the time scale down the middle. Appointment details are blurred.](images/mpxtrmcal10-day-view.jpg)

Across the top is a ribbon with three tabs:

| Tab | What it is for |
|---|---|
| **Calendar View** | The calendar itself: booking and managing appointments |
| **Grid View** | The same appointments as a list you can sort, filter, print and export |
| **Patients Grid** | The patient list, to look someone up without leaving the calendar |

## The date picker

The panel on the left is a small monthly calendar. Click a day to show it.
Days that have appointments are shown in **bold**. To show several days side
by side, drag across up to seven days in the picker.

## Views

The **Calendar View** group on the ribbon switches between:

| Button | Shows |
|---|---|
| **Daily View** | One day, one column per schedule, divided into time slots |
| **Work Week View** | Monday to Friday |
| **Week View** | All seven days |
| **Month View** | The whole month, one box per day |

Day and week views are where you work: appointments can be opened,
created and dragged there. Month view is for looking ahead.

The arrows on the bar above the calendar move to the previous or next day,
week or month.

## Schedules

Each column in day view is a **schedule**: whatever the practice books
separately, such as an exam room, an X-ray machine or a physician. The
column title is the schedule's name. Which schedules exist is set up by the
administrator (see [Schedules and labels]).

## Time scale

The **Time Scale** list on the ribbon sets the height of a slot: 10, 15, 20,
30 minutes or 1 hour. It only changes your screen, and only until you close
the calendar. The default for everyone is set by the administrator.

## Other ribbon buttons

| Group | Button | What it does |
|---|---|---|
| Reminders | **Open Upcoming Reminders** | The list of appointments whose reminder is due |
| Reminders | **Print Calendar** | Page setup, then a print preview of the current view |
| App Details | **Open Auditlog Dialog** | Every recorded change to the appointments of the day selected in the date picker: who did what, and when |
| App Details | **View Questionnaire** | The on-line pre-check-in questionnaires received for that day's appointments |
| App Details | **Refresh view** | Reads the day again from the server (see [When to press Refresh]) |
| Setup | **Calendar settings** | Administrators only: working hours, time scale, schedules and labels (see [The Setup button]) |

# Booking an appointment

## Create it on the calendar

1. Go to the day, in day or week view.
2. In the column of the right schedule, click the start time and drag down
   to the end time.
3. Type a short subject (the patient's name is the usual choice) and press
   **Enter**.

The appointment is saved immediately and appears on every other calendar
showing that book.

If the time is already taken in that schedule, the calendar says who holds
it and does not create the appointment. See [Time slots: what counts as taken].

## Fill in the details

Double-click the appointment (in day or week view) to open the **Detailed
Event Information** window. It has two tabs, **Event Info** and **Event
Log**.

**Event Info** holds:

| Field | Notes |
|---|---|
| **Subject** | The text shown on the calendar. Left blank, it is filled with the patient's first and last name |
| **Medical Record** | The patient's record number. Type it and press Tab: name, telephone, e-mail and insurance are filled in from the patient record. The search button in the field lists patients to pick from |
| **...** (beside Medical Record) | Opens the patient's record |
| **Label** | A colour-coded category for the appointment (see [Schedules and labels]) |
| **Start Date**, **Start Time**, **End Time** | Change them here to reschedule precisely |
| **Schedule** | Which column the appointment belongs to. Change it to move the appointment to another schedule |
| **Patient Last Name**, **First Name** | Filled from the patient record, or typed for someone who is not a patient yet |
| **Telephone** | Mobile number for text reminders. Digits only; up to 10 |
| **eMail** | Checked for a valid address |
| **Pre-Check in Questionnaire Format** | Which on-line questionnaire this patient should fill in before the visit |
| **Send Pre-check-in Link** | Texts the patient a link to that questionnaire |
| **Open Questionnaire** | Prints the questionnaire the patient sent back |
| **Create New Patient Record** | For someone without a record: opens a new patient window, filled in from their questionnaire if one has arrived. Saving it links the appointment to the new record |
| **None / Confirmed / Cancelled** | The appointment's confirmation status |
| **Patient Was Contacted** | Tick it after phoning the patient |
| Notes box (at the bottom) | Free text: preparation, instructions, anything else |

At the bottom of the window are **tags**: short labels you can attach to an
appointment. Press the tag button to pick one from the list. If text
messages to the patient have failed, the error appears here as a tag too.

Press **Save** to store your changes. The window stays open, so you can keep
working on the same appointment; press **Exit** when you are done. The
calendar cannot be closed while an appointment window is open: save or exit
it first.

### Fields that lock

Once a text message has been sent for an appointment, the **Telephone** is
locked, and so is the **Medical Record** if it was filled in: the message
already went to that patient at that number. Likewise, once a questionnaire
link has been sent, the **Questionnaire Format** is locked.

### When a phone number is known to fail

After you save, if earlier text messages to that number have failed, the
calendar tells you why and that no reminder will reach the patient. The
appointment is saved anyway; ask the patient for a mobile number. You are
told once per appointment and number.

## The Event Log tab

Everything that has happened to this appointment, in date order: each change
and who made it, every text message sent about it (with the error, if it
failed) and every questionnaire the patient submitted. Select a line to read
its full text in the box below.

# Changing, moving and cancelling

## Moving an appointment

Drag it to another time, to another schedule's column, or (in week view) to
another day. To change only its length, drag its bottom edge.

The move is saved the moment you let go of the mouse. If the new time is
taken, the calendar says by whom and puts the appointment back where it was.

You can also reschedule from the appointment window by changing **Start
Date**, **Start Time**, **End Time** or **Schedule** and pressing **Save**.

## Changing the subject

Click the subject of a selected appointment to edit it in place. Subjects
longer than the space in the database (normally 50 characters) are cut to
fit.

## Confirming and cancelling

Open the appointment and pick **Confirmed** or **Cancelled**, then **Save**.

Patients can also do it themselves. The reminder text they receive contains a
link to a page with **Confirm** and **Cancel** buttons; their answer is stored
on the appointment and appears on every open calendar within seconds, as a
check mark or a cross. Replying to the text message itself does not confirm
anything.

A cancelled appointment stays on the calendar with a cancelled mark, so
everyone can see the patient cancelled and the slot can be offered to
someone else. To free the slot entirely, delete the appointment.

## Deleting an appointment

Select it and press the **Delete** key. Deleting needs the right to delete
appointments; without it the calendar says so and the appointment stays.

## Who changed this?

Select an appointment and press **F2** to see its audit log: every change, by
whom and when. **Open Auditlog Dialog** on the ribbon shows the same for a
whole day.

## Time slots: what counts as taken

Within one schedule, only one appointment can start at a given time. This is
enforced by the database itself and cannot be switched off.

By default the calendar also refuses an appointment that **overlaps** another
in the same schedule, for example by stretching its end over the next
appointment's start. Your administrator can allow overlaps (see
[Calendar settings]); appointments starting at exactly the same time are
still refused.

Two kinds of entry do not count as overlapping:

- notes written above the start of the working day (a common place to write
  "Dr. out today"), even when stretched down over the first slots;
- recurring and all-day entries.

They still hold the exact time they start at.

The message always names the appointment in the way, so you can decide
whether to pick another time, another schedule, or move the other one.

## Appointments in the past

When you change an appointment's date or time in the appointment window,
the calendar does not let you move it into the past, unless your
administrator has allowed it. Appointments already in the past can still be
edited.

# Reading the calendar at a glance

Small icons on each appointment show where it stands:

| Icon | Meaning |
|---|---|
| Green check mark | Confirmed |
| Red cross | Cancelled |
| Telephone handset | Patient was contacted |
| Text-message balloon | The appointment reminder was texted to the patient |
| Red text-message balloon | The reminder text **failed**, or the phone company reported the number cannot receive texts. Check the telephone number |
| Envelope | The reminder was e-mailed |
| Purple location pin | The patient has **arrived**: an encounter exists for them on that date |
| Form icon | The pre-check-in questionnaire link was texted |
| Red form icon | The questionnaire link text **failed** |
| Attached-form icon | The patient's completed questionnaire has arrived |

The colour of an appointment comes from its **label**.

Hover the mouse over an appointment to see its full subject.

Most of these icons are set by something other than you: the reminder
service texting the patient, the patient answering the questionnaire, the
front desk creating the encounter when the patient arrives. They appear on
the calendar on their own, a few seconds after it happens, as described in
the next chapter.

# Working with other people at the same time

## What you will see

Any number of people can have the same appointment book open at once, at the
front desk, in the back office, at a second location. Whenever one of them
books, moves, edits, confirms, cancels or deletes an appointment, **every
other open calendar on that book shows the change within about five
seconds**. Nobody needs to refresh or reopen anything.

The same is true for changes that do not come from a calendar at all:

- an appointment made or changed from the **Appointments** tab of a patient
  record;
- the patient pressing **Confirm** or **Cancel** on the page the reminder
  text links to;
- the reminder service sending (or failing to send) the patient a text;
- the patient's questionnaire arriving;
- the patient's encounter being created, which marks the appointment as
  arrived.

So the calendar on the screen is always the current state of the book, as
long as it is open and connected.

## How it works

You do not need this to use the calendar, but it explains its behaviour.

1. **The database announces every change.** The appointment book has
   triggers in the database: small procedures the database server runs
   itself, whenever any program adds, changes or deletes a row in that
   table. Each trigger sends a notification, carrying which appointment
   changed, where it was before and where it is now, and whether it was
   added, changed or deleted. The patient encounter, text-message and
   questionnaire tables send similar notifications.
2. **Every open calendar is listening.** When a calendar starts, it
   subscribes to those notifications. The database server keeps a queue of
   them for each subscribed calendar, so nothing is lost while a calendar is
   busy.
3. **Each calendar checks its queue every few seconds.** By default every 5
   seconds, each calendar asks the server whether anything is waiting. When
   the queue is empty, nothing more happens: an idle calendar costs the
   server almost nothing.
4. **The calendar re-reads what changed and redraws.** When notifications
   are waiting, the calendar takes the appointment out of its old slot,
   reads it again from the database and redraws the view. Because it reads
   from the database instead of trusting the notification, what you see is
   always what is stored.

Because the server, not the workstation, raises the notification, it does not
matter which program made the change, or from which computer. The workstation
that made the change receives its own notification too, and recognises that
it already shows it.

## When two people touch the same thing

**The same time slot.** Every save first asks the database whether the slot
is still free. If someone else took it a moment earlier, you get a message
naming who holds it, and nothing is overwritten:

> *That slot was just taken from another workstation.*

A dragged appointment goes back to where it was; in the appointment window,
nothing is saved and you can pick another time.

**The same appointment.** If two people have the same appointment open and
both press **Save**, the second save wins: it stores everything in that
person's window. If you have had an appointment open for a while, exit and
reopen it before changing it, so you start from what is stored now.

**While you are working.** While you are typing a new appointment's subject,
or have just opened an appointment window, the calendar holds incoming changes
so the view does not shift under you. They are applied as soon as you finish:
when you press Enter, Save or Exit.

## When to press Refresh

Normally never. **Refresh view** reads the visible days from the server
again and is there for the rare case of doubt, for example after the network
was interrupted.

If the connection to the server is lost, the calendar says:

> *Connection to server has been lost. Please restart Calendar Application.*

Close the calendar and open it again. Until you do, it cannot receive other
people's changes.

# Grid View

The **Grid View** tab lists the appointments of the book as a table: medical
record, subject, last and first name, start and end, schedule, label and
insurance. The name column carries the same confirmed, cancelled and
contacted icons as the calendar.

- **Sort**: click the **MedRecord**, **LastName**, **Starts**, **Schedule**,
  **Label** or **Insurance** column title.
- **Find**: type while the grid has focus; it jumps to the first match in the
  sorted column, and what you typed shows under **Incremental Search**. The
  **Search** button asks for a value to jump to instead.
- **Filter**: enter any of **From**, **Thru** (dates), **Schedule** and
  **Label** in the *Filter* group, then press the filter button. The small
  light beside it shows whether the filter is on; press either one again to
  turn it off.
- **Open a patient**: double-click the medical record number.
- **Print or export**: right-click the grid for **Report** (print) and
  **Excel**. The same menu changes the font, saves your column layout, or
  resets it.

# Patients Grid

The **Patients Grid** tab is the patient list. Use it to look a patient up,
check their record number or open their record while you are booking, without
leaving the calendar. Type in the grid to search by the sorted column.

# Installing the calendar

The rest of this guide is for the administrator or IT person.

MpXtrmCal10 installs like the other Mp10 desktop modules: the program sits in
the Mp10 program folder on each workstation, beside the `Mp10.ini` the other
modules use.

## What it needs

| Item | Notes |
|---|---|
| `MpXtrmCal10.exe` | The calendar program |
| `Codejock.Calendar.v13.4.2.ocx` | The calendar control. Kept in the Mp10 update folder (below); the calendar registers it on the workstation the first time it runs |
| `Mp10.ini` | In the same folder as the program. Tells it where the database is |
| An Mp10 user account | Each person logs in with their own Mp10 user name and password |

`Mp10.ini` needs the `[RDD]` section every Mp10 module uses:

```ini
[RDD]
; REMOTE, INTERNET or LOCAL
RDD-VERSION=REMOTE
; The folder that holds mp.add
PATH=\\server\adsdata\practice\
```

## The update folder and the calendar control

The System Registry entry `AutoUpdater` / `NewAppPath` names the shared
folder that holds the current Mp10 programs. **End the value with a
backslash** (`\\server\mp10\updates\`): the calendar appends file names to it
directly.

At every start the calendar compares itself with the copy in that folder. If
the folder's copy is newer, it starts the Mp10 updater and closes; the
updater replaces the program and the user opens it again.

The same folder supplies the calendar control. If the control is not
registered on the workstation, the calendar registers it from there. If the
calendar stops at start-up with:

> *Missing required components or incomplete installation.*

the control could not be registered. Registering an ActiveX control needs
administrator rights on the workstation; from a command prompt opened with
**Run as administrator**:

```
regsvr32 "\\server\mp10\updates\Codejock.Calendar.v13.4.2.ocx"
```

or start the calendar once with **Run as administrator**.

# Opening a different appointment book

## Appointment books

An appointment book is a table in the Mp10 database. The standard one is
`appntmnts`, and it is what the calendar opens unless told otherwise.

Some practices keep more than one book, for example one per location or one
per department, each a separate table with the same structure, such as
`xray_appntmnts` or `north_appntmnts`. Each workstation's shortcut decides
which book its calendar opens.

## Command-line options

The calendar takes options of the form `keyword:value` after the program
name, separated by spaces. Keywords are not case-sensitive; there is no
leading dash and no space around the colon.

| Option | Meaning | Default |
|---|---|---|
| `datafile:<table>` | The appointment book to open | `appntmnts` |
| `schedules:<id>,<id>,...` | Show only these schedules as columns, in this order | Every schedule set up in Admin10 |
| `path:<folder>` | Folder holding `mp.add`, instead of `PATH` in `Mp10.ini` | From `Mp10.ini` |
| `rdd:<type>` | `REMOTE`, `INTERNET` or `LOCAL`, instead of `RDD-VERSION` | From `Mp10.ini` |
| `user:<name>` and `pass:<password>` | Log in without the login window | Login window |

`path:` and `rdd:` are only used when **both** are given; otherwise both come
from `Mp10.ini`.

Avoid `user:` and `pass:` on shared workstations: anyone can read a shortcut's
properties, and every change would be recorded under that one user.

## Setting up a shortcut

1. Right-click the desktop → **New** → **Shortcut**.
2. For the location, enter the program, then the options:

   ```
   "C:\Mp10\MpXtrmCal10.exe" datafile:xray_appntmnts
   ```

3. Name it after the book, for example *X-Ray Appointments*.
4. Open the shortcut's **Properties** and set **Start in** to the program's
   folder (`C:\Mp10`).

To change an existing shortcut, edit the **Target** box in its
**Properties**.

Check the result by opening it: the title bar shows the book,
`Mp Appointments [xray_appntmnts]`.

### Examples

The main book, every schedule:

```
"C:\Mp10\MpXtrmCal10.exe"
```

Another book:

```
"C:\Mp10\MpXtrmCal10.exe" datafile:north_appntmnts
```

The main book, only two schedules:

```
"C:\Mp10\MpXtrmCal10.exe" schedules:ROOM1,ROOM2
```

Another book with its own schedules:

```
"C:\Mp10\MpXtrmCal10.exe" datafile:xray_appntmnts schedules:XRAY1,XRAY2,US
```

If a schedule name contains a space, put the whole option in quotes:
`"schedules:ROOM 1,ROOM 2"`.

## Working with several books

One calendar window shows one book. To work with two books, give the
workstation one shortcut per book and open both; each window updates on its
own as described in [Working with other people at the same time].

Schedules are shared by every book: Admin10 keeps a single list of them. That
is why a second book usually wants `schedules:`, so it shows only the columns
that belong to it.

`schedules:` chooses the **columns**, not the appointments. An appointment
whose schedule is not among the columns is still shown, in the **first**
column. To keep two groups of appointments truly apart, use separate books.

## Creating a new appointment book

A new book is a copy of the `appntmnts` table structure, created in the
database by the administrator (for example with Advantage Data Architect).
Three things must be right, or the book will look like it works but quietly
miss out:

1. **The name must contain `appntmnts`**, as in `xray_appntmnts`. The Mp10
   reminder service (AutoTasks) finds books by that word: it sends text,
   e-mail and voice reminders for appointments in every table whose name
   contains it, and in no other. AutoTasks builds this list when it starts,
   so **restart the AutoTasks service** after adding a book.
2. **Copy the indexes**, including the `UniqueSlot` index (`StartTime;schedule`).
   It is what stops two appointments from starting at the same time in the
   same schedule.
3. **Copy the triggers.** `appntmnts` has five, and the new table needs all of
   them with the table name changed:

   | Trigger | Purpose |
   |---|---|
   | `Trigger Appointment Insert Notification` | Live updates: new appointments |
   | `Trigger Appointment Update Notification` | Live updates: changes and moves |
   | `Trigger Appointment Delete Notification` | Live updates: deletions |
   | `Update AuditLog` | Audit log: changes |
   | `Delete AuditLog` | Audit log: deletions |

   Without the three notification triggers, calendars on that book still
   work, but each one only shows other people's changes after **Refresh** or
   a restart. Without the audit-log triggers, the **Event Log** and **F2**
   have nothing to show.

The structure update in Admin10 maintains these triggers on `appntmnts` only.
Books you create yourself keep the triggers you gave them; check them again
after anything that rebuilds the table.

Also note that the **Appointments** tab of the patient record works with the
main book, `appntmnts`.

# Calendar settings

## The System Registry

The calendar reads its settings from **Admin10 → Global System Registry**
(PrAdmin10 at professional sites), section `MpXtrmCal`. Type section and
entry names exactly as shown. The calendar reads them when it starts, so a
change applies to each workstation the next time the calendar is opened.

The working hours and the time scale can also be set from the calendar
itself; see [The Setup button].

| Entry | Default | Meaning |
|---|---|---|
| `StartTime` | `08:00:00` | Start of the working day: the first slot shown, and where day view scrolls to |
| `EndTime` | `18:00:00` | End of the working day |
| `TimeScale` | `10` | Default slot length, in minutes |
| `Allow multiple appointments at same slot` | `NO` | `YES` allows overlapping appointments in a schedule. Two appointments can still never start at the same time in the same schedule |
| `Allow Appointments In The Past` | `NO` | `YES` lets the appointment window move an appointment into the past |
| `Check_For_Server_Events` | `YES` | `NO` turns live updates off on every workstation: each calendar then shows only its own changes until it is refreshed |
| `Server_Events_Interval_Check` | `5` | How often, in seconds, each calendar checks for changes |

Leave `Check_For_Server_Events` on. A shorter interval than 5 seconds gains
little; a longer one makes other people's changes slower to appear.

Two related entries in other sections:

| Section | Entry | Meaning |
|---|---|---|
| `AutoUpdater` | `NewAppPath` | The update folder, ending in a backslash (see [Installing the calendar]) |
| `REPORTS` | `create_debug_log` | `YES` makes the calendar write a detailed log, `MpXtrmCal10.log`, in its program folder. For troubleshooting only |

## Schedules and labels

Both lists are kept in **Admin10**:

- **Calen Schedules**: one row per schedule. The **ID** is the column title on
  the calendar and the value stored on each appointment; the description is
  for your reference. Renaming an ID does not rename it on existing
  appointments, which then appear in the first column.
- **Schedule Labels**: one row per label. **Label** is the name users pick,
  **Description** is for your reference, and **Id** is the colour number the
  calendar paints appointments with that label.

Both lists can also be edited from the calendar's **Setup** button.

Calendars read both lists when they start.

## The Setup button

Users who are members of the `ADMINISTRATORS` group (or log in as `ADSSYS`)
see a **Setup** group at the right of the **Calendar View** ribbon. Its
button opens **Global Properties & Setup Information**, with three tabs:

| Tab | What it changes |
|---|---|
| **Global Settings** | **Start Time** and **End Time** of the working day, and the **Time Scale** in minutes (5 to 120, in steps of 5). These are the `StartTime`, `EndTime` and `TimeScale` entries of the System Registry |
| **Schedules** | The schedule list, the same one as Admin10's **Calen Schedules** |
| **Event Labels** | The label list, the same one as Admin10's **Schedule Labels** |

Press **Save to Disk** to store the Global Settings. They apply to your
calendar at once and to every other workstation the next time its calendar is
opened. Label changes take effect in your calendar when the window closes;
schedule changes, when each calendar is next opened.

# Troubleshooting

**Other people's changes do not appear until I press Refresh.**
Live updates are off or not reaching this book. Check, in order:
`Check_For_Server_Events` is `YES`; the book's table has the three
notification triggers ([Creating a new appointment book]); the calendar was
restarted after any change to either.

**"Connection to server has been lost."**
The workstation lost its connection to the database server. Restart the
calendar.

**"Missing required components or incomplete installation."**
The calendar control is not registered. See
[The update folder and the calendar control].

**The calendar shows the wrong book.**
Look at the title bar, then at the `datafile:` option in the shortcut's
**Target**.

**An appointment appears in the wrong column.**
Its schedule is not one of the columns shown: either it was booked under a
schedule since renamed or removed, or the shortcut's `schedules:` leaves its
schedule out. Open it and pick the right **Schedule**.

**Reminders are not sent for one book.**
The book's table name must contain `appntmnts`, and AutoTasks must have been
restarted after the table was created.
