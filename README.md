<img src="https://webservices-org.github.io/Update-Shelf/assets/product_page_icon-256.png" alt="Update Shelf logo" width="128" height="128">

# Update Shelf for macOS

Compare installed and available versions of your Mac apps and command-line tools. Review supported updates in one place and open the developer’s updater for the rest.

[Download 1.1.5 for Mac](https://github.com/WEBServices-ORG/Update-Shelf/releases/download/v1.1.5-build198/Update-Shelf-1.1.5-build198-Apple-Silicon.dmg) · [Sponsor on GitHub](https://github.com/sponsors/WEBServices-ORG) · [Support via PayPal](https://www.paypal.com/ncp/payment/VRVYW4BB3CH3L)

**Stable 1.1.5 · Build 198** · Free for Apple silicon Macs running macOS 27 or later. The app and DMG are signed with Developer ID and notarized by Apple.

[![Update Shelf 1.1.5 library showing sample apps and tools with HandBrake selected](https://webservices-org.github.io/Update-Shelf/assets/update-shelf-1.1.5-library-fhd.jpg)](https://webservices-org.github.io/Update-Shelf/assets/update-shelf-1.1.5-library-fhd.jpg)

## Install or upgrade

- **First install** — Open the DMG, drag Update Shelf into Applications, then launch it and choose **Check for updates** to scan your Mac.
- **Existing installation** — Choose **Update Shelf → Check for Update Shelf Updates** to upgrade Update Shelf itself.

[1.1.5 release notes](https://github.com/WEBServices-ORG/Update-Shelf/releases/tag/v1.1.5-build198) · [Product website](https://webservices-org.github.io/Update-Shelf/) · [All releases](https://github.com/WEBServices-ORG/Update-Shelf/releases)

## What changed in 1.1.5

Update Shelf now filters out Homebrew release candidates such as Hermes Agent 1.1.0,rc.2 from new checks and saved results. A newer stable release can still appear even if you have a release candidate installed.

## Review updates

Filter by app, tool or source. Compare versions side by side, then select an item to inspect its details. Refresh saved results before installing or removing software.

![Update Shelf 1.1.5 update candidates showing sample versions with ripgrep selected](https://webservices-org.github.io/Update-Shelf/assets/update-shelf-1.1.5-candidates-fhd.jpg)

- **Check:** Homebrew apps and tools, global npm packages, uv tools, connected GitHub releases, and supported built-in app update sources. Coverage varies. Unknown versions stay unknown.
- **Install** eligible Homebrew, npm, and uv updates through a reviewed queue. App Store updates are managed by Apple. Other vendor updates are available through their own updater or website.
- **Organize:** search, name/size sorting, postponement until tomorrow or next week, ignore-app and skip-version controls.
- **Review outcomes:** searchable, filterable history distinguishes verified changes, failures, and results needing another check. Check again does not install anything.
- **Connect sources** by mapping GitHub releases or bookmarking a developer website. Optional GitHub CLI checks can use a personal access token saved in macOS Keychain.
- **Choose automation:** separately enabled scheduled checks and a separately enabled automatic tier limited to one eligible Homebrew app per successful cycle. Opening the app never starts an update check.

## Verify the download

DMG SHA-256 `718281bed691312199e06823bea6f260d187f38db70a941d1dc12616f159ba8c`

All 444 automated tests passed. The installed app passed the Homebrew bridge check on Apple silicon.
