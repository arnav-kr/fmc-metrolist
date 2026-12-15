# Metrolist

Your Metrolist library on the watch: the categories the phone actually has content for, a list of songs for each, and
a player that controls what the phone plays. Picking a song starts a queue from that song; the audio plays on the
phone, or on the watch's own speaker once you pick the watch under **Play on**. Empty shelves such as Quick picks stay off the watch until Metrolist has something to show there.

The phone half is the open-source Metrolist app with the watch link added: download the APK from
<https://github.com/krtkygpta/metrolist/releases/latest>, no Play Store and no account beyond your own YouTube Music.

What lives in the app:

- **Controller** — skip tracks, pause, seek or turn the crown for volume. Open Queue to jump to a song in the current queue (up to 20 entries).
- **Play on** — choose the phone, an available output or the watch speaker. The phone sends audio while the watch player is active. Leaving the app stops the watch stream.
- **Theme** — choose Material You or Soft Focus for the player. The menus can follow the phone colours or use a fixed accent.
- **Widget** — long press its row in Apps → Add widget and a card left of the watch face shows the track the phone
  plays; a tap on the card opens the app. The card is written only when the track changes.
- **Page** — long press its row in Apps → Add page and the player sits next to the watch face, a swipe away, with no
  browsing around it.
- **Metrolist** — the YouTube Music categories the phone's Metrolist app offers: Quick picks (the app's own shelf), Listen
  again, Downloads, Library, Explore and the home shelves, including the ones that are shelves of albums. An album opens
  its own track list, and a song tapped there plays the album from that song with the rest queued behind it. Downloads
  and Library open their own sub-categories; Back walks up one step.
- **Search** — a keyboard on the watch (its own QWERTY grid, not the phone's, filling the bottom of the screen): type
  a name, tap Search, and the phone answers with its five best matches. Choose one and it plays, with the rest of the
  matches queued behind it; the Player and Queue screens are the same ones a browse tap leads to. Names arrive as
  printable ASCII — typographic quotes and dashes become plain ones, accents are folded away and emoji are dropped —
  because the watch's stock fonts have no glyph for anything else.

Nothing personal crosses the watch's Bluetooth link: the account, the sign-in and the library stay in Metrolist on the
phone, and the watch only names a category, an item number, a search word and a play / pause / next command.

## Requirements

- **[Metrolist with the watch link](https://github.com/krtkygpta/metrolist/releases/latest)** on the phone: download
  the APK (the release page also has the source, the `.wp2app` and the build instructions), install it next to your
  existing Metrolist — the debug build is `com.metrolist.music.debug`, so nothing is overwritten — then open
  **Settings → Watch** and turn the watch link on. Sign in to YouTube Music there; the watch has no account of its own.
- FMC patched firmware with the channel key and **the App Loader of 2026-11-30** — `loader-2026-11-30-b1128d6.wp2app`,
  built from cmf-watch-sdk `b1128d6`. FMC still lists that loader under **Experimental**; install it from there. This app
  needs exactly that one or newer: it owns Back, pages the controller sideways, draws with the stock LVGL widgets,
  shows its icons from bitmap assets in the package, and plays the streamed audio through the loader's speaker record,
  which older loaders do not have.
  Nothing re-pairs and Nothing X keeps working.
- Settings → Watch also installs the bundled Metrolist watch package over that same link: **Install Metrolist on
  watch**. Keep the watch awake during the upload; no separate installer or second pairing is used.
- The watch and the phone on the same Bluetooth link: one central at a time, so no second device (a Mac, say) while
  the phone is connected.
