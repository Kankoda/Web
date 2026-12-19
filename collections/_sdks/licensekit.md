---
title: LicenseKit

image: /assets/sdks/licensekit/header.jpg

redirect_from: /licensekit

description: LicenseKit lets you protect your apps and SDKs with commercial licenses on all major Apple platforms.

about: LicenseKit can protect your apps and SDKs with commercial licenses, and makes it easy to verify that people have the right to use your software.

features: 
  columns: 3
  items:
    - icon: lucide:circle-check
      title: License Validation
      url: /sdks/licensekit/license-validation
      text: Validate licenses in many different ways.
    - icon: lucide:binary
      title: Binary/CSV Licenses
      url: /sdks/licensekit/licenses
      text: Compile licenses into your binary.
    - icon: lucide:file-text
      title: Encrypted License Files
      url: /sdks/licensekit/licenses
      text: Create & validate encrypted license files.
    - icon: lucide:cloud-lightning
      title: Integrations
      url: /sdks/licensekit/licenses
      text: Integrate with 3rd party services.
    - icon: lucide:database
      title: License Caching
      url: /sdks/licensekit/license-validation
      text: Cache successful license validations.
    - icon: lucide:settings
      title: Service Composition
      url: /sdks/licensekit/licenses
      text: Combine multiple services.

press:
  zip: https://github.com/Kankoda/Web/releases/download/press-material/licensekit-presskit-261219.zip
  about: |-
    LicenseKit is an SDK that lets you protect your software with commercial licenses on all major Apple platforms, as well as on Android.
    
    LicenseKit makes it easy to verify that people have the right to use your software, and lets you define the tiers and features of your license models, which can then be enforced by code.

    LicenseKit can compile binary licenses into your software, validate remote licenses from 3rd party license APIs, integrate with payment platforms like Gumroad, and generate encrypted license files.

    LicenseKit is now available on Android, with 1:1 feature parity with LicenseKit for Apple platforms. One single LicenseKit license gives you access to both platforms for a specific product.
  features-intro: >-
    LicenseKit can create and validate licenses in many different ways, with or without a network connection. Some of its most prominent features are:
  features-outro: >-
    LicenseKit for Apple is installed with the Swift Package Manager, and LicenseKit for Android is installed with Gradle. LicenseKit has commercial license tiers for individual developers as well as for larger organizations.
  screenshots:
    - /assets/sdks/licensekit/device-tilted.png
---

{% assign tiers = site.data.tiers.licensekit %}

<section class="showcase gold">
  <a name="pricing"></a>
  <article class="wide wrapper slide-in">
    {% include kankoda/licenses/pricing-title name=page.title %}
    {% include kankoda/licenses/tier-price-toggle yearly-saving=16 %}
    {% include kankoda/licenses/tier-boxes tiers=tiers %}
    {% include kankoda/licenses/business-disclaimer %}
  </article>
</section>

<section class="showcase blue">
  <a name="feature-table"></a>
  <article class="wide wrapper slide-in">
    <h2>Full Feature Comparison</h2>
    <p>Compare all features across all plans.</p>
    {% include licenses/licensekit-feature-table tiers=tiers %}
  </article>
</section>