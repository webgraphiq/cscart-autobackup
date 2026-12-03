# Autobackup for CS-Cart

**🛑 PREMIUM ADD-ON: This repository does not contain the open-source code. It serves as the official listing and documentation page for the WebGraphiq premium add-on.**

**Autobackup** (Automated Cloud Backup & Database Optimizer) is a scheduled database-backup add-on for CS-Cart and Multi-Vendor. A cron job dumps the shop database, can optimize it, drops old `autobackup_*` files, and can upload the dump to **pCloud**.

## [🛒 Buy & View Live Demo](https://www.webgraphiq.com/autobackup.html)

One-time license. The current price and the live demo are on the product page.

## Why store owners use it

- Backup every N days (1–31). Default is **1 day**.
- Optimize / analyze on its own schedule (1–31 days). Default is **30 days**.
- Delete Autobackup files older than the retention you set (1–31 days). Default is **7 days**.
- Compress as **zip**, **tgz**, **gz** (phpMyAdmin-style, for large dumps), or leave the file uncompressed.
- Optional pCloud upload: every backup, only Sunday’s file, or only the last day of the month.
- Mail about the upload result. Leave the address empty to skip the mail.
- Finished files show up under **Administration → Database backups**.
- No CS-Cart core file edits.

## Cron

The job is `autobackup.backup`, protected by the cron password from settings.

- Settings screen prints example commands: **PHP CLI**, **wget**, and **curl**.
- wget / curl call the storefront URL (no admin login). Save the cron password first so the examples use the real value.
- PHP CLI uses the admin script and has no HTTP domain.

## pCloud

Optional. Username/password login is not used; pCloud expects an **OAuth 2.0 access token**.

- Region: **EU** (default) or **US**.
- Target directory (default `CS-Cart_db_backup`).
- Upload on each backup, weekly (Sunday only), or monthly (last day of the month). All three are off until you turn one on.
- Notification email subject is the pCloud upload report.

The token stays in the add-on settings. It is not part of this listing.

## What you control

- License key on **Add-ons → Wg Autobackup**.
- Backup, optimize, and delete periods.
- Compression.
- Cron password.
- pCloud token, region, directory, and which backups are uploaded.
- Notification address.

## Requirements

- CS-Cart or Multi-Vendor **4.12.1** or newer, including **4.21**
- PHP **8.3** or a current 8.x release used by that shop
- A server cron that can run PHP CLI, wget, or curl
- Optional: a pCloud account and an OAuth 2.0 access token

## This repository

<p align="center">
  <a href="https://www.webgraphiq.com/autobackup.html">
    <img alt="Buy and view the live demo" src="https://img.shields.io/badge/CS--Cart-Buy%20%26%20View%20Live%20Demo-28a745?style=for-the-badge&labelColor=1A365D">
  </a>
</p>

<p align="center"><strong>One-time license · scheduled database backup and optional pCloud upload</strong></p>

This is the public product listing. The add-on package, license checks, and source files are not published here. After purchase, the package is readable PHP under the WebGraphiq commercial license, installed from your WebGraphiq account.

Support: [webgraphiq.com](https://www.webgraphiq.com) · webgraphiq@gmail.com

© WebGraphiq. All rights reserved. [License](https://www.webgraphiq.com/license.html)

## Other Premium CS-Cart Add-ons by WebGraphiq

More CS-Cart and Multi-Vendor add-ons are listed on the [WebGraphiq GitHub profile](https://github.com/webgraphiq).
