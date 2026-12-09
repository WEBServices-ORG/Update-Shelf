<img src="docs/assets/product_page_icon-256.png" alt="Update Shelf logo" width="128" height="128">

# Update Shelf Releases

## Current stable release

**Update Shelf 0.9.97 (build 177)** for Apple silicon Macs running macOS 14 or later. The app is free to download. [Support development via PayPal](https://www.paypal.com/ncp/payment/VRVYW4BB3CH3L)

[Download page](https://webservices-org.github.io/Update-Shelf/) · [Release notes](https://github.com/WEBServices-ORG/Update-Shelf/releases/tag/v0.9.97-build177)

Needs attention now reports outdated Homebrew receipts when the app already matches the catalog. MPluginManager shows the developer’s installer version alongside the macOS installer receipt.

Update Tools adds **Adopt Apps** for supported matches, **Update Homebrew**, **Homebrew Doctor**, cleanup previews, and a reviewed global npm update.

Opening or reopening Update Shelf shows saved results without starting an update check. Manual checks and separately enabled scheduled checks remain available. Saved results cannot authorize installation until refreshed. Broader release QA remains partial.

The app and disk image are Developer ID signed, Apple-notarized, and stapled.

All 425 automated tests passed across 53 suites, along with the broker and scheduled-lock checks. The Homebrew controls and targeted scan results were verified on macOS 27.2.1. Five checks reported a temporary GitHub rate limit.

Source coverage varies. App Store updates remain managed by Apple; unsupported app updaters are handoffs, not direct installs. Broader keyboard/VoiceOver, second-Mac/standard-account, natural timer delivery across sleep, and failure/denial coverage remain unfinished. Stable designation does not claim those checks passed.

## App preview

![Update Shelf Homebrew on Disk with storage measurements and cleanup preview buttons](docs/assets/update-shelf-0.9.97-screenshot-fhd.jpg)

Update Shelf 0.9.97 build 177 · Homebrew on Disk

## What the app does

Update Shelf finds supported updates for Mac apps and tools, installs eligible updates after review, and directs you to the responsible app or store for the rest.

- **Check:** Homebrew apps and tools, global npm packages, uv tools, connected GitHub releases, and supported built-in app update sources. Coverage varies; unknown versions stay unknown.
- **Install** eligible Homebrew, npm, and uv updates through a reviewed queue. App Store updates are managed by Apple. Other vendor updates are available through their own updater or website.
- **Organize:** search, name/size sorting, postponement until tomorrow or next week, ignore-app and skip-version controls.
- **Review outcomes:** searchable, filterable history distinguishes verified changes, failures, and results needing another check. Check again does not install anything.
- **Connect sources** by mapping GitHub releases or bookmarking a developer website. Optional GitHub CLI checks can use a personal access token saved in macOS Keychain.
- **Choose automation:** separately enabled scheduled checks and a separately enabled automatic tier limited to one eligible Homebrew app per successful cycle. Opening the app never starts an update check.

Not every Mac app or plug-in is covered. An update candidate is not necessarily installable here. Signing/notarization and targeted tests do not mean broader QA is complete.

## Install

[Download Update-Shelf-0.9.97-build177-Apple-Silicon.dmg](https://github.com/WEBServices-ORG/Update-Shelf/releases/download/v0.9.97-build177/Update-Shelf-0.9.97-build177-Apple-Silicon.dmg), open it, and drag Update Shelf into Applications.

DMG SHA-256 `ccd35b6043e12af10f0f5979cb7cece559fd4dc3b7731b860c4c0e538aa31c2b`
