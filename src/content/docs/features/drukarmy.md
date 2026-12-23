---
title: "DrukArmy"
description: "Connect your own DrukArmy account to BamDude with a code, see whose account it is, and disconnect it on both sides"
---

[DrukArmy](https://drukarmy.org.ua) (ДрукАрмія) is a Ukrainian volunteer community whose members 3D print parts for the defenders of Ukraine. Each person using BamDude can connect their own DrukArmy account to it.

The connection shows whose account it is. BamDude asks DrukArmy for the account's name and code only; it does not read or change print requests.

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
