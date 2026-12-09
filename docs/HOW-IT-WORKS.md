# How Wameed works

Wameed is made of three parts: the **Wameed Player** (the app), the **Wameed Server** and the
**Wameed Node**. Viewers only ever see the Player. The provider who gives them their subscription
manages everything from the Server, and only some providers run a Node.

![Wameed architecture](../screenshots/architecture.png)

## Words used in these pages

| Word | Meaning |
|---|---|
| **Panel** | The IPTV service you buy from, reached with an address, username and password. |
| **Line** | One username and password on a panel, meaning one subscription. |
| **Connections / screens** | How many streams a line or customer may play at the same time. |
| **Provider** | Whoever gives viewers their access: a reseller, or simply you for your family. |
| **Customer** | One viewer account created by a provider. Each customer gets a 6-character code. |
| **Xtream Codes / M3U** | The two common ways IPTV services hand out channels. Wameed supports both. |
| **Docker** | Free software that runs ready-made programs ("containers") such as Wameed Node. |

## The three components

### 1. Wameed Player: the app
The app people watch on: Android TV, Google TV, NVIDIA Shield, Chromecast with Google TV, and
Android phones.

- Free, with no ads, in Arabic and English.
- Sign in with a **6-character code**, or enter a server address, username and password by hand.
- Live TV, movies and series, search, a source picker, continue watching, and automatic updates.
- Sign-in details are stored encrypted on the device.

### 2. Wameed Server: the control centre
A web admin used by **providers** (the people who give subscriptions). It handles settings only;
**no video ever passes through it.**

- Upstream IPTV panels: the provider's own subscriptions (Xtream Codes).
- **Customers**: who can watch, until when, on how many screens, and in which mode.
- **Codes**: a lifetime 6-character code for each customer.
- **Channel merging**: the same channel from several panels becomes one channel with several
  sources, in the provider's chosen order.
- **Movies and series merging**: one entry per title with *Source 1 · Source 2 · …*, matched by
  TMDB. See [Merging](GUIDE.md#merging-one-channel-one-movie-many-sources).
- **Line status**: whether each upstream line is working, expired, banned, has a wrong password,
  or has no screens left.
- **Nodes**: pairing, health, viewers, bandwidth, and a "refresh catalogue" action.
- **Alerts** through a Telegram bot.

### 3. Wameed Node: the stream proxy (optional)
A small Docker container the provider runs on their own machine or server. It lets **one
subscription serve many viewers**:

- It opens the upstream line once and shares it with everyone watching the same channel.
- It switches to another source automatically when a channel dies or stutters. On sports
  channels it switches only when the feed actually dies, so a match does not jump between
  providers.
- Live TV always takes priority over movies on a shared line.
- It speaks Xtream Codes, M3U and HDHomeRun, so other players work with it too.
- It keeps a copy of its settings and keeps serving if the Server is unreachable.
- It always connects **out** to the Server. Only its stream port has to be reachable from
  outside.
- It can be updated without interrupting viewers: the new version takes over new viewers while
  the old one finishes the streams already playing.

## Two ways to deliver: Direct mode and Node mode

Each customer is set to one of two modes. The provider chooses it per customer in the Server.

| | **Direct mode** | **Node mode** |
|---|---|---|
| Where the video comes from | Straight from the upstream panel to the app | Through the provider's Wameed Node |
| What the provider needs | Only a Wameed Server account | A Server account plus a machine running Wameed Node |
| Best for | Each customer has their **own** line(s) with enough connections | **One** line is shared by several viewers, such as a family with one subscription |
| Failover | The app switches between the customer's own lines | The node switches between all its sources |
| Ports, DNS, firewall | None | Inbound: the stream port (default 34343). Outbound: 443 to the Server, which home internet always allows. |

In both modes the customer simply types their code, and the app is told which mode applies.

## Types of users

| Who | What they use | What they can do |
|---|---|---|
| **Viewer** | Wameed Player | Watches. Signs in with a code and never creates anything. |
| **Provider (provider-admin)** | Wameed Server admin | Signs up by themselves, then manages their own panels, customers, codes, merges, nodes and alerts. Sees **only** their own customers. |
| **Platform owner** | Wameed Server (owner view) | Sees providers, nodes and overall health, and can suspend a provider. Never sees another provider's customers. |

**Which setup do I need?**
- **Every viewer has their own subscription:** use **Direct mode**. You only need a Server account;
  there is nothing to install.
- **One subscription for the whole family:** use **Node mode**. Run a Wameed Node, create one
  customer per person, and set each to *Via node*.

A line with 1 connection serves everyone while they watch the **same** channel. Watching
**different** channels at the same time needs one connection per channel.

## Privacy and safety

- Provider names are never shown to viewers, not in lists and not in error messages.
- Passwords for upstream panels and customer lines are stored encrypted, on the Server and on
  nodes.
- Codes cannot be read by providers in bulk, and guessing them is rate-limited.
- Wameed provides **no content**. Each provider is responsible for the subscriptions they use.
