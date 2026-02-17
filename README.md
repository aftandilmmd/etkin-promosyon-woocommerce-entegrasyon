# Etkin Promosyon Sync

Seamless WooCommerce integration for [Etkin Promosyon](https://www.etkinpromosyon.com/) (Birikim Promosyon) wholesale API. Automate your entire product catalog -- from import to daily updates.

> **[Türkçe README için tıklayınız](README.tr.md)**

---

> **This is a proprietary plugin.** The source code is not included in this repository. To purchase a license or request a demo, please [get in touch](#license--contact).

---

## Why Etkin Promosyon Sync?

Managing thousands of promotional products by hand is slow, error-prone, and expensive. This plugin eliminates manual work by keeping your WooCommerce store perfectly in sync with the Etkin Promosyon catalog -- automatically.

## Features

### Product Management

- Import **simple and variable products** with full color variation support
- Up to **6 images per product** -- featured image + gallery, automatically downloaded and attached
- Product descriptions, SKUs, catalog page numbers, and all metadata mapped to WooCommerce fields
- **Hierarchical category sync** with parent/child relationships and category thumbnails
- Intelligent **change detection** via MD5 hashing -- only updated products are re-synced

### Automated Sync Engine

- **Scheduled synchronization** via WP-Cron with flexible intervals (every 15 min, 30 min, hourly, twice daily, daily, weekly)
- **Independent schedules** for products, stock, and prices -- sync stock hourly while running full product sync daily
- **Smart batch processing** for catalogs of any size -- configurable batch sizes (10--200 products) with automatic continuation
- Built-in **time limit (50s)** and **memory guard (80% threshold)** to prevent server overload
- **Pause, Resume, and Stop** any running sync at any time without losing progress

### Price & Stock Control

- **Real-time stock updates** -- quantities and in-stock/out-of-stock status synced directly from the API
- **Configurable price markup** -- apply a percentage or fixed amount on top of wholesale prices
- Variation-level stock and price tracking for variable products

### Admin Dashboard

- **Live progress bar** visible across all WordPress admin pages during active syncs
- **Sync Status page** -- last sync times, next scheduled runs, progress tracking, and sync controls
- **Filterable log viewer** -- browse by severity (debug/info/warning/error) and sync type, with pagination and one-click cleanup
- **One-click manual sync** buttons for full sync, categories, products, stock, or prices individually
- **Connection test** to verify API credentials before going live

### Developer Friendly

- **Test mode** with bundled JSON fixtures (~3,100 products, 75 categories) -- develop and debug without API access
- **Dual logging** -- custom database table + WooCommerce logger integration
- Clean **interface-based API architecture** -- easily extendable for custom API implementations
- **HPOS compatible** -- works with WooCommerce High-Performance Order Storage
- Full **Turkish translation** included (tr_TR)

## Requirements

| Requirement | Minimum |
|---|---|
| WordPress | 6.0+ |
| PHP | 7.4+ |
| WooCommerce | 7.0+ |

## How It Works

```
Etkin Promosyon API ──> Plugin ──> WooCommerce
     (wholesale)        (sync)      (your store)
```

1. **Connect** -- Enter your API credentials in Settings and test the connection
2. **Configure** -- Set sync schedules, batch sizes, and price markup
3. **Sync** -- Run your first full sync or let the scheduler handle it
4. **Monitor** -- Track progress in real-time from the Sync Status dashboard

The plugin fetches product data, categories, stock levels, and prices from the Etkin Promosyon API and maps them to WooCommerce products. Products with multiple colors are automatically created as variable products with variations. Images are downloaded and attached to the media library. Categories are created with their full hierarchy.

## Screenshots

### Settings Page

![Settings Page](screenshots/settings.png)

### Sync Status Dashboard

![Sync Status](screenshots/status.png)

## Architecture Overview

The plugin is built with a modular, class-based architecture:

- **API Layer** -- Interface-based design with production and test implementations
- **Sync Engine** -- Separate handlers for categories, products, stock, prices, and images
- **Batch Processor** -- Lock-based concurrency control with automatic WP-Cron continuation
- **Admin UI** -- Three dedicated pages (Settings, Sync Status, Logs) with AJAX-powered interactions
- **Database** -- 3 custom tables for sync state tracking, logging, and category mapping

## License & Contact

This plugin is **proprietary software**. The source code is not publicly available.

**To purchase a license, request a demo, or inquire about custom development:**

- **Author:** Aftandil MMD
- **Website:** [pilyus.com](https://pilyus.com)

All rights reserved.
