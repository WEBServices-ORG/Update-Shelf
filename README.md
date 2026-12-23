<img src="https://webservices-org.github.io/Update-Shelf/assets/product_page_icon-256.png" alt="Update Shelf logo" width="128" height="128">

# Update Shelf Releases

[Download 1.0.0 for macOS 27](https://github.com/WEBServices-ORG/Update-Shelf/releases/download/v1.0.0-build186/Update-Shelf-1.0.0-build186-Apple-Silicon.dmg) · [Sponsor on GitHub](https://github.com/sponsors/WEBServices-ORG) · [Support via PayPal](https://www.paypal.com/ncp/payment/VRVYW4BB3CH3L)

## Stable build

**Update Shelf 1.0.0 (build 186)** supports macOS 27 or later on Apple silicon. Filter apps and tools in the new native library, compare versions side by side and review the selected item in the inspector. Open the sidebar to find sources and Update Tools.

On eligible Macs, choose **Update Shelf → Check for Update Shelf Updates** to get 1.0.0. The app and disk image are Developer ID signed and notarized by Apple.

[Download 1.0.0](https://github.com/WEBServices-ORG/Update-Shelf/releases/download/v1.0.0-build186/Update-Shelf-1.0.0-build186-Apple-Silicon.dmg) · [1.0.0 release notes](https://github.com/WEBServices-ORG/Update-Shelf/releases/tag/v1.0.0-build186)

DMG SHA-256 `b9c54eb067292ae515dbdc579be33f70394b4e1bcdeb7a640ba5305ab97f0af8`

![Update Shelf 1.0.0 update candidates showing sample versions with ripgrep selected](https://webservices-org.github.io/Update-Shelf/assets/update-shelf-1.0.0-candidates-fhd.jpg)

[Product website](https://webservices-org.github.io/Update-Shelf/) · [All releases](https://github.com/WEBServices-ORG/Update-Shelf/releases)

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

On macOS 27 or later, download the DMG above, open it, and drag Update Shelf into Applications.
