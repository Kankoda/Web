---
title: MediaKit

image: /assets/sdks/mediakit/header.jpg

redirect_from: /mediakit

description: MediaKit lets you create modern streaming media apps with SwiftUI on all major Apple platforms.

about: MediaKit has a rich set of models, views, and utilities, to get you up and running in no time. Build content-rich apps with list, grids, shelves, lazy loading, and powerful media tools.

features: 
  columns: 3
  items:
    - icon: lucide:box
      title: Models
      url: /sdks/mediakit/features
      text: Pre-defined media models that describe movies, shows, and collections.
    - icon: lucide:layout-template
      title: Views
      url: /sdks/mediakit/features
      text: Ready-made SwiftUI views that render your media on every platform.
    - icon: lucide:layout-grid
      title: Grids & Shelves
      url: /sdks/mediakit/features
      text: Build content-rich browse screens with grids and scrolling shelves.
    - icon: lucide:infinity
      title: Pagination
      url: /sdks/mediakit/features
      text: Lazy load large media catalogs as the user keeps scrolling.
    - icon: lucide:play
      title: Video Player
      url: /sdks/mediakit/features
      text: A full video player that drops straight into your SwiftUI views.
    - icon: lucide:wrench
      title: Video Utilities
      url: /sdks/mediakit/features
      text: Video splash screens, synced progress, and Chromecast support.

press:
  zip: https://github.com/Kankoda/Web/releases/download/press-material/mediakit-presskit-261219.zip
  about: |-
    MediaKit is a Swift & SwiftUI SDK that lets you create streaming media apps for all major Apple platforms.

    MediaKit has a rich set of models, views, and utilities, to get you up and running in no time. Build content-rich apps with lists, grids, shelves, lazy loading, a full video player, and powerful media tools.
  features-intro: >-
    MediaKit takes care of the building blocks that every streaming media app needs, so that you can focus on your content. Some of its most prominent features are:
  features-outro: >-
    MediaKit is available on GitHub, where you find releases, an issue tracker, and documentation. It has commercial license tiers for individual developers as well as for larger organizations.
  screenshots:
    - /assets/sdks/mediakit/device-tilted.png
---

{% assign tiers = site.data.tiers.mediakit %}

<section class="showcase gold">
  <a name="pricing"></a>
  <article class="wide wrapper slide-in">
    {% include kankoda/licenses/pricing-title name=page.title %}
    {% include kankoda/licenses/tier-price-toggle %}
    {% include kankoda/licenses/tier-boxes tiers=tiers %}
    {% include kankoda/licenses/business-disclaimer %}
  </article>
</section>

<section class="showcase blue">
  <a name="feature-table"></a>
  <article class="wide wrapper slide-in">
    <h2>Full Feature Comparison</h2>
    <p>Compare all features across all plans.</p>
    {% include licenses/mediakit-feature-table tiers=tiers %}
  </article>
</section>