<img src="https://webservices-org.github.io/Update-Shelf/assets/product_page_icon-256.png" alt="Update Shelf logo" width="128" height="128">

# Update Shelf Releases

[Download RC4 for macOS 27](https://github.com/WEBServices-ORG/Update-Shelf/releases/download/v1.0.0-rc.4-build183/Update-Shelf-1.0.0-rc.4-build183-Apple-Silicon.dmg) · [Sponsor on GitHub](https://github.com/sponsors/WEBServices-ORG) · [Support via PayPal](https://www.paypal.com/ncp/payment/VRVYW4BB3CH3L)

## Stable build

**Update Shelf 0.9.99 (build 179)** for Apple silicon Macs running macOS 14 or later. The app is free to download. The app source code is private.

[Product website](https://webservices-org.github.io/Update-Shelf/) · [Public releases](https://github.com/WEBServices-ORG/Update-Shelf/releases)

When an installed app already matches the Homebrew catalog, an older local receipt appears only in Technical details. Failed checks and ownership issues still appear in Needs attention.

Choose **Browse Homebrew Casks** under **Update Tools** to search by app name, cask token, or description. See catalog versions and open official cask pages. The catalog loads on opening and with **Refresh Catalog**.

Update Tools also includes **Adopt Apps** for supported matches, **Update Homebrew**, **Homebrew Doctor**, cleanup previews, and a reviewed global npm update.

Opening or reopening Update Shelf shows saved results without starting an update check. Manual checks and separately enabled scheduled checks remain available. Saved results cannot authorize installation until refreshed. Broader release QA remains partial.

The app and disk image are Developer ID signed, Apple-notarized, and stapled.

All 428 automated tests passed across 54 suites, along with the broker and scheduled-lock checks. Live catalog loading, filtering, empty search results, and refresh were verified on macOS 27.2.1.

Source coverage varies. App Store updates remain managed by Apple; unsupported app updaters are handoffs, not direct installs. Broader keyboard/VoiceOver, second-Mac/standard-account, natural timer delivery across sleep, and failure/denial coverage remain unfinished. Stable designation does not claim those checks passed.

## Release candidate

**Update Shelf 1.0.0 RC4 (build 183)** supports macOS 27 Golden Gate on Apple silicon. Test administrator permission independently of Homebrew. RC4 adds support for Homebrew revision 62e3a41da2. You can protect individual apps from bulk updates and exclude selected GitHub repositories from checks.

On eligible Macs, choose **Update Shelf → Check for Update Shelf Updates** to get RC4. The stable build 179 download is currently unavailable. RC4 requires macOS 27.

[Download RC4](https://github.com/WEBServices-ORG/Update-Shelf/releases/download/v1.0.0-rc.4-build183/Update-Shelf-1.0.0-rc.4-build183-Apple-Silicon.dmg) · [RC4 release notes](https://github.com/WEBServices-ORG/Update-Shelf/releases/tag/v1.0.0-rc.4-build183)

DMG SHA-256 `02cc6bb6032182ff22c56f76d9b113737fea114f42cdcae5bace09134fab9d70`

![Update Shelf 1.0.0 RC4 Homebrew Cask Catalog showing a search for audio editors](https://webservices-org.github.io/Update-Shelf/assets/update-shelf-1.0.0-rc.4-screenshot-fhd.jpg)

## Stable app preview

![Update Shelf Homebrew Cask Catalog showing a search for music players](https://webservices-org.github.io/Update-Shelf/assets/update-shelf-0.9.99-screenshot-fhd.jpg)

Update Shelf 0.9.99 build 179 · Homebrew Cask Catalog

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

On macOS 27, download the release candidate DMG above, open it, and drag Update Shelf into Applications.

Historical build 179 DMG SHA-256 `c1642b125ab33e25faa3cc9707bd787c626b7d93a4b1a23ef3eefd2cdf6882f7`
