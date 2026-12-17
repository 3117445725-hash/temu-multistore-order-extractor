# Privacy Policy — Temu Multi-Store Order Extractor

**Effective date:** 17 December 2026

## 1. Purpose

Temu Multi-Store Order Extractor is a browser extension for the account holder or an authorized operator to collect order information visible in the Temu Seller Center order pages, optionally read order details needed for the export, match order prices with the supported price page, and generate an Excel workbook on the user's device.

## 2. Information accessed and processed

When the user explicitly starts a collection task, the extension may read information displayed in the user's authenticated Temu Seller Center pages, including:

- Store name and order identifiers;
- Order and sub-order identifiers, SKU/product identifiers, order status and order dates;
- Order prices and related shipping/order fields available to the user;
- Recipient name, delivery address, postal code and phone number when the Temu page exposes those fields and the user runs the corresponding order-detail collection;
- Price information visible on the supported price page when the user uses the price-matching feature.

This information can include personal information relating to the recipient. The extension processes it locally in the browser to perform the requested collection and create the Excel file.

## 3. Local storage and export

Collection state and the data required to resume or export a task are stored in the browser's extension-local storage. The generated Excel workbook is created and downloaded locally by the browser.

The extension does not send order records, recipient names, delivery addresses, phone numbers, order identifiers, price records, Temu session cookies, or Temu login credentials to the extension publisher or to a publisher-operated server.

Users are responsible for handling exported workbooks securely, limiting access to authorized personnel, and deleting local files when they are no longer needed.

## 4. Network requests

The extension may make a request to the public GitHub Releases API for this repository to check whether a newer public release is available:

https://api.github.com/repos/3117445725-hash/temu-multistore-order-extractor/releases/latest

That request contains the public repository path and ordinary network request metadata handled by GitHub. It does not include Temu order data or recipient information. The extension downloads its bundled Excel template from its own installed extension package; it does not download or execute remote JavaScript code.

The extension may access the user's currently open Temu Seller Center pages and the supported price page to perform the features described above. It does not use those permissions to transmit page contents to the publisher.

## 5. Sharing and sale

The publisher does not sell, rent, or share order or recipient information with third parties. No analytics, advertising, or tracking service is included in the extension's order-collection workflow.

## 6. Data retention and deletion

The user controls the browser profile, extension storage, and downloaded Excel files. Uninstalling the extension or clearing its local extension data removes locally stored extension state, subject to the browser's own behavior and any copies the user has exported. The publisher does not retain copies of collected Temu order or recipient records.

## 7. Security

The extension is designed to keep order and recipient information on the user's device. Users should keep their operating system and browser updated, protect their browser profile, and avoid sharing exported workbooks through public links.

## 8. Changes and contact

This policy may be updated when the extension's functionality or data handling changes. The current policy is published in this repository.

For privacy questions, contact the extension publisher through the repository's GitHub issue page:

https://github.com/3117445725-hash/temu-multistore-order-extractor/issues

