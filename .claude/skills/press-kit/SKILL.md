---
name: press-kit
description: Create or update the press kit (zip file + /press page) for a Kankoda app or SDK. Use when asked to add a press kit for a product, update press texts or screenshots, add icon variants, or regenerate press kit zips.
---

# Press Kits

Every app and SDK can have a press kit, which consists of:

- A zip file named `press.zip`, with `About.txt`, `Icons/` and `Screenshots/`. It's built to `build/` (ignored by git) and uploaded manually to the `press-kits` GitHub release.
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
| Generated zips | `build/<press.zip>` (ignored by git) |
| Zip download URL | `urls.press_kits` in `_config.yml` + `/` + `press.zip` |

## The press value

```yaml
press:
  zip: <slug>-press-kit.zip   # File name in build/ and in the GitHub release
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

- Use plain text only. The same text goes into `About.txt`, so don't use Markdown links or formatting.
- Always use `|-` for `about` and `>-` for the feature texts, since texts that end with `:` break plain YAML values.
- Use the `about` text to highlight new features. Look at recent posts in `collections/_posts` for the product, and only mention things that have shipped.
- The bullet list comes from the product's `features`, so don't repeat them in the press texts.
- Icons are 1024x1024 PNGs. The first icon is saved as `Icon.png`, and others as `Icon-<Title>.png`.
- Screenshots are listed in display order. Prefer the same images as the product page.

## Steps

1. Add or update the `press` value on the product page.
2. Run `scripts/press-kit <slug>` (or `scripts/press-kit` for all products). This validates the data and assets, creates the press page if it's missing, and writes the zip.
3. Check the page at `/apps/<slug>/press` or `/sdks/<slug>/press`.
4. Upload `build/<slug>-press-kit.zip` to the `press-kits` release at https://github.com/Kankoda/Web/releases, replacing any existing asset with the same name.
5. Commit the product page and the press page.

Run `scripts/press-kit --list` to see which products have press data. Always regenerate the zip after changing press texts, features, icons, or screenshots. The zips are reproducible, so an unchanged product produces an identical zip.
