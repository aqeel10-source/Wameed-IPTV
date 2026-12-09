# Wameed: features and how-to

- [For viewers](#for-viewers)
- [For providers](#for-providers) ([merging](#merging-one-channel-one-movie-many-sources))
- [Running a Wameed Node](#running-a-wameed-node)

To install the app, see [INSTALL.md](../INSTALL.md). To understand the parts, see
[HOW-IT-WORKS.md](HOW-IT-WORKS.md).

---

## For viewers

| I want to… | How |
|---|---|
| **Sign in** | Open Wameed → choose the language → **Code** → type the 6 characters your provider sent → **Connect**. |
| **Sign in without a code** | **Server address + username** → enter the address, username and password from your provider. |
| **Watch live TV** | **Live TV** in the side menu → pick a group → pick a channel. Press **Up/Down** while watching to change channel. |
| **Keep favourites** | Long-press **OK** on a channel to add it to favourites (long-press again to remove it). |
| **Find anything** | **Search**: type any part of a name, in Arabic, English or the original title. |
| **Pick a better copy of a movie** | Open the movie → **Sources** row → choose *Source 1, 2, …*. Quality (4K/FHD/HD) and Arabic subtitles or audio are shown next to each one. |
| **Watch a series** | Open the series → choose the season → choose the episode. The **Sources** row works the same way. The next episode starts by itself. |
| **Continue where I stopped** | The **Continue watching** row on the home screen. |
| **Change audio or subtitles** | While playing, press **OK** → the audio or subtitle button. |
| **Switch language** | **Account → Language** (العربية / English). Titles change to that language too. |
| **Update the app** | Nothing to do: Wameed offers updates when you open it. |

**If you see a message:**
- *"Subscription expired"*: your provider's subscription has ended. Contact your provider.
- *"You're already watching on your allowed screens"*: stop watching on the other device it names,
  or ask your provider for more screens.
- *"Try another source"* (movies and series): pick a different *Source* number.

---

## For providers

The Wameed Server admin is a website: **wameed.stream/admin** (Arabic and English).

### Getting started
Customers who each have their **own** line need nothing but this website (Direct mode). A Wameed
Node is only for sharing one line among several viewers.

1. **Sign up.** Choose a username and password, then link your Telegram account to the
   **Wameed Server** bot with the one-time code shown. The bot is your only channel for alerts
   and password resets; there is no email.
2. **Add a panel**: *Panels → Add*. Enter your upstream Xtream Codes address and its login. Add
   more panels if you have them.
3. **Check channels**: *Channels*. The same channel from different panels is merged into one,
   with its sources in order. You can rename channels, change their logos, hide them, group them
   and set the source order.
4. **Clean up movies and series**: *Upstream panels → Movies & series rules* (see below).

### Merging: one channel, one movie, many sources

When you have more than one panel, the same channel or film usually exists several times
("beIN Sports 1 HD" on one panel, "AR: BEIN SPORTS 1 FHD" on another). Wameed merges them, so the
viewer sees **one** entry, and behind it the copies become **sources**.

**Live channels**: *Channels & merges*
- **Automatic:** clear spelling variants on the same panel are merged by themselves.
- **Merge suggestions:** unclear cases (`+`, time-shift, `HD2`) and the same channel found on
  **several panels** are listed as suggestions. Nothing is merged until you press **Merge**, or
  **Accept all cross-provider** to take them all at once. **Ignore** hides a suggestion for good.
- **Split:** open a merged channel and **Split** a source to make it a separate channel again.
- **Source order:** inside a channel, move sources **↑ / ↓**. The first working source plays,
  and the next one takes over automatically if it fails.
- **Panel priority:** *Upstream panels*, the **↑ / ↓** buttons next to each panel set which panel
  is tried first for every channel.
- **Groups:** put channels into your own groups (for example *Sports*, *Kids*, *Lebanon*), with a
  name, an Arabic name and a logo.

**Movies and series (the library)**: automatic
- Copies are matched by their **TMDB** id. When a panel gives no id, Wameed matches by title and
  year, and accepts only a confident match.
- The viewer sees one poster with **Source 1 · Source 2 · …**, each showing quality and Arabic
  subtitles or audio. Panel names are never shown.
- Titles appear in the viewer's language (Arabic or English), and search finds every name a title
  is known by.
- **Rules** (*Upstream panels → Movies & series rules*):
  - **Arabic-friendly only:** hides titles with neither Arabic audio nor Arabic subtitles. You
    can keep chosen dubs, such as Turkish.
  - **No CAM / TS copies:** hides cinema recordings.
  - **Hide uncertain duplicates:** hides a one-source leftover when a merged entry of the same
    film already exists.
- **Refresh catalogue** (*Nodes*) fetches the latest lists from the panels now, instead of
  waiting for the next automatic refresh.

### Customers
| I want to… | How |
|---|---|
| **Add a customer** | *Customers → Add*: username, password (**Generate** makes an 8-character one), expiry date, number of screens, mode (Direct or via a node) and their lines. A code is created automatically. The username and password are only needed if the customer signs in by hand or uses another player; with the code they never type them. A ready-made welcome message with install steps is shown: copy it and send it to the customer yourself (WhatsApp, SMS…). |
| **Send the code** | Open the customer: the 6-character code and a ready-to-send message are there. |
| **Extend or stop** | Change the expiry date, or disable the customer. Running streams stop at expiry. |
| **Reset a password** | Open the customer → **Reset password**. The new password is shown once. Apps signed in with the code pick it up by themselves. |
| **New code or cancel a code** | Open the customer → **Regenerate code** or **Revoke code**. |
| **Remove a device** | Open the customer → *Devices* → remove. |

### Watching over things
- **Dashboard**: viewers now, customers, lines, and alerts.
- **Line status**: every upstream line, with the reason when it fails (expired, banned, wrong
  password, screens full, panel unreachable).
- **Alerts** (Telegram): a customer is running on a backup line, a line has expired or been
  banned, or lines expire this week.
- **Audit log**: who changed what, and when.

---

## Running a Wameed Node

You need a node only for **Node mode**, when one line is shared by several viewers.

**Requirements**
- Any always-on machine with Docker: a home server, NAS, mini PC or cloud VPS (64-bit Linux).
- An upload speed of about **5 Mbit/s per viewer** for HD.
- One port reachable from outside for viewers (stream port, default **34343**).

**Setup**

> The Wameed Node image is **not yet publicly available**. These steps describe how setup works;
> the exact install command will be published here when it is.

A Linux machine is recommended.

1. Start the Wameed Node container. On first start it asks you to create the node admin
   password; there is no default password.
2. In the Server admin go to *Nodes → Pair* and enter the pairing code the node shows. From then
   on the node gets its panels, channels and customers from the Server by itself.
3. If anyone watches from **outside your home**, forward the stream port (34343) on your router
   to this machine. If everyone is on the same home Wi-Fi, you can skip this. If your home
   internet address changes, turn on **dynamic DNS** (a free name that always points to your
   home) on the node page. The node's own page tests whether it is
   reachable from outside.
4. Set the customers that should use it to **Via node** in *Customers*.

**The node's own page** handles only the machine itself: the admin password, readiness checks,
dynamic DNS, your own domain with automatic HTTPS, and ports. Everything else is managed in the
Server.

**Updating** a node never cuts viewers. The new version serves new viewers, and the old one keeps
playing until its last viewer stops.
