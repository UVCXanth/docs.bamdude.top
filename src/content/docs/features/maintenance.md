---
title: "Maintenance Tracker"
description: "Schedule and track printer maintenance tasks with history"
---

Schedule and track maintenance tasks to keep your printers running reliably. BamDude includes model-aware maintenance types and detailed history logging.

---

## :material-tools: Overview

The maintenance tracker helps you:

- **Schedule** recurring maintenance tasks
- **Track** when maintenance was last performed
- **Get notified** when maintenance is due
- **Log** detailed maintenance history with notes

### Page layout

The Maintenance page renders all printers in a 3-column responsive grid (1 column on mobile, 2 on tablet, 3 on desktop). The in-header toolbar carries search-by-name, **Status** filter (All / Overdue / Due Soon / OK), **Location** filter (auto-populated from the `storage_location` field on each printer), **Hide offline** toggle, and a sort selector (Name / Status / Hours / Location). When a Location filter is active, printer cards are grouped under that location header — the same `storage_location` value is the grouping key everywhere across BamDude (Stats, Inventory).

The page has two tabs: **Status** (the printer cards with their due/warning counts and per-task progress bars) and **History** (every logged reset, see [Maintenance History](#maintenance-history)). The gear button beside them opens **Settings → Maintenance**: the reset confirmation switch, the [Extended maintenance](#extended-maintenance) switch, the maintenance types, which printers carry them and per-printer interval overrides. The search, filters and sort of the Status tab are remembered in the browser.

---

## :material-format-list-checks: Maintenance Types

### Default Types

BamDude includes nine bundled maintenance task types with **model-aware filtering**: a "Lubricate Linear Rails" task only appears on A1 / H2 series, never on X1 (which doesn't have linear rails). The filter is keyed by the printer's mechanical class, derived from its model code:

| Mechanical class | Models | Tasks that appear |
|---|---|---|
| **Carbon rods** | X1, X1 Carbon, X1E, P1P, P1S | Clean Carbon Rods *(no lubricate task — carbon rods are intentionally run dry)* |
| **Steel rods** | P2S, X2D | Clean / Lubricate Steel Rods |
| **Linear rails** | A1, A1 Mini, H2D, H2D Pro, H2C, H2S | Clean / Lubricate Linear Rails |
| **Universal** | every model | Clean Build Plate / Clean Nozzle / Check Belt Tension / Check PTFE Tube |
| **Own task list** | H3C, P3C | their own tasks ([below](#h3c-p3c)), Clean Build Plate, Check Belt Tension |

| Type | Default interval | Applies to |
|---|---|---|
| **Clean Build Plate** | Every 25 hours | All printers |
| **Clean Nozzle / Hotend** | Every 100 hours | All printers |
| **Check Belt Tension** | Every 200 hours | All printers |
| **Check PTFE Tube** | Every 500 hours | All printers |
| **Clean Carbon Rods** | Every 100 hours | X1 series, P1 series |
| **Lubricate Steel Rods** | Every 50 hours | P2S, X2D |
| **Clean Steel Rods** | Every 100 hours | P2S, X2D |
| **Lubricate Linear Rails** | Every 50 hours | A1, A1 Mini, H2 series |
| **Clean Linear Rails** | Every 100 hours | A1, A1 Mini, H2 series |

Defaults seed once on first boot. Hidden defaults can be restored later via **Restore Default Tasks**.

### H3C and P3C {#h3c-p3c}

The H3C and the P3C have their own task lists, each linked to Bambu's guide for it. They are added once the first printer of that model is added, and the task types page lists them only while one exists. They replace the generic tasks they cover — Clean / Lubricate Linear Rails, Clean Nozzle / Hotend and Check PTFE Tube, and on the P3C every rod task — so neither shows a carbon-rod task.

| H3C | Interval |
|---|---|
| Lubricate X/Y Rails | 30 days |
| Grease Z Screws | 90 days |
| Oil XY Idler Pulleys | 90 days |
| Grease Toolhead | 90 days |
| Oil SwapTek Rack | 30 days |
| Clean Hotends | 100 hours |
| Clean Extruder Wheel | 7 days |
| Clean Cameras | 90 days |
| Clean Fans | 90 days |
| Replace Air Filter | 1440 hours |
| Check Filament Tubes | 500 hours |
| AMS 3H: Check Desiccant | 30 days |
| AMS 3H: Inlets & Gears | 90 days |
| AMS 3H: Clean Dryer Fans | 180 days |

| P3C | Interval |
|---|---|
| Clean & Lubricate XYZ Axes | 30 days |
| Grease Toolhead | 90 days |
| Clean Extruder Wheel | 7 days |
| Clean Hotends | 100 hours |
| Oil SwapTek Rack | 30 days |
| Clean Cameras | 90 days |
| Clean Fans | 90 days |
| Replace Air Filter | 1440 hours |
| Check Filament Tubes | 500 hours |

Bambu's guides give an interval only for the air filter (1440 hours of printing); the others are defaults, editable per printer. The P3C tasks follow the sections of Bambu's P3C maintenance page, which has no AMS 3P section. A calendar task never performed counts from the day the printer was added, so a new printer does not open with every one overdue; an hours-based one counts from hour 0, so a printer that arrives with many hours on it (an import, say) sees the filter due at once.

### Custom Types

Create your own maintenance tasks in **Settings → Maintenance**, under **Maintenance Types** → **Add Custom Type**. **Printer models** limits a type to some models: picking a model takes the place of **All models**.

Deleting a custom type removes it from every printer. Its maintenance history stays, under the task's name at each reset.

### One item per printer and type

A printer has exactly one maintenance item of each type: one interval, one "last done" and one history. A second item of the same type cannot be created.

A database from an earlier version may hold duplicates — two items of one type on one printer, after which a task could show as due right after it was marked done. The update merges them: the item that was performed last is kept with its own interval and state (when none was ever performed, the oldest one), and the history of the others moves to it.

### Hiding Default Types

Remove irrelevant default types by clicking the delete icon. Restore all defaults with **Restore Default Tasks**.

---

## :material-calendar-clock: Interval Types

| Type | Description |
|------|-------------|
| **Print Hours** | Based on actual print time (e.g., every 100 hours) |
| **Calendar Days** | Based on wall-clock time (e.g., every 30 days) |
| **Number of Prints** | Based on the printer's successful prints (e.g., every 50 prints) |
| **Filament (g)** | Based on the grams of filament the printer has printed (e.g., every 1000 g) |

A task type has its interval type, and a printer's task can take another one under **Interval Overrides** in **Settings → Maintenance**. Changing only the unit there keeps the number: 100 print hours become 100 prints, not the type's default.

**What counts as a print hour.** The hours counter grows only while BamDude sees the printer connected and printing: it adds the time between two consecutive checks that both find the printer connected and in the printing state. Paused time is not counted — a paused printer does not move. Time the printer spent offline is not counted either: when a printer drops off the network and comes back later with a print running, the gap is not added, and counting resumes from the moment it is seen printing again. The same holds for a printer that was in Maintenance Mode or archived.

**What counts as a print and a gram.** Each printer counts its successful prints and the grams of filament its prints used. A print is counted when it ends, with the grams of its archive — what the print used, whether or not the inventory charged a spool for it: a failed or cancelled print adds what it used up to where it stopped but no print, and a calibration print its grams but no print. A print that ended while BamDude was stopped is counted when BamDude closes it as completed; one it closes as failed or cancelled adds nothing, because nobody saw where it stopped, and neither does a stop BamDude could not place (the printer reported no progress and the print's file could not show how far it got). A print whose start of printing BamDude missed — the connection to the printer dropped while it was preparing and came back only after it had stopped, or the printer's message that printing began never arrived — counts as one stopped before its first layer and adds 0 g. A completed print whose end BamDude did not finish counting — it stopped at that moment — is counted when its printer first connects after BamDude starts again; a failed or cancelled one adds nothing. Prints brought back from a Git backup are history and add nothing. When a print's weight changes later — its 3MF arrives after the print ended, or you correct the weight in the archive — the printer's grams change by the difference. The counters live on the printer, like its hours, so deleting an archive takes nothing back. They start at zero when the feature arrives; earlier prints are not counted.

A task counted in prints or grams counts from its last reset. A custom task counts from when it is assigned to the printer, a default task from zero, and a task done in a closed [downtime record](/features/downtime/) from the record's end. The task's card shows what is left — «12 prints left», «150 g left», «Overdue by 1.2 kg» — and is due soon within the last 10 % of its interval, as an hours task is.

The maintenance check after a print runs for every print that ran, failed and cancelled ones included, since each adds print hours and grams.

---

## :material-check-circle: Logging Maintenance

1. Go to **Maintenance** page
2. Find the due/overdue item
3. Click **Reset** on the task
4. The dialog asks first; add an optional comment (what you did, parts replaced — up to 10 000 characters) and confirm with **Reset**
5. Counter resets

**Esc** closes the dialog while the comment is empty; once you have typed one it stays open, so the text is not lost — **Cancel** still closes it.

To reset without the dialog, switch off **Show the reset confirmation dialog** in **Settings → Maintenance** (on by default). Then **Reset** resets the task at once and the history entry has no comment. The switch applies to everyone on the farm; changing it needs the `settings:update` permission. A reset from Telegram is logged the same way, without a comment. A reset made with an API key is logged under the key's owner.

---

## :material-alert: Due Status

| Status | Meaning |
|:------:|---------|
| :material-check-circle:{ style="color: #4caf50" } OK | Not due yet |
| :material-alert:{ style="color: #ff9800" } Due Soon | Within the last 10 % of the interval (90 % consumed) |
| :material-alert-circle:{ style="color: #f44336" } Overdue | Past due |

---

## :material-history: Maintenance History {#maintenance-history}

The **History** tab lists every reset, per printer or for all printers:

| Field | Description |
|-------|-------------|
| **Date** | When performed |
| **Printer** | The printer, by the name it had at the reset |
| **Type** | The task, by the name it had at the reset |
| **Hours** | The printer's print hours at the reset |
| **Performed by** | The user, or the Telegram chat, at the reset |
| **Notes** | The comment given with the reset |

With [Extended maintenance](#extended-maintenance) on, a reset done in a downtime record carries a **Downtime record** link under its task.

The history outlives what it records: deleting a printer, removing a task from a printer or deleting a custom type keeps its entries, with the names as they were. Renaming a printer or a task later does not rewrite them. Entries of a deleted printer appear under **All printers**; a user whose groups are limited to some printers sees only those printers' entries.

**Cleaning up** needs the `maintenance:delete` permission. **Clear** deletes the entries older than a number of days (at least 1) — of the printer the tab is filtered to, or of every printer you can see — and the bin on a row deletes that one entry, each after a confirmation. The tasks stay as they are: their last reset does not change.

Export the history to **Excel (.xlsx)** or **CSV**, for the printer the tab is filtered to or for all printers. Both include the date, printer, task, hours, who performed it and the notes — useful for warranty / service records. The CSV opens in Excel with the names intact.

---

## :material-bell-ring: Notifications

Get notified when maintenance is due via any configured notification provider. Enable **Maintenance Due** event in **Settings** > **Notifications**.

Telegram bot users receive actionable notifications with a **Mark Done** inline button.

---

## :material-wrench-cog: Extended maintenance {#extended-maintenance}

The **Extended maintenance** switch in **Settings → Maintenance** (off by default, for the whole farm) adds two pages under **Maintenance** in the menu: [Downtime and repairs](/features/downtime/), a journal of every stretch a printer could not print — why it stopped, what was done, which parts went in — and [Spare parts](/features/spare-parts/), the farm's stock of spare parts — what came in and at what price, what went where — with its catalog. This page becomes the menu's **Overview** and works as before.

A downtime record can mark this printer's tasks done: each resets exactly as **Reset** here does, and its history entry belongs to the record.

With `spare_parts:read`, a printer's card on the **Status** tab, opened, also lists the [parts on the printer](/features/spare-parts/#installed) with their hours and the last replacement of each part that is used up, and **Install**, **Remove** and **Installed before tracking** with `spare_parts:update`.

### Service life {#service-life}

With `spare_parts:read`, the **Status** tab opens with **Service life**: every printer, accessory and part on your printers against its own life — **Used** (… of … h, prints or g) and **Left**, as the server orders them. An [archived](/features/archived-printers/) printer is left out, and so is what is installed on it. A printer counts the life of its [depreciation](/features/stats/#printer-wear); an accessory or a part the life of its valuation, or of its item's **Life of a new one**, in its group's basis (see [Depreciation](/features/spare-parts/#depreciation)). Without either it reads **no life set**.

**Soon** marks 10 % of the life left or less, **Life reached** the end; each is announced once, through the **Maintenance Due** notification, when it is reached — a revaluation or a replacement that raises the life again says nothing. **Needs action** marks one whose price is waiting for a valuation, with the amount; with `spare_parts:manage` the row values it there, or leaves the price in the repair costs. A printer's reminder comes whatever the switch; an accessory's or a part's only with **Extended maintenance** on.

### The printer asks {#printer-reminders}

Some printers remind you of their own maintenance on their screen — «Carbon rods need cleaning now», «Linear rods need cleaning and lubrication now». With **Extended maintenance** on, BamDude shows such a reminder where it belongs: the task it concerns is marked **The printer asks**, with the printer's text in the hint, and the printer's card, opened, lists **The printer asks for maintenance** — each reminder with the tasks it concerns, or **No task of this printer is about it**.

**Record the maintenance**, with `maintenance:update`, opens a [downtime record](/features/downtime/#a-record-by-hand) for the printer, prefilled with the cause **Planned maintenance** and the reminder's text, and takes you to it (if the printer has an open record already, the reminder is added to that one); mark the tasks done there. The printer clears its reminder only when the maintenance is confirmed on its own screen, so BamDude leaves a task's due state as it is: resetting the task here does not take the reminder away, and the reminder does not make the task due.

---

## :material-lightbulb: Tips

:::tip[Bed Cleaning]
Clean with IPA between prints for best adhesion. Deep clean with dish soap weekly.
:::

:::tip[Document Everything]
Add notes when logging maintenance to build a history of what works.
:::

:::tip[Preventive is Better]
Follow intervals rather than waiting for problems. Preventive maintenance avoids costly failures.
:::

> Originally based on [Bambuddy](https://github.com/maziggy/bambuddy) documentation.

### Sidebar attention

The sidebar shows a dot without a number on the corner of the **Maintenance** icon: yellow when maintenance is due soon, red when any maintenance is overdue. Overdue takes priority. Hovering it says which. With [Extended maintenance](#extended-maintenance) on, the dot stays on the icon whether the section is open or folded; the yellow counts of **Downtime and repairs** and **Spare parts** show only beside those entries, and **Overview** counts the tasks overdue and due soon in the dot's colour. The scope is active, non-archived printers, further restricted by an API key's printer list. A printer in Maintenance Mode is inactive and does not contribute; an offline active printer still does.

The menu reads a compact summary without creating maintenance assignments or default types. A new release's default type appears after the existing detail, overview or background workflow seeds it. The summary refreshes periodically, and maintenance actions refresh it immediately.
