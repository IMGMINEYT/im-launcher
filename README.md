# IM Launcher

IM Launcher is an Android launcher for **Minecraft Bedrock Edition**. It puts everything a Bedrock player needs one tap away from the game: a single START button, a floating ball that opens an addon library on top of Minecraft, a download manager, a live stream chat bridge, and a small arcade for the minutes in between.

It is a single APK, made and maintained by [IMGMINE](https://www.youtube.com/@imgmine). This repository is its documentation. It does not contain the app, a download link, or any build of it.

---

## Contents

- [What it does](#what-it-does)
- [Screenshots](#screenshots)
- [Features in detail](#features-in-detail)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Permissions and why each one is needed](#permissions-and-why-each-one-is-needed)
- [Privacy](#privacy)
- [FAQ](#faq)
- [Licence and legal note](#licence-and-legal-note)

---

## What it does

| Area | What you get |
| --- | --- |
| Starting the game | One START button, a click sound, and an optional "Direct open Minecraft" mode that returns you to the session you were already in instead of a fresh launch |
| Inside the game | A draggable floating ball that opens a small window on top of Minecraft: addon library, search, downloads, scanner, commands, seeds, servers, news, developer tools |
| Content | IMGMINE's own addon database plus public Bedrock catalogues (MCPEDL, 9Minecraft, Laby for skins, WiseHosting for seeds) |
| Downloads | A download manager with parallel downloads, pause and resume, speed and remaining time, history, storage view and an offline library |
| Live streaming | A bridge that reads YouTube, Kick or Twitch live chat and shows it inside Minecraft through a companion addon, with a superchat detector and chat commands |
| Extras | Three built in games, five themes, twenty languages, a command reference, a coordinate calculator, notifications, and backup and restore |

---

## Screenshots

All screens below were captured from the released app, running on a clean Android device.

Because that device had no Minecraft installed, IM Launcher opened in its reduced state: the floating ball, the small window and the addon browser only appear while Minecraft is running, so those screens are not in this gallery. Nothing here is a mock-up or a redraw. Screens that could not be captured are described in text in the next section and left out rather than staged.

### First launch: permissions explained before anything is asked

<img src="screenshots/01-permissions.jpg" width="300" alt="IM Launcher permission explainer screen">

IM Launcher explains each permission in plain words before Android asks for it. Every permission can be skipped, and the app still opens with only the matching feature switched off.

### First launch: language

<img src="screenshots/02-language-top.jpg" width="300" alt="Language picker, top of the list"> <img src="screenshots/03-language-list.jpg" width="300" alt="Language picker, rest of the list">

Twenty languages, with Hinglish instead of Hindi. The choice applies to the whole app, including the games and the settings screens.

### The main screen

<img src="screenshots/04-main-screen.jpg" width="300" alt="IM Launcher main screen">

The main screen is deliberately plain: the logo, SETTINGS, the START button, the legal disclaimer, and the Stream Chat panel. Everything that belongs to a running game lives in the floating window instead.

When Minecraft is missing, START says so instead of failing silently:

<img src="screenshots/06-minecraft-not-installed.jpg" width="300" alt="Minecraft is not installed popup">

### Stream Chat

<img src="screenshots/05-stream-chat.jpg" width="300" alt="Stream Chat panel expanded">

The Stream Chat panel opens under its button. It installs the companion chat addon, starts and stops the bridge, switches between panel, bubble and chat display modes, chooses the platform (YouTube, Kick, Twitch), and takes a YouTube live URL or handle.

---

## Features in detail

### Start and session resume

START opens Minecraft Bedrock. With **Direct open Minecraft** switched on in Settings, IM Launcher returns you to the game session you already had open rather than starting a new one, so an accidental return to the launcher does not cost you your world.

### The floating ball and the small window

While Minecraft is running, a small draggable ball floats over the game. Tapping it opens a compact window on top of Minecraft:

- addon list with banner image, name and a short description
- search that tolerates typos
- category buttons (ALL, ADDONS, WORLDS, TEXTURES, SKINS, SEEDS, COMMANDS, SERVERS, NEWS, DEVELOPER)
- a download button and a "?" button for the full description
- a download manager button and a device scanner button
- three quick taps on the launcher name expand the same window to fill the screen, with the layout re-flowed for the taller space

The window is small on purpose: while it is open, touches go to the window and not to the game behind it, and there is no dark overlay dimming Minecraft. The ball disappears when Minecraft is closed or swiped away.

### Addon library and sources

IM Launcher reads IMGMINE's own addon database and several public Bedrock catalogues:

| Source | What it is used for |
| --- | --- |
| IMGMINE database | IMGMINE's own addons and packs, uploaded through the IMGMINE bot |
| MCPEDL | addons, worlds, textures, skins, with Latest and Popular views in ALL |
| 9Minecraft | Bedrock mods and addons |
| Laby | single skin search |
| WiseHosting | Bedrock seeds, with a COPY SEED button |

The list scrolls endlessly, images load with their own progress indicator, a missing image shows a placeholder with a retry, and tapping an image opens it full screen with a close button. Where a catalogue publishes several versions of a file, the app picks the one matching the Minecraft version installed on the phone and marks unsupported entries.

### Download manager

A separate screen for downloads, reachable from the main window:

- three downloads at a time, each with progress, speed, and time remaining
- pause, resume, cancel, retry
- downloads continue in the background
- automatic retry when a connection drops
- history, storage use, and an offline library
- install, share or delete a finished file

### Device scanner

"Scan device stuff" walks the folders Android gives the app access to and lists every `.mcaddon`, `.mcpack`, `.mcworld`, `.mctemplate` and `.mcfunction` file it finds, with its icon, name and size, and installs it with one tap. It is meant for files that arrived through WhatsApp, a browser download or a file manager.

### Commands and the coordinate calculator

A built in Bedrock command reference: over a thousand commands, a Daily Use section of the most common ones, a searchable list, and a COPY button for each. The coordinate calculator converts between Overworld and Nether coordinates, measures distance, and keeps saved waypoints.

### Seeds, servers and news

- **Seeds**: Bedrock seeds with an image and a short description, subcategories such as villages, mountains and islands, a COPY SEED button, and the full description behind "?".
- **Servers**: Bedrock servers with icon, name, live player count and an online indicator.
- **News**: Minecraft news from public sources, newest first, with images and descriptions.

### Developer tools

A set of Bedrock resource tools built into the app with its own interface, so the user never sees a website: the tools take the input, generate the pack, and the result installs into Minecraft. Bedrock only; there is nothing for Java Edition.

### Stream chat bridge

The bridge connects the app to a live stream's chat and pushes it into Minecraft through the companion addon:

- YouTube (including a phone-local mode that needs no API key), Kick and Twitch
- display as a panel, as floating bubbles, or as plain chat
- blocked words and blocked users
- superchat detection, with an optional minimum amount
- chat commands: the stream's chat can trigger in-game actions through the addon, with a configurable gap between commands
- a one-time connection report that shows why a connection was rejected

The companion addon is installed from the app itself with INSTALL CHAT ADDON, and the panel shows whether the addon in the running world is the right version.

### Games

Three small offline games behind one controller button, with a shared score bar:

- **Block Merge 1000**: a Minecraft styled drag and merge puzzle with a thousand items, merge animations and sounds per theme, power items (Chest, Dynamite, Diamond Pickaxe, Ender Pearl, Golden Apple) and a high score
- **Endless Runner**: a miner running through five biomes with animated Minecraft mobs and obstacles as enemies
- **Challenge Spin**: one SPIN button with a set of spin animations and over a thousand short challenges

CHANGE GAME switches between them with a short hold and a loading animation. The app always opens on Block Merge, and a game resumes where it was left.

### Themes

Five themes, each with its own background, buttons, switches, logo, loading animation, press animation and sound: Dark, White, Liquid Glass, Fun and Retro. Rounded panels can be switched on or off, and a theme can be unlocked for a timed period instead of bought.

### Language

Twenty languages, chosen on first launch or later in Settings: English, Hinglish, Spanish, French, German, Portuguese, Italian, Russian, Turkish, Indonesian, Japanese, Korean, Chinese (Simplified), Vietnamese, Polish, Dutch, Thai, Bengali, Ukrainian and Swedish. Addon names and scraped content stay in their original language.

### Notifications

Up to ten notifications a day between 9 AM and 9 PM, mixed between new addons, tips, friend activity and download problems, plus a daily reminder. Notifications are part of the app rather than an optional extra; individual kinds can be switched off in Settings.

### Backup and restore

An automatic daily backup of the app's own data, with a manual RESTORE. A passphrase can be set under Advanced for a manual backup. Nothing is uploaded anywhere; backups stay on the phone.

### Updates

When a new version is published, the app shows an update screen with the version, what changed and a DOWNLOAD button, and it keeps showing it until the update is installed. Installing over the old app keeps the user's data.

### Sponsor slot

IM Launcher has no third party ad network inside it. Instead the app can show a short sponsor slot before Minecraft opens:

- an image or banner, held for ten seconds, with a small circular countdown in the corner that turns into a close button when the countdown ends
- a video of up to fifteen seconds, not skippable, which plays through and then opens the game
- muted by default, and tapping the image or video opens the sponsor's link
- only shown when a slot is due; every failure (no slot, offline, expired, wrong file) falls back to a plain START with no delay

The slot is delivered inside the app's signed configuration, so it cannot be swapped for something else without breaking the signature the app already checks.

### Settings

Settings holds the theme, the language, permissions, notifications, backup and restore, the legal centre (privacy policy, terms, licences and the rest), the version and update check, the Direct open Minecraft switch, and a code box for time limited unlocks.

---

## How it works

IM Launcher is a native Android app written in Java. It is a client, not a store: it holds no addon files of its own and reads the catalogues it shows, then hands the download to Android's installer.

- **Content** comes from IMGMINE's database and from public Bedrock catalogues. Nothing is mirrored or re-hosted.
- **The floating window** is an Android overlay service. That is why the app asks for "display over other apps": it is the only way to draw on top of a running game.
- **The stream bridge** talks to the companion addon inside Minecraft over a local connection, so chat never leaves the phone except to the platform it came from.
- **The sponsor slot and the legal pages** are delivered in a signed configuration. The app checks the signature before using any of it, and falls back to normal behaviour if anything is wrong.
- **The app has no user account.** There is nothing to sign up for and no IMGMINE login.

---

## Requirements

- Android 5.0 (API 21) or newer
- Minecraft Bedrock Edition installed from Google Play
- Around 5 MB of storage for the app itself
- An internet connection for browsing, downloads, news and the update check. The games, the command reference and the coordinate calculator work offline

---

## Permissions and why each one is needed

| Permission | Why the app asks for it | What happens if you say no |
| --- | --- | --- |
| Display over other apps | Draws the floating ball and the small window on top of Minecraft | The game still opens normally; the floating window is unavailable |
| All files access | Lets the scanner and the installer read and write Minecraft's own folders, and import packs you downloaded elsewhere | Downloads and imports are limited to the folders Android gives the app by default |
| Notifications | Download progress, update notices and the daily reminder | The app works; you get no notices |
| Install unknown apps | Lets the update screen hand the downloaded update to Android's installer | Updates have to be installed by hand from a file manager |
| Internet | Catalogues, images, downloads, news, update check and the stream bridge | Only the offline features work |

The app asks for all of them on one screen at first launch, explains each in plain words, and never blocks you from using the app if you decline.

---

## Privacy

- No account, no sign in, no IMGMINE profile is required to use the app.
- Files on the phone are only read when the scanner or an import runs, and nothing is uploaded unless a button is pressed for it.
- Downloads and installed packs stay on the phone.
- The stream bridge sends chat only to and from the platform you connected.
- The app's own data (settings, history, high scores) stays on the device and is included in the backup file if you make one.

---

## FAQ

**Is IM Launcher an official Minecraft app?**
No. IM Launcher is an unofficial companion app made by IMGMINE. It is not affiliated with, endorsed by, or associated with Mojang Studios, Microsoft or Minecraft.

**Do I need Minecraft to use it?**
For the launcher's main job, yes. Without Minecraft installed the app opens in a reduced state: START tells you Minecraft is missing, and the floating window, addon browser and downloads stay off. The games, the command reference and the coordinate calculator still work.

**Does it work with Java Edition?**
No. It is built for Bedrock Edition on Android only.

**Why does it want access to all files?**
Because Minecraft keeps its worlds, packs and addons in shared storage, and the scanner and installer have to read and write there. Android shows this as "All files access". The app does not upload your files.

**Where do the addons come from?**
From IMGMINE's own database and from public Bedrock catalogues. IM Launcher does not re-host other people's files; it links to the source and lets Android do the download.

**Does it have ads?**
It has no third party ad network. A sponsor slot can be shown before the game starts, and it is skipped entirely if anything is wrong with it.

**Will my worlds or packs be touched by an update?**
No. Updates install over the old app and keep its data, and IM Launcher never modifies a world on its own.

**Which Android versions are supported?**
Android 5.0 and newer, on phones. The layout is built for phone screens in portrait and landscape.

---

## Licence and legal note

IM Launcher is proprietary software made by IMGMINE. This repository contains documentation and screenshots only. It does not contain the application, a build of it, a download link, or any release.

The text and screenshots in this repository are © IMGMINE. You may quote short parts with a link back to this repository. You may not republish the whole of it, or present the app as your own work.

Minecraft is a trademark of Mojang Studios. IM Launcher is an unofficial app and is not affiliated with, endorsed by, or associated with Mojang Studios, Microsoft or Minecraft.
