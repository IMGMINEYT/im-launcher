# IM Launcher

IM Launcher is an Android launcher for **Bedrock Edition**. It puts the things a Bedrock player needs one tap away from the game: one START button, a floating ball that opens an addon library on top of the game, a download manager, a live stream chat bridge, and a small arcade for the minutes in between.

It is a single APK made and maintained by [IMGMINE](https://www.youtube.com/@imgmine). This repository is its documentation. It does not contain the app, a build of it, or a download link.

---

## Contents

- [At a glance](#at-a-glance)
- [Screenshots](#screenshots)
- [Design](#design)
- [Features in detail](#features-in-detail)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Permissions and why each one is needed](#permissions-and-why-each-one-is-needed)
- [Privacy](#privacy)
- [FAQ](#faq)
- [Version history](#version-history)
- [Known issues](#known-issues)
- [How these screenshots were made](#how-these-screenshots-were-made)
- [Licence and legal note](#licence-and-legal-note)

---

## At a glance

| | |
| --- | --- |
| What it is | An unofficial companion launcher for Bedrock Edition on Android |
| Platform | Android 5.0 and newer, phones, portrait and landscape |
| Size | Around 4.4 MB for the app itself |
| Written in | Java, native Android |
| Account | None. No sign up, no login, no profile |
| Content | IMGMINE's own addon database plus public Bedrock catalogues |
| Ads | No third party ad network in this build. One optional sponsor slot before the game starts |
| Cost | Free |

### What you get

| Area | What it does |
| --- | --- |
| Starting the game | One START button, and an optional mode that returns you to the session you already had open |
| Inside the game | A draggable ball that opens a small window over the game: addon library, search, downloads, scanner, commands, seeds, servers, news, developer tools |
| Content | IMGMINE's database and public catalogues (MCPEDL, 9Minecraft, Laby for skins, WiseHosting for seeds) |
| Downloads | A download manager with parallel downloads, pause and resume, speed, remaining time, history, storage view, offline library |
| Live streaming | A bridge that reads YouTube, Kick or Twitch live chat and shows it inside the game through a companion addon, with a superchat detector and chat commands |
| Extras | Three offline games, five themes, twenty languages, a command reference, a coordinate calculator, notifications, backup and restore, an update screen |

---

## Screenshots

Everything below is a real capture of the app running on a clean Android device. The gallery is honest about its limits: that device had **no game installed**, and IM Launcher deliberately runs in a reduced state without it. The floating ball, the small window, the addon browser, the download manager and the games only exist on top of a running game, so they are not in this gallery. Nothing here is a mock-up, a redraw or a staged screen. The screens that could not be captured are described in text further down.

The captures were taken from build 68, the version this documentation describes, on a 720 x 1616 Android device, with the app's default Retro theme and English language.

### First launch: permissions, explained before anything is asked

<img src="images/2-permissions.jpg" width="300" alt="IM Launcher permission explainer screen">

The first screen is not an Android dialog. IM Launcher explains, in its own words, what it needs and why: display over other apps for the floating ball, all files access for the scanner and imports, notifications for download progress and invitations. Two buttons: CONTINUE walks you through them, SKIP FOR NOW moves on and leaves each feature switched off until you grant it. The note at the bottom says the same screen lives in Settings, so nothing is a one-time decision.

<img src="images/14-zoom-permission-cards.jpg" width="600" alt="Zoomed: the permission cards on the explainer screen">

Each permission gets a card with its name and a plain sentence about the feature it unlocks. No permission is a wall: refusing one only switches its feature off.

### First launch: language

<img src="images/3-language-top.jpg" width="300" alt="Language picker, top of the list"> <img src="images/4-language-bottom.jpg" width="300" alt="Language picker, bottom of the list">

Twenty languages, with Hinglish (Hindi written in English letters) instead of Hindi, because that is how the audience actually types. Each row shows the language in its own script and in English, so a wrong pick is easy to spot. The choice applies to the whole app, games and settings included.

<img src="images/15-zoom-language-rows.jpg" width="600" alt="Zoomed: language rows showing native and English names">

### The main screen

<img src="images/5-main-screen.jpg" width="300" alt="IM Launcher main screen">

The main screen is deliberately plain, and that is a design decision, not an unfinished one. Everything that belongs to a running game lives in the floating window instead, so this screen only carries the logo, SETTINGS, the START button, the legal disclaimer and the Stream Chat panel. The logo row is also a help target, and the whole top bar keeps the same height on every phone.

<img src="images/16-zoom-settings-row.jpg" width="600" alt="Zoomed: logo and SETTINGS button in the top bar">

<img src="images/17-zoom-start-button.jpg" width="600" alt="Zoomed: the START button and its label">

<img src="images/18-zoom-disclaimer.jpg" width="600" alt="Zoomed: the unofficial app disclaimer">

When the game is missing, START says so instead of failing silently:

<img src="images/6-start-no-minecraft.jpg" width="300" alt="Game not installed message with an OK button">

<img src="images/19-zoom-minecraft-missing.jpg" width="600" alt="Zoomed: the game is not installed message">

### Stream Chat

The Stream Chat panel is the largest piece of UI on the main screen, so it gets its own walkthrough. It opens under its button and holds the whole bridge: the companion addon installer, the bridge switch, the three display modes, the platform switches, and a section per platform.

<img src="images/7-stream-chat-panel.jpg" width="300" alt="Stream Chat panel open, phone local YouTube mode">

<img src="images/20-zoom-bridge-controls.jpg" width="600" alt="Zoomed: bridge status line and START BRIDGE">

<img src="images/21-zoom-display-modes.jpg" width="600" alt="Zoomed: PANEL, BUBBLE and CHAT display modes">

The display mode row is three large buttons, not a dropdown: PANEL, BUBBLE and CHAT, each with its own icon and each independently switchable. The green bar above them is the master chat switch, and it says out loud how to turn it off (swipe left) so the gesture is discoverable.

<img src="images/22-zoom-platform-row.jpg" width="600" alt="Zoomed: YouTube, Kick and Twitch platform switches">

<img src="images/9-stream-chat-platforms.jpg" width="300" alt="Stream Chat panel, platform row and Kick section">

<img src="images/10-stream-chat-kick.jpg" width="300" alt="Stream Chat panel with Kick switched on">

<img src="images/23-zoom-kick-connect.jpg" width="600" alt="Zoomed: Kick channel field and the swipe to connect control">

<img src="images/8-stream-chat-api-mode.jpg" width="300" alt="Stream Chat panel with SOURCE OPTIONS open showing the API fields">

<img src="images/24-zoom-source-options.jpg" width="600" alt="Zoomed: SOURCE OPTIONS with the API mode fields">

SOURCE OPTIONS switches a platform between the phone-local reader (no API key, nothing to configure) and the API mode, which asks for a live URL and a key. The panel explains the trade-off in one line instead of a paragraph.

<img src="images/13-stream-chat-scroll.jpg" width="300" alt="Stream Chat panel scrolled to the Kick section">

<img src="images/11-stream-chat-addons.jpg" width="300" alt="Stream Chat panel with ADDITIONS open showing bubble and addon controls">

<img src="images/25-zoom-addon-controls.jpg" width="600" alt="Zoomed: bubble and addon controls">

<img src="images/12-stream-chat-commands.jpg" width="300" alt="Stream Chat panel with COMMAND SETTINGS open">

<img src="images/26-zoom-command-controls.jpg" width="600" alt="Zoomed: command settings, chat commands switch and command interval">

---

## Design

IM Launcher is built for one hand on a small screen, with a game waiting behind it. That single constraint drives most of the visual decisions.

### Themes

Five themes ship in the app: **Dark**, **White**, **Liquid Glass**, **Fun** and **Retro**. A theme is not a colour swap. Each one carries its own background, buttons, switches, logo treatment, loading animation, press animation and sound. The screenshots in this repository were taken on Retro, the default, which is why the type is a pixel font and the panels have hard edges and thick outlines.

Every UI change has to be checked against all five themes. A control that reads well on Dark can disappear on White, and a slider that looks right on Liquid Glass can look unfinished on Retro. The rule the app follows is that a new control gets per-theme styling before it ships, and that symbols may change shape or shade between themes but must stay recognisable.

### Type and contrast

Headings are bold and name the block under them (THEME, FLOATING BALL, the game section), on every screen and in both dark and light themes. Body text stays small and quiet. Explanations are not printed next to every button: a description appears when you tap the heading it belongs to. This is a deliberate correction to the usual "helpful" clutter, which on a phone eats the space the content needs.

One thing worth knowing if you are reading the screenshots closely: on the Retro theme the START label sits low-contrast on the green button. It is legible on a phone in daylight, but it is the weakest piece of contrast in the app and it is listed under [Known issues](#known-issues).

### Controls

- **Sliders, not tap switches**, for anything with a range. Rounded bar, arrow handle, and the same colour language everywhere: left or off is red, right or on is green.
- **Big primary actions.** START, START BRIDGE and the display mode buttons are full width. Secondary controls are visibly smaller so they do not compete.
- **Nothing overflows.** Panels are checked at the smallest supported height, and button labels are never allowed to clip.
- **Images keep their proportions** when a panel grows from small to full screen, and nothing is allowed to jump to an unusable place.
- **Content refreshes itself.** Categories reload when they open, so there is no Refresh button taking up a row.

### Motion

Page changes animate, panels expand with a short transition, and the press states are part of the theme rather than a generic ripple. The one rule above all of them is that the app must not make the game stutter: effects that cost frames get simplified or removed, which is why the Liquid Glass background was rebuilt once for exactly that reason.

The press animations and the ball pop run on a hardware layer for the length of the animation and drop back to normal drawing when it ends, so a press does not repaint the panel underneath it.

### Performance

Three things keep the app smooth on a small phone:

- **The language pass runs once.** The app used to re-apply the chosen language on every pre-draw pass across the whole view tree, and every rewrite forces a layout pass. On English that cost little; on any other language it ran every frame. It is now a one-shot pass, and the activity rebuild happens only when the picker callback asks for it. This was the cause of a reported stutter and it is fixed.
- **Animations get a hardware layer**, as described under Motion.
- **Nothing is allowed to lag the game.** Effects that cannot hold their frame budget are simplified rather than kept for looks.

### Wording

The app talks about the game, not the brand. Buttons, headings, permission notes, settings rows and the stream chat panel say **Bedrock** or **the game** instead of the product name, and that pass covered all twenty languages rather than English alone, because a half-translated interface reads worse than a plainly worded one. The only places the name is kept are the attribution line, the legal terms section and a third-party catalogue's own label, which are legal text and someone else's name respectively.

---

## Features in detail

### Start and session resume

START opens Bedrock Edition. With **Direct open** switched on in Settings, IM Launcher returns you to the game session you already had open instead of starting a fresh one, so leaving the game to answer a message does not cost you your world.

<img src="images/29-start-flow.svg" alt="Flow diagram: START, game check, direct open or fresh launch">

What you see: one button, one press. If the game is not installed the app says so and does nothing else, instead of opening a launcher shell with no game behind it.


IM Launcher is an Android launcher for **Bedrock Edition**. It puts the things a Bedrock player needs one tap away from the game: one START button, a floating ball that opens an addon library on top of the game, a download manager, a live stream chat bridge, and a small arcade for the minutes in between.

It is a single APK made and maintained by [IMGMINE](https://www.youtube.com/@imgmine). This repository is its documentation. It does not contain the app, a build of it, or a download link.

---

## Contents

- [At a glance](#at-a-glance)
- [Screenshots](#screenshots)
- [Design](#design)
- [Features in detail](#features-in-detail)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Permissions and why each one is needed](#permissions-and-why-each-one-is-needed)
- [Privacy](#privacy)
- [FAQ](#faq)
- [Version history](#version-history)
- [Known issues](#known-issues)
- [How these screenshots were made](#how-these-screenshots-were-made)
- [Contact](#contact)
- [Licence and legal note](#licence-and-legal-note)

---

## At a glance

| | |
| --- | --- |
| What it is | An unofficial companion launcher for Bedrock Edition on Android |
| Platform | Android 5.0 and newer, phones, portrait and landscape |
| Size | Around 4.4 MB for the app itself |
| Written in | Java, native Android |
| Account | None. No sign up, no login, no profile |
| Content | IMGMINE's own addon database plus public Bedrock catalogues |
| Ads | No third party ad network in this build. One optional sponsor slot before the game starts |
| Cost | Free |

### What you get

| Area | What it does |
| --- | --- |
| Starting the game | One START button, and an optional mode that returns you to the session you already had open |
| Inside the game | A draggable ball that opens a small window over the game: addon library, search, downloads, scanner, commands, seeds, servers, news, developer tools |
| Content | IMGMINE's database and public catalogues (MCPEDL, 9Minecraft, Laby for skins, WiseHosting for seeds) |
| Downloads | A download manager with parallel downloads, pause and resume, speed, remaining time, history, storage view, offline library |
| Live streaming | A bridge that reads YouTube, Kick or Twitch live chat and shows it inside the game through a companion addon, with a superchat detector and chat commands |
| Extras | Three offline games, five themes, twenty languages, a command reference, a coordinate calculator, notifications, backup and restore, an update screen |

---

## Screenshots

Everything below is a real capture of the app running on a clean Android device. The gallery is honest about its limits: that device had **no game installed**, and IM Launcher deliberately runs in a reduced state without it. The floating ball, the small window, the addon browser, the download manager and the games only exist on top of a running game, so they are not in this gallery. Nothing here is a mock-up, a redraw or a staged screen. The screens that could not be captured are described in text further down.

The captures were taken from build 68, the version this documentation describes, on a 720 x 1616 Android device, with the app's default Retro theme and English language.

### First launch: permissions, explained before anything is asked

<img src="images/2-permissions.jpg" width="300" alt="IM Launcher permission explainer screen">

The first screen is not an Android dialog. IM Launcher explains, in its own words, what it needs and why: display over other apps for the floating ball, all files access for the scanner and imports, notifications for download progress and invitations. Two buttons: CONTINUE walks you through them, SKIP FOR NOW moves on and leaves each feature switched off until you grant it. The note at the bottom says the same screen lives in Settings, so nothing is a one-time decision.

<img src="images/14-zoom-permission-cards.jpg" width="600" alt="Zoomed: the permission cards on the explainer screen">

Each permission gets a card with its name and a plain sentence about the feature it unlocks. No permission is a wall: refusing one only switches its feature off.

### First launch: language

<img src="images/3-language-top.jpg" width="300" alt="Language picker, top of the list"> <img src="images/4-language-bottom.jpg" width="300" alt="Language picker, bottom of the list">

Twenty languages, with Hinglish (Hindi written in English letters) instead of Hindi, because that is how the audience actually types. Each row shows the language in its own script and in English, so a wrong pick is easy to spot. The choice applies to the whole app, games and settings included.

<img src="images/15-zoom-language-rows.jpg" width="600" alt="Zoomed: language rows showing native and English names">

### The main screen

<img src="images/5-main-screen.jpg" width="300" alt="IM Launcher main screen">

The main screen is deliberately plain, and that is a design decision, not an unfinished one. Everything that belongs to a running game lives in the floating window instead, so this screen only carries the logo, SETTINGS, the START button, the legal disclaimer and the Stream Chat panel. The logo row is also a help target, and the whole top bar keeps the same height on every phone.

<img src="images/16-zoom-settings-row.jpg" width="600" alt="Zoomed: logo and SETTINGS button in the top bar">

<img src="images/17-zoom-start-button.jpg" width="600" alt="Zoomed: the START button and its label">

<img src="images/18-zoom-disclaimer.jpg" width="600" alt="Zoomed: the unofficial app disclaimer">

When the game is missing, START says so instead of failing silently:

<img src="images/6-start-no-minecraft.jpg" width="300" alt="Game not installed message with an OK button">

<img src="images/19-zoom-minecraft-missing.jpg" width="600" alt="Zoomed: the game is not installed message">

### Stream Chat

The Stream Chat panel is the largest piece of UI on the main screen, so it gets its own walkthrough. It opens under its button and holds the whole bridge: the companion addon installer, the bridge switch, the three display modes, the platform switches, and a section per platform.

<img src="images/7-stream-chat-panel.jpg" width="300" alt="Stream Chat panel open, phone local YouTube mode">

<img src="images/20-zoom-bridge-controls.jpg" width="600" alt="Zoomed: bridge status line and START BRIDGE">

<img src="images/21-zoom-display-modes.jpg" width="600" alt="Zoomed: PANEL, BUBBLE and CHAT display modes">

The display mode row is three large buttons, not a dropdown: PANEL, BUBBLE and CHAT, each with its own icon and each independently switchable. The green bar above them is the master chat switch, and it says out loud how to turn it off (swipe left) so the gesture is discoverable.

<img src="images/22-zoom-platform-row.jpg" width="600" alt="Zoomed: YouTube, Kick and Twitch platform switches">

<img src="images/9-stream-chat-platforms.jpg" width="300" alt="Stream Chat panel, platform row and Kick section">

<img src="images/10-stream-chat-kick.jpg" width="300" alt="Stream Chat panel with Kick switched on">

<img src="images/23-zoom-kick-connect.jpg" width="600" alt="Zoomed: Kick channel field and the swipe to connect control">

<img src="images/8-stream-chat-api-mode.jpg" width="300" alt="Stream Chat panel with SOURCE OPTIONS open showing the API fields">

<img src="images/24-zoom-source-options.jpg" width="600" alt="Zoomed: SOURCE OPTIONS with the API mode fields">

SOURCE OPTIONS switches a platform between the phone-local reader (no API key, nothing to configure) and the API mode, which asks for a live URL and a key. The panel explains the trade-off in one line instead of a paragraph.

<img src="images/13-stream-chat-scroll.jpg" width="300" alt="Stream Chat panel scrolled to the Kick section">

<img src="images/11-stream-chat-addons.jpg" width="300" alt="Stream Chat panel with ADDITIONS open showing bubble and addon controls">

<img src="images/25-zoom-addon-controls.jpg" width="600" alt="Zoomed: bubble and addon controls">

<img src="images/12-stream-chat-commands.jpg" width="300" alt="Stream Chat panel with COMMAND SETTINGS open">

<img src="images/26-zoom-command-controls.jpg" width="600" alt="Zoomed: command settings, chat commands switch and command interval">

---

## Design

IM Launcher is built for one hand on a small screen, with a game waiting behind it. That single constraint drives most of the visual decisions.

### Themes

Five themes ship in the app: **Dark**, **White**, **Liquid Glass**, **Fun** and **Retro**. A theme is not a colour swap. Each one carries its own background, buttons, switches, logo treatment, loading animation, press animation and sound. The screenshots in this repository were taken on Retro, the default, which is why the type is a pixel font and the panels have hard edges and thick outlines.

Every UI change has to be checked against all five themes. A control that reads well on Dark can disappear on White, and a slider that looks right on Liquid Glass can look unfinished on Retro. The rule the app follows is that a new control gets per-theme styling before it ships, and that symbols may change shape or shade between themes but must stay recognisable.

### Type and contrast

Headings are bold and name the block under them (THEME, FLOATING BALL, the game section), on every screen and in both dark and light themes. Body text stays small and quiet. Explanations are not printed next to every button: a description appears when you tap the heading it belongs to. This is a deliberate correction to the usual "helpful" clutter, which on a phone eats the space the content needs.

One thing worth knowing if you are reading the screenshots closely: on the Retro theme the START label sits low-contrast on the green button. It is legible on a phone in daylight, but it is the weakest piece of contrast in the app and it is listed under [Known issues](#known-issues).

### Controls

- **Sliders, not tap switches**, for anything with a range. Rounded bar, arrow handle, and the same colour language everywhere: left or off is red, right or on is green.
- **Big primary actions.** START, START BRIDGE and the display mode buttons are full width. Secondary controls are visibly smaller so they do not compete.
- **Nothing overflows.** Panels are checked at the smallest supported height, and button labels are never allowed to clip.
- **Images keep their proportions** when a panel grows from small to full screen, and nothing is allowed to jump to an unusable place.
- **Content refreshes itself.** Categories reload when they open, so there is no Refresh button taking up a row.

### Motion

Page changes animate, panels expand with a short transition, and the press states are part of the theme rather than a generic ripple. The one rule above all of them is that the app must not make the game stutter: effects that cost frames get simplified or removed, which is why the Liquid Glass background was rebuilt once for exactly that reason.

The press animations and the ball pop run on a hardware layer for the length of the animation and drop back to normal drawing when it ends, so a press does not repaint the panel underneath it.

### Performance

Three things keep the app smooth on a small phone:

- **The language pass runs once.** The app used to re-apply the chosen language on every pre-draw pass across the whole view tree, and every rewrite forces a layout pass. On English that cost little; on any other language it ran every frame. It is now a one-shot pass, and the activity rebuild happens only when the picker callback asks for it. This was the cause of a reported stutter and it is fixed.
- **Animations get a hardware layer**, as described under Motion.
- **Nothing is allowed to lag the game.** Effects that cannot hold their frame budget are simplified rather than kept for looks.

### Wording

The app talks about the game, not the brand. Buttons, headings, permission notes, settings rows and the stream chat panel say **Bedrock** or **the game** instead of the product name, and that pass covered all twenty languages rather than English alone, because a half-translated interface reads worse than a plainly worded one. The only places the name is kept are the attribution line, the legal terms section and a third-party catalogue's own label, which are legal text and someone else's name respectively.

---

## Features in detail

### Start and session resume

START opens Bedrock Edition. With **Direct open** switched on in Settings, IM Launcher returns you to the game session you already had open instead of starting a fresh one, so leaving the game to answer a message does not cost you your world.

<img src="images/29-start-flow.svg" alt="Flow diagram: START, game check, direct open or fresh launch">

What you see: one button, one press. If the game is not installed the app says so and does nothing else, instead of opening a launcher shell with no game behind it.

### The floating ball and the small window

While the game runs, a small draggable ball floats over it. Tapping it opens a compact window on top of the game, and the window is small on purpose: while it is open, touches go to the window and not to the game behind it, and there is no dark overlay dimming the game. The ball disappears when the game is closed or swiped away.

Inside the window:

- the addon list, with banner image, name and a short description
- search that tolerates typos
- category buttons: ALL, ADDONS, WORLDS, TEXTURES, SKINS, SEEDS, COMMANDS, SERVERS, NEWS, DEVELOPER
- a download button, and a "?" button for the full description
- a download manager button and a device scanner button

Three quick taps on the launcher name expand the same window to fill the screen, and the layout re-flows for the taller space instead of stretching.

This is the part of the app that needs **Display over other apps**. It is an Android overlay service, which is the only way an app can draw on top of a running game.

### Addon library and sources

IM Launcher reads IMGMINE's own database and several public Bedrock catalogues. It is a client, not a store: it does not mirror or re-host other people's files, it links to the source and hands the download to Android.

| Source | What it is used for |
| --- | --- |
| IMGMINE database | IMGMINE's own addons and packs, uploaded through the IMGMINE bot |
| MCPEDL | addons, worlds, textures, skins, with Latest and Popular views inside ALL |
| 9Minecraft | Bedrock mods and addons |
| Laby | single skin search |
| WiseHosting | Bedrock seeds, with a COPY SEED button |

The list scrolls endlessly, images load with their own progress indicator, a missing image shows a placeholder with a retry, and tapping an image opens it full screen with a close button. Where a catalogue publishes several versions of a file, the app picks the one that matches the game version installed on the phone and marks entries it cannot support.

<img src="images/28-addon-flow.svg" alt="Flow diagram: category to list to download to installer to world">

### Download manager

A separate screen, reachable from the main window:

- three downloads at a time, each with progress, speed and time remaining
- pause, resume, cancel, retry
- downloads continue in the background
- automatic retry when the connection drops
- history, storage use, and an offline library
- install, share or delete a finished file

### Device scanner and import

"Scan device stuff" walks the folders Android gives the app access to and lists every `.mcaddon`, `.mcpack`, `.mcworld`, `.mctemplate` and `.mcfunction` file it finds, with icon, name and size, and installs any of them with one tap. It exists for the packs that arrive through WhatsApp, a browser download or a file manager, which is how most people actually get addons.

### Commands and the coordinate calculator

A built-in Bedrock command reference: over a thousand commands, a Daily Use section with the common ones, a searchable list, and a COPY button on each entry. The coordinate calculator converts between Overworld and Nether coordinates, measures distance, and keeps saved waypoints.

### Seeds, servers and news

- **Seeds**: Bedrock seeds with an image and a short description, subcategories such as villages, mountains and islands, a COPY SEED button, and the full description behind "?".
- **Servers**: Bedrock servers with icon, name, live player count and an online indicator.
- **News**: game news from public sources, newest first, with images and descriptions. Content gets the space here, not the heading.

### Developer tools

Bedrock resource tools built into the app with their own interface, so the user never sees a website: the tool takes the input, generates the pack, and the result installs into the game. Bedrock only. Java Edition tools are not exposed, because a tool that cannot produce a working Bedrock result is worse than no tool.

### Stream chat bridge

The bridge connects the app to a live stream's chat and pushes it into the game through a companion addon. This is the most configurable part of the app, so it is worth walking through the panel in the order it appears.

**Installing the addon.** INSTALL STREAM CHAT ADDON hands the companion addon to Android's installer. The panel then shows whether the addon running in the current world is the right version, which is the most common reason chat looks broken.

**The bridge switch.** A status line reads the state in plain words, for example BRIDGE: OFF with the pending display mode, and START BRIDGE is the action under it.

**Display modes.** Three independent switches, PANEL, BUBBLE and CHAT, so chat can appear as a panel inside the game, as floating bubbles, or as plain chat lines.

**Platforms.** YouTube, Kick and Twitch are separate switches. Each selected platform gets its own section underneath, with its own state line and its own controls. Kick connects with a swipe on the connect bar, and has REFRESH / RETRY for when a channel is offline or the name was wrong.

**Source options.** Per platform, the app can read chat phone-local, which needs no API key and stops only on login, consent or access limits, or through the platform API, which asks for a live URL and a key. The panel states the trade-off in one line and the switch is a single button, not a settings maze.

**Blocked words and blocked users.** Filters live in the same panel, so a stream can be cleaned up without touching the game.

**Superchat detection**, with an optional minimum amount, so a paid message is not missed in a fast chat.

**Chat commands.** COMMAND SETTINGS holds the switch, the command interval (ten seconds by default), STOP COMMANDS + CLEAR QUEUE for an emergency stop, and REVIEW COMMAND SETTINGS for the full list. The stream's chat can trigger in-game actions through the addon, with a configurable gap between commands so a raid cannot turn into a command flood.

**Additions.** ADDITIONS opens the BUBBLE + ADDON CONTROLS block, which shows the connection state to the addon and lets you refresh the settings the addon is using.

**One-time connection report.** ONE-TIME CONNECTION REPORT explains why a connection was rejected, once, instead of leaving a silent dead panel.

The bridge talks to the addon over a local link on the phone, so chat never goes anywhere except to the platform it came from.

### Games

Three small offline games behind one controller button, with a shared score bar:

- **Block Merge 1000**: a pixel-art drag and merge puzzle with a thousand items, merge animations and sounds per theme, power items (Chest, Dynamite, Diamond Pickaxe, Ender Pearl, Golden Apple) and a high score.
- **Endless Runner**: a miner running through five biomes with animated blocky mobs and obstacles.
- **Challenge Spin**: one SPIN button, a set of spin animations and over a thousand short challenges.

CHANGE GAME switches between them with a short hold and a loading animation. The app opens on Block Merge, and a game resumes where it was left.

### Themes

Five themes, each with its own background, buttons, switches, logo, loading animation, press animation and sound: Dark, White, Liquid Glass, Fun and Retro. Rounded panels can be switched on or off independently of the theme. A theme can be unlocked for a timed period rather than bought.

Themes are locked until they are unlocked, and there are two ways to unlock one:

- **Watch a promo to the end.** The promo screen is the same one the sponsor slot uses, and a completed view unlocks the theme immediately.
- **Wait.** If no promo is configured or available, the original wait applies: 24 hours per theme rank, counted from the install's own base time so changing the phone clock does not hand out unlocks. A theme can never become permanently unreachable just because no promo is running.

Whichever theme is active keeps working. If the active theme is somehow not unlocked, the app falls back to Dark rather than leaving you on a locked one.

### Language

Twenty languages, chosen on first launch or later in Settings:

| | | | |
| --- | --- | --- | --- |
| English | Hinglish | Español (Spanish) | Français (French) |
| Deutsch (German) | Português (Portuguese) | Italiano (Italian) | Русский (Russian) |
| Türkçe (Turkish) | Bahasa Indonesia | 日本語 (Japanese) | 한국어 (Korean) |
| 中文简体 (Chinese, Simplified) | Tiếng Việt (Vietnamese) | Polski (Polish) | Nederlands (Dutch) |
| ไทย (Thai) | বাংলা (Bengali) | Українська (Ukrainian) | Svenska (Swedish) |

Addon names and scraped content stay in their original language. Translating a catalogue entry would be inventing it.

### Notifications

Up to ten notifications a day between 9 AM and 9 PM, mixed between new addons, tips, friend activity and download problems, plus a daily reminder. Individual kinds can be switched off. Notifications are part of the app, not an optional add-on you have to discover.

### Backup and restore

An automatic daily backup of the app's own data on first open, with a manual RESTORE. A passphrase can be set under Advanced for a manual backup. Nothing is uploaded: backups stay on the phone.

### Updates

When a new version is published the app shows an update screen with the version, what changed and a DOWNLOAD button, and keeps showing it until the update is installed. Installing over the old app keeps the user's data.

### Sponsor slot

This build has no third party ad network. Instead the app can show a short sponsor slot before the game opens, under the button that says **Watch a promo to start**:

<img src="images/30-promo-flow.svg" alt="Flow diagram: signed config, slot due check, image or video, fallback to plain START">

- an image or banner, held for the configured time, with a small circular countdown in the corner that becomes a close button when the countdown ends
- a video, which plays through and then opens the game
- muted by default; tapping the image or video opens the sponsor's link
- shown only when a slot is due; every failure (no slot, offline, expired, wrong file) falls back to a plain START with no delay
- the config can carry several active promos and the app is served one of them in rotation, so the same creative is not shown on every launch

The slot arrives inside the app's signed configuration, so it cannot be swapped for something else without breaking the signature the app already checks.

A promo watched to the end is counted once: the app posts a view to the configuration service with the promo id, the time, a random install id and a nonce. No account, no personal data, nothing else. See [Privacy](#privacy).

### Settings

Settings holds the theme, the language, permissions, notifications, backup and restore, the legal centre (privacy policy, terms, licences), the version and update check, the direct open switch, and a code box for time limited unlocks.

A pending restore is offered inside Settings as its own row. Earlier builds checked for a restore journal as the screen opened and jumped to the backup screen instead, which is why SETTINGS could look like it did nothing; that redirect is gone and a SETTINGS tap always opens Settings.

---

## How it works

<img src="images/31-architecture.svg" alt="Diagram: app, overlay service, download manager, signed config, bridge, addon, catalogues">

IM Launcher is a native Android app written in Java. It is a client: it holds no addon files of its own, reads the catalogues it shows, and hands downloads to Android's installer.

| Part | What it does |
| --- | --- |
| Main activity | The main screen, START, the Stream Chat panel, the update check |
| Overlay service | Draws the ball and the small window over the game. Needs display over other apps |
| Addon browser | Categories, search, images, version matching, entry detail |
| Download manager | Parallel downloads, resume, retry, history, offline library |
| Scanner | Finds pack files already on the phone and installs them |
| Stream bridge | Connects to a platform's chat and feeds the companion addon over a local link |
| Signed config | Carries the sponsor slot and the legal pages. Checked before use, with a fallback |
| Games | Offline, self-contained, resumable |

---

## Requirements

| Requirement | Detail |
| --- | --- |
| Android | 5.0 (API 21) or newer |
| The game | Bedrock Edition installed from Google Play. Without it the app opens in its reduced state |
| Storage | Around 5 MB for the app; addon and world downloads need their own space |
| Connection | Needed for browsing, downloads, news, the update check and the stream bridge. The games, the command reference and the coordinate calculator work offline |
| Screen | Built for phone screens, portrait and landscape |

---

## Permissions and why each one is needed

| Permission | Why the app asks for it | What happens if you say no |
| --- | --- | --- |
| Display over other apps | Draws the floating ball and the small window on top of the game | The game still opens normally; the floating window is unavailable |
| All files access | Lets the scanner and the installer read and write the game's own folders, and import packs you downloaded elsewhere | Downloads and imports are limited to the folders Android gives the app by default |
| Notifications | Download progress, update notices and the daily reminder | The app works; you get no notices |
| Install unknown apps | Lets the update screen hand the downloaded update to Android's installer | Updates have to be installed by hand from a file manager |
| Internet | Catalogues, images, downloads, news, the update check and the stream bridge | Only the offline features work |

The app asks for all of them on one screen at first launch, explains each in plain words, and never blocks you from using the app if you decline.

The whole first run, in order:

<img src="images/27-install-flow.svg" alt="Flow diagram: install the APK, first launch, permissions, language, main screen, floating ball, addon library">

---

## Privacy

- No account, no sign in, no IMGMINE profile is required.
- Files on the phone are only read when the scanner or an import runs, and nothing is uploaded unless a button is pressed for it.
- Downloads and installed packs stay on the phone.
- The stream bridge sends chat only to and from the platform you connected.
- When a promo is watched to the end, one view report goes to the configuration service: the promo id, the time, a random install id generated on the phone and a random nonce. No account, no device identifiers, no location, nothing that identifies you.
- The app's own data (settings, history, high scores) stays on the device and is included in the backup file if you make one.

---

## FAQ

**Is IM Launcher an official app?**
No. IM Launcher is an unofficial companion app made by IMGMINE. The licence note at the end of this page is the one place that spells out what that means.

**Do I need the game to use it?**
For the launcher's main job, yes. Without the game installed the app opens in a reduced state: START says the game is missing, and the floating window, addon browser, download manager and games stay off. The command reference and the coordinate calculator still work.

**Does it work with Java Edition?**
No. Bedrock Edition on Android only.

**Why does it want access to all files?**
The game keeps worlds, packs and addons in shared storage, and the scanner and installer have to read and write there. Android shows this as "All files access". The app does not upload your files.

**Where do the addons come from?**
From IMGMINE's own database and from public Bedrock catalogues. IM Launcher does not re-host other people's files; it links to the source and lets Android do the download.

**Does it have ads?**
Not from an ad network. One sponsor slot can appear before the game starts, and it is skipped entirely if anything is wrong with it.

**Will my worlds or packs be touched by an update?**
No. Updates install over the old app and keep its data, and IM Launcher never modifies a world on its own.

**How do I report a problem or ask for a fix?**
Email **imgmineeworks@gmail.com** with the app version, your Android version, what you did and what happened. A screenshot of the screen helps more than a paragraph. The address is also in [Contact](#contact), together with the one place to send takedown or legal requests.

**Why is the Settings button not doing anything for me?**
It works on phones. It did not respond on the clean cloud device used for these screenshots, and that is tracked under [Known issues](#known-issues) rather than hidden.

---

## Version history

Version name **1.0.0**, versionCode **68** is the build this documentation describes. Everything here is written against what that build and the test builds after it contain.

| Build | Date | What it is |
| --- | --- | --- |
| 1.0.0, versionCode 68 | 15 December 2026 | The published build. No ad network in the app, the sponsor slot delivered in the signed config, and the security and stability work from builds 60 to 67 |
| 1.0.0, versionCode 69 | 15 December 2026 | Hardening test build. Same package and version name, installs over 68 and keeps its data |
| 1.0.0, later test builds | 15 December 2026 | Language pass made one-shot, START label contrast fixed, promo wording and completed-view reporting, press animations on a hardware layer |
| 1.0.0, current test builds | 16 December 2026 | Settings restore redirect removed at both sites, on create and on resume, and verified in the decoded APK. Wording pass across the user-facing strings, 144 distinct changes with the translations included |
| 1.0.0, versionCode 59 | 8 December 2026 | The build users had before 68: one controller button after News, full screen games, own pixel-art items |
| 1.0.0, versionCodes 45 to 58 | 4 to 8 December 2026 | Internal test builds on the way to 59 |

Only 59 and 68 were published to users. The rows above them are test builds, listed so the numbers mean something, not release notes.

---

## Known issues

These are real and observed, not guesses:

- **SETTINGS looked dead on the cloud device used for the screenshots.** The cause was in the code: the settings screen checked for a recovery record as it opened and, when one existed, launched the backup screen and finished, which looks exactly like nothing happening. It did it in two places, when the screen was created and again when it resumed, and the record is written by the daily automatic backup, so it could hit any phone that had backed up once. Both redirects are removed in the current build, and the shipped APK was decoded to confirm the settings screen no longer references the backup screen at all. The app still offers the restore prompt once when it starts, and the RESTORE A BACKUP row inside Settings. Confirmed in the build, not yet confirmed on a phone.
- **The START label used to be low contrast on the Retro theme.** It was painted with a fixed cyan to sky-blue gradient whatever sat behind it, about 2.0:1 on green. The label now samples the button's own background and picks whichever of two gradients reads better, so light and mid-tone buttons get the dark one and dark themes keep the look they had.
- **Game-dependent screens are not in the gallery.** The floating ball, the small window, the addon browser, the download manager, the scanner and the games need a device with the game running. They are described in text here and will be added to the gallery when a phone capture is available.

---

## How these screenshots were made

- The app was installed from build 68 on a clean cloud Android device, with no game installed and no user data, then driven screen by screen: permissions, language, main screen, START with no game, and the Stream Chat panel with its sections opened one at a time.
- Every image in `images/` is a capture from that run. The `zoom-` files are magnified crops of the same captures, made so that small controls read clearly at documentation size. They are crops, not redrawn images.
- The five SVG files are diagrams drawn for this documentation. They describe flows and are not screenshots.
- No image in this repository was edited to show something the app did not show.

---

## Contact

One address for everything, and the only one this repository uses:

**imgmineeworks@gmail.com**

- **Support**: a bug, a crash, a feature that does not work, or a question about how something in the app behaves.
- **Business**: sponsorships, collaborations, or anything about the sponsor slot.
- **Takedown and legal requests**: if you own content that appears in the app or in the addon catalogue and you want it removed or credited differently.

For support, include the app version, your Android version and what you were doing when it went wrong. IMGMINE on YouTube is [@IMGMINE YOUTUBER](https://www.youtube.com/@imgmine).

---

## Licence and legal note

IM Launcher is proprietary software made by IMGMINE. This repository contains documentation and screenshots only. It does not contain the application, a build of it, a download link, or any release.

The text and screenshots in this repository are © IMGMINE. You may quote short parts with a link back to this repository. You may not republish the whole of it, or present the app as your own work.

IM Launcher is an unofficial app. It is not affiliated with, endorsed by, or associated with Mojang or Microsoft, and the game and its trademarks belong to their owners.
