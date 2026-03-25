# shopify-admin skill

A [Cowork](https://claude.ai) skill for building native-feeling Shopify Admin pages using the **App Home** framework — Shopify's official system for embedding custom UI inside the admin using Polaris web components and App Bridge APIs.

## What it does

Install this skill and Claude will know how to:

- Pick the right **page template** (Homepage, Index, Details, Settings)
- Use the correct **App Bridge chrome components** (`ui-title-bar`, `ui-save-bar`, `ui-nav-menu`)
- Apply the right **composition patterns** (metrics cards, setup guides, resource lists, empty states, etc.)
- Use all **`s-*` Polaris web components** with correct props — layout, forms, actions, overlays, feedback
- Call the right **App Bridge APIs** — Toast, Navigation, Modal, Resource Picker, Save Bar, and more
- Avoid the most common mistakes (wrong `s-stack` direction, `window.location` navigation, mixing chrome APIs, etc.)

The skill bundles the full official Shopify App Home reference docs so Claude can look up exact component APIs and examples on demand.

## Install

Download `shopify-admin.skill` from the [Releases](../../releases) page and install it in Cowork via **Settings → Skills → Install from file**.

## Example prompts

Once installed, just describe what you want to build:

> *"Create the homepage for my Shopify app — metrics card with total orders, a 3-step setup guide, and a recent orders list below."*

> *"Build a settings page with an API key field, secret field, and webhook toggle. Show the save bar when anything changes."*

> *"After saving, show a success toast and navigate back to the homepage."*

## What's inside the `.skill` file

```
shopify-admin/
├── SKILL.md                          # Instructions and component guide
└── references/
    ├── app-bridge/                   # title-bar, save-bar, app-nav, app-window
    ├── apis/                         # Toast, Navigation, Modal, Resource Picker, + 15 more
    ├── patterns/
    │   ├── templates/                # Homepage, Index, Details, Settings
    │   └── compositions/             # Metrics card, Setup guide, Index table, + more
    └── web-components/
        ├── actions/                  # s-button, s-link, s-menu, ...
        ├── feedback/                 # s-banner, s-badge, s-spinner
        ├── forms/                    # s-text-field, s-select, s-checkbox, + 12 more
        ├── layout/                   # s-page, s-section, s-stack, s-grid, s-box, ...
        ├── media/                    # s-icon, s-image, s-avatar, s-thumbnail
        ├── overlays/                 # s-modal, s-popover
        └── typography/               # s-heading, s-text, s-paragraph, s-tooltip
```

## Benchmark

Tested against 3 real-world Shopify Admin UI prompts:

| | With skill | Without skill |
|---|---|---|
| Pass rate | **100%** | 92% |
| Avg time | ~30s | ~95s |
| Avg tokens | ~65K | ~75K |

The key win: without the skill, Claude tends to use `window.location` for post-save navigation (which breaks the admin chrome) and forgets `direction="inline"` on `s-stack` for metric/badge layouts.

## Note on docs

The reference docs bundled in this skill are sourced from [Shopify's public App Home API documentation](https://shopify.dev/docs/api/app-home). All credit to Shopify for the source material.
