# Installation guide

## Chromium-based browsers

Supported build targets: Chrome, Edge, Brave, Opera, Vivaldi, 360 and QQ Browser.

1. Download the ZIP whose name matches your browser from the [latest release](https://github.com/3117445725-hash/temu-multistore-order-extractor/releases/latest).
2. Extract the ZIP to a local folder.
3. Open the browser's extension management page:
   - Chrome: `chrome://extensions`
   - Edge: `edge://extensions`
   - Brave: `brave://extensions`
   - Opera: `opera://extensions`
   - Vivaldi: `vivaldi://extensions`
4. Enable Developer mode.
5. Select **Load unpacked** and choose the extracted folder containing `manifest.json`.
6. Open Temu Seller Center, navigate to the order list and refresh the page.
7. Open the extension and start collection.

## Firefox

1. Download `TemuOrderExtractor-firefox-v1.2.1.zip`.
2. Extract it.
3. For temporary testing, open `about:debugging#/runtime/this-firefox`, choose **Load Temporary Add-on**, and select `manifest.json`.
4. Temporary add-ons are removed when Firefox closes. A persistent release requires Mozilla signing and distribution.

## Safari

The Safari target is a build artifact only. Safari distribution requires Apple's Safari Web Extension packaging, signing and installation workflow. The ZIP is not a signed Safari extension and cannot be installed directly as a store release.

## Data handling

The extension processes Temu order details and generates the workbook locally in the browser. It does not need a Python process, local HTTP service, command window, or localhost port. The GitHub connection is used only to check public release metadata and download extension packages.

Recipient information is accessed only through the normal authorization and disclosure controls presented by Temu. The extension does not bypass Temu account permissions.

## Updating

The extension popup includes a **Cloud Update** section. The update source is preconfigured as:

`3117445725-hash/temu-multistore-order-extractor`

When the popup opens, the extension automatically checks the latest public release. If a newer release exists, choose **Download new package**.

A manually loaded developer-mode extension cannot silently replace its own files. After downloading a new package, extract it and reload or replace the unpacked extension from the browser's extension management page. Browser-store installations use their respective signed store update channels.
