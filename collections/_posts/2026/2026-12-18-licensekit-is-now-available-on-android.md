---
title:  LicenseKit is now available on Android
date:   2026-12-18 06:00:00 +0100
tags:   releases sdks licensekit

assets: /assets/blog/26/1218/
image: /assets/blog/26/1218/image.jpg
image-show: 0

github-android: https://github.com/Kankoda/LicenseKit-Android
---

{% include data/sdk name="LicenseKit" %}

We're happy to announce that [{{sdk.name}}]({{sdk.url}}) is now available on [Android]({{page.github-android}})! You can now protect your apps and SDKs with commercial licenses on all major Apple platforms, as well as on Android.


## 1:1 Feature Parity

[{{sdk.name}} for Android]({{page.github-android}}) has 1:1 feature parity with [{{sdk.name}} for Apple platforms]({{sdk.url_github}}). Both SDKs share the same concepts and have similar APIs, so you can use the same license setup and validation logic in all your apps and SDKs, regardless of platform.

All license services exist in both SDKs. This means that you can use binary and CSV licenses, encrypted license files, 3rd party integrations, license caching, and service composition on all supported platforms.


## Shared Encryption Logic

Encrypted license files can be generated and parsed by both SDKs. This means that you can generate a license file with either SDK, and use the very same file to unlock your software on both Apple platforms and Android.

This makes it easy to sell your multi-platform software to customers who need it on both platforms, since you only have to create and distribute a single license file.


## One License, Both Platforms

A single {{sdk.name}} license gives you access to both platforms. If you already have a license, you can start using {{sdk.name}} on Android right away, at no extra cost.

If your iOS and Android app/SDK have different IDs, just [reach out]({{site.urls.email}}) and we'll adjust the ID to fit each platform.


## Getting Started

[{{sdk.name}} for Apple]({{sdk.url_github}}) is installed with the Swift Package Manager, while [{{sdk.name}} for Android]({{page.github-android}}) is installed with Gradle. See each repository for installation instructions.

The [online documentation]({{sdk.url_docs}}) for more information on how to set up {{sdk.name}} for your product. Although these docs are iOS specific, the SDKs are so similar that you will be able to apply them on Android too. We will start looking into Android-specific documentation later.

Visit the [{{sdk.name}} website]({{sdk.url}}) to compare all plans, or [sign up for a license]({{sdk.url_gumroad}}) to get started. We'd love to hear what you think, so feel free to [reach out]({{site.urls.email}}) if you have any questions or need help integrating {{sdk.name}} into your app.
