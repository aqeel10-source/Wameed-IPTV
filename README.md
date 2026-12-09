<p align="center"><img src="screenshots/banner.png" alt="Wameed" width="640"></p>

# Wameed · وميض

**Everything you watch, in a flash.** Wameed is an IPTV player built for the TV first. It runs on
**Android TV, Google TV, NVIDIA Shield, Chromecast with Google TV and Android phones**, in
**Arabic and English**.

> Wameed is only a player. It does **not** provide, sell or host any channels, movies or series.
> You sign in with the service you already have.

**Download:** [wameed.stream/wameed-tv.apk](https://wameed.stream/wameed-tv.apk) ·
**Downloader code: `9814116`** · Install guide: [INSTALL.md](INSTALL.md)

---

## The Wameed platform

![Wameed architecture](screenshots/architecture.png)

| Part | What it is | Who uses it |
|---|---|---|
| **Wameed Player** | The TV and phone app shown below | Viewers |
| **Wameed Server** | Web admin: panels, customers, codes, channel and movie merging, line status, alerts. No video passes through it. | Providers |
| **Wameed Node** *(optional)* | A Docker stream proxy that shares one subscription with many viewers and switches sources automatically | Providers with shared lines |

**Two delivery modes**, chosen per customer:
- **Direct mode**: video goes straight from the provider's panel to the app. Nothing to host.
- **Node mode**: video goes through the provider's Wameed Node, so one line can serve a whole
  family.

**Three types of user**:
- **Viewers** watch, using only a code.
- **Providers** sign up themselves (a Telegram account is required) and manage only their own customers.
- **The platform owner** sees providers and health, never their customers.

📖 **[How it works](docs/HOW-IT-WORKS.md)** · **[Features and how-to](docs/GUIDE.md)** ·
**[Install guide](INSTALL.md)**

## Highlights (Wameed Player)

- **Sign in with a 6-character code** from your provider. There is nothing else to type with the
  remote. A server address with username and password (Xtream Codes), or an M3U link, also works.
- **Live TV** with channel groups and favourites. Switching channels is fast, and the app recovers
  by itself when a stream stalls.
- **Movies and series** with posters, plots, cast and ratings. Titles appear **in your language**
  (Arabic or English).
- **Search by any name:** Arabic, English or the original title.
- **Choose a source** when a title is available more than once (*Source 1 · Source 2 · …*). Each
  source shows its quality (4K / FHD / HD) and whether it has Arabic subtitles or Arabic audio.
  This works for movies and for series.
- **Continue watching**, watched marks, next-episode autoplay, and audio and subtitle selection.
- Built for the **remote control**, with D-pad focus everywhere, and a full **right-to-left** layout
  in Arabic.
- **Automatic updates** inside the app.

## Screenshots

| Home | Live TV |
|---|---|
| ![Home](screenshots/01-home.jpg) | ![Live TV](screenshots/02-live-tv.jpg) |
| **Movies** | **Choose a source (movie)** |
| ![Movies](screenshots/03-movies.jpg) | ![Movie sources](screenshots/04-movie-sources.jpg) |
| **Series** | **Choose a source (series)** |
| ![Series](screenshots/05-series.jpg) | ![Series sources](screenshots/06-series-sources.jpg) |

## Requirements

- One of these devices:
  - Android TV or Google TV 7.0 or newer, such as NVIDIA Shield, Chromecast with Google TV, Mi Box,
    or a TV with Google TV;
  - an Android phone or tablet with Android 7.0 or newer.
- An IPTV subscription from your provider: a Wameed code, or Xtream Codes or M3U details.

## Privacy

Your sign-in details stay on the device, encrypted. Wameed never shows them or exports them.
Movie and series details come from [TMDB](https://www.themoviedb.org/). This product uses the TMDB
API but is not endorsed or certified by TMDB.

---

<sub>This repository is the public page for Wameed: screenshots and the install guide. New releases
are published at wameed.stream.</sub>
