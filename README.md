# XLR8 Guard

XLR8 Guard removes ads from the apps you choose, together with the empty space they leave, so the app's own content fills the gap.

It blocks current ad SDKs, including ironSource LevelPlay, Unity Ads, Vungle, Google AdMob and Ad Manager, and AppLovin MAX, as well as many older networks. When an ad is blocked, the app is told no ad was available, so it doesn't sit waiting for one.

## Setup

1. Enable XLR8 Guard in LSPosed Manager. On Android 11 and newer, also add **System Framework** to its scope and reboot once. This lets the apps you clean see XLR8 Guard, and only XLR8 Guard, so they can report what was blocked.
2. Add the apps you want cleaned to its scope. Then switch them on in XLR8 Guard, or set **Block ads in** to **All apps**.
3. Restart those apps. Changes apply the next time each app starts.

## Options

- **URL filtering**, per app: also blocks ad addresses loaded in web pages. If it breaks a site, add the site to **URL filtering exceptions** in Settings.
- **DNS for cleaned apps**, in Settings: cleaned apps look up addresses with AdGuard, NextDNS or another DNS over HTTPS provider instead of the phone's DNS. Web pages and game engines inside those apps still use the phone's DNS.
- Light, dark or system theme.

## Source and support

Source code, issues and the full changelog: https://github.com/XLR8Labs-io/xlr8-guard

XLR8 Guard continues [MinMinGuard](https://github.com/chiehmin/MinMinGuard) by FatMinMin and contributors. It is licensed under GPL-3.0.
