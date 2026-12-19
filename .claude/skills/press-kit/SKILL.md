---
name: press-kit
description: Create or update the press kit (zip file + /press page) for a Kankoda app or SDK. Use when asked to add a press kit for a product, update press texts or screenshots, add icon variants, or regenerate press kit zips.
---

# Press Kits

Every app and SDK can have a press kit, which consists of:

- A zip file named `<slug>-presskit-<yymmdd>.zip`, with `About.txt`, `Icons/` and `Screenshots/`. It's built to `build/` (ignored by git) and uploaded manually to the GitHub release in the product's `press.zip` URL.
- A press page at `/apps/<slug>/press` or `/sdks/<slug>/press`, that uses the shared `_layouts/press.html` layout.

All press data lives in a `press` front-matter value on the product page, so regenerating never needs more instructions than this file.

## Where things are

| What | Where |
|---|---|
| Press data | `press:` in `collections/_apps/<slug>.md` or `collections/_sdks/<slug>.md` |
| Name, eyebrow, icon, links | `_data/apps.yml` or `_data/sdks.yml` (matched by `name` == page `title`) |
| Feature list | The product page's existing `features` (apps: list, SDKs: `features.items`) |
| Generator | `scripts/press-kit` |
| Page layout | `_layouts/press.html` (H2s are listed in the side menu) |
| Press overview | `pages/press.html` (`/press`), lists every product with `press` data automatically |
| Product page link | `_includes/kankoda/sections/press-kit`, shown by the app and SDK layouts when `press` exists |
| Generated pages | `collections/_apps/<slug>-press.md`, `collections/_sdks/<slug>/press.md` |
| Generated zips | `build/<slug>-presskit-<yymmdd>.zip` (ignored by git) |
| Zip download URL | `press.zip` on the product page (full URL, set by the generator) |

## The press value

```yaml
press:
  zip: https://github.com/Kankoda/Web/releases/download/<tag>/<slug>-presskit-<yymmdd>.zip
  about: |-
    First paragraph: what the product is, and for which platforms.

    Second paragraph: what makes it special, and any recently added features.
  features-intro: >-
    A general paragraph that leads into the feature list, ending with something like "Some of its most prominent features are:"
  features-outro: >-
    A closing paragraph, e.g. availability, platforms, and where to get it.
  icons:          # Optional. Defaults to the product icon from _data.
    - title: Default
      image: /assets/apps/<slug>/icon.png
    - title: Dark
      image: /assets/apps/<slug>/icon-dark.png
  screenshots:    # Optional. Omit for products without screenshots.
    - /assets/apps/<slug>/screenshot-1.jpg
```

Writing rules:

- `press.zip` is the full download URL. The generator only replaces its file name, so to move a product to another release, change the release part of the URL and regenerate. For a new product, set it to a URL in the release to use, with any zip file name, like `https://github.com/Kankoda/Web/releases/download/press-material/<slug>-presskit.zip`.
- Products with their own website, like KeyboardKit and Wally, still have a product page here. It keeps `redirect_to` to the external site, and only holds `features` and `press`, so the `/press` subpage works like for other products. `_data` keeps linking to the external site.
- When an app and an SDK share a slug, like KeyboardKit, the generator adds the type to the name and file name, e.g. `keyboardkit-app-presskit-<yymmdd>.zip` and "KeyboardKit SDK Press Kit". `/press` does the same for its headings.
- Use plain text only. The same text goes into `About.txt`, so don't use Markdown links or formatting.
- Always use `|-` for `about` and `>-` for the feature texts, since texts that end with `:` break plain YAML values.
- Use the `about` text to highlight new features. Look at recent posts in `collections/_posts` for the product, and only mention things that have shipped.
- The bullet list comes from the product's `features`, so don't repeat them in the press texts.
- Icons are 1024x1024 PNGs. The first icon is saved as `Icon.png`, and others as `Icon-<Title>.png`.
- Screenshots are listed in display order. Prefer the same images as the product page.

## Steps

1. Add or update the `press` value on the product page.
2. Run `scripts/press-kit <slug>` (or `scripts/press-kit` for all products). This validates the data and assets, creates the press page if it's missing, writes the zip with today's date, removes older zips for the product from `build/`, and sets `press.zip` on the product page to the new zip URL. It prints the release to upload each zip to.
3. Check the page at `/apps/<slug>/press` or `/sdks/<slug>/press`.
4. Upload `build/<slug>-presskit-<yymmdd>.zip` to the release in the product's `press.zip` URL, and remove the product's older zip assets from it.
5. Commit the product page (with its new `press.zip` value) and the press page. Deploy after the upload, so the download links never point to a missing file.

Run `scripts/press-kit --list` to see which products have press data. Always regenerate the zip after changing press texts, features, icons, or screenshots. The zips are reproducible, so an unchanged product produces an identical zip, although the date in the file name changes.
