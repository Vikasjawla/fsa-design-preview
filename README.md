# FSA design preview

Static design previews for two Filter Systems Australia pages. Each page comes in two versions so they can be compared side by side.

These are previews only. They are not the live Filter Systems Australia website, and forms, cart and checkout do not work here.

## Pages

| Page | Type | Version 1 | Version 2 |
| --- | --- | --- | --- |
| Hard Water Filters for Australian Homes | Category page | [hard-water-filters-version-1](hard-water-filters-version-1/) | [hard-water-filters-version-2](hard-water-filters-version-2/) |
| Is Rainwater Safe to Drink? | Blog article | [rainwater-safety-version-1](rainwater-safety-version-1/) | [rainwater-safety-version-2](rainwater-safety-version-2/) |

- **Version 1** is built inside FSA's current site design.
- **Version 2** is an alternative design.

Both versions sit inside a copy of the live site's header, menu and footer. Search, cart, wishlist and sign-in only link to the live site.

The root [`index.html`](index.html) links to all four previews.

## Structure

```
index.html                         Preview index
hard-water-filters-version-1/      Category page, current design
hard-water-filters-version-2/      Category page, alternative design
rainwater-safety-version-1/        Blog article, current design
rainwater-safety-version-2/        Blog article, alternative design
assets/                            Explainer video, poster image and web fonts
robots.txt                         Blocks all crawlers
.nojekyll                          Serve files as-is on GitHub Pages
```

Each page is a single self-contained `index.html` with its styles and content images inlined. Fonts are hosted in `assets/fonts`: the same Work Sans files the live site serves, plus Libre Caslon Text as the heading fallback, both under the SIL Open Font Licence. The header and footer use the logo, icons and badges served from the live Filter Systems Australia site. The Version 1 hard water page also plays the ScaleSoft® explainer video from `assets/`. There is no build step and no dependencies.

## Viewing locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Hosting

The repo is set up for GitHub Pages: enable Pages on the `main` branch (root folder) in the repository settings.

## Search engines

The previews are kept out of search results. `robots.txt` disallows all crawling, and every page carries `noindex, nofollow` meta tags. Links on the pages point to the live Filter Systems Australia site.

## Ownership

Filter Systems Australia names, product details and branding belong to Filter Systems Australia. This repository holds design previews for review only.
