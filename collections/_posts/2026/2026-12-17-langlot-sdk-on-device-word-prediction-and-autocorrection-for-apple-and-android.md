---
title:  Langlot SDK – on-device word prediction & autocorrection
date:   2026-12-17 06:00:00 +0100
tags:   releases sdks langlot

assets: /assets/blog/26/1217/
image: /assets/blog/26/1217/image.jpg
header: /assets/sdks/langlot/header.jpg
image-show: 0

release: https://github.com/Kankoda/Langlot/releases/tag/1.0.0
github: https://github.com/Kankoda/Langlot
getting-started: https://kankoda.github.io/Langlot/documentation/langlot/getting-started-article
langlot-research: https://langlotresearch.com
---

{% include data/sdk name="Langlot" %}

We just released [{{sdk.name}} SDK]({{sdk.url}}) 1.0 - an on-device word prediction & autocorrection SDK for all Apple platforms, as well as for Android.

![Langlot logo]({{page.header}})


## Features

{{sdk.name}} suggests word completions, fixes typos, and predicts the next word before it's typed, in 20+ languages. 

Langlot runs on-device, is fast and memory-conservative, works offline, and never sends typed text to a server.

* **Completions** - Suggest word completions as the user types.
* **Autocorrection** - Detect and fix misspelled words, with an understanding of accents and special characters.
* **Next Word Prediction** - Predict the next word to let user build sentences by tapping suggestions.

{{sdk.name}} is powered by a core engine from [Langlot Research]({{page.langlot-research}}), a language technology company here in Stockholm.


## Platforms

[{{sdk.name}} for Apple]({{page.github}}) supports iOS 17, macOS 15, tvOS 17, watchOS 10, and visionOS 1, and is installed with the Swift Package Manager. [{{sdk.name}} for Android]({{page.github}}-Android) requires Android 7.0 (API 24) and is installed with Gradle. 

Both SDKs have similar APIs to simplify multi-platform use, and a single license gives access to both platforms.


## Languages

{{sdk.name}} supports the following languages:

Croatian, Czech, Danish, Dutch, English (Australia, Canada, South Africa, UK & US), Finnish, French, German, Hungarian, Icelandic, Italian, Latvian, Lithuanian, Norwegian (Bokmål), Polish, Portuguese (Brazil & Portugal), Romanian, Slovak, Slovenian, Spanish, and Swedish, with more on the way.

Language files are downloaded on demand. Once downloaded, they work completely offline.


## Getting Started

After [registering a license]({{page.getting-started}}), you just have to create a {{sdk.name}} engine, set a language, and start making predictions:

```swift
try await Langlot.registerLicense(...)
let langlot = Langlot()
try await langlot.setLanguage(.englishUS)

let candidates = try langlot.predict("helo")
```

Each candidate describes how it should be applied, such as how many characters to erase before inserting it, and whether it should be applied as an autocorrection when the user ends the word.


## Commercial License

[{{sdk.name}}]({{sdk.url}}) requires a license to be used. A free license lets you try {{sdk.name}} in English, while a Starter license unlocks all languages and unlimited operations, at an early bird price. 

[The Business license]({{sdk.url}}) adds an on-device license file, custom terms, software escrow, and other business benefits.


## Conclusion

[{{sdk.name}} 1.0]({{page.release}}) is available now, together with [online documentation]({{sdk.url_docs}}) and a demo app for each platform. Visit the [{{sdk.name}} website]({{sdk.url}}) to compare all plans, or [sign up for a license]({{sdk.url_gumroad}}) to get started.

We'd love to hear what you think, so feel free to [reach out]({{site.urls.email}}) if you have any questions or need help integrating {{sdk.name}} into your app.
