<p align="center"><img src="assets/banner.png" alt="Winfluencers: earn from your own coupon code." width="100%"></p>

<p align="center"><a href="https://github.com/Winvestour/winfluencers/releases/latest"><b>Download for Windows or Linux</b></a> &nbsp;·&nbsp; <a href="https://play.google.com/store/apps/details?id=com.winvestour.influencer"><b>Google Play</b></a> &nbsp;·&nbsp; <a href="https://www.winvestour.com/winfluencers"><b>Open in the browser</b></a></p>

# Winfluencers

Winfluencers is Winvestour's influencer program. You get a personal coupon code: your followers get a discount on Winvestour products, and you earn a share of every sale made with it, including the customer's renewals.

<img src="assets/how-it-works.png" alt="How Winfluencers works: 1. Apply; 2. Connect your accounts; 3. Share your coupon; 4. Get paid" width="100%">

## Inside Winfluencers

The application screen: join as an individual influencer, as an agency managing several creators, or through an agency in your country.

<a href="https://www.winvestour.com/winfluencers"><img src="assets/join.webp" alt="Winfluencers application screen with the three ways to join" width="100%"></a>

## What you get

- **A personal coupon code** that gives your followers a discount.
- **Commission on every sale** made with your code, and on each renewal after it.
- **One code for everything:** Wommerce, Wocial, hosting and domains.
- **A live earnings dashboard** where every payment can be traced to its order.
- **For agencies:** manage many influencers, run bulk campaigns, see reports and split commissions.

## Joining

Joining is free: no application fee, no monthly charge and no minimum sales. A free Winvestour account is all you need. Your earnings build up in your dashboard, and you can withdraw as soon as your balance passes the payout threshold.

## Download

| Platform | How to get it |
|---|---|
| Windows 10/11 | `.exe` or `.msi` from the [latest release](https://github.com/Winvestour/winfluencers/releases/latest) |
| Linux | `.deb`, `.rpm` or `.AppImage` from the [latest release](https://github.com/Winvestour/winfluencers/releases/latest) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.winvestour.influencer), or the [direct APK](https://www.winvestour.com/downloads/Winfluencers.apk) for devices without Play Store |
| Any browser | [winvestour.com/winfluencers](https://www.winvestour.com/winfluencers), same account and data |

The Windows installer is not code-signed yet, so Windows may show an "unknown publisher" prompt. It is built in the open from this repository by GitHub Actions, so you can check exactly what you install.

## Questions

<details><summary><b>Do I need a big following?</b></summary><br>
No. There is no minimum follower count. Your earnings depend on the sales made with your code.
</details>

<details><summary><b>Is the commission one-off?</b></summary><br>
No. As long as the customer you brought keeps their subscription, you earn on every renewal.
</details>

<details><summary><b>Which products can I promote?</b></summary><br>
All Winvestour products: Wommerce plans, Wocial, hosting and domains. One code works for all of them.
</details>

More answers on the [Winfluencers page](https://www.winvestour.com/winfluencers).

## About this repository

This is the native desktop app for Winfluencers: a small [Tauri v2](https://tauri.app) window, about 2 MB, that opens the live Winfluencers web app. Everything Winfluencers does (campaigns, account verification, earnings tracking and payouts) runs on the web and is the same on every platform. This repository only holds the native wrapper:

- a branded, frameless rose title bar
- a single instance: opening it again focuses the open window
- window size and position remembered between launches
- no application logic, no telemetry, no bundled secrets

To build it yourself you need [Rust](https://rustup.rs), [Node.js](https://nodejs.org) 20+ and the [Tauri prerequisites](https://tauri.app/start/prerequisites/):

```bash
npm install
npm run tauri build
```

Installers land in `src-tauri/target/release/bundle/`. macOS builds are not planned.

## More from Winvestour

One Winvestour account works across all four apps.

<table><tr>
<td align="center" valign="top" width="33%"><a href="https://github.com/Winvestour/wommerce"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-wommerce.png" width="48" alt=""><br><b>Wommerce</b></a><br><sub>Online store</sub></td>
<td align="center" valign="top" width="33%"><a href="https://github.com/Winvestour/wocial"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-wocial.png" width="48" alt=""><br><b>Wocial</b></a><br><sub>Social media</sub></td>
<td align="center" valign="top" width="33%"><a href="https://github.com/Winvestour/wellers"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-wellers.png" width="48" alt=""><br><b>Wellers</b></a><br><sub>Reseller program</sub></td>
</tr></table>

<p align="center"><sub>Made by <a href="https://www.winvestour.com">Winvestour LLC</a>. Keep buzzing.</sub><br><sub><a href="https://www.winvestour.com">Website</a> · <a href="https://www.winvestour.com/contact">Contact</a> · <a href="https://www.winvestour.com/privacy">Privacy</a> · <a href="https://www.winvestour.com/terms">Terms</a> · <a href="https://x.com/winvestour">X</a> · <a href="https://instagram.com/winvestour">Instagram</a> · <a href="https://www.tiktok.com/@winvestour">TikTok</a> · <a href="https://www.youtube.com/@Winvestour">YouTube</a></sub></p>

## Licence

MIT, see [LICENSE](LICENSE).
