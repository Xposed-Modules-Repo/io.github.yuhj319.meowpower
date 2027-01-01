<div align="center">
  <h1>MeowPower (喵力全开) — Xiaomi &amp; Redmi HyperOS LSPosed Module</h1>
  <p><strong>Fine-tune the Security Center on Xiaomi and Redmi devices running HyperOS or MIUI (compatible with 西米露)</strong></p>
  <p>HyperOS / MIUI LSPosed module for Xiaomi &amp; Redmi Security Center: charge limit, bypass charging, thermal &amp; Game Turbo tuning, keep-alive, and ad removal.</p>
  <p>
    <a href="https://github.com/Xposed-Modules-Repo/io.github.yuhj319.meowpower/releases"><img src="https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.yuhj319.meowpower?label=Release&amp;color=blue" alt="Release"></a>
    <a href="https://github.com/Xposed-Modules-Repo/io.github.yuhj319.meowpower/releases"><img src="https://img.shields.io/github/downloads/Xposed-Modules-Repo/io.github.yuhj319.meowpower/total?label=Downloads&amp;color=brightgreen" alt="Downloads"></a>
    <img src="https://img.shields.io/badge/Platform-HyperOS%20%2F%20MIUI-orange" alt="Platform: HyperOS / MIUI">
    <img src="https://img.shields.io/badge/LSPosed-API%20102-purple" alt="LSPosed API 102">
    <img src="https://img.shields.io/badge/Languages-%E4%B8%AD%E6%96%87%20%7C%20EN%20%7C%20%E6%97%A5%E6%9C%AC%E8%AA%9E-informational" alt="Languages: 中文 | EN | 日本語">
  </p>

[简体中文](README.md) | **English** | [日本語](README_JA.md)

</div>

Does overnight charging always stop at 80%? Does one-tap cleanup keep killing your background apps? Is the game sidebar still pushing guides and game boosters? **MeowPower** is an LSPosed module for Xiaomi and Redmi devices running HyperOS. It lets you set your own charging limit, keep apps running in the background, hide promotions, and copy live charging readings with a single tap.

| Item | Details |
| --- | --- |
| **Package name** | `io.github.yuhj319.meowpower` |
| **Supported systems** | Xiaomi / Redmi HyperOS |
| **LSPosed requirement** | LSPosed with support for `libxposed API 102` |
| **Fixed scope** | `com.miui.securitycenter` (Security service)<br>`com.miui.securityadd` (System service components, SecurityAdd) |
| **Interface languages** | 简体中文 (Simplified Chinese), English, 日本語 (Japanese)<br>**Note: In-app language switching is not yet available in current public releases.** For `15.8`, English users can download the standalone `MeowPower-15.8-en.apk` from [Releases](https://github.com/Xposed-Modules-Repo/io.github.yuhj319.meowpower/releases/tag/1000008-15.8). |
| **Root access** | Required for live charging monitoring, persistent changes, and the in-app "Restart Scope" button |

---

## Core Features (Charging Control / Thermals / Game Turbo / Ad Removal)

Go to **Features → Security service** and open the category you want. The **Details** option next to each switch explains which system behavior it changes.

### Charging Protection

- **Nighttime charging**: Separately block nighttime charging protection from starting and from writing its status, preventing this policy from stopping charging at 80%.
- **General protection and charging limit**: Block general charging protection from triggering and from writing data. If you keep general protection enabled and turn on **Rewrite limit percentage**, you can set the threshold to **50%–100%**. Turn off threshold rewriting to restore the official threshold.
- **Fast charging, docking, and wireless charging**: Leave fast charging to the system, force it on, or force it off. Separate switches are available for pogo pin dock protection and silent wireless charging.
- **Bypass charging**: Leave the system behavior unchanged, prevent bypass charging from starting automatically, or prevent it from stopping automatically, depending on whether your device supports bypass charging.
- **Battery health**: Rewrite the health level read by the system, or independently rewrite the percentage shown on the charging protection page. Leave the displayed value blank to read the system data again.

### Performance and Power

- **Regular battery saver**: Individually prevent battery saver mode from lowering the refresh rate or brightness, shortening the screen timeout, disabling the always-on display, or turning off 5G or synchronization. Separate options are also available for Wi-Fi antennas, vibration, wake gestures, and the cooling fan.
- **Ultra battery saver**: Adjust policies that disable apps, freeze auto-start, remove animations, restrict the notification shade, and reduce touch responsiveness.
- **Performance and thermals**: Block some power mode switches, high-temperature assessments, and thermal throttling policies. The available adjustments depend on your ROM and device model.

### Gaming and Graphics

- **Game policies**: Set a performance profile, keep Game Turbo enabled, prevent settings from resetting when you exit a game, and retain acceleration policies when the game moves to the background. Game network acceleration, speed-limit timers, dynamic performance, and slow charging during gaming can each be configured separately.
- **Graphics**: Switches for frame interpolation, super resolution, and graphics capability checks. Frame interpolation and super resolution can be enabled independently; actual results depend on the device and the game.
- **Game toolbox**: Expand the range of apps available in the sidebar, show or hide the sidebar, and make the toolbox use the sidebar as its entry point. On devices with native floating windows, you can adjust the minimum ROM version required for the global sidebar.

### System and Background Apps

- **Processes and cleanup**: Separately block one-tap cleanup from killing background apps, force stopping, killing processes by PID, and removing recent tasks. You can also enable protection for locked apps.
- **Auto-start and permissions**: Configure auto-start, background launches, chained launches, and some MIUI AppOps policies. In Settings, **"Don't hook auto-start and permission allowances at all"** is enabled by default for new configurations and skips registration of the related hooks. Existing configurations retain the previously saved choice.

### Network and Security

- **Network policies**: Control Wi-Fi, mobile data, background network access, disconnection when a data limit is exceeded, and hotspot data usage. You can also adjust temporary network rules, default roaming behavior, and cloud-controlled network disconnection policies.
- **Installation and protection**: Protect the installer process and adjust behaviors such as installation checks, privacy-screen triggers, App lock, and recent-task thumbnails. You can also prevent security scans from automatically disabling ADB.

### Privacy and Content

- **Analytics and diagnostics**: Disable OneTrack, legacy Analytics, OneTrack crash reporting, and Ultra battery saver diagnostic uploads in the Security service.
- **Ads and recommendations**: Hide standard ad cards in Security Center, disable cloud recommendation requests from the home page and Security (手机管家), and remove the related ad placements from the data usage assistant, scan results, app management, first-aid toolkit, and performance optimization results.
- **Sidebar promotions**: Hide in-game Xunyou reward offers, game guide sites, and similar promotional entries and pop-up bubbles.

---

## SecurityAdd Extensions

Go to **Features → System service components** to adjust the following options.

### Battery Saver, Gaming, and GPU

- **Ultra battery saver**: Set the limit on personally selected apps to **6–60 apps**. Choose whether the list of candidate apps includes system apps and cloned apps, and whether to apply the extreme-cold whitelist.
- **Gaming and GPU tuning**: Unlock GPU tuning options, edit the game whitelist, and choose between the system default, power saving, balanced, and high-quality graphics presets. Additional switches are available for UPQ2 super resolution and game HDR.

### Touch, Haptics, and Other Extensions

- **Touch and haptic enhancements**: Unlock advanced touch settings with four levels: **Default, Sensitive, Super sensitive, and Ultra responsive**. You can also enable the 4D gaming haptics option.
- **Voice changer and network acceleration**: Configure the availability of the in-game voice changer and toggle dedicated-network acceleration for games.
- **System injection and assistance**: Adjust input simulation settings and configure the availability of Kids space.
- **Privacy and content**: Disable OneTrack analytics and crash reporting, game web analytics, Game Turbo news recommendations, and LinkBoost game network diagnostic uploads.

---

## Home & Utilities

### Live Charging Monitor

- **Live readings (root required)**: View battery level, charging status, current, power, voltage, temperature, and battery health.
  - After a successful reading, you can copy the values together with the sampling time.
  - The refresh interval can be set to **2, 5, 10, or 30 seconds**. The default is 2 seconds.

### Settings and Configuration Management

- **Language**: Supports Simplified Chinese, English, and Japanese. Choose a language manually or follow the system. If none of the languages in your system's language list has a translation, English is used. **Note: In-app language switching is not yet available in current public releases.** For `15.8`, English users can download the standalone `MeowPower-15.8-en.apk` from [Releases](https://github.com/Xposed-Modules-Repo/io.github.yuhj319.meowpower/releases/tag/1000008-15.8).
- **Configuration backup and restore**: Export your switch settings as JSON or import them from a file to restore your settings after reinstalling or switching devices.
- **Debug logs**: Record details of intercepted hook calls. Search the LSPosed logs for `MeowPower` to view them.
- **Persistence**: Write supported options to system properties and Android Settings. The original values are backed up before changes are applied.

> [!WARNING]
> Persistent changes may remain in effect after the module is disabled or uninstalled. To undo them, restore the original values in the app before disabling or uninstalling the module.

---

## Installation & LSPosed Scope

1. Install the APK.
2. Enable **MeowPower (喵力全开)** in LSPosed and make sure the fixed scope includes:
   - Security service (`com.miui.securitycenter`)
   - System service components (`com.miui.securityadd`)
3. Restart the target processes or reboot your phone. You can also use the **Restart Scope** button in the app.
4. Open the module and confirm on the home page that LSPosed is connected. Then go to **Features** and adjust the switches as needed. On first launch, you can also change the language on the support page. **Note: In-app language switching is not yet available in current public releases.** For `15.8`, English users can download the standalone `MeowPower-15.8-en.apk` from [Releases](https://github.com/Xposed-Modules-Repo/io.github.yuhj319.meowpower/releases/tag/1000008-15.8).

> [!NOTE]
> Live charging monitoring, persistence, and the in-app **Restart Scope** button require root access.

---

## Compatibility & Notes

- **Hardware limitations**: Fast charging, bypass charging, and game graphics are limited by your device's hardware capabilities.
- **Failed persistent writes**: If some persistent entries fail to write, check the results in the app. Write access depends on the device and its SELinux policy.
- **Switches stop working after system component updates**: If individual switches stop working after a system component update, note your device model, ROM, component versions, and the affected switches, and check the `MeowPower` entries in the LSPosed logs. The module attempts to relocate hooks in the background using semantic fingerprints.
