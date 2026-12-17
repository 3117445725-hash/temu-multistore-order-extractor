# Temu Multi-Store Order Extractor

Official public distribution repository for the Temu multi-store order extractor browser extension.

## Latest release

The current release is **v1.2.1**.

Download the ZIP that matches your browser from the [Releases page](https://github.com/3117445725-hash/temu-multistore-order-extractor/releases).

| Browser | Release asset |
|---|---|
| Chrome | `TemuOrderExtractor-chrome-v1.2.1.zip` |
| Edge | `TemuOrderExtractor-edge-v1.2.1.zip` |
| Brave | `TemuOrderExtractor-brave-v1.2.1.zip` |
| Opera | `TemuOrderExtractor-opera-v1.2.1.zip` |
| Vivaldi | `TemuOrderExtractor-vivaldi-v1.2.1.zip` |
| 360 Browser | `TemuOrderExtractor-360-v1.2.1.zip` |
| QQ Browser | `TemuOrderExtractor-qq-v1.2.1.zip` |
| Firefox | `TemuOrderExtractor-firefox-v1.2.1.zip` |
| Safari | `TemuOrderExtractor-safari-v1.2.1.zip` |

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
- The extension checks this repository's public latest release for updates. The update source is preconfigured; no manual repository entry is required.
- Browser-store releases must follow each store's signing and review requirements.

## Compatibility note

The 360 and QQ browser packages require a Chromium kernel with the extension APIs used by the build. Safari distribution requires Apple's Safari Web Extension signing and packaging workflow; the ZIP alone is not a signed Safari App Store extension.

## Privacy

See the [Privacy Policy](PRIVACY.md). The extension processes order and recipient details locally in the browser and exports the workbook to the user's device; it does not send order or recipient records to the publisher.

## Chrome Web Store distribution

A separate Chrome Web Store submission package is being prepared for Unlisted distribution. It is not yet published. Once installed from the Chrome Web Store, Chrome will manage extension updates through the official store channel. The public ZIP releases remain for developer-mode installation on other supported browsers.

## Scope

This repository contains public installation packages, release notes, checksums and installation documentation only. It does not contain the development workspace, local helper scripts, credentials, or data collected from Temu orders.
