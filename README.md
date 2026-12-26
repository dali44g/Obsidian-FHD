# Obsidian FHD: a modern 1080p skin for enigma2 (OpenPLi, OpenATV and other images)

A dark "Obsidian Telemetry" skin: OLED-black canvas, electric-cyan and RF-amber accents, Inter for text and
JetBrains Mono for technical data. It is built on the structure of
PLi-FullNightHD, the reference Full HD skin maintained by OpenPLi, so all of its ~480 screen and
plugin definitions use widget names that the OpenPLi code expects.

- **Resolution:** 1920×1080 (the box must support Full HD skins)
- **Fonts:** Inter, JetBrains Mono and Noto Kufi Arabic (for Arabic text) ship inside the skin (SIL OFL licence).
- **Weather (optional):** with the OAWeather plugin installed, the infobar shows the current
  weather in the top-left corner and the OAWeather screens use the Obsidian style. Without the
  plugin, nothing changes.

## Screenshots

Captured on a Vu+ Solo2 with OpenATV 7.6 (on-screen layer only, over a neutral background).

| Infobar | Channel list |
|---|---|
| ![Infobar](docs/screenshots/infobar.png) | ![Channel list](docs/screenshots/channel-list.png) |
| **Main menu** | **Setup menu** |
| ![Main menu](docs/screenshots/main-menu.png) | ![Setup menu](docs/screenshots/setup-menu.png) |
| **Settings** | **EPG grid** |
| ![Settings](docs/screenshots/settings.png) | ![EPG grid](docs/screenshots/epg-grid.jpg) |
| **Event view** | **Message box** |
| ![Event view](docs/screenshots/event-view.png) | ![Message box](docs/screenshots/message-box.png) |
| **Install plugins** | **Volume** |
| ![Install plugins](docs/screenshots/install-plugins.jpg) | ![Volume](docs/screenshots/volume.png) |

### New in 1.5

Captured on a Vu+ Solo2 with OpenATV 8.0.1, over live TV.

| Infobar (Halo) | Channel list (Floating) |
|---|---|
| ![Infobar Halo](docs/screenshots/infobar-halo.jpg) | ![Floating channel list](docs/screenshots/channel-list-floating.jpg) |
| **Obsidian Apps** | **Main menu with dashboard** |
| ![Obsidian Apps](docs/screenshots/obsidian-apps.jpg) | ![Main menu](docs/screenshots/menu-dashboard.jpg) |
| **Floating submenu** | **Weather** |
| ![Floating submenu](docs/screenshots/menu-submenu.jpg) | ![Weather](docs/screenshots/weather.jpg) |
| **Quick menu** | **Plugin browser** |
| ![Quick menu](docs/screenshots/quick-menu.jpg) | ![Plugin browser](docs/screenshots/plugin-browser.jpg) |

### New in 1.8.3

- **Flare on OpenViX, OpenBH and OpenPLi:** the keys move through the channel list and the guide again.
- **Flare on OpenViX:** the guide of all channels on a time line, and the plugin page with logos.
- **Dock:** its own Flare look, smoked glass and warm light.
- **Flare infobar:** the film rating as five stars, next to the poster.

### New in 1.8.2

| Main menu (Flare) | Channel list (Flare Mini TV) |
|---|---|
| ![Flare main menu](docs/screenshots/flare-menu.jpg) | ![Flare channel list](docs/screenshots/flare-channel-list.jpg) |
| **Infobar (Flare)** | **Plugin logos** |
| ![Flare infobar](docs/screenshots/flare-infobar.jpg) | ![Plugin logos](docs/screenshots/plugin-logos.jpg) |

Preview pictures with example programmes.

- **Flare style pack:** dark smoked glass and warm light for the menus, settings, channel list, guide, timers, plugin
  pages, messages, infobar and volume. Two channel lists: Mini TV, or Live TV behind the list. Install it from
  Menu > Obsidian Apps > Styles.
- **Plugin logos (new free app):** 124 HQ logos for the plugin page and the main menu of the Flare style. Install it from
  Menu > Obsidian Apps. [Guide](https://dali44g.github.io/Obsidian-FHD/#app-logos).
- **Slate:** a fifth colour, Crystal Black, and a quality badge that shows SD, HD, FHD or 4K.
- **Posters 1.2.0:** the poster of the next programme is fetched in advance; in the Flare infobar it takes the place of
  the channel logo.
- Lite size for the Halo and Glass infobars, and a TV picture with a progress bar on the software update page.

### New in 1.8.1

![Slate style](docs/screenshots/slate-banner.jpg)

Captured on a Vu+ Solo2 with OpenATV 8.0.1, over live TV.

| Main menu (Slate) | Channel list (Slate) |
|---|---|
| ![Slate main menu](docs/screenshots/slate-menu.jpg) | ![Slate channel list](docs/screenshots/slate-channel-list.jpg) |
| **Infobar (Slate)** | **Dock with the Live Subtitles card** |
| ![Slate infobar](docs/screenshots/slate-infobar.jpg) | ![Dock](docs/screenshots/dock-slate.jpg) |

**Posters 1.1.0:** film backdrop in the Floating channel list.

![Floating channel list with a film backdrop](docs/screenshots/floating-backdrop.jpg)

- **Slate style pack:** a calm dark look with big cards for the menus, settings, channel list and infobar, in 4
  colours (Terracotta, Ice, Amber, Jade). Main menu as a card row or a sidebar over live TV; channel list as Mini TV,
  Open or Cards. Install it from Menu > Obsidian Apps > Styles.
- **Live Subtitles 1.1.0 (beta):** 25 languages, spoken and as subtitles; a new PC translator (version 3) runs them all
  at home, with a one-line setup for Windows, Mac and Linux.
  [Guide and PC setup](https://dali44g.github.io/Obsidian-FHD/#app-subtitles).
- **Posters 1.1.0:** film backdrops in the Floating and Slate channel lists (off by default). **Dock 1.1.0:** Slate
  theme and a subtitle Offset row.

### New in 1.8

![Live Subtitles](docs/screenshots/live-subtitles.jpg)

![Stream](docs/screenshots/stream-banner.jpg)

- **Live Subtitles (free app, beta):** subtitles for channels that have none, made from the channel's speech, in its
  own language or translated into yours. Runs on your own PC (Docker, everything stays at home) or with a free Groq
  key (cloud). Synced mode holds the picture a few seconds so the words match the lips.
  [Guide and PC setup](https://dali44g.github.io/Obsidian-FHD/#app-subtitles).
- **Stream (free app, beta):** turns the receiver into an Xtream Codes server for your home: watch its channels on a
  phone, tablet or another TV in an IPTV app (TiviMate, IPTV Smarters, VLC...), with an Xtream Codes login or an M3U
  link. One device at a time, home network only, off until you turn it on.
  [Guide](https://dali44g.github.io/Obsidian-FHD/#app-stream).
- **New website** with a guide for each app in English, French and Arabic:
  [dali44g.github.io/Obsidian-FHD](https://dali44g.github.io/Obsidian-FHD/). On the receiver, the HELP key on an app
  page shows a QR code that opens its guide on your phone.
- Install the apps from Menu → **Obsidian Apps**. Full list of changes: [CHANGELOG.md](CHANGELOG.md).

### New in 1.7

![Matchday style pack](docs/screenshots/matchday.jpg)

![Scan & Send: Obsidian Cast, Posters and Mawaqit from your phone](docs/screenshots/scan-and-send.jpg)

- **Matchday style pack (free download):** sports TV graphics for the menus, settings, channel list and infobar,
  with live receiver stats. Get it from Menu → **Obsidian Apps** → **Styles**.
- **Obsidian Cast (free add-on):** send a photo from your phone to the TV by scanning a code. OK shows it full
  screen, Green saves it to your USB or HDD drive. Home network only; nothing is kept on the flash.
- **Obsidian Posters (free add-on):** a film or series poster, rating and short plot with the infobar. It needs your
  own free TMDB key, entered from your phone with a QR code.
- **Mawaqit:** sign in and choose your mosque from your phone with a QR code.

### New in 1.6

Captured on a Vu+ Solo2 with OpenATV 8.0.1, over live TV.

| Edge main menu with dashboard | Edge channel list |
|---|---|
| ![Edge main menu](docs/screenshots/edge-menu.jpg) | ![Edge channel list](docs/screenshots/edge-channel-list.jpg) |

- **Edge style (free download):** a new look for the main menu, submenus, settings and the channel list, with a
  hardware dashboard (memory, CPU and temperature rings, storage, network chart) and an information card for the
  selected channel. Get it from Menu → **Obsidian Apps** → **Styles** → **Edge** → Download. Menus and the channel
  list can each use Classic, Floating or Edge; Edge is removed again in one step.
- **More style packs (free downloads):** Nova, K7 and, new in 1.6.3, Synthwave (neon 80s menus, settings,
  channel list and infobar). Mix menus, channel list and infobar from different styles in Menu → **Obsidian Apps** →
  **Styles** → **Customise**.
- **Obsidian Mawaqit (free add-on):** prayer times of your mosque from mawaqit.net, with a full-screen prayer
  screen, the day's prayers beside the infobar, a next-prayer tab, a reminder before the adhan and adhan and iqama
  alerts over live TV (English, French, Arabic). Install it from Menu → **Obsidian Apps** → **Mawaqit**.
  It needs a free mawaqit.net account: the password is used once to get an access token and is never stored; only
  the timetable of the chosen mosque is downloaded (about once a week).
- Downloads from Obsidian Apps come from this repository's GitHub Releases; add-ons are installed only when their
  size and checksum match the published catalogue.

## Floating menu (new in 1.4, optional)

A second menu style: floating cards over live TV, with a live dashboard next to the main menu
(temperature, CPU load, fan, uptime, RAM, flash and disks with their model, network speed and an
online badge). Texts follow the receiver language (English, French, Arabic).

**Turn it on:** Menu → **Obsidian Apps** → **Floating menu** → GREEN (Turn on), then restart the GUI when asked.
Turn it off there to go back. The classic menus stay the default. The **Floating channel list** is switched on the
same way, and **Weather** and **Bitrate** can be hidden there too.

| Main menu | Submenu |
|---|---|
| ![Floating main menu](docs/screenshots/floating-menu.png) | ![Floating submenu](docs/screenshots/floating-submenu.png) |

- The dashboard values come from two small converters installed with the package
  (`ObsidianSysInfo`, `ObsidianMenuTitle`). They read local system files every 10 seconds, only
  while the menu is open.
- **Online badge:** to check the internet connection, the receiver opens a short connection to a
  public DNS server (1.1.1.1 or 8.8.8.8, port 53) at most once a minute, only while the menu is
  open. Nothing is sent and no data is collected.
- **Update check:** while the Floating main menu or Obsidian Apps is open, the receiver reads
  one small file from this repository (`release/version.txt`) at most every 6 hours. When a newer
  version exists, the menu footer says so and **About & update** in Obsidian Apps
  installs it with the same command as Option A below.

## Install

### Option A: one command on the receiver (recommended)
Open an SSH or telnet session to the receiver and run:
```sh
wget -qO- https://raw.githubusercontent.com/dali44g/Obsidian-FHD/main/install.sh | sh
```
Run the same command again to update. Then select **Obsidian-FHD** in the skin settings.

### Option B: install the package by hand
Download `release/enigma2-plugin-skins-obsidian-fhd_all.ipk` from this repository, copy it to
`/tmp` on the receiver and run `opkg install /tmp/enigma2-plugin-skins-obsidian-fhd_all.ipk`.
The style packs (`enigma2-plugin-skins-obsidian-fhd-edge_all.ipk`, `-nova_all.ipk`, `-k7_all.ipk`,
`-synthwave_all.ipk`, `-matchday_all.ipk`, `-slate_all.ipk`, `-flare_all.ipk`), the logos for the Flare style
(`-pluginlogos_all.ipk`) and the add-ons (`enigma2-plugin-extensions-obsidian-mawaqit_all.ipk`, `-posters_all.ipk`,
`-cast_all.ipk`, `-dock_all.ipk`, `-stream_all.ipk`, `-subtitles_all.ipk`) are optional and installed the same way,
after the skin.

If something goes wrong, OpenPLi falls back to its default skin automatically.

## Notes
- Rounded corners use the `cornerRadius` attributes from recent OpenPLi releases. On older
  images enigma2 ignores them and draws square corners, so nothing breaks.
- If a screen looks wrong on your box, the GUI log has the details:
  `grep -i skin /home/root/logs/*.log` or run `init 4; enigma2` over SSH.

## Credits
Derived from PLi-FullNightHD by littlesat / OpenPLi (based on Magic_HD_Shadow_MiniTV by Vali),
which is freeware. The original credit line is kept in the skin as its licence requires.

## Licence
CC BY-NC-SA 4.0, see `LICENSE` (credits for PLi-FullNightHD and the fonts are listed there).
