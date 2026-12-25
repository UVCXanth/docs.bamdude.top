---
title: "PrintArmy"
description: "Connect your own PrintArmy account to BamDude with a code, search the print requests open to you, and disconnect it on both sides"
---

[PrintArmy](https://drukarmy.org.ua) (ДрукАрмія) is a Ukrainian volunteer community whose members 3D print parts for the defenders of Ukraine. Each person using BamDude can connect their own PrintArmy account to it and look through the print requests open to them without leaving BamDude.

BamDude reads the account's name and code and the print requests. It changes nothing at PrintArmy: a request is taken on PrintArmy's own site.

---

## :material-connection: Connecting { #connecting }

1. Open **Settings → Network → PrintArmy** and press **Connect PrintArmy**.
2. The card shows a code. Press **Open PrintArmy**, sign in there and check that the page shows the same code.
3. Approve it. The card turns to **Connected as …** by itself, usually within ten seconds.

The code is valid for 15 minutes and survives a page reload. Your PrintArmy password is never entered in BamDude.

:::tip[Approved, and the card still waits]
Now and then PrintArmy loses an approval. If the card is still waiting after a minute or two, press **Cancel**, take a new code and approve that one.
:::

The connection is personal: nobody else using this BamDude sees it, and an API key has no access to it. Connecting needs the **Connect PrintArmy** permission (`drukarmy:auth`), which Operators and Administrators have; a group of your own also needs `settings:read` to open the Settings page.

---

## :material-printer-3d: Print requests { #requests }

Open **Libraries** in the sidebar and pick the **PrintArmy** tab. The list is PrintArmy's own: it is already narrowed to your role there and to what the printers in your **PrintArmy** profile can print, not the printers in BamDude. Only requests for filament printers are shown. If that profile has no printer or no country, the page says which one to add.

- **Sections** – Engineering, Medical, Mock-ups, International and Quality control, with the number of requests in each where PrintArmy counts them.
- **Search and sorting** – search by the request's number, the product's code or Ukrainian name, or the code of whoever created the request; sort by urgency, creation date, what is left, or deadline. Emptying the search box shows the whole list again.
- **Filters** – material, minimum batch, model size, *Fits a printer*, difficulty, nozzle, colour, region, *Only with my quality check passed* and *Only without post-processing*. On a narrow screen they open with the **Filters** button.
- **Minimum batch** – the most the whole minimum batch may weigh, in grams: type 700 to see only what 700 g of filament is enough for. Requests whose weight PrintArmy does not know are not shown then.
- **By the filament I have** – the list under the weight, with what is left in your inventory, built-in or Spoolman: each material with all its spools added up, then its colours. Pick one and BamDude fills in the material, the colour and the weight. With a colour, requests for *Any* colour are found as well, and for *Dark* or *Light* when your filament is plainly one of them. Only materials the section asks for are listed; support filament is left out, and a multicolour spool or one of a colour PrintArmy has no name for counts only in its material. The list needs the `inventory:read` permission.
- **Fits a printer** – the printer models of your farm: pick some to see only what fits them. PrintArmy compares every side of a model with one number, so a printer counts by the smaller side of its plate: 180 mm for an A1 mini, 256 mm for a P1S, 320 mm for an H2D. With several picked, the largest counts. The list needs the `printers:read` permission.
- **Requests for you** – above the list: the requests for your groups, for the models or makers of your printers, and the ones PrintArmy has pinned for everyone. They are not repeated in the list below.

The list grows as you scroll it. A card shows the picture, the urgency, the priority PrintArmy gave the request (*Increased*, *High* or *Highest*, also the colour of the card's frame), the day it is needed around, how many pieces are needed and the minimum batch, with its weight. The day is a guide, not a limit: a request whose day has passed is still open. The bar shows how far the request is: shipped, printed, taken, and still free. Click the picture or the name for everything else: more pictures, the print parameters, the description and the instruction files. The files open on PrintArmy's site, so sign in there in the same browser first.

To take a request, press **Open on PrintArmy**.

:::note[Not the newest second by second]
PrintArmy refreshes its list every ten minutes and its counts every hour, so a request somebody has just taken may still be shown.
:::

The tab needs the same **Connect PrintArmy** permission as the card. Requests are read when you open the tab and are not stored in BamDude; the recipient's address is neither shown nor kept, only the town and region are shown.

---

## :material-clock-outline: How long it lasts { #how-long }

PrintArmy ends every connection 90 days after it was made. The card shows the date and, in the last two weeks, a reminder. To start a new 90 days, disconnect and connect again.

When the connection has ended, or you revoked it at PrintArmy, the card says so and offers **Connect again**.

PrintArmy keeps **one** connection to BamDude for an account. If you connect the same account to two BamDude installations, they share it: disconnecting one disconnects the other.

---

## :material-link-off: Disconnecting { #disconnecting }

Press **Disconnect** on the card and confirm. BamDude forgets the connection and asks PrintArmy to close it. If PrintArmy does not confirm, the card says so; open the [security settings](https://app.drukarmy.org.ua/profile/security) of your PrintArmy account and remove BamDude under the connected applications.

You can also remove BamDude there at any time.

---

## :material-backup-restore: After restoring a backup { #after-a-restore }

A backup carries the connection as it was on that day. PrintArmy closes a connection whose old key is used again, so after restoring an older backup, or starting a second copy of the same data, the card may say that the connection ended. Connect again.
