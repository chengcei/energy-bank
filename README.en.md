# Energy Bank 🌱

**Make time for what matters to you.**

[简体中文](README.md) · [Report a problem](https://github.com/chengcei/energy-bank/issues) · [Suggest an improvement](https://github.com/chengcei/energy-bank/issues/new)

Energy Bank is an Android time-management app. Treat focus as a deposit and entertainment as spending, with Xiaoyuan by your side.

This repository contains the product overview, updates and feedback. The application source code and APK downloads are not published here.

## A bank for your time

- **Set your budget:** choose a daily entertainment allowance, focus duration and reward. The defaults are 60 minutes of entertainment per day and a 5-minute reward for completing 25 minutes of focus.
- **Deposit focus time:** allow yourself an optional preparation period, then confirm when you are ready to begin.
- **Track entertainment spending:** select apps to manage. With the required system access enabled, their usage reduces your allowance; when it runs out, Energy Bank brings you back to the app.
- **Meet Xiaoyuan:** choose a male or female companion with matching built-in Chinese and English voice prompts. Light, dark and system themes are available.
- **Liquid-glass navigation:** the bottom navigation follows swipes with a spring indicator and compatibility effects for older Android versions.
- **Choose quiet reminders:** optional focus Do Not Disturb and system screen pinning. Completion reminders are silent by default during Do Not Disturb, with a vibration-only option subject to system settings.
- **Keep it local:** core features work without an account. An optional local account supports an encrypted transfer string plus your original password to restore the exported account and ledger snapshot on another device. There is no automatic cloud sync.

## Screenshots

The screenshots below show the Chinese interface. English is also available in the app.

<p>
  <img src="docs/images/home.png" width="300" alt="Home: available time, Xiaoyuan, focus deposits, entertainment spending and the focus button">
  <img src="docs/images/settings.png" width="300" alt="Settings: companion, focus options, daily agreement, appearance, language and author links">
</p>

## Current status

**Current development version: 0.8.3-beta · Android beta**

Recent work includes:

- Refined liquid-glass bottom navigation with swipe following, a spring indicator and older-version compatibility effects.
- Shorter permission explanations for Do Not Disturb, screen pinning, accessibility and background reminders.
- A runtime notification permission flow on Android 13 and above.
- Local accounts, encrypted transfer strings, male and female Xiaoyuan voices, focus timing, energy credits and entertainment limits remain available.
- The support page has a payment-method picker, but the Alipay and overseas checkout destinations are still being verified. Unverified payment links are not enabled in the app.
- The theme button now switches directly between light and dark mode with a crossfade, and settings cards and regular options have smoother motion feedback.

Emulator checks are complete and physical-device testing is in progress. 0.8.2-beta has launched successfully on an OPPO Reno5 5G running Android 13. The latest permission-flow build still needs to be reinstalled for continued acceptance testing. The main checks are lock-screen and background reminders, entertainment deductions, permission flow, and layout at different screen sizes and font scales.

The app has not launched on an app store. Contact the author through the social profiles below about test builds and volunteer testing.

The current UI test build is 0.8.3-beta.

The UI remains Kotlin and Jetpack Compose. Rust is reserved for a possible standalone accounting-core experiment instead of a full rewrite.

See [CHANGELOG.md](CHANGELOG.md) for the update history.

## Feedback

Please use [Issues](https://github.com/chengcei/energy-bank/issues) and include:

1. Device brand and model, Android version and app version.
2. Steps to reproduce, expected behaviour and what actually happened.
3. For reminder problems, whether the screen was locked, the app was in the background, or Do Not Disturb or battery saver was enabled.
4. For permission problems, whether the system prompt appeared and what you selected.
5. A screenshot or short recording, if convenient.

Do not post passwords, encrypted transfer strings, payment information or recordings containing private notifications.

## Author

[BiliBili](https://space.bilibili.com/3706947765274901) · [YouTube](https://www.youtube.com/@Chengcei) · [X](https://x.com/Chengcei_yt) · [GitHub](https://github.com/chengcei)

© 2026 Chengcei. All rights reserved.
