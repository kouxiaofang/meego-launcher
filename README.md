# meego-launcher

A third-party Android launcher that recreates the look and feel of the MeeGo / Nokia N9 home screen.

## Release Notes

### v3.0
- Added English and Traditional Chinese: English is the default, and the matching language is shown automatically when the system language is one of the bundled locales.
- The default animation is suppressed; the home screen and app drawer animations are redrawn to mimic HyperOS 4.
- App clones are shown as independent entries instead of sharing the main app's entry.

### v2.0
- Home cards: the card aspect ratio now matches the screen size.
- Music card: added previous, play/pause and next controls, this needs notification read, reply & control access.
- Video card: added a play/pause button.
- Check for updates: added version checking; the APK is downloaded to `Download` and the installer is launched automatically.

### v1.0
> **The home screen, app drawer and widgets page loop horizontally when swiped**

### Card-style recents home
- Recent tasks are laid out as cards: swipe down to open the menu, long-press a card to enter clean-up mode, tap the × to stop that app's background process, and swipe down to clean all background tasks at once.

### App drawer
- Supports switching between 4/5-column layouts, hiding/showing labels, placing folders first/last, and hiding/showing notification badges; swipe down to open the menu.

### Widgets page
- HyperOS does not expose its built-in clock and weather widgets, so this project ships two clock widgets and two weather widgets of its own. The widgets page can be closed.

### Misc
- Double-tap an empty area of the home screen to lock the screen (requires Shizuku or Root).
- Backup / restore: export the app drawer layout and the widget layout to `Download/MeegoBackup`, and restore them with one tap after switching phones or reinstalling.


## Requirements

> **Displaying and managing background tasks requires root or the latest version of Shizuku, with the Shizuku service kept running.**

- The launcher itself starts and displays, but the following core features depend on Shizuku (or Root) authorization:
  - Reading app usage records (the "Usage access" permission can also be granted separately).
  - Stopping other apps' background processes from the card page.
  - Double-tap to lock the screen.
- If Shizuku is outdated or not running, the related features degrade or become unavailable, and a hint is shown on the page.
- Without Root, Shizuku or "Usage access", the card page may appear empty with a permission hint card.


## Compatibility

This project has **only been tested on a real Xiaomi phone running HyperOS 4**; it has not been verified on other brands, system versions or models.

Because it relies heavily on private system window inset behavior, `AppWidgetHost` implementation details and the Shizuku authorization flow, **it is not guaranteed to run correctly on phones from other brands or on other systems** (layout offsets, widgets that cannot be added, failures to stop background processes, crashes, etc. may occur).

Please evaluate the risks yourself before using it on a device that is not running HyperOS 4. Feedback on issues is welcome, but fixes are not guaranteed.


## Disclaimer

- This project is a personal, non-commercial reimplementation; its visual style pays tribute to MeeGo / Nokia N9.
- MeeGo, Nokia and related trademarks and interface designs belong to their respective owners; this project is not affiliated with or authorized by them.
- If any icon, name or other asset in this project infringes copyright, please contact the author through the project Issues or the repository page, and the content will be removed immediately upon notice.


## Acknowledgements

- [Shizuku](https://github.com/RikkaApps/Shizuku) (RikkaApps) — privileged API access without root.
- [Open-Meteo](https://open-meteo.com/) and [ip-api](https://ip-api.com/) — free weather and geolocation data.
- [Photon](https://photon.komoot.io/) (Komoot) — multilingual geocoding based on OpenStreetMap, used for city search in non-Latin languages.


## Donate
- If you like this app and want to support its continued development, you can tip the author via WeChat. Support directly speeds up development.
- ![Donation QR code](https://github.com/kouxiaofang/meego-launcher/blob/09d942cd11d8ce29e3d064a3ee6bab4fa01dde3d/wechatpay.png?raw=true)
