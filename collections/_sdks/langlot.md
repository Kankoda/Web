---
title: Langlot

image: /assets/sdks/langlot/header.jpg

redirect_from: /langlot

description: Langlot is an on-device prediction & autocorrection SDK for all major Apple platforms, as well as for Android.

about: Langlot is easy to use and lets you get up and running in no time.

features: 
  columns: 4
  items:
    - icon: lucide:spell-check
      title: Suggestions & Autocorrect
      url: /sdks/langlot/features#autocomplete
      text: Suggest words completions and fix typos while typing.
    - icon: lucide:sparkles
      title: Word Prediction
      url: /sdks/langlot/features#next-word-prediction
      text: Predict the next word in the blink of an eye.
    - icon: lucide:languages
      title: 20+ Languages
      url: /sdks/langlot/features#languages
      text: Support many languages, fully on-device.
    - icon: lucide:tablet-smartphone
      title: On-Device
      url: /sdks/langlot/features#languages
      text: Fully on-device, completely private.

press:
  zip: https://github.com/Kankoda/Web/releases/download/press-material/langlot-presskit-261219.zip
  about: |-
    Langlot is an on-device word prediction and autocorrection SDK for all major Apple platforms, as well as for Android. It suggests word completions, fixes typos, and predicts the next word, in 20+ languages.

    Langlot 1.0 has just been released. It runs fully on-device, is fast and memory-conservative, works offline, and never sends typed text to a server. It's not based on an LLM model, but uses highly focused, deterministic data models that are downloaded on demand, or in advance if needed.
    
    Langlot is powered by a core engine from Langlot Research, a language technology company in Stockholm.
  features-intro: >-
    Langlot makes it easy to add world-class text input features to custom keyboards, text editors, and any app where people type. Some of its most prominent features are:
  features-outro: >-
    Langlot for Apple supports iOS, macOS, tvOS, watchOS, and visionOS, and is installed with the Swift Package Manager. Langlot for Android is installed with Gradle. Both SDKs have similar APIs, and a single license gives access to both platforms.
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