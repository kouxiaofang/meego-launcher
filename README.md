# meego-launcher

- A third-party Android launcher that recreates the look and feel of the MeeGo / Nokia N9 home screen.
- 这是一款模仿 MeeGo / Nokia N9 桌面的第三方安卓桌面。
- ![app screenshot](https://github.com/kouxiaofang/meego-launcher/blob/bc48a683e26668c6a676aed6289a884f3912247a/app%20screenshot.jpg?raw=true)

## Release Notes / 说明

### v3.3
- Reduced energy consumption.
- 优化耗电问题。
- Home cards supported Locking to prevent being cleared and Blurred to protect privacy.
- 支持主页卡片锁定和模糊。
- Long pressing app icon added shortcut menu.
- 长按应用图标新增快捷菜单。

### v3.2
- Icon size adjusting supported.
- 支持图标尺寸调整。
- Dark mode supported, automatically switching according to system setting.
- 支持深色模式，随系统设置自动切换。
- Optimized display and animation effects.
- 优化页面显示与动画效果。

### v3.1
- Added 6 new style home clock, you can left/right swipe to change.
- 新增6种样式的主页时钟，左右滑动切换。
- Home clock can be moved and resized basing on the 4-columns grid.
- 主页建立4列网格系统，自由调节时钟尺寸和位置。
- Home clock supports hiding and restoring display.
- 主页时钟支持隐藏和恢复显示。

### v3.0
- Multilingual support: English is the default, Chinese & Traditional Chinese are supported.
- 多语言支持：默认英文，支持中文与繁体中文。
- The default animation is suppressed; the home screen and app drawer animations are redrawn to mimic HyperOS 4.
- 禁用了系统默认动画；模仿 HyperOS 4重绘了主屏与应用抽屉的启动/退出动画。
- App clones are shown as independent entries instead of sharing the main app's entry.
- 应用分身的图标与主页卡片独立显示，不再与主应用共享。
- Navigation keys could be hide or restored. If you hide Navigation keys, third-party gesture navigation software is necessary.
- 可隐藏或恢复虚拟导航键。隐藏导航键前需要安装并启用第三方手势导航软件。

### v2.0
- Home cards: the card aspect ratio now matches the screen size.
- 桌面卡片：卡片宽高比改为与屏幕尺寸一致。
- Music card: added previous, play/pause and next controls. Video card: added a play/pause button. This needs notification read access.
- 音乐卡片：新增上一首、播放/暂停和下一首控件，视频卡片：新增播放/暂停按钮。需要通知读取权限。
- Check for updates: added version checking; the APK is downloaded to `Download` and the installer is launched automatically.
- 检查更新：新增版本检测；APK 下载到 `Download` 目录并自动启动安装器。

### v1.0
> **The home screen, app drawer and widgets page loop horizontally when swiped**
> **主屏、应用抽屉和小组件页面，循环滑动切换**

### Card-style recents home / 卡片式最近任务桌面
- Recent tasks are laid out as cards: swipe down to open the menu, long-press a card to enter clean-up mode, tap the × to stop that app's background process, and swipe down to clean all background tasks at once.
- 最近任务以卡片形式排布：下滑打开菜单，长按卡片进入清理模式，点击 × 停止该应用的后台进程，下滑一次性清理所有后台任务。

### App drawer / 应用抽屉
- Supported switching between 4/5-column layouts, hiding/showing labels, icon size adjusting, placing folders forward/behind, and hiding/showing notification badges; swipe down to open the menu.
- 支持 4/5 列布局切换、隐藏/显示应用名称、图标大小调节、文件夹置于最前/最后，隐藏/显示通知角标；下滑打开菜单操作。

### Widgets page / 小组件页面
- HyperOS4 does not expose its built-in clock and weather widgets, so this project ships two clock widgets and two weather widgets of its own. The widgets page can be closed.
- HyperOS4 未开放其内置的时钟和天气小组件，因此本项目自带了两个时钟小组件和两个天气小组件。小组件页面可关闭。

### Misc / 其他
- Double-tap an empty area of the home screen to lock the screen, hidding Navigation keys (requires Shizuku).
- 双击桌面空白区域锁屏，隐藏虚拟按键（需要 Shizuku）。
- Backup / restore: export the app drawer layout and the widget layout to `Download/MeegoBackup`, and restore them with one tap after switching phones or reinstalling.
- 备份/恢复：将应用抽屉布局和小组件布局导出到 `Download/MeegoBackup`，换机或重装后一键恢复。

## Requirements / 运行要求

> **Displaying and managing background tasks requires the latest version of Shizuku, with the Shizuku service kept running.**
> **主页显示和管理后台任务需要最新版 Shizuku，并保持 Shizuku 服务运行。**

- The launcher itself starts and displays, but the following core features depend on Shizuku authorization:
- 桌面本身可以启动并显示，但以下核心功能依赖 Shizuku 授权：
  - Reading app usage records (the "Usage access" permission can also be granted separately).
  - 读取应用使用记录（“使用情况访问”权限也可单独授予）。
  - Stopping other apps' background processes from the card page.
  - 在卡片页面停止其他应用的后台进程。
  - Double-tap to lock the screen.
  - 双击锁屏。
- If Shizuku is outdated or not running, the related features degrade or become unavailable, and a hint is shown on the page.
- 如果 Shizuku 版本过旧或未运行，相关功能将降级或不可用，并在页面上显示提示。
- Without Shizuku or "Usage access", the card page may appear empty with a permission hint card.
- 没有 Shizuku 或“使用情况访问”时，卡片页面可能显示为空，并带有权限提示卡片。

## Compatibility / 兼容性

This project has **only been tested on a real Xiaomi phone running HyperOS 4**; it has not been verified on other brands, system versions or models.
本项目**仅在运行 HyperOS 4 的真实小米手机上测试过**；尚未在其他品牌、系统版本或机型上验证。

Because it relies heavily on private system window inset behavior, `AppWidgetHost` implementation details and the Shizuku authorization flow, **it is not guaranteed to run correctly on phones from other brands or on other systems** (layout offsets, widgets that cannot be added, failures to stop background processes, crashes, etc. may occur).
因为高度依赖私有系统窗口 inset 行为、`AppWidgetHost` 实现细节以及 Shizuku 授权流程，**不保证在其他品牌手机或其他系统上正常运行**（可能出现布局偏移、无法添加小组件、停止后台进程失败、崩溃等问题）。

Please evaluate the risks yourself before using it on a device that is not running HyperOS 4. Feedback on issues is welcome, but fixes are not guaranteed.
在非 HyperOS 4 的设备上使用前自行评估风险。欢迎反馈问题，但不保证修复。

## Disclaimer / 免责声明

- This project is a personal, non-commercial reimplementation; its visual style pays tribute to MeeGo / Nokia N9.
- 本项目是个人非商业的重新实现；其视觉风格致敬 MeeGo / Nokia N9。
- MeeGo, Nokia and related trademarks and interface designs belong to their respective owners; this project is not affiliated with or authorized by them.
- MeeGo、Nokia 及相关商标和界面设计归各自所有者所有；本项目与它们无关联，也未获其授权。
- If any icon, name or other asset in this project infringes copyright, please contact the author through the project Issues or the repository page, and the content will be removed immediately upon notice.
- 如本项目中的任何图标、名称或其他资源侵犯了版权，请通过项目 Issues 或仓库页面联系作者，收到通知后将立即移除相关内容。

## Acknowledgements / 致谢

- [Shizuku](https://github.com/RikkaApps/Shizuku) (RikkaApps) — privileged API access without root.
- [Open-Meteo](https://open-meteo.com/) and [ip-api](https://ip-api.com/) — free weather and geolocation data.
- [Photon](https://photon.komoot.io/) (Komoot) — multilingual geocoding based on OpenStreetMap, used for city search in non-Latin languages.

## Donate / 捐赠
- If you like this app and want to support its continued development, you can tip the author via WeChat. Support directly speeds up development.
- 如果你喜欢这款应用并想支持其持续开发，可以通过微信给作者打赏。支持会直接加速开发。
- ![Donation QR code](https://github.com/kouxiaofang/meego-launcher/blob/09d942cd11d8ce29e3d064a3ee6bab4fa01dde3d/wechatpay.png?raw=true)
