<img src="docs/icon.png" alt="Gumshoos logo" width="128">

# Gumshoos

[Download the latest release][download-latest]. Requires Android 12 (API 31) or higher.

## About

**Gumshoos is a search window for your Android home screen that works with any launcher.**

It is Nova Launcher's home-screen search, without having to use Nova. Tap a widget, a tile or an icon and a card appears over whatever you are doing. Type a few letters to find an app, a contact, a calculation, or a web search. The window is already there, waiting, so it opens without the pause of launching an activity.

<p align="center">
  <img src="docs/screenshots/window_1.jpeg" alt="The search window showing the Frequent tab and a grid of apps" width="480">
</p>

## Features

- **Opens instantly.** The window is created once and kept in memory, so showing it is a visibility change rather than an app launch. Everything slow, such as the app index, icons, contacts and usage history, is loaded in advance.
- **Forgiving matching.** Type initials (`bb` finds Big Basket), camel case (`bms` finds BookMyShow), a piece from the middle of a name, skipped letters, or a typo. Accents are ignored, so `poke` finds Pokémon. Each way of matching can be switched off.
- **Instant answers.** A calculator, number bases (`0x1F`), unit conversion (`5 km in miles`), currency (`20 usd to eur`) and time zones (`3pm IST to PST`). An answer only appears when the query clearly is one, so a bare `2048` still finds the game.
- **Contacts.** Matching contacts appear with call and message buttons. Contacts are optional, and you can hide individual ones.
- **Search using.** Hand what you typed to Google, Play Store, Maps, YouTube, Spotify, ChatGPT or DuckDuckGo. Reorder or hide providers, and choose whether Google and DuckDuckGo open their app or a browser.
- **Frequent, Recent and New tabs.** With nothing typed, the window shows the apps you use most, the ones you opened last, and anything installed recently.
- **Your own names.** Give any app a nickname (`ig` for Instagram) or hide it from search entirely.
- **Customisable.** The window's colour, corner radius, transparency, rows, columns, icon size and label size are all settings, and the settings screen shows a live preview of the real window.

### Widgets

Three home-screen widgets, each with its own settings screen: a wide search bar, a compact **Finder** pill (two or three cells wide), and a plain app icon. The bar can carry action icons (Gemini, Voice Search, today's date, the weather, Lens), and every widget can change its colours, opacity, corners, outline, shadow and margins.

<p align="center">
  <img src="docs/screenshots/widget_3.jpeg" alt="The Finder widget on a home screen" width="420">
  <img src="docs/screenshots/widget_1.jpeg" alt="The search bar widget with Gemini and voice search actions" width="420">
  <img src="docs/screenshots/widget_2.jpeg" alt="The app icon widget sitting among other dock icons" width="420">
</p>

### Settings

<p align="center">
  <img src="docs/screenshots/settings_1.jpeg" alt="The settings home screen" width="250">
  <img src="docs/screenshots/settings_2.jpeg" alt="The Permissions screen" width="250">
  <img src="docs/screenshots/settings_3.jpeg" alt="The Providers screen" width="250">
</p>

## Installation

1. Download the APK from the [latest release][download-latest] and open it. Android will ask to allow installs from your browser or file manager the first time.
2. Open Gumshoos. The first screen asks for the permissions below. Only **Draw over other apps** is required.
3. Add a way to open search. Go to **Launching** and add the search bar widget, the Finder widget or a search icon to your home screen. See [Opening search](#opening-search).

Gumshoos is a personal project and isn't on the Play Store.

## Permissions

- **Draw over other apps** (required). The search window is drawn on top of whatever is on screen. This is what lets it appear immediately.
- **Usage access** (optional). Orders the Frequent and Recent tabs by what you actually open, including apps you used before installing Gumshoos. Without it, apps are listed alphabetically.
- **Contacts** (optional). Lets you search your contacts. Without it, the Contacts section simply doesn't appear.
- **Location** (optional, coarse only). Only used to pick the city for the weather action on the search bar widget. You can type a place name instead.
- **Internet.** Used to fetch exchange rates once a day, and for web suggestions if you turn them on. Web suggestions are **off by default**, because they send what you type to a search engine.

Gumshoos runs a small foreground service so Android keeps the ready-to-show window in memory. It doesn't need to show notifications, and you can turn them off.

## Opening search

- **Widgets.** The search bar and Finder widgets open search directly and are the fastest option.
- **Search icon.** Add an icon to the home screen from **Launching**, or turn on a second icon in your app drawer.
- **Quick Settings tile.** Add the Gumshoos tile to your Quick Settings panel.
- **Assistant gesture.** Gumshoos can offer itself as an assistant, so the assistant gesture or button opens search. Some phones restrict which apps can be chosen here.

The launcher icon opens settings rather than search, on purpose.

## Caveats

- Some launchers decide where a pinned widget or icon lands, or may refuse to add one. If that happens, add the widget from the launcher's own widget picker.
- The window closes when you switch away. When you leave with the Home or Recents swipe on gesture navigation, Android only tells apps about it once the gesture is well underway, so the window closes a moment after you let go.
- Google Lens only works from the widget if the standalone Lens app is installed.

## FAQs

### Why doesn't the launcher icon open search?

Because most people reach search from a widget or tile, and the launcher icon is the only way into settings. The **Launching** screen lists everything that opens search.

### Does it work with my launcher?

It doesn't depend on one. The window is its own overlay, so any launcher that can hold a widget or a shortcut can open it.

### Is anything sent anywhere?

Exchange rates are fetched once a day. Web suggestions are off by default, and when they are on, text is sent to the search engine you chose only after the fifth character. Nothing else ever leaves the phone.

### An app I want isn't showing up

Check **Manage apps** in settings, where apps can be hidden. If you installed it recently, **Advanced → Rebuild index** re-reads every installed app.

## Building from source

```sh
./gradlew assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/gumshoos-<version>-debug.apk`. The debug build installs alongside a release build.

Before sending a change, run the build, lint and unit tests together, since `assembleDebug` alone doesn't run lint:

```sh
./gradlew assembleDebug lintDebug testDebugUnitTest
```

`CLAUDE.md` describes the architecture and the reasoning behind it in detail.

## License

GNU General Public License v3.0. See [LICENSE](LICENSE).

[download-latest]: ../../releases/latest
