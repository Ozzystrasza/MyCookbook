# My Cookbook

A personal recipe book website hosted from this public GitHub repository. Anyone with the link can browse recipes. Only you can add or edit them, using a GitHub personal access token stored in your browser.

**Live site (after Pages is enabled):** https://ozzystrasza.github.io/MyCookbook/

## First-time setup

### 1. Publish with GitHub Desktop

1. Open this repository in GitHub Desktop.
2. Commit all files and push to `main`.

### 2. Turn on GitHub Pages

1. On GitHub, open the repo **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Branch: `main`, folder: `/ (root)`.
4. Save. Wait a minute, then open https://ozzystrasza.github.io/MyCookbook/

### 3. Create a personal access token (cook only)

1. GitHub → **Settings → Developer settings → Personal access tokens**.
2. Prefer a **fine-grained** token:
   - Resource owner: your account
   - Repository access: **Only select repositories** → `MyCookbook`
   - Permissions → **Repository permissions → Contents**: **Read and write**
3. Generate the token and copy it. You will paste it into the site once per device.

Do not commit the token into the repo. The site keeps it in `localStorage` on that browser only.

## Using the app

### Opening the book

On first visit you choose:

- **Just browsing** — read recipes only. No editor controls.
- **I'm the cook** — paste your token to unlock New recipe, Edit, and Manage.

Use **Sign out** / **Switch role** in the header to return to that gate.

### Browsing and filtering

Use the filter button to combine recipe status, category, and ingredient filters. Category and ingredient lists are searchable, and each lets you match recipes with all selected items or any selected item. **Confirm** applies the filter choices; **Clear** resets them.

### Cook tools

- **New recipe** — title, category, image, and one or more groups. Each group has ingredients and steps.
- **Manage** — categories, measures (cups, grams, …), the ingredient catalog, and **Compras** for non-recipe items (both item catalogs support a name + optional picture).
- Recipe lines pick ingredients and measures from those catalogs.
- The shopping list can combine recipe ingredients with items from **Compras**; both use the shopping-list quantity stepper.

### Saving and sync

Edits are **local-first**: they are stored in IndexedDB on your device and marked pending. Use the sync button in the header to push pending changes to GitHub in one commit. Pending changes older than a day also try a background sync when you open the site as cook.

Shared catalog files (`_index.json`, categories, measures) are **auto-merged** on sync when both devices changed them. If the same recipe or image diverged, Sync asks whether to **overwrite GitHub** with this device’s version or **discard only those conflicting local files**.

After a successful sync, GitHub Pages rebuilds the public site (often under a minute). Until you sync, other devices will not see your edits.

Shopping lists and favorites stay on the device only (`localStorage`).

### Add to Home Screen

- **Android (Chrome):** menu → **Add to Home screen** / **Install app**.
- **iPhone (Safari):** Share → **Add to Home Screen**.

## Project layout

| Path | Purpose |
| --- | --- |
| `index.html` | Book UI + cook/visitor gate |
| `recipe.html` | Compatibility redirect to `index.html?recipe=…` |
| `edit.html` | Create/edit recipe (cook, desktop) |
| `manage.html` | Categories, measures, ingredients (cook, desktop) |
| `js/sync.js` | IndexedDB queue + sync to GitHub |
| `vendor/page-flip.browser.js` | StPageFlip (page-turn) browser bundle |
| `data/categories.json` | Category catalog |
| `data/measures.json` | Measure catalog |
| `data/ingredients/` | Ingredient catalog + `_index.json` |
| `data/shopping-items/` | Compras catalog + `_index.json` |
| `data/recipes/` | Recipes + `_index.json` |
| `data/images/` | Ingredient, Compras, recipe, and cover images |

On narrow screens, edit and manage open inside the book instead of separate pages. Book browse and recipe reading use [StPageFlip](https://nodlik.github.io/StPageFlip/) via the vendored script above (loaded in `index.html` before `js/book.js`). List view and shopping list do not use it.

## Local preview

Opening `index.html` as a `file://` URL often blocks fetching JSON. Use GitHub Pages, or from this folder run:

```bash
npx --yes serve .
```

Then open the URL it prints (usually http://localhost:3000).

## Privacy reminder

This repository is **public**. Recipes and photos are readable by anyone who finds the repo or site URL. Editing still requires your write token (or collaborator access on GitHub).
