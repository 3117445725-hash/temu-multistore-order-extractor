# Temu Multi-Store Order Extractor

Official public distribution repository for the Temu multi-store order extractor browser extension.

## Latest release

The latest public ZIP release is **v1.2.9**. Download the browser-specific package from the [v1.2.9 release](https://github.com/3117445725-hash/temu-multistore-order-extractor/releases/tag/v1.2.9).

Download the ZIP that matches your browser from the [Releases page](https://github.com/3117445725-hash/temu-multistore-order-extractor/releases).

| Browser | Release asset |
|---|---|
| Chrome | `TemuOrderExtractor-chrome-v1.2.9.zip` |
| Edge | `TemuOrderExtractor-edge-v1.2.9.zip` |
| Brave | `TemuOrderExtractor-brave-v1.2.9.zip` |
| Opera | `TemuOrderExtractor-opera-v1.2.9.zip` |
| Vivaldi | `TemuOrderExtractor-vivaldi-v1.2.9.zip` |
| 360 Browser | `TemuOrderExtractor-360-v1.2.9.zip` |
| QQ Browser | `TemuOrderExtractor-qq-v1.2.9.zip` |
| Firefox | `TemuOrderExtractor-firefox-v1.2.9.zip` |
| Safari | `TemuOrderExtractor-safari-v1.2.9.zip` |

Release assets include the browser extension, bundled Excel template and local workbook-generation engine. SHA-256 values are published in `checksums.json`.

## Installation

1. Download and extract the ZIP for your browser.
2. Open the browser's extensions management page.
3. Enable Developer mode (for Chromium-based browsers).
4. Choose **Load unpacked** and select the extracted extension directory.
5. Open Temu Seller Center, refresh the order page and open the extension.

For browser-specific notes and limitations, see [INSTALL.md](INSTALL.md).

## Design

- Browser-only order processing and Excel generation.
- No local Python service, localhost listener, command window or separate runtime is required.
- Order, recipient and price data remain in the browser's local extension storage.
- Non-store ZIP builds can check this repository's public latest release for updates. The Chrome ZIP build checks the static cloud manifest at `update-manifest.json` first, with the GitHub Releases API as a fallback. It offers the matching browser ZIP for download; unpacked Chrome installations still require the browser's normal extension reload/update confirmation.
- Browser-store releases must follow each store's signing and review requirements.

## Compatibility note

The 360 and QQ browser packages require a Chromium kernel with the extension APIs used by the build. Safari distribution requires Apple's Safari Web Extension signing and packaging workflow; the ZIP alone is not a signed Safari App Store extension.

## Privacy

See the [Privacy Policy](PRIVACY.md). The extension processes order and recipient details locally in the browser and exports the workbook to the user's device; it does not send order or recipient records to the publisher.

## Chrome Web Store distribution

A separate Chrome Web Store submission package is being prepared for Unlisted distribution. It is not yet published. Once installed from the Chrome Web Store, Chrome will manage extension updates through the official store channel. The public ZIP releases remain for developer-mode installation on other supported browsers.

## Chrome Web Store update automation

The first Chrome Web Store item must be created and submitted manually in the Developer Dashboard. After the Unlisted item has been published once, the repository includes a manual GitHub Actions workflow at `.github/workflows/publish-cws.yml` for subsequent Chrome Web Store API v2 uploads and submissions.

Before running the workflow:
1. Upload a CWS-specific ZIP as a GitHub Release asset named `TemuOrderExtractor-chrome-cws-vX.Y.Z.zip` under tag `vX.Y.Z`.
2. Add these encrypted GitHub Actions repository secrets: `CWS_PUBLISHER_ID`, `CWS_EXTENSION_ID`, `CWS_CLIENT_ID`, `CWS_CLIENT_SECRET`, and `CWS_REFRESH_TOKEN`.
3. Run **Publish Chrome Web Store Unlisted update** from Actions and enter the matching version.

The workflow uses Chrome Web Store API v2. It uploads the exact versioned ZIP, checks upload status, and submits the update for review. It does not bypass Google's review process. Never put OAuth credentials in source files or chat messages.

## Scope

This repository contains public installation packages, release notes, checksums and installation documentation only. It does not contain the development workspace, local helper scripts, credentials, or data collected from Temu orders.
