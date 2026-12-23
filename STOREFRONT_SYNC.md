# STOREFRONT_SYNC.md — Migrating Checkout + Two‑Way 887‑Item eBay Sync

## Overview
Once `./listings.csv` is exported from the Citrus Outboard Recycling site, this guide documents the two‑way sync between the website catalog and eBay (887+ active listings). The goal is to keep inventory, pricing, and listings consistent across three possible downstream platforms:

1. **WooCommerce + WP‑Lister Pro**
2. **Shopify + Marketplace Connect**

## Sync Flow

### 1. Export `listings.csv`
- The website’s CSV catalog loader expects `./listings.csv` at the repo root.
- Required columns (at minimum): `title`, `brand`, `hp`, `category`, `price`, `condition`, `ebay_id`, `sku`, `stock`.
- See the website’s CSV column spec for the exact header order.

### 2. Choose Target Platform
| Platform | Plugin / App | Key Config |
|---|---|---|
| **WooCommerce** | WP‑Lister Pro | Connect eBay store → map CSV columns → set sync direction (website → eBay, eBay → website). |
| **Shopify** | Marketplace Connect | Connect eBay account → import 887 listings → enable “Two‑way sync” for inventory and pricing. |

### 3. Initial Import
- **WP‑Lister Pro**: Use the “Import Listings” function; select the exported CSV. Review mapped fields; adjust Brand and HP bucket parsers if needed.
- **Shopify + Marketplace Connect**: Use the “Import from eBay” wizard; the app will create Shopify products for each of the 887 eBay listings.

### 4. Two‑Way Sync Settings
- **Inventory**: Enable automatic stock updates. When a sale occurs on eBay or the website, the other channel is decremented (or set to out‑of‑stock) within the plugin’s sync interval (typically 15‑30 min).
- **Pricing**: Keep a price rule margin. WP‑Lister Pro can apply a % markup/ markdown; Marketplace Connect can use fixed price adjustments.
- **Listing Changes**: Title, description, and condition changes made in either channel are pushed to the other during the next sync run.

### 5. Daily / Weekly Maintenance
- Check the plugin’s sync log for errors (common: mismatched SKU, eBay API throttling, missing required fields).
- Re‑run the CSV import if new parts are added or descriptions are updated.
- Verify that the 887 eBay items remain in sync; flag any that fail to update for manual review.

### 6. Rollback / Manual Override
- If the automated sync stalls, individual listings can be edited directly in the target platform.
- To re‑establish sync: disable sync, make the matching change in the other channel, then re‑enable.
- Keep a backup of the last good `listings.csv` export before major changes.

### 7. CSV Column Reference (for developers)
| Column | Description | Example |
|---|---|---|
| `title` | Full part title (used for exact HP match) | `Yamaha F25C 25HP 2‑stroke lower unit` |
| `brand` | One of: Mercury, Mariner, Yamaha, Johnson, Evinrude, Honda, Suzuki, Tohatsu, OMC, Chrysler/Force, Other | `Yamaha` |
| `hp` | Horsepower value (numeric or bucket) | `25` or `2‑15 HP` |
| `category` | `Parts` / `Wholesale 2-Stroke` / `Wholesale 4-Stroke` | `Parts` |
| `price` | Retail price in USD | `125.00` |
| `condition` | `New` / `Used` / `Rebuilt` | `Used` |
| `ebay_id` | eBay item ID (for two‑way linking) | `123456789` |
| `sku` | Internal SKU (must be unique) | `YAM_F25_LU` |
| `stock` | Available quantity | `3` |

### 8. Notes
- The initial sync will create **887** line items; allow several minutes for the first full pass.
- eBay API rate limits may cause temporary pauses; the plugins handle back‑off automatically.
- After the first sync, verify that `price`, `stock`, and `condition` match between the website and eBay for a sample of 5–10 items.
- If the website’s CSV is updated (new parts, price changes), re‑upload and trigger a manual sync to propagate changes.

---

*This document will be updated as the sync workflow evolves. Keep it version‑controlled alongside `listings.csv` and the website source.*