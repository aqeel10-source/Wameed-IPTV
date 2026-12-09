# How Wameed works

Wameed is made of three parts: the **Wameed Player** (the app), the **Wameed Server** and the
**Wameed Node**. Viewers only ever see the Player. The provider who gives them their subscription
manages everything from the Server, and only some providers run a Node.

```mermaid
flowchart LR
    subgraph Direct mode
      P1[IPTV panel] -- video --> A1[Wameed Player]
    end
    subgraph Node mode
      P2[IPTV panel] -- video --> N[Wameed Node]
      N -- video --> A2[Wameed Player]
      N -- video --> A3[Wameed Player]
    end
    S[(Wameed Server)] -. settings only, no video .-> A1
    S -. settings only, no video .-> N
    S -. settings only, no video .-> A2
```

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
  TMDB.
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
| Ports, DNS, firewall | None | One stream port open (default 34343) |

In both modes the customer simply types their code, and the app is told which mode applies.

## Types of users

| Who | What they use | What they can do |
|---|---|---|
| **Viewer** | Wameed Player | Watches. Signs in with a code and never creates anything. |
| **Provider (provider-admin)** | Wameed Server admin | Signs up by themselves, then manages their own panels, customers, codes, merges, nodes and alerts. Sees **only** their own customers. |
| **Platform owner** | Wameed Server (owner view) | Sees providers, nodes and overall health, and can suspend a provider. Never sees another provider's customers. |

Anyone can be a provider for their own family: sign up, add your subscription, create a customer
for each family member, and send each one their code.

## Privacy and safety

- Provider names are never shown to viewers, not in lists and not in error messages.
- Passwords for upstream panels and customer lines are stored encrypted, on the Server and on
  nodes.
- Codes cannot be read by providers in bulk, and guessing them is rate-limited.
- Wameed provides **no content**. Each provider is responsible for the subscriptions they use.
