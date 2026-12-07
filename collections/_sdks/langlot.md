---
title: Langlot

image: /assets/sdks/langlot/header.jpg

redirect_from: /langlot

description: Langlot is an on-device autocomplete & autocorrection SDK for all major Apple platforms, as well as for Android.

about: Langlot is easy to use and lets you get up and running in no time.

features: 
  columns: 3
  items:
    - icon: lucide:spell-check
      title: Autocomplete & Autocorrect
      url: /sdks/langlot/features#autocomplete
      text: Suggest words and fix typos while typing.
    - icon: lucide:sparkles
      title: Predictions
      url: /sdks/langlot/features#next-word-prediction
      text: Predict the next word before it's typed.
    - icon: lucide:languages
      title: 11 Languages
      url: /sdks/langlot/features#languages
      text: Support many languages, fully on-device.
---

{% assign tiers = site.data.tiers.langlot %}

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
    {% include licenses/langlot-feature-table tiers=tiers %}
  </article>
</section>