---
title: "DrukArmy"
description: "Connect your own DrukArmy account to BamDude with a code, search the print requests open to you, and disconnect it on both sides"
---

[DrukArmy](https://drukarmy.org.ua) (ДрукАрмія) is a Ukrainian volunteer community whose members 3D print parts for the defenders of Ukraine. Each person using BamDude can connect their own DrukArmy account to it and look through the print requests open to them without leaving BamDude.

BamDude reads the account's name and code and the print requests. It changes nothing at DrukArmy: a request is taken on DrukArmy's own site.

---

## :material-connection: Connecting { #connecting }

1. Open **Settings → Network → DrukArmy** and press **Connect DrukArmy**.
2. The card shows a code. Press **Open DrukArmy**, sign in there and check that the page shows the same code.
3. Approve it. The card turns to **Connected as …** by itself, usually within ten seconds.

The code is valid for 15 minutes and survives a page reload. Your DrukArmy password is never entered in BamDude.

:::tip[Approved, and the card still waits]
Now and then DrukArmy loses an approval. If the card is still waiting after a minute or two, press **Cancel**, take a new code and approve that one.
:::

The connection is personal: nobody else using this BamDude sees it, and an API key has no access to it. Connecting needs the **Connect DrukArmy** permission (`drukarmy:auth`), which Operators and Administrators have; a group of your own also needs `settings:read` to open the Settings page.

---

## :material-printer-3d: Print requests { #requests }

Open **Libraries** in the sidebar and pick the **DrukArmy** tab. The list is DrukArmy's own: it is already narrowed to your role there and to the printers in your **DrukArmy** profile, not to the printers in BamDude. If that profile has no printer or no country, the page says which one to add.

- **Sections** – Engineering, Medical, Mock-ups, International and Quality control, with the number of requests in each where DrukArmy counts them.
- **Search and sorting** – search by the request's number, the product's code or Ukrainian name, or the code of whoever created the request; sort by urgency, creation date, what is left, or deadline.
- **Filters** – material, printer type, model size, difficulty, nozzle, colour, region, *Only with my quality check passed* and *Only without post-processing*. On a narrow screen they open with the **Filters** button.
- **Requests for you** – above the list: the requests for your groups, for the models or makers of your printers, and the ones DrukArmy has pinned for everyone.

A card shows the picture, the urgency, the deadline, how many pieces are needed and the smallest number you can take, with the filament that number needs. The bar shows how far the request is: shipped, printed, taken, and still free. Click the picture or the name for everything else: more pictures, the print parameters, the description and the instruction files. The files open on DrukArmy's site, so sign in there in the same browser first.

To take a request, press **Open on DrukArmy**.

:::note[Not the newest second by second]
DrukArmy refreshes its list every ten minutes and its counts every hour, so a request somebody has just taken may still be shown.
:::

The tab needs the same **Connect DrukArmy** permission as the card. Requests are read when you open the tab and are not stored in BamDude; the recipient's address is neither shown nor kept, only the town and region are shown.

---

## :material-clock-outline: How long it lasts { #how-long }

DrukArmy ends every connection 90 days after it was made. The card shows the date and, in the last two weeks, a reminder. To start a new 90 days, disconnect and connect again.

When the connection has ended, or you revoked it at DrukArmy, the card says so and offers **Connect again**.

DrukArmy keeps **one** connection to BamDude for an account. If you connect the same account to two BamDude installations, they share it: disconnecting one disconnects the other.

---

## :material-link-off: Disconnecting { #disconnecting }

Press **Disconnect** on the card and confirm. BamDude forgets the connection and asks DrukArmy to close it. If DrukArmy does not confirm, the card says so; open the [security settings](https://app.drukarmy.org.ua/profile/security) of your DrukArmy account and remove BamDude under the connected applications.

You can also remove BamDude there at any time.

---

## :material-backup-restore: After restoring a backup { #after-a-restore }

A backup carries the connection as it was on that day. DrukArmy closes a connection whose old key is used again, so after restoring an older backup, or starting a second copy of the same data, the card may say that the connection ended. Connect again.
