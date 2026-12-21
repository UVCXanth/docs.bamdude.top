---
title: "Spare Parts"
description: "The farm's spare-parts stock: what came in and at what price, what went where, the parts on each printer and their hours"
---

With **Extended maintenance** switched on (see [Turning it on](/features/downtime/#turning-it-on)), **Maintenance → Spare parts** keeps the farm's stock of spare parts: nozzles, hotends, belts, PTFE tube, grease. It has four tabs:

| Tab | What it holds |
|---|---|
| **Stock** | What is on the shelf, its value, and what has fallen below its minimum |
| **Acts** | Every change of the stock, one act at a time |
| **Service life** | How long the parts of each item that goes on a printer last |
| **Catalog** | The [groups](#groups) and [items](#items): what parts exist and which printers they fit |

Nothing changes the stock except an [act](#acts). A [downtime record](/features/downtime/) takes the parts of a repair through acts as well, and shows what they cost.

---

## :material-warehouse: Stock {#stock}

The tab opens with three figures:

| Figure | |
|---|---|
| **Stock value** | What is left of each batch, at the price it came in at |
| **Used parts** | The parts taken off a printer and put back on the shelf. They are counted, at no price |
| **Below minimum** | The items whose stock is under their **Minimum stock** |

The table lists each item with **In stock** — for a part installed in a printer, **new** and **used** apart — its **Value** and a **below minimum** mark. **Search the stock**, the **Group** filter and **Below minimum only** narrow it. Click an item to open [its page](#item-page).

### Minimum {#minimum}

An item is below its minimum when what it has in stock — new and used together — is under its **Minimum stock**; a minimum of 0 is no minimum. The **Spare parts** entry in the menu carries a yellow badge with the number of such items.

The act that takes an item below its minimum sends the **Spare Part Below Minimum** [notification](/features/notifications/) (`spare_parts_low`, off by default). It is sent once per fall: the item is announced again only after its stock has come back up to the minimum and fallen once more. An archived item is never announced.

---

## :material-file-document-multiple: Acts {#acts}

Every change of the stock is an act with its own code, `SA-0042`. An act is never edited or deleted: a mistake is put right by a new act, or the act is [reversed](#reversal).

| Act | What it records |
|---|---|
| **Receipt** | Parts that came in, at their prices |
| **Installation** | A part put on a printer |
| **Return to stock** | A part taken off a printer and back on the shelf, used |
| **Retired** | A part taken off a printer for good |
| **For a repair** | Parts used up in a repair |
| **Issue** | Parts handed to someone |
| **Loss** | Parts lost or broken on the shelf |
| **Inventory** | The difference a count found |
| **Installed before tracking** | A part that was on a printer before the stock was kept |
| **Reversal** | An act undone |

The **Acts** tab lists them newest first, with the item names under each code. **Kind**, **From**, **To** and **Find an act by its code** narrow the list. Click a code to open the act: its date, who made it, the printer, the downtime record, the supplier or the person the parts went to, the amount, the note, and a line per item with its part, its batch, the quantity and the amount. An act that reverses another, or was reversed, links to it.

An installation that took a part straight from another printer reads **Move**, and its act names the printer under **From printer**. A printer outside your printers is not named there: it reads **A printer outside your printers**. The **Kind** filter lists moves under **Installation**.

### Receipt {#receipt}

**Receipt** on the Stock tab records what came in: the **Date**, the **Supplier**, a **Note**, and a row per item with a **Quantity** and a **Unit price**. Each row becomes a batch at its own price. A price is required in every row — 0 is a price too — and cannot be negative. **New item** on an empty row adds an item to the catalog without leaving the receipt; **Add a row** adds the next one.

A part installed in a printer comes in whole units, and each unit becomes a part with its own code, `SI-0007`.

A row of an [accessory or an AMS](#accessories) takes **Serial numbers** — one per unit, in order, separated by commas or new lines; optional. More serial numbers than units is refused. When the accessory is not [depreciated separately](#depreciation), the row says so: its price will go into the value of the printer it is installed on.

### Write-off {#write-off}

**Write off** on an [item's page](#item-page) takes parts off the shelf. The **Kind** decides what else it asks:

| Kind | Asks for |
|---|---|
| **For a repair** | Optionally the **Printer** the parts went into |
| **Issue** | **To whom** and **Why** |
| **Loss** | The **Reason** |

A part that is used up is written off by **Quantity**, taken from the oldest batch first, each part at its own batch's price. Asking for more than the stock holds is refused with what is there: **Only … in stock**. A part installed in a printer is written off by ticking its parts in **Parts on the shelf**, new or used. Such a part is not written off for a repair: it goes on a printer through [Install](#install).

### Inventory {#inventory}

**Inventory** counts the rows the stock table shows, so filter first to count one group. For each item:

- a part that is used up takes **Counted**;
- a part installed in a printer takes a tick for each part that is not on the shelf (**Missing**) and **Found beyond the stock, new**.

An item can be left out of the count with the button on its row. What was found needs a **Unit price of what was found**, filled in with the item's last receipt price. **Record the count** writes the difference as one Inventory act: a shortage leaves the oldest batches first, a missing part is retired, a surplus comes in as a new batch.

**Counted** starts at exactly what the stock holds, so a row you leave as it is records no difference. The count keeps the stock each row showed when it was opened, even while the stock is read again in the background.

If the stock of some rows changed while the count was open, the count is refused: those rows are read again, show what is there now with the mark **Changed since it was shown**, and are counted again. The other rows keep what you entered.

### Reversing an act {#reversal}

A **Receipt**, **Installation**, **For a repair**, **Issue**, **Loss** or **Inventory** act has **Reverse** for those who hold `spare_parts:manage`; an act of a downtime record needs `maintenance:update` as well. Give **Why the act is reversed** and **Reverse the act**: a Reversal act undoes it, and the act itself stays, marked as reversed.

An act is reversed once, and only while what it did is still in the stock; **Reverse** is offered only then. A receipt or an inventory whose parts have been used since, or an installation whose part has been moved since or came from no stock, cannot be reversed — correct it with a new act. An inventory that found the stock as it was changed nothing and is not reversed. **Return to stock**, **Retired**, **Installed before tracking** and a **Reversal** are not reversed.

Reversing an installation that replaced another part undoes the replacement too: the new part goes back to the stock, and the replaced part goes back to its place, as if it had never been taken off — off the shelf, off the other printer it was sent to, or out of retirement. That holds while nothing has touched the replaced part since; once it has been moved, installed or written off, the reversal is refused.

---

## :material-printer-3d-nozzle: Parts on a printer {#installed}

A part of a group marked **Installed in a printer** — a hotend, a nozzle — is tracked one by one: each has its code and a state, **new**, **installed**, **used** or **retired**.

On the [Maintenance](/features/maintenance/) page, a printer's card, opened, lists **Parts on the printer**: each part with its place, the day it went on, and its hours — **… h here · … h in total**. The hours are the printer's print hours: here, since the part went on; in total, the hours it had before plus every printer it has worked on. Correcting a printer's total hours — on the Maintenance page or in the bot — leaves its parts' hours as they are: a part counts only the hours the printer printed while it was on.

Under them, **Last replaced** names, for each group of parts that are used up — a belt, grease — the last [write-off for a repair](#write-off) on this printer: the group, the item, the day, the quantity, and the act, which opens on a click. A reversed act does not count.

### Install {#install}

**Install** asks for the part — the items that fit the printer are listed first — and **Which part**: a new one, the oldest in stock, or a used one with its hours. **Place** says where on the printer it goes, suggesting the places already used there.

- **Where it goes** — when [accessories](#accessories) from the stock stand on the printer, a part can go **Onto the printer itself** or into one of them (a carbon cassette into a filter).
- **AMS unit on the printer** — for an AMS: which unit it is, AMS-A to AMS-D, the AMS Lite or an AMS-HT.
- **Nozzle** — on a printer with two nozzles or a hotend rack: **Right nozzle**, **Left nozzle** or **Rack position …**; **No particular nozzle** leaves it to every print. A part that names a nozzle takes part only in the prints of that nozzle.

Before you save, the form says what the install does with the part's price — see [Depreciation](#depreciation):

| The form says | |
|---|---|
| **Its price … goes into the value of …** | The printer, or the accessory, takes the price into its value |
| **Depreciated on its own** | The item is depreciated separately: the part keeps its price for its own valuation |
| **… has no life or valuation yet: its price … will reach no print** | The receiver is not commissioned, and the install adds nothing to its value. **Value … now** commissions it first, right there — a printer with `printers:update`, an accessory with `spare_parts:manage`; otherwise the price stays in the repair costs |
| **The item has no life yet: its price … will reach no print** | A separately depreciated item without a life: set one in the catalog first |

When the printer has a part of the same group at that place, it is offered under **Replaced:**, ticked. The replaced part needs **Where the part goes**:

| Choice | |
|---|---|
| **To the stock, used** | Back on the shelf, with a **Shelf place** |
| **To another printer** | Straight onto another printer: its **Printer** and **Place on that printer** |
| **Retired** | Taken out for good, with **Why the replaced part is retired** |

A retired part's remaining value goes to what it stood on, as its price did. **Write its remainder off as a loss** keeps it from every print instead — for a part that failed through no customer's doing, a bad batch of nozzles, say.

### Remove {#remove}

**Remove** on a part's row takes it off the printer. It asks where the part goes — the same three choices — and **Why it is removed**, which is always required.

### Installed before tracking {#before-tracking}

**Installed before tracking** records a part that was on the printer before BamDude kept the stock: the item, **Installed on**, **Printer hours then**, **Hours the part had before**, the place and a label. It has no batch and no price. From then on it is removed and moved like any other part.

A deleted printer's parts return to the stock, used, through a Return act.

---

## :material-power-plug: Accessories {#accessories}

A group's **Kind** makes its items accessories: **Accessory** — a filter, a TPU feeder, a hub — or **AMS**. An accessory is installed on a printer like a part, and parts can go into it. Its parts stand where it stands: move the filter to another printer and the cassette inside goes with it.

An accessory is known by its serial number, given at the [receipt](#receipt) or when it is [installed before tracking](#before-tracking), and set or corrected later on the [item's page](#item-page) (**Edit the serial number of …**); a serial number belongs to one part that is not retired. BamDude asks each connected printer for its modules when it connects and every ten minutes, and an accessory whose serial number the printer names follows the printer by itself:

- standing on another printer or on the shelf → it is taken off there and installed here, by an act BamDude records, its price routed as a person's install would route it; a new one is taken by its serial number, not the oldest in stock;
- standing here → its **AMS unit** follows the report, without an act — it moves no part and no money;
- named here before and missing from two reports in a row → it goes back to the stock, used, unless the printer still names a module at its place without a serial number.

A printer that does not answer changes nothing. A serial number two printers name at once moves nothing: both show it as **Conflict**, and BamDude asks the other printer again at once, until one stops naming it.

**Printer settings → Add-ons** lists the printer's modules as the printer reports them and, with `spare_parts:read`, **From the stock**: the accessories on it, each with its code, serial number and AMS unit, the life it has left, **Soon**, **Life reached** or **Needs action** as in [Service life](/features/maintenance/#service-life), and the parts in it. A module the printer names whose serial number the stock does not know is marked **Unaccounted accessory**; **Receive into the stock** opens a receipt with that serial number filled in, **Installed before tracking** enters it as already on the printer.

---

## :material-cash-clock: Depreciation and the cost of prints {#depreciation}

Accessories and parts can carry their wear into the cost of every print, as a [printer does](/features/stats/#printer-wear).

**What counts a life.** A group's **Life counted in** is **Printing hours**, **Prints** or **Grams of filament** — or **No life**, the default, which counts nothing. An item of such a group has its **Life of a new one** in that basis, and can be **Depreciated separately**.

**Depreciated separately.** Each of its parts is valued on its own: **Valuation of SI-…** on the [item's page](#item-page), with `spare_parts:manage`, commissions it with its **Price new**, its **Life of a new one**, what it has **Already worked** (empty = its counter now) and the **Price paid** (empty = the price new in proportion to the life left), revalues it, and lists its history — the latest record can be deleted. From then on every print the part takes part in is charged its share: its units at its rate, until its value is spent.

**Not depreciated separately.** The part's price goes into the value of what it is installed on, once, when it leaves the stock: the printer, an accessory that is depreciated separately, or — through an accessory that is not — the printer that accessory stands on. A receiver that is not commissioned takes nothing: the install form says so and offers to value it first, or the price stays in the repair costs; a part retired from such a receiver is written off as a loss. Only when a printer's own report installs a part there does its price wait for the receiver: commissioning or revaluing it takes the price in; reversing the install takes it back; **Let its waiting price go** while commissioning drops it — it stays in the repair costs.

**What a print used.** An AMS, by the grams its unit fed — every AMS when the plan does not say; another accessory, every print; a part with a nozzle, the prints of that nozzle; any other part, every print; a part inside an accessory, when the accessory was used. A print with no weight of its own adds no grams. The figures are written a moment after the print ends, once its weight is final; a print that ended while BamDude was stopped is written when its printer connects again.

**Where it shows.** Click the cost on an archive card: **What the print cost** ends with **What the print wore**, which lists **The printer** and each accessory and part in its own units with its money, or **–** when it had no valuation; a print that was charged nothing shows **–** and opens the list too. Deleting a print from the archive leaves what it wore in the counters. A part's counter is what these rows add up to, so it lags the printer's hour counter by the prints BamDude did not see.

**Needs action.** A price waiting on a receiver, or a separately depreciated part installed new without a life, sends the administrators one inbox notice for each such part, and shows **Needs action** in [Service life](/features/maintenance/#service-life), where the row values the receiver or leaves the price in the repair costs.

**Upgrading.** Every group starts with **No life** and every item not depreciated separately, so the cost of prints stays as it was until you set something up — with one exception: installing a new part with a price on a commissioned printer now adds that price to the printer's value. With **Extended maintenance** off, nothing is written for accessories and parts and their counters do not move; a printer's depreciation goes on.

---

## :material-timer-sand: Service life {#service-life}

The tab **Service life** lists each item of a group marked **Installed in a printer**, the longest-lived first:

| Column | |
|---|---|
| **Retired** | Its parts that wore out: taken off a printer with **Retired** as where they went — through [Remove](#remove) or as a replaced part |
| **Mean life, h** | The mean of those parts' hours in total: before tracking plus every printer they worked on. Empty while none has worn out |
| **On printers now** | Its parts installed now |

A part lost or issued from the shelf, or missing at an inventory, did not wear out on a printer and is not counted. Two manufacturers' nozzles of one group, side by side, show which lasts longer. **Search the items** and the **Group** filter narrow the list; click an item to open [its page](#item-page). The tab counts the parts of every printer, for a user limited to some printers too: it names no printer.

---

## :material-file-cabinet: An item's page {#item-page}

Click an item in the stock to open its page:

| Part | What it shows |
|---|---|
| **Service life** | Under the name, for a part installed in a printer: **Mean life: … h, … retired**, or **No part of it has worn out yet** — as on the [Service life](#service-life) tab |
| **Batches** | Each receipt of the item: **Received**, **Came**, **Left**, **Unit price** and its **Act** |
| **Parts** | For a part installed in a printer: each **Part** with its serial number, **Label**, **State**, **Hours** and **Where** — a printer, the accessory it is in and its place, or **on a printer outside your printers**. **Valuation of …** opens a part's [valuation](#depreciation) when its group counts a life |
| **Acts of the item** | The acts journal of this item alone |

A label is edited on the part's row and saved with Enter. **Write off** opens the [write-off](#write-off).

A part's code opens **History of …**: each printer the part has been on, newest first, with its **Place**, **Installed**, **Removed** — or **On it now** — its **Hours** there and **Why it came off**. What BamDude wrote reads **Replaced**, **Printer deleted** or **Installation reversed**; a reason a person gave is shown as typed. A printer outside your printers is left out.

---

## :material-wrench-check: Parts used in a repair {#parts-used}

On a [downtime record](/features/downtime/#a-record), **Parts used** lists what the repair took, through acts on the record's printer:

- **Write off for a repair** — a part that is used up, from the oldest batch first;
- **Install** — a part installed in a printer, replacing the one at its place as described [above](#install).

Each line names its act, and a reversed one is marked **reversed**. **Parts cost** adds them up at their batches' prices.

A part noted in a record before the stock was kept shows **Noted before the stock**: it stays as it was and can be removed. Deleting a record keeps its acts and installations; they lose the link to the record only.

---

## :material-shape: Groups {#groups}

A group is a kind of part, with the characteristics that tell one item of it from another. **New group** asks for:

| Field | |
|---|---|
| **Name** | Nozzles, Belts, Hotends… |
| **Unit** | What a quantity is counted in — **pcs**, **m**, **g**, **ml** are suggested, any text will do |
| **Installed in a printer** | A part that is fitted and works hours (a hotend, a nozzle) rather than used up. Its parts are [tracked one by one](#installed) |
| **Kind** | **Part**, **Accessory** or **AMS** — see [Accessories](#accessories). It cannot change while a part of the group is installed, holds parts or has a serial number |
| **Life counted in** | **No life**, **Printing hours**, **Prints** or **Grams of filament** — see [Depreciation](#depreciation). A basis its parts already have valuations or counted use in cannot be taken away |
| **Characteristics** | Up to 10, in order — for a nozzle: diameter, type, material. **Numeric** makes `0,4` and `0.4` one value |

The group's card lists its characteristics, the numeric ones tagged **numeric**. Editing a group renames it, changes its unit and **Installed in a printer**, and edits the characteristics one at a time: rename, make numeric, remove, or **Add characteristic**. A change that would make two items of the group the same is refused. A characteristic that items already have values for cannot be removed. **Archive group** hides the group and its items: groups and items are archived, never deleted.

---

## :material-package-variant: Items {#items}

An item is its group, its **Manufacturer** and its values of the group's characteristics — that is its identity. Two spellings of one part are one item: `0,4` and `0.4` in a numeric characteristic, a different letter case, extra spaces.

**New item** asks for the **Group**, the **Manufacturer**, the values (the catalog suggests the ones already used) and the printer models the item fits, then **Find or add**:

- when the catalog already has that item, it opens with **Already in the catalog: …** — and when that item is archived, the notice says so and **Restore item** brings it back;
- otherwise the item is added.

An item with no models is **universal** — PTFE, grease, alcohol — and fits every printer. Once the item exists, its dialog edits the manufacturer, the values and the models, and adds:

| Field | |
|---|---|
| **Manufacturer part number** | |
| **Purchase link** | The list shows it as a link to the shop page |
| **Shelf place** | |
| **Minimum stock** | Below it the item is marked and announced — see [Minimum](#minimum) |
| **Note** | |
| **Life of a new one** | In the group's basis, when it counts a life. Empty = none set. A reminder comes at 10 % left and at the end |
| **Depreciated separately** | Its parts are valued on their own; otherwise their price goes into the value of what they are installed on |

An edit that would make the item the same as another one is refused, and the dialog offers **Open the other item**. **Archive item** hides an item; **Show archived** lists archived groups and items, and **Restore item** brings one back.

The search box finds items by group name, manufacturer, part number and values. Click a group's name to list only its items.

When you pick a part for a printer whose model the item does not list, and you hold `spare_parts:manage`, BamDude asks **Add … to the models … fits?** — **Add** puts the model on the item, **No** keeps the item as it is. It asks once per item.

---

## :material-shield-account: Permissions {#permissions}

| Permission | Allows |
|---|---|
| `spare_parts:read` | See the stock, the acts, the service life, the catalog, an item's page and a part's history, the parts on a printer and the **Spare parts** menu entry |
| `spare_parts:update` | Receipt, write-off, inventory; install, remove and record a part installed before tracking; edit a part's label and an accessory's serial number; add an item through **Find or add**. An act that names a downtime record needs `maintenance:update` as well |
| `spare_parts:manage` | Create and edit groups and their characteristics; edit and archive items; reverse an act — one of a downtime record needs `maintenance:update` as well; value a part or an accessory and let a waiting price go |

On a new farm, **Administrators** hold all three, **Operators** read and update, **Viewers** read. On an existing farm, the update gives every group that holds `maintenance:update` read and update, and every group that holds `maintenance:read` read; Administrators get all three.

A user whose groups are limited to some printers sees the acts and parts of those printers, and the acts of no printer — a receipt, an inventory. The acts of a deleted printer are not shown to them. A part on another printer shows on its item's page as **on a printer outside your printers**, and an act whose reversal would reach such a printer cannot be reversed by them.
