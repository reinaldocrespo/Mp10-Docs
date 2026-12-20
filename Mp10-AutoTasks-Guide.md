---
title: "Mp10 AutoTasks — Administrator's Guide"
subtitle: "Backups, electronic remittances, modality worklist, and automated reports"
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
---

# About this guide

Mp10 includes a background service called **AutoTasks**. It runs unattended on
your server and takes care of work that would otherwise have to be done by hand
every day:

- taking a **backup** of your data on a schedule you choose, archiving it and
  checking the archive is sound,
- **collecting files from your clearinghouse** — remittances, claim status
  responses and acknowledgements — and posting them into Mp10,
- reading **remittance PDFs** downloaded from insurer portals,
- asking insurers whether a patient's **coverage is active**,
- texting patients an **appointment reminder** with a link to confirm or cancel,
- texting patients a **birthday greeting**, if you switch it on,
- **closing claims** once their month-end reports are final, so those reports
  keep printing the same figures, if you switch it on,
- e-mailing a **weekly status** of the practice to the people who run it, if
  you switch it on,
- keeping a **modality worklist** in step with the schedule, so imaging
  equipment can be told who its next patient is,
- keeping the **CMS reference data** behind the claim checks current — the
  Medicare fee schedule and NCCI tables each quarter, the ICD-10-CM code set
  each year — and e-mailing what it did,
- keeping a surgery center's **Medicare ASC fee schedule** in step with the rates CMS
  publishes, and e-mailing every price change, and
- running **reports** on a schedule and e-mailing them to whoever needs them.

Each of those is turned on separately. Nothing in this list happens until you
set the corresponding entry in the System Registry, with two exceptions noted
in their own chapters: eligibility requests and the CMS reference updates
default to on.

This guide is for the person who administers Mp10 at the practice. It does not
assume you are a programmer. It does assume you can open the **Admin10** module
and that you know where your practice keeps its shared folders.

Anything in this guide that must be done by whoever installed Mp10 (your IT
person or your reseller) is marked **IT task**.

> **A note on wording.** Throughout this guide, *setting* means an entry in the
> Mp10 System Registry — not the Windows registry. They are unrelated. Nothing
> in this guide requires you to open Windows' own registry editor.

# How AutoTasks works

AutoTasks runs as a Windows service on your Mp10 server. Once started it wakes
up at a fixed interval, checks whether there is anything to do, does it, and
goes back to sleep.

| Setting | Section | Default | What it does |
|---|---|---|---|
| `RUN_EVERY_N_SECONDS` | `AUTOTASKS` | `120` | How often the service wakes up, in seconds |

Two consequences worth understanding, because they explain most "why hasn't it
happened yet?" questions:

- **Nothing happens instantly.** If you drop a file into a folder, AutoTasks
  picks it up on its next wake-up — up to two minutes later by default.
- **Scheduled work fires on the first wake-up at or after the time you set**,
  not exactly on the second.

## The log file

AutoTasks writes everything it does to a log file sitting next to the service
program, named after it with a `.out` extension. On a typical install:

```
C:\Mp10\AutoTasks.out
```

This file is the single most useful thing to look at when something has not
happened. It is plain text — open it with Notepad. Every line is stamped with
the date and time.

The log is capped so it cannot fill the disk:

| Setting | Section | Default | What it does |
|---|---|---|---|
| `MAXIMUM_LOG_FILE_SIZE` | `GENERAL` | `8192` | Largest log size, in bytes (`8192` is 8 KB), before it is rotated |

When the log reaches that size it is renamed to the same name with `.1` added
(`AutoTasks.out.1`), replacing the previous `.1`, and a new log is started. So
the last two logs are always there, between one and two times the cap in all:
look in the `.1` file for what happened just before the current log began. A
larger cap costs nothing extra, so set it large enough to cover the period you
want to look back on.

# Where settings live: the System Registry

All three capabilities in this guide are switched on and configured in one
place: **Admin10 → Global System Registry**.

![The Global System Registry in Admin10](images/system-registry.png)

Every setting has four parts:

| Column | Meaning |
|---|---|
| **Section** | The group a setting belongs to, e.g. `BACKUPS`, `SCANNING` |
| **Entry** | The name of the setting, e.g. `BACKUP_PATH` |
| **Value** | What you are setting it to |
| **Description** | A free-text note for whoever reads it next |

## Adding or changing a setting

1. Open **Admin10** and go to the **Global System Registry**.
2. To find an existing setting, type into **Filter only Section** (for example
   `BACKUPS`) or use **Incremental Search**.
3. Press **New** to add a setting, or select a row and press **Change** to edit
   one.
4. Fill in **Section**, **Entry** and **Value** in the *Entries* tab at the
   bottom.
5. Press **Save**.

> **Type the Section and Entry names exactly as shown in this guide.** They are
> matched by name. A misspelled entry is not an error — it is simply a setting
> nobody reads, so the feature stays switched off with no warning.

**AutoTasks re-reads its settings at the start of every cycle**, so a change
you make in the System Registry takes effect within a couple of minutes. There
is nothing to restart.

The exception is anything the service holds in memory rather than reads: the
daily jobs remember that they have already run today, so a backup that has
already failed today will not try again until tomorrow unless the service is
restarted (see *Backups*).

# Backups

AutoTasks can take an **Advantage Database Server hot backup** — a consistent
copy of your live data taken while people are still working in Mp10 — and
optionally compress it into a dated zip file, keeping only the most recent few.

## Turning backups on

Backups run only when **all three** of these are set. Leave any one of them
blank and no backup will ever run.

| Entry | Example | What it means |
|---|---|---|
| `BACKUP_PATH` | `\\adsserver\backup\mp10\` | Where the backup image is written |
| `BACKUP_TIMES` | `02:00:00` | Earliest time of day the backup may start |
| `BACKUP_DAYS` | `2345` | Which days of the week it may run |

All three go in section **`BACKUPS`**.

One optional setting lives with them:

| Entry | Example | Default | What it means |
|---|---|---|---|
| `BACKUP_MAX_HOURS` | `8` | `8` | How long the database backup may run before AutoTasks is treated as hung and restarted |

AutoTasks watches itself for hangs: if it stops responding, it restarts rather
than sitting there doing nothing all night. The database backup is the one step
that legitimately runs for hours, so it gets its own allowance, and
`BACKUP_MAX_HOURS` is it. Set it comfortably above the longest backup your site
has ever taken — the completion e-mail tells you what that is.

> **If a backup is cut short you are told about it.** AutoTasks notices at its
> next start that a backup was running when it stopped, and e-mails
> `Mp10 backup INTERRUPTED`. See *Being told what happened* below.

### BACKUP_PATH — read this carefully

This is the one setting people most often get wrong.

The backup is written by the **Advantage Database Server**, not by Mp10 and not
by your workstation. The path must therefore make sense *to the database server
process*:

- **UNC paths work** — `\\server\share\folder\`
- **Local drive letters on the database server work** — `D:\Backups\`
- **Mapped network drives do NOT work** — `Z:\Backups\` will fail, even if `Z:`
  is perfectly visible from your own PC

The account the Advantage service runs under must have permission to write
there. *(IT task.)*

### BACKUP_DAYS — the day codes

Days are given as a string of digits run together, one digit per allowed day:

| Digit | Day |
|---|---|
| 1 | Sunday |
| 2 | Monday |
| 3 | Tuesday |
| 4 | Wednesday |
| 5 | Thursday |
| 6 | Friday |
| 7 | Saturday |

So:

| Value | Meaning |
|---|---|
| `2345` | Monday through Thursday |
| `234567` | Monday through Saturday |
| `1234567` | Every day |
| `7` | Saturdays only |

### BACKUP_TIMES

A 24-hour time, `HH:MM:SS`. `02:00:00` means "any time from 2 a.m. onward".

Pick a time when the practice is quiet. A hot backup does not lock anybody out,
but it does work the server hard.

**A backup is attempted at most once per calendar day.** Once AutoTasks has
started one, it will not start another today, however many times it wakes up.

> **A failed attempt still counts as the day's attempt.** If the backup fails,
> AutoTasks does not keep retrying — it waits until tomorrow. This is
> deliberate: a hot backup runs for hours and hammering the database server all
> day cannot fix a wrong path or a full disk. It does mean **a failure needs
> somebody to act on it**, which is what the failure e-mail is for. If you fix
> the cause and want a backup the same day, stop the AutoTasks service, delete
> that dictionary's `backup_lastattempt_….txt` next to the AutoTasks program
> (see below), and start the service again. A restart on its own is not
> enough: the day's attempt is remembered on disk so that a restart cannot
> set off a second hours-long backup.

**One AutoTasks serving several dictionaries.** When `Mp10.ini` lists more
than one (`PATH01`, `PATH02`, … under `[RDD]`), each dictionary is backed up on
its own schedule, from its own `BACKUPS` entries, and reported from its own
`eMail` settings. The once-a-day rule applies to each dictionary separately:
one dictionary's backup never uses up another's day. The day's attempt is
remembered in a file per dictionary next to the AutoTasks program, named after
the dictionary's path — for `\\server\e$\AdsData\Ver10\mp.add` it is
`backup_lastattempt_SERVER_E_ADSDATA_VER10_MP_ADD.txt`.

> **A dictionary with no outgoing mail server set up is backed up silently.**
> The notices go out through the `eMail` section of the dictionary being backed
> up, not through another dictionary's. If one dictionary's notices never
> arrive, check that its `eMail` section has `SMTP-ServerName`, `SMTP-User`,
> `SMTP-Pass` and `Address` filled in — the AutoTasks log says
> "No outgoing mail server is configured" when they are not.

## Optional: zipping and retention

If you also set a zip path, AutoTasks compresses each backup into a dated
archive, **reads that archive back to check it**, and only then prunes old ones.

| Entry | Example | Default | What it means |
|---|---|---|---|
| `BACKUP_ZIP_PATH` | `D:\Backups\Zips\` | *(blank)* | Where dated zips are written. Blank = do not zip |
| `MAX_BACKUPS_TO_KEEP` | `20` | `20` | How many zips to keep. Oldest beyond this are deleted |
| `ARCHIVE_MAX_HOURS` | `12` | `12` | How long the zip step may run before it is stopped and reported as failed |
| `FILES_TO_SKIP` | `oldtable.adt;temp.adt` | *(blank)* | Data files to leave out of the backup, separated by semicolons |

Zip files are named by date, so they sort chronologically:

```
Mp10Data-2026-07-31.zip
```

Unlike `BACKUP_PATH`, the zip path is used by AutoTasks itself, so an ordinary
path reachable from the Mp10 server is fine.

> **`MAX_BACKUPS_TO_KEEP` deletes files.** Once the number of zips in
> `BACKUP_ZIP_PATH` exceeds this number, the oldest are erased automatically.
> Keep that folder for backups only, and set the number to match the disk space
> you have.

### Files that cannot be compressed are copied instead

Not all data compresses. A memo file holding scanned documents is already
compressed — the scans are JPEGs or PDFs — and running it through compression
again reads every byte for nothing, making the result very slightly *larger*.

AutoTasks samples each file before adding it, and simply copies the ones
compression cannot help. The archive comes out the same size either way; the
difference is that no time is wasted on files that were never going to shrink.

> **A practice storing images in Mp10 should not expect a small archive.** If
> most of your data is scanned documents, the zip will be close to the size of
> the backup itself. That is the data, not a fault — and it means the archive
> folder needs roughly as much free space as the backup folder, for **each**
> archive you keep. Check `MAX_BACKUPS_TO_KEEP` against the free space you
> actually have.

### The archive is checked before it counts as a backup

An archive is not treated as a backup until AutoTasks has opened it again and
confirmed every file inside it is intact and the right size. Only then does it
delete anything older.

This matters more than it sounds. If the archive cannot be written or does not
check out, **nothing is deleted** — the previous archives are left exactly as
they were, and you get a failure e-mail. Older backups are never traded away
for a new one that might not work.

What happens to the failed archive depends on how it failed, because the two
cases are worth different things to you.

**It was written but did not check out.** The archive is complete and wrong.
That is worth keeping to look at, so it is renamed out of the way:

```
Mp10Data-2026-07-31.failed
```

Note the name replaces `.zip` rather than adding to it, so these can never be
mistaken for archives or counted as one.

**It ran out of room, or could not be written.** The file is truncated. There is
nothing to learn from half an archive, and keeping a partial copy of a very
large backup on a disk that has just filled up only makes the next night worse —
so it is deleted, and the failure e-mail says so.

**It took longer than `ARCHIVE_MAX_HOURS`.** The zip step is stopped, along with
everything it started, and the night is reported as a failed archive. Whatever
had been written by then is renamed to `.failed` in the same way, so it cannot
occupy one of your retention slots as though it were a good backup.

> **A slow archive is not a broken one.** `ARCHIVE_MAX_HOURS` exists only so a
> zip that will never finish cannot park AutoTasks on it indefinitely — it is
> not a target. The failure e-mail says how long the archive actually ran; if it
> was simply still working, raise this number rather than leaving the site with
> no archive. Zipping a large, image-heavy database can legitimately take many
> hours.

> **Kept `.failed` files are pruned, but only the most recent few survive.**
> They do not count towards `MAX_BACKUPS_TO_KEEP`; AutoTasks keeps the last
> three and erases older ones, naming each in the log and in the notice. Treat a
> `.failed` file as something to investigate, then delete it once you are done.

### Restoring from an archive

To get files back out of an archive, use the archiving program directly. From
the folder holding the AutoTasks program:

```
python backup_zip.py restore --zip "D:\Backups\Zips\Mp10Data-2026-07-31.zip" --target "D:\Restored"
```

To check an archive without extracting anything:

```
python backup_zip.py verify --zip "D:\Backups\Zips\Mp10Data-2026-07-31.zip" --mode full
```

`verify` finishes with a status of `0` when the archive is sound and `4` when it
is not, and writes what it found to `backup_zip.result.json`. The `full` check
reads every byte, so on a large archive it takes a while — that is why the
nightly run uses a faster structural check instead, and why this thorough one is
available to run by hand whenever you want reassurance.

Extracting files is only half of a recovery: what comes out of the zip is a
backup *image*, not a database anyone can log into. Turning it back into one is
covered in *Restoring the database* at the end of this chapter.

### What must be installed for backups to work

| What | Why | Where |
|---|---|---|
| Python 3 | Creates and checks the zip archive | `GENERAL` / `PYTHONPATH` — folder holding `python.exe`, with a trailing backslash. Blank = rely on the system `PATH` |
| `backup_zip.py` | The archiving program itself | Must sit in the same folder as the AutoTasks program |

> **If either is missing, no archive is created.** The database backup itself
> still runs and your data is still written to `BACKUP_PATH` — but there will be
> no zip, and you will get a failure e-mail saying so.

## Being told what happened

Backups run at night, when nobody is watching. AutoTasks e-mails a short report
each time one finishes — **whether it worked or not** — so you find out without
having to go and look.

| Entry | Example | Default | What it means |
|---|---|---|---|
| `NOTIFY_EMAIL` | `support@structuredsystems.com` | `support@structuredsystems.com` | Who to notify. Blank = do not send |

Each backup sends **one** message, when everything is finished. The first line
gives the result of the whole night, then come the details of the database
backup, and under a line of dashes the details of the zip archive, with any
older archives that were deleted to stay within `MAX_BACKUPS_TO_KEEP`.

**A step that failed shows in red**: the words `FAILED`, `INTERRUPTED` and
`INCOMPLETE` wherever they appear in the message.

The archive part is the more useful of the two, because rotation is the only
part of the process that destroys anything, and this is the only record you get
of it.

```
The Mp10 backup archive was created and verified.

Data dictionary : \\adsserver\data\mp10\mp10.add
Archive         : D:\Backups\Zips\Mp10Data-2026-08-01.zip
Size            : 3072.0 MB (3,221,225,472 bytes)
Files archived  : 428
Source          : \\adsserver\backup\mp10\
Started         : 2026-08-01 04:37:11
Finished        : 2026-08-01 04:52:44
Duration        : 00:15:33
Verification    : headers - passed

Removed         : 2 older archive(s)
                  Mp10Data-2026-06-28.zip
                  Mp10Data-2026-06-29.zip
```

The **Verification** line is the one to read. If it is not there, or the subject
says FAILED, nothing was deleted and the archive should not be relied on.

### Sending to more than one person

`NOTIFY_EMAIL` takes as many addresses as you like. Separate them with commas
or semicolons — you can mix the two, and spaces around them do not matter:

```
support@structuredsystems.com; manager@yourpractice.com, it@yourpractice.com
```

Anything that is not an address is ignored rather than sent, so one typo in the
list does not stop the others receiving their copy. Look in `AutoTasks.out` for
`Backup notice sent to` to see how many recipients it actually used.

Delivery uses the same `eMail` settings as automated reports (see *Making sure
e-mail actually goes out*). If those are not configured, backups still run
normally; only the notification is lost, and the log records that it could not
be sent.

### When something goes wrong

Failures are e-mailed too, with `FAILED` in the subject so you can spot or
filter them, or `INTERRUPTED`. They mean very different things.

**`Mp10 backup FAILED`** — the database backup did not happen. There is no new
copy of your data today. The message carries the error the database server
reported, which is usually enough to identify the cause:

```
The Mp10 hot backup FAILED.  NO BACKUP WAS TAKEN TODAY.

Data dictionary : \\adsserver\data\mp10\mp10.add
Destination     : \\adsserver\backup\mp10\
Started         : 2026-08-01 02:00:03
Failed          : 2026-08-01 02:00:09
Ran for         : 00:00:06

ADS error       : 7077
ADS message     : The specified path is invalid
```

**`Mp10 backup FAILED, incomplete`** — the backup ran to the end, but the
database server could not copy one or more tables. The message names each one
with the server's error. Those tables are not in the backup, or only an older
copy of them is. The usual causes are a program that had the table open for its
own use only (error 7008) and another backup of the same database still running
(error 7131). The zip is still made, the dashboard shows the backup as failed,
and older archives are rotated as on any night — so act on it before the last
complete one is rotated out.

**`Mp10 backup completed, archive FAILED`** — less serious. The message opens
with *The Mp10 hot backup completed, but the zip archive FAILED.* The backup
itself worked and today's data is safe in `BACKUP_PATH`; only the zip step failed, so there is no
dated archive for today and **nothing was rotated or deleted**. The dashboard and
the weekly status e-mail show the backup as failed until a night with a good zip. Usually a full
disk, a permission problem on `BACKUP_ZIP_PATH`, or Python missing from the
server.

**`Mp10 backup INTERRUPTED`** — the backup started and AutoTasks stopped before
it finished. Whatever is in `BACKUP_PATH` is half a backup and must not be
relied on; earlier archives are untouched. The service was restarted, the server
rebooted, or the backup passed `BACKUP_MAX_HOURS` and the hang watchdog
restarted it. The log says which: look for a `WATCHDOG` line just before the
restart, and if it is there, raise `BACKUP_MAX_HOURS` — the backup was still
working when it was cut off. Once AutoTasks is running again, the dashboard and the
weekly status e-mail show the backup as failed, with the time it started, until a
good one replaces it.

A backup interrupted **today** is not retried today, for the same reason a
failed one is not: an hours-long backup that keeps being cut short would
otherwise restart every couple of minutes for the rest of the day. The e-mail
says which case you are in.

The message names what actually went wrong and where to look. Two files next to
the AutoTasks program carry the detail:

| File | What is in it |
|---|---|
| `backup_zip.log` | What the archiver did, file by file, and why it stopped |
| `backup_zip.stdout.log` | Anything Python itself printed. **Look here first if `backup_zip.log` does not exist at all** — that combination means Python could not start |

> **A failure e-mail means no backup today, and none is coming without you.**
> AutoTasks does not retry after a failure — see *BACKUP_TIMES* above — so the
> message is not a warning about a passing glitch. Somebody has to fix the cause
> and, if the practice cannot go a day without a backup, restart the service.

Silence still means something is wrong: if the service itself is stopped, it
cannot send anything at all. A night with no message of any kind is worth
looking into.

### E-mail has to be set up first

The notices go out through the practice's outgoing mail server, configured in
the `eMail` section (see *Making sure e-mail actually goes out*). If that has
not been set up, AutoTasks does not attempt to send at all — it writes a line to
`AutoTasks.out` naming the settings that are blank and carries on.

Backups themselves are unaffected either way. Notification is the last step, and
nothing about it can stop a backup from running or succeeding.

## A working example — backups

| Section | Entry | Value |
|---|---|---|
| `BACKUPS` | `BACKUP_PATH` | `\\adsserver\backup\mp10\` |
| `BACKUPS` | `BACKUP_TIMES` | `02:00:00` |
| `BACKUPS` | `BACKUP_DAYS` | `234567` |
| `BACKUPS` | `BACKUP_ZIP_PATH` | `D:\Backups\Zips\` |
| `BACKUPS` | `MAX_BACKUPS_TO_KEEP` | `30` |
| `BACKUPS` | `NOTIFY_EMAIL` | `support@structuredsystems.com; manager@yourpractice.com` |
| `GENERAL` | `PYTHONPATH` | `C:\Program Files\Python313\` |

This takes a backup Monday through Saturday, any time after 2 a.m., zips it to
a local disk, checks the archive, keeps the last 30 zips, and e-mails two people
when it is done.

## Backups are not a disaster recovery plan on their own

A backup that has never been restored is a hope, not a backup. Copy the zips
off-site — or at minimum onto a different physical machine — and test a restore
periodically. AutoTasks writes the file and checks that it is readable; making
sure it survives a fire, a theft or a ransomware event is a decision only the
practice can make.

Restoring is a single command, and it is worth running once so you know it works
before you ever need it:

```
python backup_zip.py restore --zip "D:\Backups\Zips\Mp10Data-2026-07-31.zip" --target "D:\RestoreTest"
```

That command brings the files back out of the zip. Making a working database
out of them is the next section.

## Restoring the database

Unzipping an archive is not a restore. The files the nightly backup writes
look like a database — tables, memo files, a data dictionary — but Advantage's
own documentation is blunt about them: they exist solely to be restored from,
and reading them directly produces unpredictable results. Indexes are not in
the backup at all. What turns a backup image back into a database people can
log into is the **restore**, and it is done from the Admin program.

There are two steps. The first is only needed when the copy you want is inside
a zip.

### Step 1 — get the backup image onto a disk the server can reach

Last night's backup is already sitting in `BACKUP_PATH`, unzipped. If that is
the copy you want, skip straight to step 2.

For an older or off-site copy, extract the archive first, exactly as shown in
*Restoring from an archive*:

```
python backup_zip.py restore --zip "D:\Backups\Zips\Mp10Data-2026-07-31.zip" --target "D:\RestoreTest"
```

Where you extract it matters. The restore in step 2 is carried out by the
Advantage service **on the server**, so the same rule as `BACKUP_PATH`
applies: the extracted folder must be on the server itself, or on a share the
server machine can read. A drive letter that exists only on your workstation
means nothing to the server.

### Step 2 — restore with Admin10

Start Admin10 and log in with user code `adssys`. ADSSYS is Advantage's own
administrator account, not an ordinary Mp10 user — its password is the
database administrator password, and the restore option does not appear on
the menu for anyone else.

> **If your ADSSYS password is still whatever it was on installation day,
> change it.** Anyone holding it can do everything described here, including
> overwriting a database.

Then pick **File → Database → Restore DB From Backup**. It asks for three things:

| Field | What to enter |
|---|---|
| Backup image `.add` path | The dictionary file inside the backup image — e.g. `D:\RestoreTest\mp10.add`, or the `.add` directly under `BACKUP_PATH` |
| Backup dictionary password | The ADSSYS password **as it was when that backup was taken**. If the password has changed since, an old image still wants the old password |
| Destination `.add` path | Where the restored database should be created — e.g. `D:\RestoredDb\mp10.add` |

Both paths are read by the server, so the workstation-drive-letter rule above
applies to them too. Both must end in `.add`.

> **The destination must never be the live data directory.** A restore
> overwrites whatever is at the destination. Restore to a new or scratch
> directory, look at the result, and only then decide what to do with it —
> pointing the practice at a restored copy is a deliberate step, best taken
> with support on the line.

A restore can take a long time on a large database — every table is copied
and every index is rebuilt from scratch, which is work the nightly backup
skipped. A progress window shows that the restore is alive, how long it has
been running and, once the server starts reporting it, how far along it is.
Once the server starts reporting progress the restore can be cancelled from
that window; a cancelled restore leaves an incomplete copy at the
destination, which should be deleted before trying again.

When it finishes you have a complete, working copy of the practice's
database at the destination — dictionary, tables and freshly built indexes —
completely separate from the live one. That is also the cheapest reassurance
there is: restore into a scratch folder once in a while, log into the copy,
and you know the night the archive is actually needed, it will work.

### When there is no working database to log into

The instructions above assume you can start Admin10 normally. On the day you
most need a restore that may not be true: Admin10 connects to a data
dictionary at start-up, and the reason you are restoring may be that there is
no longer a dictionary to connect to.

There is a way in, and it is worth knowing *before* the bad day.

**Point Admin10 at the backup image itself.** A backup image contains its own
`mp.add`, so it is a data dictionary in its own right and Admin10 can log
into it like any other. Start it with the backup folder as the path:

```
PrAdmin10.exe PATH:h:\adsdata\restore\backup\
```

Give the path of the *folder* holding the backup's `mp.add`, with a trailing
backslash — Admin10 adds the dictionary name itself. (The same thing can be
done by changing the `PATH` entry in `mp10.ini`, but the command line leaves
the file alone, which is one less thing to put back afterwards.)

Log in as `adssys` using **the ADSSYS password as it was when that backup was
taken**, then use **File → Database → Restore DB From Backup** exactly as described
above. You are now connected to the backup, but you still restore *from* it,
naming its `.add` as the source and a fresh folder as the destination.

> **Use that session for the restore and nothing else.** Advantage is explicit
> that backup files exist to be restored from and that reading them directly
> "can produce unpredictable results" — indexes are not even included in a
> backup. Admin10 may also tell you the data dictionary version is older than
> the program expects; that notice is informational and you should ignore it
> here. Never run a structure update against a backup image — that is your
> only copy of the data, and it is not the thing to be experimenting on.

**If Admin10 cannot open the dictionary at all**, it now offers the restore
by itself. When the connection fails for any reason other than a rejected
password, it asks:

```
The data dictionary could not be opened:
   \\server\share\data\mp.add
   ADS error 7077

Restore a database from a backup image now?
```

Answer yes and you get the restore dialog directly, without logging in —
Advantage allows a restore to run on a bare connection to a directory, with
no dictionary involved. Answer no and you get the familiar offer to create a
new dictionary instead.

Two things about that prompt are deliberate. It does **not** appear when the
password was simply wrong, so it is not a way around the login. And once the
restore is done Admin10 closes, because it still has no dictionary — start it
again pointing at the restored folder, and you are back to a normal session.

### The restore utility: MpRestore10

Both routes above still go through Admin10, a program built around having a
database. There is also a small separate one that is not:

```
MpRestore10.exe
```

It sits beside the other Mp10 programs and does exactly one thing. There is
no login, because there is no dictionary to log into. It asks only for a
folder on the server to connect through, and then shows the same restore
dialog described earlier, with the same three fields.

The folder it asks for is **not** the database — it is any folder the
Advantage service itself can read, used purely to reach the server. Your data
folder is the obvious choice and is offered as a starting point (taken from
`mp10.ini`), but if that is the part that has gone missing, any other folder
on the server does just as well. The usual rule applies: it must be a path
the *server* can resolve, so UNC paths and drive letters local to the server
work, while a drive mapped on your own PC does not.

> **The Advantage service has to be running.** A restore is carried out by
> the Advantage Database Server itself, not by the program in front of you.
> Advantage's own documentation is flat about it: *"Online backup and restore
> functionality is only supported with the Advantage Database Server."*
> Advantage Local Server — the mode where there is no service, just files on
> disk — cannot restore a backup at all, and no Mp10 program can work around
> that. If the machine holding your data has no Advantage service running,
> the service is the first thing to fix.

The path can also be given on the command line, handy for a recovery shortcut
prepared in advance:

```
MpRestore10.exe PATH:\\server\share\mp10data\
```

> **Prepare this before you need it.** Check once, on a calm afternoon, that
> MpRestore10 starts and connects — and while you are there, run a restore
> into a scratch folder with it. A recovery tool nobody has ever opened is
> the same kind of promise as a backup nobody has ever restored.

# Automatic error report e-mails

When something goes wrong in a desktop program — PrBill10, Patients10, any of
them — Mp10 already asks the person at the keyboard whether to send a report
to Structured Systems. What this adds is what happens to that report
**whether or not they say yes**: every error a desktop program hits is
recorded regardless, and AutoTasks e-mails anything that has not already been
sent on its next wake-up (every two minutes by default — see *How AutoTasks
works*, above). A user declining to send no longer means the report is lost;
it just waits for AutoTasks to pick it up.

## Errors are grouped, not listed one by one

The same error often happens more than once — on the same workstation, or on
several. AutoTasks does not send one e-mail per occurrence. It sends **one
message per distinct error**, however many times it happened, and the message
says how many times and where.

Each message tells you:

- which program and which build,
- which workstations and users hit it, and when it was first and last seen,
  and
- the list of program locations the error passed through — the stack — so
  Structured Systems can see where it happened.

It deliberately leaves out the detailed diagnostic dump — the full parameter
and variable listing stays in the database, not in your inbox. **It also
leaves out machine details:** CPU, memory and the free-resources figures are
recorded with the error but never e-mailed. If Structured Systems needs those
to chase a resource-exhaustion problem, they come from the database, not from
this message.

## Turning it on

**It ships switched off.** There is no default address — until an
administrator sets one, nothing is sent, ever.

| Entry | Example | Default | What it means |
|---|---|---|---|
| `NOTIFY_EMAIL` | `support@structuredsystems.com` | *(none — blank)* | Who to notify. Blank = do not send. **This is what switches the feature on** |
| `MAX_ROWS_TO_KEEP` | `1000` | `1000` | How many error reports to keep before the oldest already-sent ones are deleted. Pruning is part of the error-report pass, so **while `NOTIFY_EMAIL` is blank, or while e-mail itself is not set up, this setting does nothing at all**. Once both are in place it is applied on every wake-up, whether or not there is anything to send — so lowering it takes effect within a couple of minutes on a quiet site, not only after the next error |
| `MAX_GROUPS_PER_RUN` | `10` | `10` | Most distinct errors e-mailed on any one wake-up; anything left over waits for the next one |

All three live in section **`ERRORREPORTS`**.

Delivery uses the same mail settings as backups and automated reports — see
*E-mail has to be set up first*, above. If those are not configured,
AutoTasks does not attempt to send an error report either, and the log
records that it could not be sent.

## A worked example

This is reproduced exactly as AutoTasks composes it — labels, spacing and all
— because that is what will actually land in your inbox:

```
Subject: [PrBill10.exe] BASE/1005|POSTPAYMENT|2214 - 4x on 2 station(s)

Signature : BASE/1005|POSTPAYMENT|2214
Program   : PrBill10.exe  build 931
Occurred  : 4 time(s)
First seen: 2026-07-30 09:14:02
Last seen : 2026-08-01 11:47:55

Stations and users (oldest to newest)
   FRONTDESK-2         jsmith              2026-07-30 09:14:02   ErrorNum 8841
   FRONTDESK-2         jsmith              2026-07-30 15:02:11   ErrorNum 8852
   BILLING-1           mrivera             2026-08-01 08:30:47   ErrorNum 8901
   BILLING-1           mrivera             2026-08-01 11:47:55   ErrorNum 8919

Stack (most recent report)
------------------------------------------------------------
Called from:POSTPAYMENT(2214)
Called from:APPLYBALANCE(861)
Called from:_BEND(0)
------------------------------------------------------------
Full detail -- including the variables dump and machine/resource stats omitted from this e-mail -- is in SystemErrors.
```

The program name in both the subject and the `Program` line is the file name
of the running executable, spelled exactly as it sits on disk — `PrBill10.exe`,
not `PRBILL10.EXE`. The `build` figure is the internal build number the program
was compiled with (a plain counter such as `931`), not the dictionary version.

The signature — `BASE/1005|POSTPAYMENT|2214` above — is an internal
fingerprint, not a sentence. It is the part that decides which occurrences
belong together: the error subsystem and code (`BASE/1005`), then the routine
and the line number inside it. Two occurrences with the same signature are
treated as the same error and arrive in one message.

The first line of the message and its closing sentence use internal labels
rather than plain English. They are quoted here exactly because that is what
will arrive in your inbox — the rest of this guide talks about "the error
report" and "the record kept in the database," not those names.

## If sending fails

If the mail server is unreachable or rejects the message, AutoTasks retries
on later wake-ups. After three failed attempts it gives up on that report and
records the fact in the log — see *The log file*, above.

## What gets deleted, and what never does

Once the number of error reports on file goes over `MAX_ROWS_TO_KEEP`,
AutoTasks deletes the oldest ones to bring it back down — but only reports
that have already been sent. **A report that has never been sent is never
deleted to make room for a new one.** If your site is generating errors
faster than they can be e-mailed, the table grows past the keep-limit rather
than losing a report nobody has seen yet.

## Where to look when nothing arrives

Everything this feature does — including whether each message actually got
out — is written to `AutoTasks.out`, the same log backup notices use. If an
error happened and no e-mail followed, that is the first place to look.

# Weekly status e-mail

Once a week AutoTasks can e-mail a short status of the practice to the people
who run it — an owner, an administrator, an outside billing manager — who may
never sign in to Mp10. It puts the dashboard's backlogs, the health of the
server and what each biller did about refused lines in front of them. Each
backlog shows how much it changed since the last e-mail, so one that is getting
worse stands out.

It is switched off until you give it at least one address.

## What it contains

The Structured Systems logo sits above the title. When mail goes out through
CDO (`SENDMETHOD` `CDO`, the Windows default) the logo travels inside the
message. With any other send method the e-mail loads it from
structuredsystems.com, so a mail program that holds back web pictures shows
it only after the reader allows them. Nothing else in the e-mail is loaded
from the web.

Six sections, in this order:

1. **Needs attention** — the dashboard's backlogs as of sending: encounters
   with no patient signature, unbilled encounters, rejected claims not yet
   worked, claims with no status, claims with error tags, auto-created claims
   nobody has reviewed (all users, with the count per creator), unpaid refusals
   with the dollars pending, and possible duplicate patients. Each shows its
   oldest date where the dashboard shows one, and the change since the last
   e-mail that was sent.

   Unbilled encounters, rejected claims and claims with no status each have a
   second line, **91 to 180 days ago**: the same count for the 90 days before
   the dashboard's 90. The dashboard stops at 90 days; this line shows what
   has passed out of its view, which is also what is closest to a payer's
   filing limit.

   **Unbilled encounters within 7 days of the payer's filing limit** counts
   unbilled active encounters of any date whose deadline (the encounter's date
   plus the payer's *Days to file claims*) is 7 days away or less, with the
   oldest such encounter's date. Payers with *Days to file claims* at 0 are
   not counted. It is the same count as the dashboard's Billing card line.
2. **Accounts receivable** — what is owed to the practice as of the end of
   the week, in dollars, by the age of the claim: 0-30, 31-60, 61-90, 91-180
   and over 180 days, with insurance and patient balances apart, a total, and
   the change in each row since the last e-mail. Claims that owe nothing are
   not included. See
   [The accounts receivable figures](#the-accounts-receivable-figures).
3. **Last week** — encounters (in all and per site), orders placed and claims
   created in the Monday-to-Sunday week, beside the average of the 12 weeks
   before it.
4. **Last 12 months** — the billing dashboard's two bar charts: what was
   billed and what was collected, month by month, and the encounters per
   month. Billed is by date of service and collected by payment date, as on
   the dashboard. The figure for each month is printed under its bars. The
   last month is the month so far, so its bars are short until the month
   ends.
5. **Refusal work per biller** — for last week and for the last 4 weeks, the
   outcomes each biller recorded on unpaid refusals: resubmitted, appealed,
   called payer, written off (with the dollars), patient responsibility, no
   action needed.
6. **System health** — the last backup, the HL7 interface and the modality
   worklist where the site has them, and what was received last week:
   remittance files and lines, claim statuses, eligibility responses. The
   backup line reads as the dashboard's AutoTasks line does: the time of the
   newest backup zip (or of AutoTasks' backup notice, when that is newer or
   says the backup FAILED) and how many zips are kept. A backup more than two
   calendar days older than the e-mail does not read OK: the line turns red
   and reads *STALE, last OK*, with the time and how many days ago it was. A
   backup that FAILED is in red too. The HL7 line
   says whether the HL7 listener is running only where the listener reports
   itself; otherwise it shows the last message and the messages waiting. An
   HL7 listener that is *NOT running* and a modality worklist that is *DOWN*
   are in red as well.

The figures are read the way the dashboard reads them, so the e-mail and the
dashboard agree when they are read at the same time. A figure that cannot be
read says *could not be read*; the rest of the e-mail still goes.

**It carries no patient information**: counts, dollars, dates and staff user
names only — no patient names, record numbers, claim numbers or procedure
codes. The people it goes to may be outside the practice, and the mail crosses
the internet. Staff user names do appear: beside the auto-created claims, and
in section 5.

The subject reads `[Site name] Mp10 weekly status, 12/07/2026 - 12/13/2026`,
with the same name in brackets as AutoTasks' other notices (`AUTOTASKS` /
`SITE_NAME`, or the server's name when that is blank). The footer names the
server and the database it came from.

On an institutional installation (MpBill10) the e-mail has no unpaid refusals
line and no section 5.

### The accounts receivable figures

Each claim's balances are figured the way the **Ageing of Accounts** report
figures them when it is run *as of* a date: every insurance, a claim's age
counted from the day the claim was created, payments and adjustments counted
up to the as-of date. The e-mail
uses the Sunday the week ended as that date, so a balance paid on Monday
morning is still in Monday's e-mail.

- **Insurance** is the charge less the patient's share, the insurance payments,
  the insurance adjustments and the co-insurance assigned. **Patient** is the
  patient's share less the patient's payments and adjustments (on an
  institutional installation, also less the patient payments carried over
  from the earlier version of the program).
- **Claims that owe nothing are not included**, exactly as the report leaves
  them out with *Do not include Negatives* ticked. A claim is counted when
  its insurance balance or its patient balance is above zero, and then both
  of its balances are counted. So a claim that is overpaid on both sides, or
  paid in full, is left out; a claim that owes on the insurance side and is
  overpaid on the patient side counts both, and the overpayment reduces the
  patient column. The e-mail says so under the section's heading.
- The five rows are the report's columns added together: 30, 60, 90, then
  120 + 180, then 270 + 365 + Over 365. They follow the report's edges, which
  run one day past the name: its 30 column holds claims up to 31 days old, so
  *0-30 days* does too, and *Over 180 days* starts at 182.
- To compare with the report, run the *Ageing of Accounts* report by
  creation date with *Do not include Negatives* ticked. The figures are the
  same for the same date. The report is run as of the end of a month and the
  e-mail as of a Sunday, so the two agree to the cent only when that Sunday
  is the last day of the month; on any other week the e-mail is a few days
  ahead of or behind the printed report.
- **Change** compares each row's total with the last e-mail that was sent. Money
  moves down the table as claims get older, so a row can grow with nothing new
  billed.

This is the slowest part of the e-mail: it reads every claim and every payment
on file. On a database with several hundred thousand claims the e-mail takes
about a minute to prepare instead of a few seconds, once a week, and AutoTasks
does nothing else during that minute.

## The settings

| Section | Entry | Example | Default | What it means |
|---|---|---|---|---|
| `AUTOREPORTS` | `STATUS_REPORT_EMAILS` | `manager@example.com` | *(blank)* | Who gets it: one or more addresses, separated by commas, semicolons, spaces or line breaks. An entry that is not an e-mail address is left out. Blank = off. **This is what switches it on** |
| `AUTOREPORTS` | `STATUS_REPORT_DAY` | `2` | `2` | The day of the week it is sent: 1 Sunday, 2 Monday, 3 Tuesday, 4 Wednesday, 5 Thursday, 6 Friday, 7 Saturday |
| `AUTOREPORTS` | `STATUS_REPORT_TIME` | `07:00` | `07:00` | The time of day (24-hour, `7:00` or `07:00`) from which it is sent on that day, by the clock of the computer AutoTasks runs on |

The entries appear in the settings list the first time AutoTasks runs after the
update; you do not have to create them. A change is picked up on AutoTasks'
next cycle. A day or time AutoTasks does not understand is replaced with the
default (Monday, 07:00); while the e-mail is switched on, `AutoTasks.out` says
so once a day.

## When it is sent

Once a week, on the set day, at the first AutoTasks cycle at or after the set
time. It reports the Monday-to-Sunday week that ended before that day: sent on
Monday 12/14/2026, it covers 12/07/2026 to 12/13/2026. With day `1` (Sunday)
the week that includes the send day has not ended yet, so the e-mail covers the
week that ended a full week earlier: sent on Sunday 12/20/2026, it still covers
12/07/2026 to 12/13/2026.

If sending fails — the mail server cannot be reached, or refuses the password —
AutoTasks tries again on a later cycle, at least 30 minutes after the last try:
**3 tries in all, on the same day only**. After the third failure it stops for
that week, the error is in `AutoTasks.out`, and a message for the developers is
recorded with the error reports (and e-mailed with them, when *Automatic error
report e-mails* are switched on). With no outgoing mail server set up, each try
fails at once with *no outgoing mail server is configured*. If AutoTasks cannot
read or write its weekly record in the database, it sends nothing, tries again
30 minutes later, and records the same kind of message for the developers.

A late send time leaves fewer tries: with `23:30`, only the 23:30 try fits
before midnight. A week whose tries were used up is **not** sent later, even
after the cause is fixed. To check the mail once the cause is fixed — or after
any change to the `eMail` settings — send yourself a sample (see
[Sending one sample](#sending-one-sample)).

**A missed day is skipped.** If AutoTasks was not running on the day, or every
try failed, that week's e-mail is not sent late. The next one compares its
figures with the last e-mail that was actually sent, and says which week that
was.

AutoTasks keeps one record per week in the database, with the tries and when
the e-mail went out, so a restart picks up where it left off instead of
starting the week again. A copy of each e-mail is kept as an HTML file in the
`weekly-status` folder beside `AutoTasks.out`, as
`weekly-status-<the Sunday the week ended>.html`; the newest 12 are kept.

## Before you switch it on

- **E-mail has to be set up.** The e-mail goes out through the practice's
  outgoing mail server, like the backup notices — see
  [E-mail has to be set up first](#e-mail-has-to-be-set-up-first).
- **The data dictionary must be at version 11.02 or later.** That update adds
  the table that keeps the weekly record. Before it, AutoTasks sends nothing
  and writes once, on the send day, in `AutoTasks.out` that the table is
  missing.

## Seeing it without sending anything

**IT task** — run this from the AutoTasks folder, with a folder for the result:

```
AutoTasks --status-dump C:\Temp\weekly
```

Give the folder first: `AutoTasks --status-dump 20261214` alone is refused,
since that is a date with no folder. It writes the e-mail as it would go out
today into that folder —
`weekly-status-<the Sunday the week ended>.html`, which any web browser opens, and a `.json` file
with the same figures — and prints the settings and whether the e-mail would be
sent right now, and if not, why. **It sends nothing**, whatever
`STATUS_REPORT_EMAILS` says, and keeps no weekly record.

For another day, add the date:

```
AutoTasks --status-dump C:\Temp\weekly 20261214
```

The date moves the week reported: sections 2, 3 and 5. The backlogs, the
12-month charts and the system health are always as of now.

## Sending one sample

To see that the e-mail arrives, and how it looks in your mail program, before
filling in `STATUS_REPORT_EMAILS` — **IT task**:

```
AutoTasks --status-send manager@example.com
```

It sends this week's e-mail, now, to that one address, whatever the settings
say. It uses the `eMail` settings, keeps no weekly record and does not count as
the week's e-mail. This is also the way to check the mail after the `eMail`
settings change, or after the week's tries were used up. When it fails, the
reason is printed and written to `AutoTasks.out`.

The copy it sends is kept in the `weekly-status` folder as
`weekly-status-sample-<the Sunday the week ended>.html`. It never replaces the
copy of the week's real e-mail and is not one of the 12 copies kept; delete
the samples when you no longer need them.

On an institutional installation the program is `MpAutoTasks`.

# Electronic remittances: the two kinds

Payment advices reach a practice in two different shapes, and AutoTasks handles
them with two separate mechanisms. They are configured independently, in
different sections of the System Registry, and turning one on does nothing for
the other.

| | **X12 835 files** | **EOB / ERA PDFs** |
|---|---|---|
| What it is | The standard electronic remittance format, a data file | A printed advice saved as a PDF |
| Where it comes from | A clearinghouse, usually downloaded automatically | Downloaded by hand from an insurer's portal |
| Turned on by | `AUTOTASKS` / `PROCESS_835` | `SCANNING` / `EOBIMAGESPATH` |
| Folder settings live in | `X12FILE_PATH` | `SCANNING` |
| Needs Python | No | Yes |
| Files held back for a person | See that chapter | Moved to a `review` sub-folder, with a reason file |

If your clearinghouse delivers 835 files, that is the path to use — it carries
more detail and needs no interpretation. The PDF route exists for payers who
will only give you a printed advice.

Both post into the same remittances table once processed.

# Collecting files from the clearinghouse

Rather than have somebody log into the clearinghouse portal and download files
by hand, AutoTasks can collect them itself on a schedule. One mechanism brings
down everything the clearinghouse has routed to you.

## What gets collected

The clearinghouse tags each file it sends with a document type. AutoTasks saves
each one with that type at the front of the file name, so you can tell at a
glance what arrived:

| Arrives as | What it is | Processed by |
|---|---|---|
| `835_…​.txt` | An electronic remittance — a payment | *X12 835 electronic remittances* |
| `277_…​.txt` | A claim status response — what the payer did with a claim | *Claim status responses (277)* |
| `EDI_…​.txt` | An acknowledgement or notice about a claim submission | *Claim acknowledgements (EDI)* |

> **Everything lands in one folder — the one named by `X12FILE_PATH` / `835`** —
> whatever its type. That folder is the clearinghouse in-tray, not the "835
> folder", despite the setting's name. Each processor then picks out the files
> belonging to it. This is why the 835 processor only looks at names containing
> `835`.

A file that has already been collected is not written a second time: AutoTasks
checks both the in-tray and the history folder before saving.

## Turning collection on

| Section | Entry | Example | What it means |
|---|---|---|---|
| `AUTOTASKS` | `GetRoutedFiles` | `YES` | Collect files from the clearinghouse. Anything other than `YES` = off |
| `AUTOTASKS` | `GetRoutedFilesStartTime` | `07:00:00` | Earliest time of day it may run. Blank = no lower bound |
| `AUTOTASKS` | `GetRoutedFilesEndTime` | `19:00:00` | Latest time of day it may run. Blank = no upper bound |
| `AUTOTASKS` | `GetRoutedFilesFrequency` | `60` | Minutes to wait between runs on the same day |
| `AUTOTASKS` | `GetRoutedFilesDays` | `23456` | Which days it may run on, using the same day codes as `BACKUP_DAYS` |

> **Collection stops at 7 p.m. regardless of what you set.** There is a fixed
> cut-off in the program, described in the log as *"Past working hrs not
> fetching routed files to give Inmediata a rest."* Setting
> `GetRoutedFilesEndTime` later than `19:00:00` will not extend collection past
> it.

## The clearinghouse account

| Section | Entry | What it means |
|---|---|---|
| `X12WebService` | `UserName` | Clearinghouse user name |
| `X12WebService` | `Password` | Clearinghouse password |
| `X12WebService` | `FileTransfer_Url` | The file-transfer service address |
| `X12WebService` | `TimeOut` | How long to wait for a response, in milliseconds. Default `30000` |
| `X12WebService` | `MarkDownloadsAsDownloaded` | `NO` (recommended) — see below |

## `MarkDownloadsAsDownloaded` — leave this alone unless asked

Once a file is marked as downloaded, the clearinghouse will not offer it again.
When that marking happens is the whole question.

- **`NO` (the default, and the safe choice).** AutoTasks fetches the files,
  writes them to disk, and *then* tells the clearinghouse they were collected.
  If the download is interrupted or the disk is full, nothing was marked, so the
  clearinghouse still has the files and the next run collects them again.
- **`YES`.** The files are marked as downloaded as part of the fetch itself,
  before AutoTasks has written anything. If the run fails at that point, the
  clearinghouse considers the files delivered and **will not offer them again** —
  they would have to be retrieved from the portal by hand.

Set it to `YES` only if the clearinghouse specifically asks you to.

## Checking it is working

```
GetRoutedFiles
7 routed files downloaded
\\server\data\x12files\835_20260803074113.txt
\\server\data\x12files\277_20260803074115.txt
```

A run that finds nothing logs `0 routed files downloaded`, which is normal
outside business hours or when the clearinghouse has nothing new.

# X12 835 electronic remittances

An 835 is the standard electronic remittance file. AutoTasks can collect them
from the clearinghouse, read them, post the payments, and file the used ones
away — with no manual step at all once it is set up.

## The journey of an 835 file

```
   clearinghouse
        |
        |  (1) downloaded  -- AUTOTASKS / GetRoutedFiles
        v
   X12FILE_PATH / 835              <- the working folder
        |
        |  (2) processed  -- AUTOTASKS / PROCESS_835
        v
   payments posted into Mp10
        |
        |  (3) filed away
        v
   X12FILE_PATH / 835_COPY_PATH    <- the history folder
```

The file is **copied** to the history folder and then **erased** from the
working folder. Erasing is the point: it is what stops the same remittance being
processed again the next time round.

## Step 1 — Create the two folders

You need two folders, and **both must exist before you start**. AutoTasks does
not create them for you.

| Folder | Purpose |
|---|---|
| Working folder | Where 835 files arrive and wait to be processed |
| History folder | Where they are filed after they have been posted |

Requirements:

- The AutoTasks service account needs permission to **read, write and delete**
  in the working folder — it erases files there once they are safely filed.
- It needs permission to **write** in the history folder.
- Keep them separate. Do not make the history folder a subfolder that the
  working folder's file search would find.
- Do not use the working folder for anything else.

## Step 2 — Declare the folders

| Section | Entry | Example value | What it means |
|---|---|---|---|
| `X12FILE_PATH` | `835` | `\\server\data\x12files\` | The working folder — where 835 files are read from |
| `X12FILE_PATH` | `835_COPY_PATH` | `\\server\data\x12files\history\` | The history folder — where they are moved after posting |

Include the trailing backslash on both.

> **`835_COPY_PATH` is not optional in practice.** If you leave it blank,
> processed files are never erased from the working folder, so AutoTasks finds
> and reprocesses the same remittances on every single cycle, for ever. The same
> happens if the history folder does not exist or cannot be written to: the copy
> fails, so the erase is skipped. **If you see the same remittances being
> processed over and over, this is why.**

## Step 3 — Turn processing on

| Section | Entry | Value | What it means |
|---|---|---|---|
| `AUTOTASKS` | `PROCESS_835` | `YES` | Read and post 835 files. Anything other than `YES` = off |

## Step 4 — Optional: collect the files automatically

AutoTasks can fetch files from the clearinghouse itself, so nobody has to
download anything by hand. That mechanism collects remittances, claim status
responses and acknowledgements together — see *Collecting files from the
clearinghouse* below.

If you leave `GetRoutedFiles` off, everything else still works; somebody just
has to put the 835 files into the working folder themselves.

## Two things that catch people out

**The file name has to contain `835`.** AutoTasks only looks at files whose name
includes those three digits — `*835*`. A remittance saved as `remit_0731.txt`
will sit in the folder untouched, for ever, with nothing in the log to say why.
If files are being ignored, check the name first.

**Files older than six months are skipped.** Anything more than 180 days old is
left alone and noted in the log as `File more than 6 mo old`. This stops an old
archive folder being reposted by accident. If you genuinely need to post
something older, it has to be done by hand.

## A working example — 835 files

| Section | Entry | Value |
|---|---|---|
| `AUTOTASKS` | `PROCESS_835` | `YES` |
| `X12FILE_PATH` | `835` | `\\server\data\x12files\` |
| `X12FILE_PATH` | `835_COPY_PATH` | `\\server\data\x12files\history\` |
| `AUTOTASKS` | `GetRoutedFiles` | `YES` |
| `AUTOTASKS` | `GetRoutedFilesStartTime` | `07:00:00` |
| `AUTOTASKS` | `GetRoutedFilesEndTime` | `19:00:00` |
| `AUTOTASKS` | `GetRoutedFilesFrequency` | `60` |
| `AUTOTASKS` | `GetRoutedFilesDays` | `23456` |

This collects remittances from the clearinghouse once an hour, Monday to Friday,
between 7 a.m. and 7 p.m., posts them, and files them into the history folder.

## Checking it is working

At startup AutoTasks writes the state of each X12 folder into `AutoTasks.out`:

```
X12 835 dir  \\server\data\x12files\  exists
```

If that line says the folder is missing, nothing else in this chapter will work.
During a run you will see how many files were found:

```
ProcessAll835OnDir  12 Files found on \\server\data\x12files\
```

Then, as each is filed away, the copy and the erase are both logged. A file that
is found but never erased is the signature of a history-folder problem — see the
warning under *Step 2*.

# Claim status responses (277)

A 277 tells you what the payer did with a claim you submitted — accepted,
rejected, pending, and why. AutoTasks reads them and posts the status against
the claim, so the billing staff can see it without logging into a portal.

| Section | Entry | Value | What it means |
|---|---|---|---|
| `AUTOTASKS` | `PROCESS_277` | `YES` | Read and post 277 files. Anything other than `YES` = off |
| `X12FILE_PATH` | `277` | `\\server\data\x12files\` | The folder 277 files are read from |
| `X12FILE_PATH` | `277_COPY_PATH` | `\\server\data\x12files\history\` | Where they are filed after posting |

The same rule as for 835 files applies: **the history folder must exist and be
writable**, or the file is never erased and gets reprocessed on every cycle.

> **`X12FILE_PATH` / `277` and `X12FILE_PATH` / `835` should normally name the
> same folder.** Automatic collection puts *everything* it downloads into the
> folder named by the `835` entry — including 277s. If the `277` entry points
> somewhere else, downloaded 277 files will sit in the in-tray and never be
> processed. Unless you have a specific reason to separate them, set both to the
> same path.

AutoTasks accepts three shapes of status file: a standard X12 277, an XML status
report, and a tab-delimited validation report. It works out which it is by
reading the file, so you do not have to tell it.

A file that is not any of those is left alone and logged as `Unlegit 277`. That
line is normal in a shared in-tray — it is what an 835 looks like to the 277
reader — and is not an error.

# Claim acknowledgements (EDI)

When you submit claims, the clearinghouse sends back acknowledgements saying it
received them. AutoTasks reads these and records them against the claims.

| Section | Entry | Value | What it means |
|---|---|---|---|
| `AUTOTASKS` | `ProcessEDIs` | `YES` | Read acknowledgement files. Anything other than `YES` = off |
| `X12FILE_PATH` | `277` | `\\server\data\x12files\` | Read from the same folder as 277s |
| `X12FILE_PATH` | `277_COPY_PATH` | `\\server\data\x12files\history\` | Filed here afterwards |

There are no separate path settings — acknowledgements use the 277 pair.

## TA1 and 999 acknowledgements

Two more files come back for every 837 that is sent, minutes after it is
sent, before the claim-level acknowledgement above:

- **TA1** (`TA1_….txt`) — did the clearinghouse accept the file's envelope.
- **999** (`999_….txt`) — did each set of claims inside the file pass the
  837 syntax checks, and if not, which segment and which element failed.

AutoTasks reads both, works out which claims were in the 837 they answer, and
records the result on each claim:

- **Accepted** — a note on the claim (area `TA1_ack` or `999_ack`) saying the
  file was accepted. The claim's flag does not change: acceptance here only
  means the file arrived intact.
- **Rejected** — the same note, with the reason (for a 999, the segment, the
  element and the value that failed), **and** the claim turns red: a rejected
  entry in its status history and the red flag, unless the claim is already
  paid, pending or overpaid. The claim then appears on the dashboard's
  rejected-claims line.

The claims are found by reading the 837 itself, named after the number the
acknowledgement quotes (`610222951` answers `610222951.837`), in the 837
folder or the history folder. If the 837 is no longer there, the claim
history notes of recent submissions are searched instead.

Reading the same acknowledgement twice adds nothing. Afterwards the files are
filed in the history folder like every other inbound file. An acknowledgement
of an eligibility request (a 270), or of an 837 that was not sent from this
dictionary, is logged and filed without touching any claim.

# Claim submissions from Mp10 Web (837)

Billing staff can select claims in Mp10 Web and press **Create 837**. That
queues a job; it does not build or send anything. AutoTasks picks the job up
on its next sweep, builds the 837 file, and — only after someone presses
**Send to clearinghouse** on the web's Submissions page — transmits it on a
later sweep. Both halves are deliberate, separate actions, and both happen
here, in the service, not in the browser.

| Section | Entry | Value | What it means |
|---|---|---|---|
| `AUTOTASKS` | `PROCESS_837_JOBS` | `YES` | Build the 837 files Mp10 Web queues. Anything other than `YES` = off. **The default is `YES`**; set `NO` only at a site that bills from the desktop alone |
| `X12FILE_PATH` | `837` | `\\server\data\x12files\837\` | Where the built file is written. **The service's account must be able to write here** — a path the desktop can reach but the service cannot fails the job, and the job says so |
| `X12FILE_PATH` | `835_COPY_PATH` | `\\server\data\x12files\history\` | A sent file is filed here once the clearinghouse has taken it — the same history folder the 835s use |
| `X12` | `Copy837_Path` | *(optional)* | Where a built file is copied **only when it was not transmitted**, so it can be handed over by hand. Not a copy of what was sent |

Sending needs the clearinghouse web-service account in `sys_registry` under
section `X12WebService` — `FileTransfer_Url`, `UserName` and `Password` — the
same entries the desktop's claims screen sends with. A site that has never set
them gets a plain refusal naming them, and nothing is transmitted; nothing is
configured separately for the web.

**A job that never leaves *Queued* on the web page** means this service is not
running against the same dictionary, or `PROCESS_837_JOBS` is not `YES`. The
web page cannot see the service and cannot tell you which. To prove the
service side from the server without waiting for a sweep:

```
AutoTasks --job=0 --no-send
```

builds every queued job right away and prints what it did, ignoring the
switch. **Keep the `--no-send`.** Without it the same command is one full
sweep — it builds *and* transmits anything already marked for sending — and
the banner it prints says which of the two it is about to do.

Each transmission is recorded against the claims it carried, and the web's
**837** button on a claim shows them. Resubmitting a claim that was already
sent is allowed on purpose (corrected claims are normal); the web warns, it
does not block.

# Insurance eligibility (270 / 271)

AutoTasks can ask insurers whether a patient's coverage is active — a 270
request out, a 271 response back — and store the answer against the patient, so
front-desk staff see current coverage without phoning anyone.

| Section | Entry | Default | What it means |
|---|---|---|---|
| `AUTOTASKS` | `AutoSend_270` | `NO` | Send eligibility requests. Anything other than `YES` = off |
| `X12FILE_PATH` | `270` | `\\server\data\x12files\` | Working folder for eligibility files |

> **On an existing installation this is probably already set to `YES`.** Earlier
> versions turned eligibility on by default, and that value was written into the
> System Registry the first time the service ran. Changing the default does not
> change what is already stored. If you do not want eligibility requests going
> out, check the `AutoSend_270` entry and set it to `NO` yourself.

## When it happens

There is no schedule to configure. Eligibility runs on **every service cycle**,
alongside the other tasks, and asks about three groups:

1. **Patients** whose insurance record was added or changed recently
2. **Claims** awaiting submission
3. **Encounters** being prepared

## Why a patient might not be checked

This is the part that generates support calls, because nothing appears in the
log to explain a patient who was skipped. A patient's insurance record is only
asked about when **all** of these are true:

- the insurance plan is flagged to fetch eligibility — `isFetch271` ticked on the
  plan record in **Planfile**
- the plan has its **Submitter**, **Receiver** and **GS03** identifiers filled in
- the insurance record was added or changed **within the last 7 days**
- there is a **member/contract number** on the record
- it is the patient's **primary** insurance
- no eligibility response has already come back since the record was last changed

The first two are the usual culprits, and they live on the **plan**, not the
patient. If eligibility works for one insurer and not another, compare their
plan records before looking anywhere else.

The 7-day window is deliberate: it checks coverage that has recently changed
rather than re-asking about every patient in the practice every day. To force a
re-check on an older record, open and re-save it — that updates its modified
date and brings it back into the window.

# Appointment reminders by text message

Appointments entered in the calendar can be confirmed by text, so the practice
finds out about a cancellation before the slot is wasted rather than after.

AutoTasks watches **every appointments table in the data dictionary** — any
table whose name contains `appntmnts` — so a practice running more than one
calendar is covered without extra configuration.

## How a reminder happens

```
   appointment entered in the calendar
        |
        |  (1) unconfirmed, and inside the alert window
        v
   added to the SMS queue (SMSMessages)
        |
        |  (2) sent through Twilio
        v
   patient's mobile
        |
        |  (3) patient opens the link in the message
        v
   appointment marked confirmed
```

Queueing and sending are separate steps, both on every service cycle. A message
that cannot be sent stays in the queue and is retried.

## The settings

| Section | Entry | Example | Default | What it means |
|---|---|---|---|---|
| `SMS` | `SEND_APPOINTMENT_REMINDERS` | `YES` | `NO` | The on/off switch |
| `SMS` | `APPOINTMENT_REMINDERS_ALERT_DAYS` | `3` | `3` | How many days ahead to look. **Must be more than 0 or nothing is sent** |
| `SMS` | `APPREMINDER-TEXT` | see below | *(blank)* | The message itself |
| `SMS` | `COOLING_PERIOD` | `1` | `1` | Hours to wait after an appointment is changed before texting about it |
| `SMS` | `MAX-DAILY-SMS` | `100` | `100` | Most messages to send in one day, as a spend guard |
| `SMS` | `SMS_STATUS_CALLBACK_URL` | | | **No longer used.** AutoTasks ignores it; see *Finding out a text was not delivered* below |

The Twilio account lives in its own section — **IT task**:

| Section | Entry | What it means |
|---|---|---|
| `TWILIO` | `ACCOUNT_SID` | Twilio account identifier |
| `TWILIO` | `AUTH_TOKEN` | Twilio authentication token |
| `TWILIO` | `TEL_FROM` | The number messages are sent from |

## Writing the message

`APPREMINDER-TEXT` is the text the patient receives. Three placeholders are
replaced as each message is built:

| Placeholder | Replaced with |
|---|---|
| `[date]` | The appointment date and time, e.g. `08/05/2026 2:30 PM` |
| `[tel]` | The patient's mobile number |
| `[guid]` | The appointment's internal reference, for use in a confirmation link |

For example:

```
Reminder: your appointment is on [date]. Confirm or cancel: https://your-practice.example/cnf.prg?guid=[guid]
```

**Replies are not read.** A patient confirms or cancels with the link in the
message. A patient who replies to the text instead gets no answer, and the
reply changes nothing in Mp10 — it does not confirm and it does not cancel.
If your patients tend to reply, say in the message that the number does not
take replies and give the office telephone number.

> Keep it short. Long messages are split and billed as more than one.

## Which appointments get a reminder

An appointment is texted when **all** of these are true:

- it is in the future, and within `APPOINTMENT_REMINDERS_ALERT_DAYS` days
- it has **not** already been confirmed or cancelled
- no reminder has been sent for it already
- there is a mobile number of at least 10 digits on the appointment
- the appointment has a real time on it, not `00:00:00`
- it was last changed more than `COOLING_PERIOD` hours ago

**One text per patient per day, however many appointments they have.** If a
patient is booked twice on the same day, they get a single reminder about the
first. This is deliberate — it stops a patient with a morning and an afternoon
slot receiving two texts.

## Keeping the cost under control

`MAX-DAILY-SMS` is a hard stop. Once that many messages have been sent today,
the queue is left alone until tomorrow and the log records why:

```
Maximum number of SMS reached.  Total used: 100  Maximum set to: 100
```

If reminders stop partway through a busy day, this is the first thing to check.
The messages are not lost — they stay queued and go out the following day, by
which time the appointment may have passed.

Birthday greetings (next chapter) are not counted against `MAX-DAILY-SMS`. They
have a limit of their own.

## Finding out a text was not delivered — IT task

Twilio answers in two stages. When AutoTasks hands a text over, Twilio either
refuses it on the spot — a number that cannot take texts (`21614`), a patient
who replied STOP (`21610`), a number that is not valid (`21211`) — or accepts
it. AutoTasks writes a refusal into `SMSMessages` (`ErrorCode`, `ErrorText`)
straight away; no web page is involved.

A text Twilio accepted can still fail to reach the phone minutes later
(`30003` unreachable handset, `30005` unknown handset, `30006` landline,
`30007` filtered by the carrier, ...). Twilio can only report that by calling a
web page on the practice's server, and Mp10 has two such pages. Both are
mod_harbour pages in `ModHarbour/source/`, copied into the document root of the
practice's Apache, and both write `ErrorCode` and `ErrorText` onto the
`SMSMessages` row whose `sid` is Twilio's message id:

| Page | Who tells Twilio to call it | What Twilio posts |
|---|---|---|
| `TwilioErrorWebhook.prg` | The Twilio console, once for the whole account: the **Debugger webhook** (under *Monitor*; the menu has moved between console versions), set to `https://<practice-server>/TwilioErrorWebhook.prg` | `Level`, `PayloadType`, and `Payload` — JSON with `resource_sid` (the message id) and `error_code` |
| `SMSStatusCallBack.prg` | Nobody, today. Older AutoTasks builds asked for it on every text, from `SMS / SMS_STATUS_CALLBACK_URL` | `MessageSid`, `MessageStatus`, and `ErrorCode` when the status is `undelivered` or `failed` |

**The Debugger webhook is the one Mp10 relies on.** It is set once in the
Twilio console and covers every text the account sends. AutoTasks no longer
asks Twilio for a per-text status callback: it used to pass the address as
`statusCallback`, Twilio's parameter is `StatusCallback`, and on the one site
checked the status page had received nothing in months while the Debugger
webhook received every failure. `SMSStatusCallBack.prg` is kept, corrected, for
a site that wants per-text status later.

To set a new site up:

1. Copy `TwilioErrorWebhook.prg` into the document root of the Apache that runs
   mod_harbour, and make the site reachable from the internet over HTTPS.
2. In the page, `Connect2DD()` holds the dictionary path and the database
   login it uses (`PteConfirmations`). Set them for the site; the login needs
   UPDATE on `SMSMessages` only.
3. In the Twilio console, set the account's Debugger webhook to
   `https://<practice-server>/TwilioErrorWebhook.prg`.
4. Check it: the page appends to `TwilioErrorWebhook.prg.log` in the Apache
   folder on every call, and Apache's `access.log` shows the POSTs. A failed
   text shows its error in **File → Text Messages Sent** within a few minutes.

`TwilioUsageTriggerWH.prg` is a third page, for Twilio usage triggers
(spending alerts): it only logs what it is sent and writes nothing.

## Numbers that cannot take texts

Texting a landline, a disconnected number or a patient who replied STOP is
futile, and Twilio still bills for the texts it accepts. Mp10 therefore
remembers which numbers have failed, and stops texting them.

There is nothing to set up and no list to keep. The record of texts already
sent is the list: a number is treated as **unable to take texts** when a text
to it failed, in the last 12 months, for one of these reasons, and no text to
it has gone through since.

| Twilio code | What it means |
|---|---|
| `21211` | Not a valid phone number |
| `21614`, `21635` | Not a mobile number |
| `21610` | The patient replied STOP |
| `30005` | Unknown or disconnected number |
| `30006` | Landline or unreachable carrier |

A phone that was switched off (`30003`) or a text the carrier filtered
(`30007`) does not count: those say nothing about the number.

What happens with such a number:

- **AutoTasks does not text it.** Any text waiting for it — an appointment
  reminder, a questionnaire link sent from the calendar — is closed without
  being sent. **File → Text Messages Sent** shows it as
  `Not sent: this number cannot take texts - ...` with the reason and the date
  of the failure. The log says how many were closed:
  `Texts not sent, the number cannot take texts (it failed before): 2`.
- **Birthday greetings leave the patient out**, without using up one of the
  day's greetings.
- **The calendar says so when the appointment is saved**: *Text messages to
  (787) 555-0101 have failed: Unknown or disconnected number (30005),
  10/27/2026.* The appointment is saved all the same. This is the moment to ask
  the patient for a mobile number — otherwise no reminder reaches them.
- **The patient's record shows a tag**, `Texts fail: ...`, for as long as the
  number on the record is one that fails.

A number clears itself: when a later text to it goes through, or 12 months
after its last failure, when it is tried once more. Correcting the number on
the appointment or on the patient's record is all the front desk has to do.
There is no way to clear a number by hand before that.

The delivery failures (codes starting `30`) are only known where the Debugger
webhook above is set up. Without it, only the numbers Twilio refuses outright
are caught.

# Birthday greetings by text message

AutoTasks can text a short greeting to each patient on their birthday. It is
switched off until you turn it on, and it uses the same Twilio account as
appointment reminders. It works whether or not appointment reminders are on.

## The settings

| Section | Entry | Example | Default | What it means |
|---|---|---|---|---|
| `SMS` | `SEND_BIRTHDAY_GREETINGS` | `YES` | `NO` | The on/off switch |
| `SMS` | `BIRTHDAY-TEXT` | see below | `¡Feliz cumpleaños, [name]! Le deseamos mucha salud.` | The message itself |
| `SMS` | `MAX-DAILY-BIRTHDAY-SMS` | `150` | `100` | Most greetings to send in one day |
| `SMS` | `LAST_BIRTHDAY_RUN` | `20261122` | *(blank)* | Written by AutoTasks: the last day it prepared greetings. Do not edit |

The entries appear in the settings list the first time AutoTasks runs after the
update; you do not have to create them.

The `TWILIO` section (`ACCOUNT_SID`, `AUTH_TOKEN`, `TEL_FROM`) must be filled
in. If it is not, nothing is sent and the log says so.

## Who gets a greeting

A patient is texted when **all** of these are true:

- today is their birthday
- their record has a mobile number of 10 digits
- they have an **encounter in the last 24 months**
- none of their encounters records a death
- they have not already had a greeting this year
- texts to their number are not known to fail (see *Numbers that cannot take
  texts*, in the appointment reminders chapter)

The 24-month rule is there on purpose. A practice keeps every patient it has
ever registered, including people who moved away years ago and people who have
died. Only patients seen recently are greeted.

A patient is also left out when any of their encounters — however old — says
they died: the death field on the encounter, or a discharge disposition of
`20`, `40`, `41` or `42` (expired) or `DOA`. The patient record itself has no
"deceased" box, so a death that was never entered on an encounter is not known
to Mp10. The 24-month rule is what covers those.

**One greeting per phone number per day.** If two patients share a mobile
number and a birthday, one of them is greeted.

A patient born on 29 February is greeted on 28 February in years that have no
29th.

A patient who does not want texts replies STOP to any message from the
practice's number. Twilio then blocks that number for you.

## When it is sent

At **8:00 in the morning**, by the clock of the computer AutoTasks runs on. If
AutoTasks was not running at 8:00, the greetings go out when it starts, up to
8:00 in the evening. After that the day is skipped: a greeting is never sent a
day late.

If Twilio cannot be reached, AutoTasks keeps trying through the day, until
8:00 in the evening. The same goes for a blank `BIRTHDAY-TEXT` or a database
error in the morning: once it is put right, the greetings go out on the next
cycle.

The day's list is made once. If you raise `MAX-DAILY-BIRTHDAY-SMS` after the
greetings have gone out, the patients who were left out today stay left out;
the new limit applies from tomorrow.

## Writing the message

`BIRTHDAY-TEXT` is the text the patient receives. `[name]` is replaced with the
patient's first name, written with a capital first letter (`MARIA DEL CARMEN`
becomes `Maria Del Carmen`).

The default does not say who it is from. Put the practice's name in it:

```
¡Feliz cumpleaños, [name]! Le desea su equipo de (name of the practice).
```

> Keep it short. Long messages are split and billed as more than one.

If `BIRTHDAY-TEXT` is blank, nothing is sent.

**Patients reply to birthday greetings** — "thank you" is common. Replies are
not read and nobody is texted back, the same as for appointment reminders.

## Keeping the cost under control

`MAX-DAILY-BIRTHDAY-SMS` is the most greetings sent in one day. It is separate
from `MAX-DAILY-SMS`: greetings never use up the appointment reminders'
allowance, and reminders never use up the greetings'.

When more patients have a birthday than the limit allows, the patients seen
most recently are greeted and the rest are left out. The log gives both
numbers:

```
Birthday greetings queued: 100 of 112 patients. Left out by SMS/MAX-DAILY-BIRTHDAY-SMS (100): 12
```

To choose the limit, see how many patients would be greeted today (next
section) on a few different days, and set it comfortably above the largest.
Blank, `0` or anything that is not a number means `100`.

## Seeing today's list without sending anything

Before turning greetings on — **IT task** — run this from the AutoTasks folder:

```
AutoTasks --birthday-dump
```

It prints the settings, then every patient who would be greeted today with the
exact text each would get. **It sends nothing**, whatever
`SEND_BIRTHDAY_GREETINGS` says. For another day, add the date:

```
AutoTasks --birthday-dump 20270214
```

On an institutional installation the program is `MpAutoTasks`.

## Seeing what was sent

There are two ways in.

- **The dashboard of the billing program.** When birthday greetings are switched
  on, the *System health* tile has a line such as
  `Birthday greetings: 83 sent today, 2 refused by Twilio`. The line is a link:
  click it.
- **File → Text Messages Sent**, in the billing program and in the patients
  program.

Both open the same list. It starts on **today**: the *From* and *Thru* dates at
the top are both today's date. Change either date and the list is read again
as you leave the field (or press *Show*). The *Show* box chooses birthday
greetings, appointment reminders, or all texts. The newest text is first, and
a line under the list counts them.

The dashboard line counts the same texts the list shows for today, so the two
always agree. A greeting counts as *sent* once Twilio has accepted it.

Each row shows when the text was queued and sent, the patient, the mobile
number, the **Result**, how many **tries** it took, **Twilio's message id**
(the SID, which is what to quote to Twilio about one text), and the message
itself.

The **Result** column says what is known about each text. It is built from
what Twilio answered when the text was handed over — the error code and the
error text are Twilio's own:

| Result | What it means |
|---|---|
| `Accepted by Twilio` | Twilio took the text. This is the normal result |
| `Error 21610: ...` | Twilio refused it, and why. `21610` is a patient who replied STOP; `21614` is a number that cannot receive texts; `21211` is a number that is not valid |
| `Error 30003: ...` | Twilio accepted it but the phone never got it. Codes starting `30` arrive later, through the error webhook (see *Finding out a text was not delivered*) |
| `Waiting to be sent` | Queued, not handed to Twilio yet. It goes on the next cycle |
| `Not sent: ...` | Given up. A greeting that could not go out on the birthday is never sent late. `Not sent: this number cannot take texts - ...` is a text AutoTasks did not send because texts to that number have failed before |

`Accepted by Twilio` is not the same as *delivered*. Twilio accepts a text at
once and learns later whether the phone received it. A later failure turns the
row into an `Error 30...` result, but only when the site has the error webhook
set up; a successful delivery is not recorded. For one text you doubt, use
Twilio's message id on its row to look it up in the Twilio console.

If the list cannot be read at all — a database error, or a user who is not
allowed to see the texts — the window says so under the list, with the error.
An empty list is only "nothing was sent" when that line is not there.

Nothing can be changed from this window.

## What the developers are told without being asked

A problem that is not about one patient is written to the system error log,
which reaches the developers by e-mail: Twilio cannot be reached, Twilio
refuses the account or the sending number, every text of a batch is refused,
not one text of a cycle gets through, or the day's greetings could not be
prepared. Each problem is reported once a
day. A single patient's bad number is not reported; it is in the list above.

## Calendars

Sending a birthday greeting does not refresh the appointment calendars. This
takes full effect with the next **Update Data Dictionary**; until then the
calendar program itself ignores the notification, as long as it is the version
delivered with this feature.

# Closing claims

A month-end report should print the same figures in March that it printed in
January. It cannot while old claims can still be edited: removing a procedure
line or retyping an amount on a claim from last year changes every month-end
that claim was ever on, with no payment or adjustment to explain the
difference.

A **closed** claim keeps its procedure lines, their amounts and dates, its
service date and its primary payer. Its balance can still change, but only
through a payment or an adjustment, which carry their own date. Everything
else on the claim — diagnoses, the referring and performing physician, the
facility, the ICN, notes, tags — can still be edited.

## Why a practice should close its claims

Closing is off until you set it: with the days at `0`, the default, no claim
ever closes. There are two reasons to turn it on.

**The books have to stay put.** An accountant treats a month that has been
reported as final. The receivable at 30 September is one number, and it
should be the same number whether the report is printed in October or the
following June. Any change after that belongs to the month in which it was
made, as a dated entry: a payment or an adjustment. Without closing, Mp10
cannot give that. An "as of" report reads each claim as it is today, so a
line deleted in December from a claim created in September lowers what
September billed, and the September report printed now no longer matches the
one handed to the accountant then. Nothing on either report says why. The
practice's income and receivables for a closed year can move, and the only
way to find what moved is to go through the audit trail claim by claim.

**Unfinished work can disappear.** A denied or underpaid claim stays on the
ageing report and on the follow-up lists until somebody deals with it: an
appeal, a corrected claim, or a write-off that a supervisor can see. While
claims are open there is a fourth way. Delete the line, or retype its amount
to zero, and the balance is gone. The claim drops off the ageing report and
the lists of unpaid claims, no adjustment was posted, and no report shows
that money was given up.
It need not be deliberate; it is simply the quickest way to make a claim stop
appearing. At one practice, measured over eleven months, 72 claims were
brought to zero this way after their month had ended, with no payment and no
adjustment on any of them.

On a closed claim that way is shut. The balance stays until a payment or an
adjustment is posted, and an adjustment carries its date, its reason and the
user who posted it. It appears in *Reports → Payments + Adjustments*, which
can be grouped by user, so the write-offs of a month can be read and
questioned.

Closing by date alone leaves a claim open for the rest of its own month and
the days after it, and a denial that arrives in that time can still be made
to disappear. `CLOSE_CLAIMS_ON_PAYER_ANSWER` covers it: the claim closes
within a day of the insurer's answer, paid or denied.

## The settings

| Section | Entry | Example | Default | What it means |
|---|---|---|---|---|
| `BILLING` | `DAYS_INTO_MONTH_BEFORE_CLOSING` | `16` | `0` | How many days into the next month a month's claims stay open. `0` closes nothing by date |
| `BILLING` | `CLOSE_CLAIMS_ON_PAYER_ANSWER` | `YES` | `NO` | `YES` also closes a claim as soon as the insurer has answered it |
| `BILLING` | `CLAIMS_CLOSED_THRU` | `20261130` | *(blank)* | Written by AutoTasks: claims created on or before this day are closed. Do not edit, except to reopen a period (below) |
| `BILLING` | `LAST_CLAIM_CLOSE_RUN` | `20261217` | *(blank)* | Written by AutoTasks: the last day it did this work. Do not edit |

The entries appear in the settings list the first time AutoTasks runs after the
update; you do not have to create them.

## Closing by date

The days are counted from the month the claim was **created**, not from the
date of service. With `16`:

- every claim created in November can be changed through 16 December;
- from 17 December all of them are closed, the one created on the 1st and the
  one created on the 30th alike.

The 16th is also the day the automated reports set to **End of Each Period**
go out, covering November: the last figures before the month closes at
midnight.

### Closing a whole month later

Set the days to `31`. No month has a day after the 31st, so a month's claims
stay open through the whole of the next month and close when the month after
that begins:

- every claim created in September can be changed through 31 October;
- from 1 November all of them are closed.

**End of Each Period** reports then go out on the last day of every month —
the 31st, the 30th, or the 28th or 29th of February — covering the month that
closes that night.

Use `31`, not `30`. With `30`, September would close on 31 October but October
not until 1 December, because November has no day after the 30th.

So the setting is the answer to one question: *by which day of the month do we
treat last month's reports as final?*

Nothing has to run for this to take effect. The billing module, the patients
module and Mp10 Web all work the closing date out the same way, so a claim is
closed on its day even at a site where nobody prints the ageing report. Once a
day AutoTasks also writes the date into `CLAIMS_CLOSED_THRU`, which is what
keeps a period closed if the number of days is changed later.

Two things to know before you set it:

- **Setting the days closes every older claim at once**, the moment the
  setting is saved. Tell the billing staff first: anything they were still
  correcting on an old claim has to be finished, or done with an adjustment.
- With `29` or `30`, the closing day falls a day or two earlier in February
  than the number says, and the months do not all close alike. Use `28` or
  less for a day inside the next month, or `31` for a whole month later.

## Closing when the insurer answers

With `CLOSE_CLAIMS_ON_PAYER_ANSWER` set to `YES`, AutoTasks also closes, once
a day, each open claim that has

- an insurance payment or an insurance adjustment posted to it, or
- a line on an electronic remittance (835), paid or denied.

A patient's copay does not close a claim. Neither does sending the claim, nor
a rejection from the clearinghouse: a rejected claim never reached the
insurer, and it is corrected and sent again.

Each claim closed this way gets a line in the audit trail, by user AutoTasks,
on the day it was closed.

## Claims never sent stay open

A claim that was never sent is not closed, by date or by flag, while its
payer still accepts it: until the payer's **Days to file claims** (Insurance
Companies, *Ins Info* tab), counted from the date of service, are over. Never
sent means no status on the claim, no row from a 999, 277 or 835 and no
insurance payment or adjustment. Nothing is written to the claim for this: it
is worked out each time the claim is opened or saved, so the claim closes by
itself the day after the last day, or as soon as its first answer arrives.
A payer with 0 days (the value every payer starts with) gets no extra time.

`AutoTasks --close-claims-dump` shows how many claims this keeps open today.

Switch this on only with `DAYS_INTO_MONTH_BEFORE_CLOSING` above zero. With no
closing date, nearly every claim the practice ever billed would have to be
closed one by one; AutoTasks refuses a pass of more than 10,000 claims and
says so in its log.

## What the billing staff see

A closed claim opens with a red bar: *Claim is Closed*. A line keeps its
code, units, amounts and dates; its modifier, diagnosis pointer and the other
fields that carry no money can still be corrected, and nothing is repriced
when they are.

To cancel a line, press **Del** on it. The line is not removed. Mp10 asks
whether to post an adjustment for what the line still owes — the insurance
part and the patient part are shown — and, on Yes, posts it dated today and
refreshes the Payments tab. To change an amount, post the difference from the
Payments tab.

In Mp10 Web, saving a closed claim with a line added or removed, a line's
code, units, amounts or dates changed, or another service date or primary
payer, is refused with a message saying so. Any other change saves.

## Seeing what would happen without changing anything

From the folder where AutoTasks is installed:

```
AutoTasks.exe --close-claims-dump
```

It prints the settings, the date claims are closed through, how many claims
are closed and open, and how many open claims the insurer has already
answered. It closes nothing. For another day, add the date:

```
AutoTasks.exe --close-claims-dump 20270117
```

## Reopening a period

There is no button for it, on purpose. If a closed month really has to be
corrected, an administrator sets `CLAIMS_CLOSED_THRU` back to the last day
that should stay closed (for example `20261031`), and sets
`DAYS_INTO_MONTH_BEFORE_CLOSING` to `0` for as long as the period must stay
open — while the days are above zero the period stays closed whatever the
stored date says. Claims closed because the insurer answered stay closed, and
so do the ones an ageing report closed when it was printed, as it did before
this version. Put both settings back when
the correction is done, and expect the reports of that period to print
different figures afterwards.

# Electronic remittances (EOB / ERA PDFs)

Insurers publish payment advices — remittance notices, ERAs, EOBs — to their
provider portals as PDF files. AutoTasks can read those PDFs and post the
payments into Mp10 automatically, so nobody has to key them in.

This is the **PDF** route. If your payer sends X12 835 files instead, see the
previous chapter — the two are configured separately.

## What you have to do

1. **Choose a folder** where remittance PDFs will be saved.
2. **Declare that folder** in the System Registry.
3. **Save PDFs into it** as you download them.

That is the whole workflow. Everything after step 3 is automatic.

## Step 1 — Choose the folder

Any folder the Mp10 server can reach. A share on your file server is the usual
choice, so that billing staff can drop files in from their own workstations.

Requirements:

- The AutoTasks service account needs permission to **read, write and delete**
  in it. It does not merely read the PDFs — it moves them when it is done.
- If more than one person will save files there, give them all write access.
- Do not point it at a folder used for anything else. AutoTasks processes and
  then moves *every* PDF it finds there.
- It needs permission to **create sub-folders** there. It makes `review` and
  `failed` itself the first time it needs them.

## Step 2 — Declare the folder

| Section | Entry | Example value |
|---|---|---|
| `SCANNING` | `EOBIMAGESPATH` | `\\server\data\x12files\scannedEOBs\` |

The screenshot in *Where settings live* shows exactly this entry being edited.

> **Setting this value is the on/off switch.** There is no separate "enable"
> setting. If `EOBIMAGESPATH` has a value, remittance processing is on; if it is
> blank, it is off. Include the trailing backslash.

It takes effect on the next cycle — a couple of minutes — with nothing to
restart.

## Step 3 — Save your remittance PDFs there

Download the remittance PDF from your insurer's portal as you normally would,
and save it into the folder. Nothing else is required — you do not need to
rename the file or record it anywhere.

Guidelines:

- **One remittance per PDF.** If the portal offers a combined download of many
  checks, prefer separate files.
- **Let the download finish before AutoTasks wakes up.** Saving directly into
  the watched folder over a slow connection can expose a half-written file. If
  that is a risk, save to your desktop and move the finished file in.
- **Do not put anything else in the folder.** Non-remittance PDFs will be read,
  found to contain nothing usable, and left behind.

## What happens next

On its next wake-up, AutoTasks first checks that Python can be started, and
then, for each PDF in the folder:

1. **Reads the PDF.** It first tries to read the text directly. If the PDF is a
   scan with no text in it, it falls back to optical character recognition.
2. **Writes a `..._eob.json` file** beside the PDF holding what it found — the
   check number and date, the payee, and every claim and service line.
3. **Checks the remittance belongs to your practice** (see below).
4. **Matches each line to a claim** and compares the remittance with what is
   already in the remittances file (see *When a remittance is not imported*).
5. **Posts the payments** into the remittances file, ready to be applied. The
   rows of one check are written as a whole: either every row goes in, or none
   does.
6. **Files the PDF and its JSON** according to what happened.

Each file is handled on its own. A damaged or unreadable file is set aside and
the rest of the folder carries on.

## What the folders mean

Three sub-folders sit directly inside `EOBIMAGESPATH`:

| Folder | What lands there | Who creates it |
|---|---|---|
| `history` | A remittance that was imported, and a remittance that is certainly a repeat of one already in Mp10 (see below) | **You** — AutoTasks does not create it |
| `review` | A remittance AutoTasks would not import by itself. Each file comes with a `<name>.reason.txt` saying why | AutoTasks |
| `failed` | A PDF the extractor could not read at all, with the JSON it left | AutoTasks |

```
...\scannedEOBs\history\C1234567.pdf
...\scannedEOBs\review\C1234567.pdf
...\scannedEOBs\review\C1234567_eob.json
...\scannedEOBs\review\C1234567.reason.txt
...\scannedEOBs\failed\C1234567.pdf
```

> **Create the `history` sub-folder yourself.** Unlike the 835 history folder,
> this one has no setting — it is always a folder called `history` directly
> inside `EOBIMAGESPATH`. If it is missing, or the service account cannot write
> to it, the PDF cannot be moved and the same remittance is read again on every
> cycle.

A remittance entered from the desktop (the **EOB** tab of *Fetch Claims* in the
billing program, then **Save Remit**) is recorded the same way: the rows it
loaded from the EOB carry the EOB's file name (rows a check already had keep
theirs), and the PDF is moved to `history` when it came from this folder or
from `review` (with its JSON and reason file); the billing program creates
`history` if it is missing. AutoTasks therefore does not import it again. A
PDF picked from elsewhere is left where it is.

`history` does not hold everything that was read. A remittance that was not
imported, and is not a certain repeat, is **not** filed there: it waits in
`review` so that somebody looks at it.

If you want to know what happened to a particular file, search `AutoTasks.out`
for its name.

## When a remittance is not imported

Before anything is written, AutoTasks compares the remittance with what Mp10
already holds, and refuses to import it when it looks like a repeat or when it
cannot be sure of the claims. The refusal and its code are logged, and the file
goes to `review` (or to `history`, where the table says so).

| Code | Meaning | Goes to |
|---|---|---|
| `POSTED_CHECK` | The check is already **posted**. Posted checks are never touched | `history` |
| `SAME_PDF` | The same PDF was imported before, and the earlier import holds rows under this remittance's own claims | `history` |
| `SAME_PDF_INDIRECT` | The same PDF was imported before, but the earlier import was posted on a different claim of the same visit | `review` |
| `SAME_DATE_TOTAL` | The remittance has no check number, but another check has the same date, the same total and most of the same claims | `review` |
| `LINES_ALREADY_PAID` | Most of the lines have already been paid by this payer | `review` |
| `NO_LINES` | Nothing on the PDF could be read as a payment line | `review` |
| `NAME_TOO_LONG` | The file name would not fit in the remittance's file-name column | `review` |
| `DUP_TEST_FAILED` | A database read needed for the repeat check failed, so AutoTasks cannot say it is not a repeat | `review` |
| `WRITE_FAILED` | A row could not be written, or an error occurred while writing; everything written for that check was rolled back | `review` |
| `NOTHING_WRITTEN` | Nothing was written: every line was held back (see below), had no usable check number, or was already on the check under another claim | `review` |
| `JSON_UNREADABLE` | The extractor's file is empty or damaged | `review` |
| `RUNTIME_ERROR` | An unexpected error stopped the import of that file; the error is in the reason file and the log | `review` |

A check that is **in Mp10 but not yet posted** (for instance, an earlier run
imported only part of it) is not a refusal. AutoTasks adds only the claims that
are missing and leaves the rows already there alone.

A remittance that has no check number is given the next check number in
sequence, but only when at least one row is going to be written. A repeat or a
remittance that is entirely held back does not use up a number. A check number
printed on the PDF that is longer than the check column is cut to the column's
width.

### Lines that are held back

Some lines are never written unattended. The rest of the check is imported, and
each held line is logged as `EOB line skipped:` with the claim key, the key the
PDF printed, the amount and the reason:

| Reason | Meaning |
|---|---|
| `UNKNOWN_KEY` | The claim number on the PDF matches no claim |
| `PAID_OVER_BILLED` | The claim is paid more than it was billed |
| `PAID_OVER_CHECK` | The claim is paid more than the whole check |
| `PAID_OVER_CEILING` | One line pays more than the ceiling |

The ceiling guards against a misread amount on a scan, where two numbers run
together. It defaults to 5000 and is read from the System Registry:

| Section | Entry | Default |
|---|---|---|
| `SCANNING` | `EOB_PAID_CEILING` | `5000` |

Raise it only if your practice really receives single payments above that
amount.

### Which claim a payment goes to

Where a visit has a primary and a complementary (secondary) claim, a payment
goes to the claim the PDF names. A line moves to the complementary claim only
when the primary claim was **already paid before this check** and the amount
fits what the complementary claim still owes. Otherwise the payment stays on the
primary claim. If the primary claim has already received exactly this amount for
the same procedure under another check number, the payment is treated as that
same check posted again: it stays on the primary and the remittance is refused
as `LINES_ALREADY_PAID`.

### What staff do with `review`

For each file in `review`, open its `.reason.txt` first. It gives the reason
code, the check, where the PDF is (moved here with the JSON, or already in
`history` because the extractor archived it earlier), and for each line not
written the claim key, the key on the PDF, the procedure code, the amount and
the flags. It holds keys and amounts only, no patient names.

- If the code says the remittance is a repeat, check the Remittances window and
  delete the files.
- If it was held back for a claim number or an amount, enter the remittance by
  hand: see *Entering a remittance by hand* in the Patients and Billing guide,
  where the **EOB** tab of *Fetch Claims* can read the PDF for you.
- If you cannot tell, keep the files and ask support.

Nothing retries what is in `review`. When a file has been dealt with, delete it.
If a file with the same name arrives there again, the newer one replaces the
older.

### What staff do with `failed`

`failed` holds a PDF the extractor could not read: it exited with an error or
wrote nothing. It is moved there once and is not retried. Look in
`python_debug.log` for the reason. If the PDF opens normally, enter it by hand;
if Python or a library was missing, fix that and then copy the PDF back into the
main folder to try again.

## If your server serves more than one practice

A single AutoTasks server can serve several practices, each with its own data
dictionary, all watching the same folder.

AutoTasks reads the **payee** — the provider the cheque was made out to — from
each remittance and compares it against the NPIs and provider numbers registered
for the practice it is currently connected to.

- If they **match**, the remittance is processed and filed as described above.
- If they **do not match**, the file is **left exactly where it is**, untouched,
  so the run connected to the practice that owns it can pick it up.

You do not need to sort remittances by practice, and nothing is lost if a file
is downloaded into the wrong practice's queue.

> If a remittance carries no identifiable payee at all, it is treated as yours
> and processed. Most payer layouts do print one; some do not.

## What must be installed on the server

*(IT task — but if remittances are not being read, this is the first thing to
check.)*

| Component | Purpose | Registry setting |
|---|---|---|
| Python 3 | Runs the extractor | `GENERAL` / `PYTHONPATH` — folder holding `python.exe`, with a trailing backslash |
| `extract_eob.py` | The extractor itself | Must sit in the same folder as the AutoTasks program |
| Poppler | Renders scanned PDFs to images | Installed at `C:\Mp10\poppler\Library\bin` |
| Tesseract OCR | Reads text out of scans | Installed at `C:\Program Files\Tesseract-OCR` |

Poppler and Tesseract are needed **only for scanned remittances**. If your
insurers all publish normal text PDFs, remittances will process without them.

A second log, `python_debug.log`, is written next to the AutoTasks program and
holds the extractor's own output. It is the place to look if a specific PDF
fails.

AutoTasks checks that Python starts before it touches any PDF in a cycle. If it
does not, the log says so, no PDF is moved, and the same files are tried again
next cycle. The folder is shared by every practice the server serves, so a
missing interpreter must not carry other practices' remittances away.

# Keeping the CMS reference data current

Several of the claim checks in the Billing module compare a claim against
reference data that CMS publishes:

- the **Medicare Physician Fee Schedule** (the modifier-50 checks), updated
  every quarter,
- the **NCCI tables** (code pairs and unit limits), updated every quarter,
- the **ICD-10-CM code set** (every diagnosis check), updated every October
  1st, with a smaller update on April 1st in the years CMS publishes one, and
- the **CMS diagnosis lists** (the *ICD10 Not On NCD List*, *ICD10 Not Valid
  As Primary* and *Sex Conflict* checks), revised a few times a year.

AutoTasks keeps all four current on its own. Once a night it looks at the CMS
website; when a new quarter, a new ICD-10 year or an April update has been
published, it downloads the files and imports them into your data. Nothing needs to be
remembered, and the import menus in Admin10 remain available for loading a
file by hand.

## Turning it off

This is on by default. To switch it off entirely, set:

| Section | Entry | Value |
|---|---|---|
| AUTOTASKS | FETCH_CMS | NO |

A dictionary that has never had the fee schedule or NCCI tables loaded is
skipped automatically for those two — the related claim checks then simply
place no tags — so leaving FETCH_CMS on is harmless everywhere.

## The settings

| Section | Entry | Default | Meaning |
|---|---|---|---|
| AUTOTASKS | FETCH_CMS | YES | The whole feature |
| AUTOTASKS | CMSFETCH_CHECK_AT | 1 | Hour of the night (0-23) from which AutoTasks looks at the CMS site, once a night. 1 means 1 AM. Empty means no fixed time: see the next entry |
| AUTOTASKS | CMSFETCH_CHECK_HOURS | 24 | Hours between looks at the CMS site. Only used when CMSFETCH_CHECK_AT is empty |
| AUTOTASKS | CMSFETCH_PATH | empty | Where downloads land. Empty means a `cms` folder beside AutoTasks.exe, one subfolder per quarter plus one per ICD-10 year |
| CMSFETCH | NOTIFY_EMAIL | empty | Who is e-mailed what a check did; commas between addresses |

AutoTasks also keeps its own bookkeeping under the **CMSFETCH** section:
`LAST_CHECK`, `ICD10_YEAR` (the latest ICD-10 release downloaded) and
`ICD10_IMPORTED` (the latest release imported: `2027`, or `2027-04` for an
April update). Those entries are written by the service; leave them alone
unless this guide says otherwise.

### When the look happens

AutoTasks looks at the CMS site **once a night**, at the first cycle from the
hour in `CMSFETCH_CHECK_AT` (1 AM unless you change it) and within the six
hours after it. If AutoTasks was not running that night, it waits for the next
one; if it missed a whole day, it looks as soon as it runs again. A look on
which nothing new can exist costs nothing: with this year's ICD-10 release
already imported, AutoTasks does not even open the ICD-10 page until April
1st.

## Being told what happened

After any check that imported, downloaded or failed something, AutoTasks
sends one e-mail listing each event — for example that the October fee
schedule was imported, or that the new ICD-10-CM year was downloaded and
applied. A quiet check, when CMS has published nothing new, sends nothing.

The recipients come from **CMSFETCH / NOTIFY_EMAIL**. If that is empty, the
error-report address (**ERRORREPORTS / NOTIFY_EMAIL**) is used instead; if
both are empty, no mail is sent and the log still records everything. As with
every notice AutoTasks sends, e-mail must be set up first — see **E-mail has
to be set up first** in the backups chapter.

## The yearly ICD-10 release, and its April update

The ICD-10-CM set changes every October 1st, and in some years CMS adds a
smaller update on **April 1st**. CMS posts the April files months ahead;
AutoTasks imports them from April 1st, not before, and dates what they change
April 1st (codes they retire end March 31st). The April files land in their
own folder, `icd10-YYYY-04`, beside the year's `icd10-YYYY`. The same goes for
the Alphabetic Index used by the diagnosis search.

AutoTasks downloads the release's
order file and addendum, imports them — new codes added, retired codes
end-dated so older claims still read correctly, titles and laterality
updated — and writes a **report of every change** beside the downloaded
files. The e-mail names that report.

If the import cannot run — most often because another session had the
diagnosis table open at that moment — nothing is changed, the e-mail says so,
and AutoTasks tries again on its next check until it succeeds.

A database that has not had its Data Dictionary updated yet cannot take the
import: its diagnosis table lacks the columns the import needs. There,
AutoTasks downloads the files, says so in one e-mail, and then waits
quietly. The first check after the Data Dictionary update imports the year
on its own; nothing has to be run by hand.

To load a year by hand instead (or on a machine where AutoTasks is not
running), use **Admin10 → File → Code Sets → Add 20xx ICD10 Data** against the downloaded
`icd10cm_order_YYYY.txt`, then set **CMSFETCH / ICD10_IMPORTED** to that year
so AutoTasks does not import it again. Clearing ICD10_IMPORTED makes AutoTasks
import that year again at its next check.

## The Index to Diseases (searching diagnoses by words)

The Billing module's ICD10 tab finds codes from plain words ("left kidney
stone"). Besides the code descriptions, it searches the CMS **Index to
Diseases and Injuries** and the Neoplasm Table. AutoTasks downloads them with
the year's code files, into the same `icd10-YYYY` folder, and loads them into
your data on its own. **CMSFETCH / ICD10_INDEX_IMPORTED** records the year
loaded.

Until the Data Dictionary has been updated, the table the index goes into does
not exist. AutoTasks then waits quietly and loads the index at the first
check after the update. The search still works meanwhile, from the code
descriptions alone.

To load it sooner, use **Admin10 → File → Code Sets → Load ICD10 Index** and pick the folder
that holds `icd10cm_index_YYYY.xml`.

## ICD-10-PCS procedure codes (institutional)

Hospitals code inpatient procedures in ICD-10-PCS. The encounter coding
screen of Patients10 checks, searches and suggests those codes from a table
AutoTasks keeps current.

At each check AutoTasks reads the CMS ICD-10 page and picks the newest
release in force:

- the fiscal year's set, which takes effect every **October 1st**. From June
  on AutoTasks asks for the coming year, and uses the current one until CMS
  posts it;
- that year's **April 1st update**, when CMS publishes one. CMS posts it
  months ahead; AutoTasks loads it from April 1st, not before.

Every release is a whole code set. AutoTasks downloads it into an
`icd10pcs-YYYY` (or `icd10pcs-YYYY-04`) folder and replaces the table with
it. A newer release replaces an older one, never the other way round. If CMS
reissues a release under another file name, the reissue is loaded too. The
e-mail of the check says which release was loaded.

Two entries under **CMSFETCH** record what is loaded: `ICD10PCS_IMPORTED` (the
release: `2027`, or `2027-04` for an April update) and `ICD10PCS_FILE` (the
CMS file it came from). Clearing either one makes AutoTasks load the release
again at its next check.

Until the Data Dictionary has been updated (version 10.99) the table does
not exist, and AutoTasks waits quietly. To load the codes right away, or
where AutoTasks is not running, use **MpAdmin10 → File → Code Sets →
Download ICD-10-PCS Procedure Codes from CMS**. It does the same step and
writes the same two entries, so AutoTasks does not repeat it.

One case is not caught: CMS replacing a file without renaming it. Run the
menu item, which offers to load the release again.

## The CMS diagnosis lists

Three claim checks compare a claim's diagnoses with lists CMS publishes:

| Check | The list | Where CMS publishes it | How often it changes |
|---|---|---|---|
| ICD10 Not On NCD List | The diagnoses that justify a mammogram (NCD 220.4) and a bone density study (NCD 150.3) | A spreadsheet with each *change request* that revises a National Coverage Determination | A few times a year |
| ICD10 Not Valid As Primary | The diagnoses Medicare does not accept as the first diagnosis | The *Medicare Code Editor* definitions that come with each year's inpatient final rule | Once a year: posted in August, in force October 1st |
| Sex Conflict | Female-only and male-only diagnoses | Version 41.1 of the same definitions, the last one that carried these lists | Not any more |

The Dashboard guide explains each check and what the biller does about its
tag.

**How the lists are loaded the first time.** The lists live in two tables
that **Update Data Dictionary** creates (version 11.00). At its end the
update downloads the three lists from CMS and says what it loaded, so the
checks work from the first claim. If the computer running the update cannot
reach the CMS website it says which list failed; AutoTasks then loads it at
its next nightly check.

**How they stay current.** At each nightly check AutoTasks:

- reads the CMS page that lists the change requests, and loads every one
  newer than the last it loaded that carries either list;
- from August on, reads the CMS page that offers the Medicare Code Editor
  definitions, and loads a newer version when there is one;
- loads the female-only and male-only lists once, if they are still empty.

A list is always replaced whole, and only by a file that looks right. A file
with far fewer codes than the list already loaded, or whose layout AutoTasks
does not recognise, is refused: the loaded list stays, the e-mail says so,
and AutoTasks tries again the next night.

Two entries under **CMSFETCH** record what is loaded: `NCD_LAST_CR` (the
newest change request AutoTasks has gone through) and `MCE_VERSION` (the
version of the Medicare Code Editor list). Other entries there whose names end
in `_NOTE` or `_SINCE`, and `NCD_ADDR_CR`, record the warnings already mailed.
All are written by the service; leave them alone.

**By hand.** In **Admin10 → File → Code Sets**:

- **Download CMS Diagnosis Lists from CMS** does what the update does: it
  downloads and loads every list that is empty. When none is, it offers to
  download and load them all again.
- **NCD Diagnosis Lists**, **MCE Unacceptable Principal Dx** and **MCE
  Sex-Specific Diagnoses** each load a file you downloaded yourself. They are
  for the day CMS has moved a file and the download cannot find it.

### When CMS changes a page

AutoTasks finds each new file by reading a CMS web page. If CMS rearranges
that page, nothing fails: AutoTasks would find "nothing new" every night and
the lists would grow old with nobody the wiser. So the e-mail also carries a
warning when:

| The warning says | What it means |
|---|---|
| A CMS page *has not answered since* a date | The page could not be read seven nights in a row. One bad night is not mentioned |
| The page of change requests *no longer shows any ICD-10 coding revision* | CMS changed the page's layout or wording |
| That page *shows no ICD-10 coding revision issued in the last twelve months* | CMS issues several a year, so the page has probably moved or is no longer kept |
| A change request *has been on the CMS list since* a date *but its file is not at the address AutoTasks expects* | Either CMS published no lists with it, or it now names the files differently. Said once for each change request; two in a row means the address changed |
| The CMS page *no longer links a final rule Medicare Code Editor file* | CMS changed the page or the file's name |
| The newest Medicare Code Editor file *is still fiscal year* ... | From November 1st, the page does not offer the file for the year that began October 1st |

Each warning is mailed **at most once a week** and written to the log every
night, and it stops by itself when the page reads normally again. In every
case the lists already loaded stay in use, so the claim checks keep working
with the last good list.

What to do: open the address the warning gives. If CMS has published a newer
list, download it and load it with the matching **Code Sets** entry above,
then tell your Mp10 support contact, because the page AutoTasks reads has to
be updated in the program.

One case cannot be detected: CMS keeping the page as it is and leaving a
change request off it.

## Diagnosis suggestions by procedure

The ICD10 tab also suggests the diagnoses most often billed with the claim's
procedure codes. AutoTasks recounts those every night, at its first check
after 21:00, from the primary claims of the last 24 months. On a large
practice this takes under a minute.

| Section | Entry | Default | Meaning |
|---|---|---|---|
| BILLING | ICD10-SUGGEST-MONTHS | 24 | How many months back a claim still counts |
| BILLING | ICD10-SUGGEST-BUILT | — | The day of the last recount, written by AutoTasks |

If a night's recount fails, it is tried again an hour later. Clearing
ICD10-SUGGEST-BUILT makes AutoTasks recount at its next check after 21:00.
**Admin10 → File → Rebuild → Rebuild ICD10 Suggestions** recounts right away, for example on
the day the Data Dictionary is updated.

## Procedure code search counts

The claim's *BillCode* cell finds procedure codes by words and puts the most
billed codes first. It relies on two tables that AutoTasks rebuilds every
night, at its first check after 21:00:

- **every description your practice has used for each code**, from the fee
  schedules of all payers and from past claim lines;
- **how many claim lines billed each code** in the last 12 months, counted
  per fee schedule. Payers that share a fee schedule are counted together.

On a large practice this takes a few seconds.

| Section | Entry | Default | Meaning |
|---|---|---|---|
| BILLING | CPT-SEARCH-MONTHS | 12 | How many months back a claim line still counts (1 to 60) |
| BILLING | CPT-SEARCH-BUILT | — | The day of the last rebuild, written by AutoTasks |

Until the Data Dictionary has been updated, the tables do not exist and
AutoTasks waits quietly. If a night's rebuild fails, it is tried again an
hour later. Clearing CPT-SEARCH-BUILT makes AutoTasks rebuild at its next
check after 21:00. **Admin10 → File → Rebuild → Rebuild CPT Search** rebuilds right away. Run
it on the day the Data Dictionary is updated: until the first rebuild, the
search uses each fee schedule's own descriptions only and shows no counts.

## Order item search

The order screen finds order items by words and puts the most used items
first. It relies on one table that AutoTasks rebuilds every night, at its
first check after 21:00. For each order item it holds:

- **the words the item can be found by**: its description, procedure code and
  body part, the CMS short description of the code, the descriptions your
  practice has billed the code under (those above, under *Procedure code
  search counts*), and the search synonyms set up in Admin10;
- **how many times the item was ordered** in the last 12 months, and **how
  many claim lines billed its code** (the procedure code search counts).

On a large practice this takes a few seconds. Only that table is written: no
item, order or claim is changed.

| Section | Entry | Default | Meaning |
|---|---|---|---|
| BILLING | ITEM-SEARCH-BUILT | — | The day of the last rebuild, written by AutoTasks |

Until the Data Dictionary has been updated, the table does not exist:
AutoTasks writes one `ITEMSEARCH:` line a day to its log saying it is waiting,
and builds nothing. Each rebuild writes one `ITEMSEARCH:` line with the number
of items and how long it took. If a night's rebuild fails, it is tried again
an hour later. Clearing ITEM-SEARCH-BUILT makes AutoTasks rebuild at its next
check after 21:00. **Admin10 → File → Rebuild → Rebuild Item Search** rebuilds right away: run
it on the day the Data Dictionary is updated, and after changing the search
synonyms. An item added since the last rebuild is still found, by its own
description, procedure code and body part, with no counts.

## Checking it is working

- The log (`AutoTasks.out`) carries one `CMSFETCH:`
  line per decision: what was current, what was imported, what is not posted
  yet. "Not posted yet" close to a quarter change is normal and can last
  weeks — CMS publishes on its own schedule, and no e-mail is sent for it.
- The downloaded files are under the CMSFETCH_PATH folder.
- In the Billing module, the dashboard's claim checks that depend on this
  data (the modifier-50, NCCI and MUE tags, and the three that use the CMS
  diagnosis lists) only work where the data has been loaded. For the
  diagnosis lists, the blue **?** button on a claim's ICD10 tab says when one
  is not loaded.

# Surgery center (ASC) fee schedule

Medicare pays an ambulatory surgery center from a fee schedule that CMS
publishes every quarter: a **rate** for each procedure code. What the center is
paid is that rate times a **conversion factor**, which CMS sets once a year and
which is different for each area (a **CBSA**, the core-based statistical area
of the practice's city). AutoTasks can keep the center's Medicare fee schedule
in Mp10 in step with those rates, so the prices on claims and on patient
quotes are the ones Medicare pays.

Everything in this chapter is **off** until it is switched on. It is meant for
a practice that bills Medicare as a surgery center; any other practice has
nothing to do.

## What it does

- Once a day AutoTasks looks at the CMS website. When the current quarter's
  rates have been posted and are not loaded yet, it downloads and loads them.
  The first time, it also loads the earlier quarters of the year as *history*.
  History is read by the *ASC Payment Differences* report and never changes a
  price.
- It then **reprices the fee schedule** named by the setting `INS_ID`: for each
  procedure code that Medicare pays a surgery center for, the new price is the
  rate times the year's factor (brachytherapy sources, indicator H2, are paid
  the rate itself). Skin substitutes (S2) and drugs (K2) are not repriced: the
  contractor's own schedule does not price them from the rate this way. A price
  already within 50 cents (or 0.1%) of the
  new one is left alone. An old price is not overwritten: its row is closed the
  day before the quarter starts, and a new row is dated the quarter's first
  day, so a claim for an earlier service date still gets the earlier price. The
  new row keeps the expiry date the old one had before it was closed, so a row
  somebody retired stays retired. A row with the modifier **FB** (device given
  to the center at no cost) is priced at the rate less CMS's device amount,
  times the factor; **FC** (partial credit) less half of it. CMS publishes the
  device amounts with the rates. A quarter that came without them leaves the FB
  and FC rows as they are. A row with the modifier **73** (stopped before
  anesthesia) or **52** (reduced or discontinued, no anesthesia needed) is
  priced at half, as Medicare pays it; for a code that implants a device, 73
  takes the device amount off first. Modifier **74** (stopped after anesthesia)
  and the others, 25 included, get the code's full price.
- Once a month it fetches the current quarter's file again, because CMS
  sometimes reissues it, and loads it if it changed.
- Once a month it also compares the factor you entered with what the payers
  actually paid (see *The factor alert*).
- It e-mails every price change and every problem.

Nobody has to approve a quarterly update. Instead, an update can be
**undone** (see *Undo last update, and Apply again*).

## When it runs

There is no fixed day. The step is part of AutoTasks' nightly look at the CMS
site (from the hour in `AUTOTASKS` / `CMSFETCH_CHECK_AT`, 1 AM by default), and
it runs
only while `CMS_ASC` / `DOWNLOAD` and `AUTOTASKS` / `FETCH_CMS` are both `YES`.

- **A new quarter** (January, April, July, October): each look checks whether
  CMS has posted the current quarter's rates. The first look after they appear
  downloads, loads and applies them, and the e-mail goes out at the same cycle.
  CMS often posts a quarter shortly before it starts or in its first weeks;
  until then the log says *not posted yet*, and only after 21 days is that
  e-mailed (once, then weekly).
- **A reissue:** once a calendar month the current quarter's file is fetched
  again. It is loaded and applied only if it differs from the one loaded.
- **Waiting to apply:** a quarter that loaded but could not change prices
  (no factor for the year, no e-mail address, or no mail server) is tried again
  at every look until it applies.
- **The factor check:** once a calendar month (see *The factor alert*).

**By hand:** there is no command that makes AutoTasks look at CMS now; clearing
`CMSFETCH_CHECK_AT` and setting a smaller `CMSFETCH_CHECK_HOURS` makes it look
more often. What can be done by hand is in
**CMS ASC Setup**: saving a different factor reprices that year's loaded
quarters at once, **Undo last update** reverses the newest update and **Apply
again** puts it back.

**A quarter that changes no price** still loads and is recorded (*Last update*
shows it), nothing is written to the fee schedule, and the e-mail's subject is
*Mp10 CMS ASC: update*. That is common outside January: most rates do not
move from one quarter to the next, and a price within 50 cents (or 0.1%) of the
new one is left alone.

## The factor is per CBSA and per year

CMS publishes the rates without a factor. The factor is different for each
CBSA and changes every January, so Mp10 keeps one factor, and one CBSA, **for
each year**. You enter the year's factor in **CMS ASC Setup** (below), or let
Mp10 read it from the fee schedule spreadsheet Medicare's contractor (the MAC)
sends the center: see *Reading the factor from the contractor's sheet*. Until
you do:

- with no factor at all, the rates load but **no price changes**, and the
  e-mail says so; and
- from the second year on, Mp10 **carries last year's factor forward as an
  estimate** when it first needs the new year's, so prices keep working in
  January. The dialog shows its source as *ESTIMATED*. The estimate stays an
  estimate until you **confirm** it (the *Confirm this estimate* box) or enter
  the real factor, or until the monthly check finds that the payments agree
  with it, which marks it *CONFIRMED*.

The CBSA is taken, the first time a year is read, from the practice's city. You
can change it in the same dialog.

## Turning it on

> **Before anything is switched on, ask the practice owner which addresses
> receive the e-mails.** Nothing changes a price unless somebody can be told
> about it, and the owner decides who that is.

1. **Update the Data Dictionary** first. The feature needs tables that older
   dictionaries lack; without them everything in this chapter stays silent.
2. Ask the owner for the **addresses** that go in `CMS_ASC` / `NOTIFY_EMAIL`.
3. Make sure the server can send e-mail (see *E-mail has to be set up first* in
   the backups chapter) and that `AUTOTASKS` / `FETCH_CMS` is `YES` (it is by
   default; the ASC step runs as part of the CMS reference data job).
4. Set `CMS_ASC` / `DOWNLOAD` to `YES`. AutoTasks acts at its next cycle.
5. Close and reopen Admin, open **CMS ASC Setup** (below; its menu item
   appears only while `DOWNLOAD` is `YES`) and enter the CBSA, the year's
   factor and the notification address.

The factor, the flag and the address can be done in any order; technically it
does not matter. With the flag on and no factor, the rates load and nothing is
repriced until a factor is saved; with no address, nothing is repriced either.
Settle the addresses with the owner first anyway, because the first update
that changes a price is mailed to them.

### The settings

| Section | Entry | Default | Meaning |
|---|---|---|---|
| CMS_ASC | DOWNLOAD | NO | `YES` switches the whole feature on. `AUTOTASKS` / `FETCH_CMS` must be `YES` too |
| CMS_ASC | INS_ID | MEDICARE | The fee schedule (the plans' *ins_id*) that is repriced and compared |
| CMS_ASC | NOTIFY_EMAIL | empty | Who is e-mailed; commas between addresses. Empty means `CMSFETCH` / `NOTIFY_EMAIL`, then `ERRORREPORTS` / `NOTIFY_EMAIL` |
| CMS_ASC | SEQUESTER | 0.98 | What the payer pays of the allowed amount. A number above 0 and below 1. Change it only when the law does |

AutoTasks also writes `LAST_HASH_CHECK`, `LAST_FACTOR_CHECK` and
`PROBLEM_MAILED` in the same section: when it last checked the file, when it
last checked the factor, and when it last mailed each problem. Leave them
alone.

Reading the settings creates any that are missing, with the defaults above, so
the entries appear in the System Registry the first time Admin or AutoTasks
looks.

## No price changes unless somebody can be told

AutoTasks **does not change a price unless it can send the e-mail about it**:
there must be an address (in `CMS_ASC`, or the fallbacks above) and an outgoing
mail server set up. If either is missing, the rates still load, no price
changes, and the log says why. Once both are in place, the next check applies
the quarter.

This holds for changes made from the dialog too: **every price change is
mailed**, whoever made it. AutoTasks sends the e-mail at its next cycle, and a
change whose mail could not go is mailed later.

## CMS ASC Setup

In **MpAdmin10** and **PrAdmin10**: **File → CMS ASC Setup**. It appears only
while `CMS_ASC` / `DOWNLOAD` is `YES`, and only to Administrators and
Supervisors. The menu is built when the program starts, so close and reopen
the program after changing the flag.

| Field | Meaning |
|---|---|
| **Year** | Opens on this year. Type another year and press Tab to look at it |
| **CBSA** | The area's code. Filled from the practice's city when the year has none |
| **Conversion factor** | The year's factor, between 0.1 and 2. A value outside the range is refused |
| **Source** | Read only: *ENTERED* (somebody typed it), *ESTIMATED* (carried from the year before), *CONFIRMED* (the payments agree). A year nobody has saved shows *(none yet)*, or *estimated, not saved* when a factor is carried from the year before |
| **Confirm this estimate** | Shown for an estimated year. Tick it and Save to say the carried factor is right; the year is then stored as *ENTERED* at that factor |
| **Notification e-mail** | Saved in `CMS_ASC` / `NOTIFY_EMAIL`. Several addresses are allowed, with commas or semicolons between them; Save refuses an entry that is not an address and names it. A red note says so when no address is set anywhere |
| **From the MAC's sheet...** | Reads the factor from the contractor's fee schedule spreadsheet into the field (below). Press Save to store it |

### Reading the factor from the contractor's sheet

The contractor's fee schedule for the year (an Excel file with the procedure
code, the effective date and the price, and the CBSA in its title) is CMS's
rate times the factor for every procedure, to the cent. Mp10 can work the
factor out from it:

1. Wait until the year's January rates are loaded (AutoTasks loads them early
   in January; the dialog says so if they are not).
2. In **CMS ASC Setup**, with the year shown, press **From the MAC's sheet...**
   and choose the file: the `.xlsx` as received, or a `.csv` saved from it.
3. The factor appears in the field with how many of the sheet's prices it
   matches. It is accepted only when at least 99% match. A sheet for another
   year, or for another CBSA than the one shown, is refused.
4. Press **Save**. The factor is stored and the year is repriced as for a typed
   factor.

**Save** stores what you changed:

- a changed **factor** is stored and **reprices the year**: the rows of every
  loaded quarter of that year are recalculated. The message says how many rows
  were added, updated and closed;
- changing only the CBSA says the factor is unchanged and nothing was repriced;
- saving with nothing changed says *Nothing changed.*;
- looking at a year, or at the next year's estimate, stores nothing.

The **Last update** box describes the newest update, whoever made it: a quarter
or a factor change, when it ran, the factor and where it came from, and the row
counts.

### Undo last update, and Apply again

**Undo last update** reverses the newest update that has not been undone. It
asks once. Prices the update changed go back to what they were, and a row it
closed is reopened. A price somebody has **edited since** is left as edited,
and the message names it. The rates stay loaded, since the report needs them.
The daily job does not apply an undone file again; a reissued file applies
normally.

Undoing a factor change also puts the factor back, so prices and factor agree.

**Apply again** appears after an undo and puts the update back: for a quarter,
that quarter; for a factor change, the same factor. It acts on the year of that
update even when the **Year** field shows another.

## What the e-mails say

The subject is `Mp10 CMS ASC: ` followed by the most serious thing the message
carries, a dash and the date (AutoTasks puts the practice's site name in front,
as in its other notices):

| Subject | Meaning |
|---|---|
| `Mp10 CMS ASC: problem` | Something failed and needs attention |
| `Mp10 CMS ASC: prices changed` | An update changed prices. The body lists each code with its old and new price and the date it applies from |
| `Mp10 CMS ASC: factor check` | The monthly check found the factor disagrees with the payments |
| `Mp10 CMS ASC: update` | Rates were loaded or reissued and no price changed |

Every message that changed prices ends with how to reverse it: **CMS ASC Setup,
Undo last update.**

**A repeated problem is mailed once, and then at most weekly.** The same problem
for the same quarter does not fill the mailbox, but the log (`AutoTasks.out`)
still records it at every check.

**"CMS has not posted that quarter yet" is not mailed at first.** It is normal
for the first weeks of a quarter, so for the first 21 days it is only in the
log. A quarter whose file is still not on the CMS page 21 days or more after the
quarter started is mailed as a **problem** (*the CMS addenda page has no file
recognised for that quarter*), then weekly, and says that prices stay at the
previous quarter's. If it arrives, check that the quarter's file really is on the
CMS addenda page: if it is, the page's file name is one Mp10 does not recognise
yet, and Mp10 support needs to know. A CMS page that cannot be reached at all is
only logged, never mailed.

**A price change whose mail cannot go is mailed later.** If the mail server is
not set up when an update has changed prices, the update stays owed and the log
says so at every cycle (*CMS ASC notice not mailed: SMTP is not configured*)
until the mail goes out.

### The factor alert

Once a month AutoTasks reads the claims already paid this year (from
February on; primary claims on the plans that use `INS_ID`, with one surgical
line, no 50, 51, 52, 53, 73, 74, FB or FC modifier, and a payment) and works
out the factor the payments imply. When there are enough lines (at least 20,
on at least 5 codes, with 80% of them agreeing) and the implied factor differs
from the stored one by more than 0.1%, it mails:

- the stored factor and the factor the payments point to, and
- how many lines and codes that rests on.

It **never changes anything by itself**. Open CMS ASC Setup and enter the right
factor; saving it reprices. The alert repeats monthly until the factor agrees.
When the year's factor is an estimate and the payments agree with it, it is
marked *CONFIRMED* without a mail.

Payers often go on paying last year's rate for part of January, so an alert
early in the year does not always mean your factor is wrong.

## Checking it is working

- The log has a `CMSFETCH:` line for every decision, including *not posted yet*
  and *factor check agrees*.
- **CMS ASC Setup → Last update** shows what the latest run did.
- On the fee schedule in Admin (see *Fee schedule dates* in the Patients and
  Billing guide), the repriced codes have rows dated the first day of the
  quarter, and the row each replaced has an expiry date. The screen opens
  showing every row that is **not expired** on the date in its *In force* box,
  which is today, so a row with a future effective date shows too and only
  closed history is hidden. Tick **Show all** to see the expired rows.
- No e-mails and no price changes usually mean `DOWNLOAD` is not `YES`,
  `FETCH_CMS` is `NO`, no address is set, the mail server is not set up, or the
  Data Dictionary has not been updated.

# Automated reports

Every Billing and Patients report with an **Automate Report** tab can run by themselves on a schedule and be
e-mailed out. You set this up from the report itself, not from a central
screen. AutoTasks does the running, so it must be installed and running on the
server. If it isn't, nothing is sent.

## Before you start

- **Who can set one up:** only members of the **Supervisors** or
  **Administrators** groups. Other users can see the **Automate Report** tab
  but cannot save from it.
- **Who can receive one:** only members of the **BillingUsers** group appear
  in the recipient list. That is true in the Patients module too. If someone
  is missing, add them to that group in the admin module, or ask your Mp10
  administrator to.
- **Outgoing e-mail must work.** See *Making sure e-mail actually goes out*
  below. Without it, reports run and nobody receives them.

The **ASC Payment Differences** report (Billing, where the surgery center fee
schedule is on) is automated the same way; its *Plan and tolerance* tab is
saved with the automation.

## Setting up a report

Open the report as you normally would. Set its parameters on the other tabs
(insurances, doctors, encounter types and so on), then go to the **Automate
Report** tab. The filters you chose on the other tabs are saved with the
automation and used every time it runs.

![The Automate Report tab, here on the Unbilled Report](images/automated-reports.png)

### Who receives it

In **Automated Report Users**, press the green **+** and pick a user from the
**RepUser** drop-down. Their e-mail address fills in beside them. Add as many
recipients as you need; the red **−** removes the selected one.

> The address comes from the user's Mp10 record. If it is wrong or missing, fix
> it on the user and pick them again here. A recipient with no e-mail address
> is dropped when you save.

### When it runs

Tick one of the **Frequency** options. The option also decides which dates the
report covers, because an automated report ignores the dates on the **Dates**
tab:

| Option | Runs | Covers |
|---|---|---|
| **Daily** | Every day | Yesterday |
| **Weekly** | Once a week, on the day selected below it | The seven days before the run day, ending yesterday |
| **First day of month** | On the 1st | The whole previous month |
| **Last day of month** | On the last day of the month | The current month |
| **End of Each Period** | On your billing period's closing day | The whole previous calendar month |
| **Monthly, on day** | On the day of the month typed beside it (1 to 28) | The whole previous month |
| **Scheduled Date** | Once, on that date | The dates you set on the **Dates** tab |
| **Suspend** | Not at all (see *Stopping a report*) | — |

**End of Each Period** uses the day of the month set in `BILLING` /
`DAYS_INTO_MONTH_BEFORE_CLOSING`. If that setting is `0` or missing, these
reports never run. In a month shorter than the setting they run on its last
day, so `31` means the last day of every month. See *Closing claims*.

Use **Monthly, on day** when the previous month is not finished on the 1st,
for example when the last day's work is still being entered that morning.
Tick it and type the day, such as `2`; the report then goes out on the 2nd of
every month and covers the whole previous month. Each report keeps its own
day, and the billing closing day is not affected. The day stops at 28 so the
report goes out in February too.

**Scheduled Date** is the only way to send a fixed date range, such as a
one-off report for last quarter. Set the range on the **Dates** tab first,
then pick the date it should go out.

Ticking **Daily** clears the monthly and weekly options, because a daily
report cannot also be monthly. Choose **Daily**, or any combination of the
others.

### What time it runs

**Scheduled Time** sets the time of day. A new automation starts with the
system default:

| Setting | Section | Default |
|---|---|---|
| `AUTO_REPORTS_TIME` | `AUTOTASKS` | `22:00:00` |

> **A report is only queued for a time that has not yet arrived today.** If it
> is 3 p.m. and you schedule a daily report for 2 p.m., it will not run this
> afternoon — it starts tomorrow. When setting up a report you want to see
> today, pick a time that is still ahead of you.

The report goes out on AutoTasks' first wake-up after that time, so allow a
couple of minutes (see *How AutoTasks works*).

### What format it arrives in

Tick one or more of the following. Each format arrives as a **separate
e-mail**, so ticking PDF and XLS sends every recipient two messages.

| Format | Good for | Password protected? |
|---|---|---|
| **Send as PDF** | Reading and printing; the usual choice | Yes |
| **Send as XLS** | Recipients who want to sort, filter or total the figures | Yes |
| **Send as Fp3** | Opening in the FastReport report viewer | No |
| **Send as HTML** | Reading on a phone or in a browser without opening an attachment viewer | No |

If you tick none, the report is sent as PDF.

An HTML report arrives as an `.html` file. Any logos or charts in the report
come as separate picture files attached to the same e-mail.

**Report Pswrd** protects the PDF and XLS attachments: the recipient needs it
to open them. Use it for anything leaving the practice, and give recipients
the password some other way, never in the same e-mail. It does not protect Fp3
or HTML attachments, so don't use those formats for patient information sent
outside the practice.

### Naming and saving

Give it a clear **Report Name**. This name identifies the automation, and it
appears in the subject of every e-mail. For example, a PDF arrives as *"PDF
formatted Daily Unbilled Report Automated Report"*. `Daily Unbilled Report` is
a better name than `report1`.

Press **Save Automated Report**.

**Run** does not send anything. It shows the report on screen with the
current parameters, the same as running it by hand. Use it to check the
filters return what you expect. To see the e-mail itself, schedule the report
a few minutes ahead and wait for it.

### More than one schedule for the same report

You can save as many automations of one report as you like, each with its own
name, recipients, filters and timing. For example, keep a *Daily Unbilled
Report* for the billing staff and a *Monthly Unbilled Report* for management.

## Changing an existing automated report

1. Open the same report and go to the **Automate Report** tab.
2. Press the magnifying glass in **Report Name**. It lists the automations
   already saved for this report. Pick one, and its recipients, timing,
   formats and filters load into the screen.
3. Make your changes and press **Save Automated Report**.

> **Do not rename it while changing it.** The name is how the automation is
> identified. Saving under a new name creates a *second* automation; the old
> one keeps running under the old name. To rename, save under the new name and
> then suspend the old one.

## Stopping a report

Tick **Suspend** and save. The automation keeps its recipients and settings
but stops running. Untick it and save to resume.

Mp10 has no button for deleting an automation, so suspending is how you
retire one.

## Making sure e-mail actually goes out

Scheduled reports are e-mailed through the practice's outgoing mail server. If
that is not configured, reports will run and produce nothing anybody sees.

These live in section **`eMail`** *(IT task)*:

| Entry | Example | What it is |
|---|---|---|
| `SMTP-ServerName` | `smtp.gmail.com` | Outgoing mail server |
| `SMTP-Port` | `465` | Its port |
| `SMTP-User` | `reports@yourpractice.com` | Account used to send |
| `SMTP-Pass` | *(password)* | Its password |
| `Address` | `reports@yourpractice.com` | Address messages come from |
| `SMTP-Auth` | `YES` | Whether the server requires a login |
| `SENDMETHOD` | `CDO` or `SMTP` | How mail is sent |

> **If you use Gmail or Microsoft 365**, an ordinary account password will not
> work. You need an app-specific password, and the account must permit it. This
> is the most common reason scheduled reports stop arriving after an otherwise
> unrelated IT change.

## Keeping a copy on disk

To have every automated report also written to a folder (useful as an audit
trail, or to feed a shared drive):

| Section | Entry | Example |
|---|---|---|
| `AUTOREPORTS` | `COPY_TO_PATH` | `\\fileserver\mp10\reports\` |

Leave it blank to skip. The folder must exist, and the account AutoTasks runs
under must be able to write to it.

## When a report does not arrive

Open the AutoTasks log (see *The log file*) and search for the report's name.
Each step leaves a line:

| What the log says | What it means |
|---|---|
| `AutoRep: <name> … queued` | Scheduled for today and waiting for its time |
| `not queued: not scheduled for today` | The frequency doesn't fall on today. Check the ticked options and the weekday |
| `not queued: suspended` | **Suspend** is ticked |
| `not queued: run time already past` | Today's run time has passed. Either it already ran today (look for its `Report e-mail` line), or it was saved after its time and starts on the next scheduled day |
| `already on queue` | Waiting for its time; nothing wrong |
| `Report e-mail SENT … to: …` | Delivered to the mail server, with the addresses it went to |
| `Report e-mail FAILED` | The mail server refused it. Check the `eMail` settings |
| `Report NOT e-mailed -- no recipients configured` | The report ran but the recipient list was empty |
| `AutoRep: not run -- AutoTasks cannot build this report` | The AutoTasks installed is older than the Mp10 module the automation was saved from. Update AutoTasks |

AutoTasks writes one `AutoRep:` line for every saved automation on every
wake-up. If the report's name never appears, either AutoTasks is not running
or it is connected to a different database than the one where the report was
saved.

# Modality worklist (imaging)

If your practice has imaging equipment — a CT, an ultrasound, an X-ray room —
the **modality worklist** is how each machine finds out who its next patient
is. Instead of a technologist typing the name, date of birth and accession
number at the console, the machine asks Mp10 and fills its own screen in.

That matters for more than convenience. A study labelled by hand is a study
that can be labelled wrongly, and a mistyped accession number is what makes an
image arrive in the wrong patient's file.

> **This chapter covers the AutoTasks half only.** AutoTasks decides which
> studies belong on the worklist and writes one small file per study. A
> **DICOM worklist server** — a separate piece, installed once on your server —
> is what the machines actually query, and it serves those files. Without it,
> AutoTasks is writing files nothing reads.
>
> If you are setting this up for the first time, read the **Mp10 Modality
> Worklist** guide instead: it covers both halves, installing the server,
> pointing a scanner at it, and what to do when the worklist looks empty. This
> chapter is the AutoTasks settings reference that guide refers back to.

## Turning it on — two separate switches

There are two, in this order, and the order matters:

```
   Admin10 -> Global System Registry
        |
        |  (1) GENERAL / MODALITY-WORKLIST = YES
        v
   run a file check in Admin10
        |                     -> the modalitywl table is created
        v
        |  (2) AUTOTASKS / EXPORT_MWL = YES
        v
   restart AutoTasks
                              -> the table is filled, and kept current
                                 on every cycle from then on
```

### Why the settings are already there, set to `NO`

The first time Mp10 looks for a setting and does not find it, **it creates the
entry itself**, set to its default, with a description of what it does. So the
first time you go looking for `MODALITY-WORKLIST` you will probably find it
already present and set to `NO`.

That is not a fault and not somebody else's change — it is Mp10 writing down a
question it just asked. Once the entry exists, **your value always wins**;
Mp10 never overwrites a value you have set.

### Step 1 — create the table

| Section | Entry | Set to |
|---|---|---|
| `GENERAL` | `MODALITY-WORKLIST` | `YES` |

Then **run a file check in Admin10**. The table is created during that check
and at no other time.

> **Order matters.** The file check reads this setting as it runs. Setting it
> to `YES` *after* a check has finished does nothing until the **next** check.
> If you have just changed it, run the check again.

### Step 2 — turn the reconcile on

| Section | Entry | Set to |
|---|---|---|
| `AUTOTASKS` | `EXPORT_MWL` | `YES` |

That takes effect on the next cycle, a couple of minutes later; settings are
re-read every cycle and nothing needs restarting.

## The settings

| Section | Entry | Example | Default | What it means |
|---|---|---|---|---|
| `GENERAL` | `MODALITY-WORKLIST` | `YES` | `NO` | Whether the `modalitywl` table exists at all. Read during a file check, not by AutoTasks |
| `AUTOTASKS` | `EXPORT_MWL` | `YES` | `NO` | The on/off switch for keeping the table current |
| `AUTOTASKS` | `MWL_SPOOL_PATH` | `C:\Mp10Mwl\worklists` | *(blank)* | Where the worklist files are written. **Must match the worklist server's own setting exactly.** Blank means no files are written |
| `AUTOTASKS` | `MWL_WINDOW_DAYS` | `1` | `1` | How far either side of today to look, in days |
| `AUTOTASKS` | `MWL_UID_ROOT` | *(blank)* | *(blank)* | **IT task.** Leave blank unless your organisation owns a registered DICOM root |

### `MODALITY-WORKLIST` — whether the table exists

Leave this `NO` and the table is never created, nothing else in this chapter
applies, and no harm is done. Practices with no imaging equipment should leave
it alone.

Setting it back to `NO` later does **not** delete the table or its contents. It
only stops future file checks from maintaining it.

### `EXPORT_MWL` — whether the table is kept current

With this `NO`, the table sits exactly as it was last left. With it `YES`,
AutoTasks re-checks the whole worklist against your schedule on every cycle —
by default every two minutes.

### `MWL_SPOOL_PATH` — where the worklist files go

The worklist server watches one directory. This tells AutoTasks to write into
that same directory, and the two settings must name **exactly the same place**.

Leave it blank and the table is still kept current but no files are written —
which is a reasonable way to run for a while before the imaging side exists,
and is what the log line `no .wl written -- AUTOTASKS/MWL_SPOOL_PATH is empty`
is telling you.

> **Wrong path, empty worklist, no error.** If the two settings disagree, each
> half does exactly what it was told: AutoTasks writes files, the server serves
> the empty directory it was pointed at, and nothing anywhere reports a
> problem. The scanner simply shows nothing. `Test-Mwl.ps1` on the server
> compares the two in one line, and is the fastest way to rule this out.

**AutoTasks owns that directory.** It writes what belongs there and deletes
everything else in it — that is how a cancelled study disappears from the
machines. Do not keep anything else in it.

### `MWL_WINDOW_DAYS` — how wide the window is

`1` means yesterday, today and tomorrow. `0` means today only. `7` means a
fortnight centred on today.

> **Widen this with care.** Everything inside the window is a live worklist
> entry that a technologist has to look past to find today's patient. A window
> of `30` is not a longer list so much as a worse one. Change it only if orders
> are genuinely being scheduled that far ahead.

Narrowing it does not lose anything permanently — see *Cancelling is not
deleting* below.

### `MWL_UID_ROOT` — how studies are identified *(IT task)*

Every study needs an identifier that is unique **worldwide**, not just within
your practice, because images may end up in systems shared with other
organisations.

Left blank — the default, and the right answer for almost everyone — Mp10 mints
one from a scheme designed for exactly this and requiring no registration.

Fill it in **only** if your organisation genuinely owns a registered DICOM
root. Digits and dots only.

> **Do not invent a value here.** An invented root is not merely untidy: it can
> collide with identifiers issued by whoever really owns it, and two different
> studies sharing an identifier is a problem that surfaces years later, in
> somebody else's archive.

Changing this later is safe. Identifiers already issued are **never rewritten**
— only newly-scheduled studies use the new root — so an existing study is never
split in two.

## Which orders appear on the worklist

An order is on the worklist when **all** of these are true:

- its encounter is **not** inactive,
- its encounter is **not** closed, and
- its start date falls within `MWL_WINDOW_DAYS` days either side of today.

Where an order has no start date of its own, the encounter's admission date is
used instead.

There is nothing to switch on per order and nothing to tick. An order that
meets those three tests is on the worklist; one that stops meeting them comes
off it.

## What happens on each cycle

AutoTasks works out the list from scratch every time, rather than trying to
remember what changed. That is deliberate: it means a missed cycle, a service
restart or a crash cannot leave the worklist permanently out of step. The next
cycle simply puts it right.

Each pass does four things:

1. **Works out which orders belong** on the worklist right now.
2. **Adds** the ones that are not there yet, and **puts back** any that had been
   cancelled but now qualify again.
3. **Cancels** anything on the worklist that no longer qualifies.
4. **Writes a file for every study a machine should see**, and **deletes every
   other file** in the worklist directory. That last sweep is what actually
   withdraws a cancelled study from the machines.

Step 4 rewrites a file only when its content has changed — or when the file has
gone missing, which is how a directory somebody has cleaned out repairs itself
on the next cycle.

## Cancelling is not deleting

When an order falls off the worklist — the encounter is closed, or the date
moves out of the window — its entry is **marked cancelled, not removed**.

This matters if it comes back. Re-open the encounter, or move the date back
into the window, and the *same* entry is reinstated with the *same* study
identifier. The study is never split into two half-studies in your image
archive.

The one case that does remove an entry outright is deleting the order itself,
which is as it should be — an order that no longer exists cannot be scanned.

## Telling the machine what kind of study it is

A worklist entry has to say whether the study is a CT, an ultrasound, an X-ray
and so on. Mp10 works that out from the **revenue code** on the order: each
revenue code carries the kind of imaging it represents.

Until those are filled in, entries are still created correctly in every other
respect — they simply do not say what kind of study they are, which is not
enough for a machine to act on. **This is a one-off data job**, done once per
practice, and AutoTasks tells you how much of it is left (below).

## What the log tells you

Every cycle writes a handful of lines to `AutoTasks.out`. Search it for
`WriteWorklistFiles`:

| Line | What it means |
|---|---|
| `active set size` | How many orders qualify for the worklist right now |
| `inserted` / `re-activated` / `unchanged` | What this cycle changed. On a quiet cycle all three are `0` and that is correct |
| `cancelled` | How many entries came off the worklist this cycle |
| `rows with a rev_code but no revcodes.Modality mapped` | How many entries cannot say what kind of study they are — with example revenue codes, so you know which ones to fill in. **This number should fall to zero** as the mapping is completed |
| `rows with no items/RevCode match at all` | Orders whose item does not resolve to a revenue code at all. Usually a catalogue problem rather than a worklist one |

Then search it for `EmitWorklistFiles` — that is the part the machines see:

| Line | What it means |
|---|---|
| `written` | Files written this cycle. High on the first run of the day, then usually `0` |
| `unchanged` | Studies already published and unaltered. This is the number that should match what a scanner sees |
| `purged` | Files removed — cancelled studies, studies past the window, and anything else that was in the directory |
| `no modality (not emitted)` | Studies held back because their revenue code does not say what kind of study they are. **These are invisible to every machine.** Non-imaging orders — laboratory, office visits — are counted here too and belong here |
| `write failures` | Should always be `0`. Anything else is a permissions or disk problem on the worklist directory |
| `published with NO station` | How many studies carry no imaging station. They answer a modality-and-date query but are invisible to a scanner filtering by station AE title. The line names example location/modality pairs — those are the missing **Imaging Stations** rows |
| `station routing is OFF` | The imaging stations table is absent or unreadable. The worklist is still published; nothing is routed |
| `no .wl written -- AUTOTASKS/MWL_SPOOL_PATH is empty` | The path is not set, so nothing is published |
| `ABORTED -- AUTOTASKS/MWL_SPOOL_PATH does not exist` | The path is set but wrong, or the directory was deleted |

A healthy log on a normal day shows a steady `active set size`, small or zero
change counts, a zero mapping count, and `written 0 / unchanged <today's
studies>` on most cycles.

## Running one cycle by hand

You do not have to wait two minutes and read around everything else the service
does. On the server:

```
AutoTasks.exe --mwl-run
```

That runs **one worklist cycle and nothing else** — no backup, no remittances,
no e-mail, no texts — and prints the same lines to the screen. It is safe to
run in the middle of a working day, and it is the quickest answer to "is the
worklist right *now*".

# Troubleshooting

Start with `AutoTasks.out`. Search it for the date you expected something to
happen. Almost every question below is answered by a line in that file.

## Nothing at all is happening

| Check | How |
|---|---|
| Is the service running? | Windows **Services**, look for the Mp10 AutoTasks service *(IT task)* |
| Is it writing to the log? | Check the timestamp on `AutoTasks.out` — it should update every couple of minutes |
| Were settings changed less than a cycle ago? | Wait one cycle — they are re-read every time, no restart needed. If a change has still not taken effect after that, check the spelling of the entry: a misspelt one is a setting nobody reads |

## The backup never runs

| Symptom | Likely cause |
|---|---|
| Nothing in the log about a backup | One of `BACKUP_PATH`, `BACKUP_TIMES`, `BACKUP_DAYS` is blank — all three are required |
| "Backup started" then an error | The path is not reachable *by the database server*. Check for a mapped drive letter; use UNC instead |
| Runs some days but not others | Check the digits in `BACKUP_DAYS` against the day-code table — 1 is Sunday, not Monday |
| Ran once, never again the same day | Working as designed — one backup per calendar day |
| Zips are disappearing | `MAX_BACKUPS_TO_KEEP` is pruning them. Raise it or move zips off elsewhere |

## No backup e-mail arrived

Check the log first — it distinguishes "the backup did not run" from "it ran but
the e-mail did not go out", and those need different fixes.

| In `AutoTasks.out` | Meaning |
|---|---|
| `Backup notice sent to N recipient(s)` | It was sent. Look in the recipients' spam folder |
| `Backup notice FAILED to send to` | The mail server rejected it — check the `eMail` settings |
| `Backup notice could not be sent (mail error)` | The mail server could not be reached at all |
| `notifications are switched off` | `NOTIFY_EMAIL` is blank |
| `holds no usable address` | Nothing in `NOTIFY_EMAIL` looks like an address — check for a typo |
| Nothing at all about a notice | The backup itself never completed. See *The backup never runs* |

| Symptom | Likely cause |
|---|---|
| Only one message instead of two | The second comes from the zip step. If `BACKUP_ZIP_PATH` is blank there is nothing to archive, and the first message says so |
| Some recipients got it, others did not | An entry in the list is not a valid address and was skipped. The log line gives the count actually used |
| A `FAILED` message, then nothing more that day | Working as designed — AutoTasks does not retry a failed backup until the next day |
| No message at all, on a night you expected one | The service is not running, or never reached the backup. Silence is not confirmation — check the log |
| `No outgoing mail server is configured` in the log | The `eMail` settings are blank. The backup still ran; only the notice was skipped |
| `already sent today; not repeating` in the log | A notice of that kind had already gone out today |

## Remittance PDFs are not being picked up

| Symptom | Likely cause |
|---|---|
| Files sit in the folder, nothing in the log | `SCANNING` / `EOBIMAGESPATH` is blank or misspelled, or the service was not restarted |
| "belongs to another practice - left in place" | Working as designed — the cheque is payable to a different practice on this server |
| The file was read but no payments appeared | The claims on it could not be matched. The log names each claim it could not resolve |
| Log says `EOB Python interpreter could not be started` | Python is not installed, or `GENERAL` / `PYTHONPATH` is wrong. Nothing was moved; fix it and the files are picked up next cycle |
| Log says `EOB Python script not found` | `extract_eob.py` is not next to the AutoTasks program |
| A PDF is in the `failed` sub-folder | The extractor could not read it. The log line reads `extract_eob.py failed, code:`; look in `python_debug.log`. Enter the remittance by hand, or fix the cause and copy the PDF back |
| Only scanned remittances fail | Poppler or Tesseract is not installed |
| A PDF is in the `review` sub-folder | AutoTasks would not import it by itself. Open the `.reason.txt` beside it: the first lines give the reason code (see *When a remittance is not imported*). Enter the remittance by hand if it is not a repeat |
| Log says `EOB refused:` followed by a code | The same reason code as in the `.reason.txt`. `POSTED_CHECK` and a direct `SAME_PDF` are certain repeats and go to `history`; the others go to `review` |
| Log says `EOB line skipped:` | One line was held back (`UNKNOWN_KEY`, `PAID_OVER_BILLED`, `PAID_OVER_CHECK` or `PAID_OVER_CEILING`); the rest of the check was imported. If a genuine large payment is held, raise `SCANNING` / `EOB_PAID_CEILING` |
| A `..._eob.json` stays in the main folder, log says `TX_ALREADY_OPEN` | Another operation had a database transaction open on the AutoTasks connection, so nothing was read or written. AutoTasks closes it after the remittance pass (next row) and the file is retried on the next cycle |
| `A transaction left open by ... was rolled back` in the log | A job ended with its database transaction still open, and AutoTasks rolled it back so later jobs do not write into it. Once is harmless; every cycle means a defect — send the log to support |
| `... could not be rolled back: disconnecting` in the log | The rollback failed too (usually the connection to the server is broken). AutoTasks dropped the connection, which makes the server roll the transaction back, and connected again. The remittances not yet read wait for the next cycle |
| `EOB JSON stopped by a runtime error` in the log | That one file went to `review` as `RUNTIME_ERROR` and the cycle carried on. Send the log line to support |

Once processed, an imported PDF is in the `history` sub-folder — it has not
been lost. A PDF AutoTasks would not import is in `review` or `failed`.
AutoTasks creates the `history`, `review` and `failed` sub-folders when they
are missing; it needs permission to create folders in the remittance folder.

## 835 files are not being processed

| Symptom | Likely cause |
|---|---|
| The same remittances are processed over and over | `X12FILE_PATH` / `835_COPY_PATH` is blank, or the history folder does not exist, or the service cannot write to it. The copy fails, so the erase is skipped. This is the most common 835 problem |
| Files sit in the folder, nothing in the log | `AUTOTASKS` / `PROCESS_835` is not `YES`, or the service was not restarted after changing it |
| Some files are processed, others ignored entirely | The ignored ones do not have `835` in the file name. Only `*835*` is looked at |
| `File more than 6 mo old` in the log | Working as designed — anything over 180 days is skipped |
| `X12 835 dir ... does not exist` at startup | `X12FILE_PATH` / `835` is wrong, or is a Windows path on a Linux server |
| `is not a legit 835` in the log | The file is not a valid 835 — often an acknowledgement or a report the clearinghouse routed alongside the remittances |
| Nothing is ever downloaded | `AUTOTASKS` / `GetRoutedFiles` is not `YES`, today is not in `GetRoutedFilesDays`, or the time is outside the start/end window |
| `Error connecting to Host` in the log | The `X12WebService` user name or password is wrong, or the server cannot reach the clearinghouse |

## Nothing is being downloaded from the clearinghouse

| Symptom | Likely cause |
|---|---|
| `0 routed files downloaded`, every time | Normal if the clearinghouse has nothing new. If it never changes, check `AUTOTASKS` / `GetRoutedFiles` is `YES` |
| Nothing after 7 p.m. | Working as designed — there is a fixed cut-off no setting can move |
| Nothing on certain days | Today is not in `GetRoutedFilesDays` |
| `Error connecting to Host` | `X12WebService` user name or password, or the server cannot reach the clearinghouse |
| Files download but 277s are never processed | `X12FILE_PATH` / `277` points somewhere other than `X12FILE_PATH` / `835`. Everything is downloaded into the `835` folder |
| A file was collected once and never again | It was marked as downloaded at the clearinghouse. Retrieve it from the portal by hand |

## Claim statuses or acknowledgements are not appearing

| Symptom | Likely cause |
|---|---|
| Nothing happens at all | `AUTOTASKS` / `PROCESS_277` or `ProcessEDIs` is not `YES` |
| The same files process repeatedly | `X12FILE_PATH` / `277_COPY_PATH` is blank, missing, or not writable |
| `Unlegit 277` in the log | Normal — that is a file in the shared in-tray that is not a 277, most often an 835 |
| A claim was sent but nothing came back | Look at the claim's notes for a `TA1_ack` / `999_ack` note. None at all: the clearinghouse has not answered yet, or `277` processing is off. A rejected 999 names the segment and element to fix |

## Eligibility is not being checked

| Symptom | Likely cause |
|---|---|
| No patients at all are checked | `AUTOTASKS` / `AutoSend_270` has been set to something other than `YES` |
| One insurer works, another does not | The failing insurer's plan record: `isFetch271` not ticked, or Submitter / Receiver / GS03 blank |
| An established patient is never checked | Their insurance record has not changed in the last 7 days. Re-save it to bring it back into the window |
| A secondary insurance is ignored | Only the primary is checked |

## The modality worklist is empty or wrong

| Symptom | Likely cause |
|---|---|
| The `modalitywl` table was never created | `GENERAL` / `MODALITY-WORKLIST` was set to `YES` *after* the last file check, not before. Run the file check again |
| The table exists but stays empty | `AUTOTASKS` / `EXPORT_MWL` is not `YES`, or the service was not restarted after it was set |
| `active set size` is `0` but there are orders today | Their encounters are closed or inactive — both are excluded — or the order dates fall outside `MWL_WINDOW_DAYS` |
| Everything is suddenly cancelled | `MWL_WINDOW_DAYS` was narrowed, or a batch of encounters was closed. Nothing is lost; widen it or re-open them and the same entries come back |
| Entries exist but say nothing about the kind of study | The revenue-code mapping is not filled in. The log line counting these names example revenue codes to start with |
| The table looks right but no files are written | `AUTOTASKS` / `MWL_SPOOL_PATH` is blank or names a directory that does not exist. The `EmitWorklistFiles` log line says which |
| Files are written but a scanner sees nothing | The two halves are pointed at different directories, or the DICOM server is not running. Run `Test-Mwl.ps1` on the server; the **Mp10 Modality Worklist** guide covers this in full |
| A study is on the table but has no file | It has no modality — see `no modality (not emitted)` in the log. A laboratory or office-visit order belongs in that count |

> **The file check does not complain when a table cannot be created.** If the
> `modalitywl` table is missing after a check that appeared to finish normally,
> do not assume the setting is wrong — the check can fail silently on a
> structure problem. Report it rather than re-running it repeatedly. *(IT
> task.)*

## The ASC fee schedule is not updating

Work down the list; the first thing that is wrong is usually the whole answer.

1. `CMS_ASC` / `DOWNLOAD` is `YES`, and `AUTOTASKS` / `FETCH_CMS` is not `NO`.
2. The Data Dictionary has been updated. Before that, the feature is silent.
3. An address is set (`CMS_ASC` / `NOTIFY_EMAIL`, or `CMSFETCH` or
   `ERRORREPORTS` as fallbacks) and the server's outgoing mail is set up. With
   either missing the rates load but **no price changes**; the log says so.
4. The year has a factor in **CMS ASC Setup**. With none, the rates load and
   nothing is repriced.
5. `CMSFETCH:` lines in the log say whether CMS has posted the quarter yet. A
   quarter that is more than 3 weeks old and still not found is also mailed as a
   problem (see *What the e-mails say*).

## Appointment reminders are not going out

| Symptom | Likely cause |
|---|---|
| No texts at all | `SMS` / `SEND_APPOINTMENT_REMINDERS` is not `YES`, or `APPOINTMENT_REMINDERS_ALERT_DAYS` is `0` |
| Queued but never sent | The `TWILIO` account settings — check `ACCOUNT_SID`, `AUTH_TOKEN` and `TEL_FROM` |
| Texts stop partway through the day | `MAX-DAILY-SMS` reached. The log says so explicitly |
| A patient with two appointments got one text | Working as designed — one reminder per patient per day |
| An appointment just entered was skipped | It is inside the `COOLING_PERIOD` — it is texted on a later cycle |
| Nothing for a specific patient | No mobile number on the appointment, a number under 10 digits, no time on the appointment, or it is already confirmed |

## Birthday greetings are not going out

Run `AutoTasks --birthday-dump` first (see *Seeing today's list without sending
anything*). It shows every setting below and today's list in one place.

| Symptom | Likely cause |
|---|---|
| Were they sent? | File → Text Messages Sent, in billing or patients, shows each one and what Twilio answered |
| No greetings at all | `SMS` / `SEND_BIRTHDAY_GREETINGS` is not `YES` |
| On, but nothing sent | The `TWILIO` account settings are not filled in. The log says so |
| On, but nothing sent | `SMS` / `BIRTHDAY-TEXT` is blank. The log says so |
| Some patients were left out | `MAX-DAILY-BIRTHDAY-SMS` reached. The log gives the number left out |
| Nothing for a specific patient | No encounter in the last 24 months, a death recorded on one of their encounters, no mobile number, a number that is not 10 digits, or another patient with the same mobile number and birthday |
| Nothing today, and AutoTasks was started in the evening | Greetings are only sent between 8:00 in the morning and 8:00 in the evening |

## A scheduled report did not arrive

| Symptom | Likely cause |
|---|---|
| It never ran at all | Check **Suspend** is not ticked; check the frequency matches today |
| Set up today, did not run today | The scheduled time had already passed when you saved it — it starts tomorrow |
| Ran, but nobody received it | The `eMail` settings, most often an expired or non-app-specific password |
| One person did not get it | Their address on their user record, not on the report |
| Arrived empty | The report's own parameters — run it manually with **Run** and see |

## Getting help

When contacting support, having these ready will save a round trip:

- the relevant section of `AutoTasks.out`, covering the time in question
- `python_debug.log`, for remittance PDF problems
- `backup_zip.log` and `backup_zip.stdout.log`, for backup archive problems
- the exact Section and Entry values you have set
- for a remittance problem, the PDF or the 835 file itself

Structured Systems · <reinaldocrespo@structuredsystems.com> · 954-744-0286
