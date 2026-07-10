# Mytheresa Technical Assessment

Three independent front-end and analytics tasks completed as part of a technical assessment for Mytheresa.

---

## Project Structure

```
Mytheresa/
├── task oop/
│   └── index.html          # OOP JavaScript — StockHelper class
├── task ui toggle/
│   ├── index.html          # UI Grid/List toggle
│   ├── 1.png               # Silk Midi Dress
│   ├── 2.png               # Leather Ankle Boots
│   └── 3.png               # Cashmere Sweater
└── task GTM json/
    └── GTM-K8PP5F4G_workspace2.json  # Google Tag Manager container export
```

No build tools, no dependencies. Pure HTML, CSS, and vanilla JavaScript.

---

## Task 1 — OOP JavaScript

**File:** `task oop/index.html`

Implements a `StockHelper` class that analyses stock availability for a luxury product catalogue.

### Class API

```js
new StockHelper(sizesOnStockArray, isOutOfStock)
```

| Member | Description |
|---|---|
| `static parseEntry(entry)` | Parses a stock string `"36::0::soldout"` into `{ size, qty, status }` |
| `getStockLevelScore()` | Returns a float `0–1`. Score = `1 − (soldout% + 0.5 × low%)`. Returns `0` if fully sold out, `null` if no sizes. |
| `shouldShowUrgencyMessage()` | Returns `true` when score < 0.5 (low availability) |
| `isCompletelySoldOut()` | Returns `true` if the `isOutOfStock` flag is set, or if every size has `qty === 0` or `status === "soldout"` |

### How to run

Open `task oop/index.html` in a browser and view the output in the browser DevTools console.

---

## Task 2 — UI Grid / List Toggle

**File:** `task ui toggle/index.html`

A responsive product listing page with a grid-to-list view toggle.

### Features

- Default **grid view** — `repeat(auto-fill, minmax(200px, 1fr))`
- Toggle button switches to **list view** (thumbnail | details | price layout)
- `aria-pressed` attribute for accessibility
- Button label updates dynamically: *Switch to List* / *Switch to Grid*
- Three sample products: Silk Midi Dress (€670), Leather Ankle Boots (€710), Cashmere Sweater (€320)

### How to run

Open `task ui toggle/index.html` in a browser. Keep the three `.png` images in the same folder.

---

## Task 3 — Google Tag Manager Container

**File:** `task GTM json/GTM-K8PP5F4G_workspace2.json`

A GTM workspace export (`GTM-K8PP5F4G`, container name: `mytheresa-test`) configured for GA4 event tracking.

### Tags

| Tag | Type | Trigger |
|---|---|---|
| GA4 Configuration | `googtag` | All pages + history change |
| GA4 – page_view | `googtag` | CE - page_view |
| GA4 – add_to_cart | `googtag` | CE - add_to_cart |
| GA4 – purchase | `googtag` | CE - purchase |

### DataLayer Variables

- **Page:** `page.url`, `page.title`, `page.category`, `page.language`, `page.currency`
- **Product:** `product.id`, `product.name`, `product.brand`, `product.category`, `product.price`, `product.quantity`
- **Transaction:** `transaction.id`, `transaction.total`, `transaction.currency`
- **Array:** `products` (full product array, transformed to GA4 `items` format via a JS variable)

### How to import

In Google Tag Manager: **Admin → Import Container**, select the JSON file, choose an existing workspace or create a new one.

> Note: The measurement ID is set to `G-XXXXTEST` (placeholder). Replace with your real GA4 Measurement ID before publishing.
