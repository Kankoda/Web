---
title: Kanalphabet

assets: /assets/apps/kanalphabet/
image: /assets/apps/kanalphabet/header.jpg

redirect_from: /kanalphabet

description: Kanalphabet is an alphabet learner for iPhone, iPad, and macOS. Learn Hiragana, Katakana, Greek, and Cyrillic while reading in your own language.

about: Kanalphabet is available on iPhone, iPad, and macOS.

features:
  - icon: lucide:languages
    title: Learn New Alphabets
    text: Kanalphabet helps you learn new alphabets through natural reading.
  - icon: lucide:book-open
    title: Read In Your Own Language
    text: Kanalphabet replaces letters in text that's written in your own language.
  - icon: lucide:monitor-smartphone
    title: Multi-Platform
    text: Kanalphabet runs on iPhone, iPad, and Mac.
  - icon: lucide:globe
    title: Supported Alphabets
    text: Hiragana, Katakana, Greek and Cyrillic.

devices:
  - eyebrow: iPhone
    title: Learn on the Go
    text: Kanalphabet inserts letters from another alphabet while you read in your own language.
    image: /assets/apps/kanalphabet/screenshot-iphone.png
    split-image-show: top
    split-image-show-ratio: 50
  - eyebrow: iPad
    title: Read on a Bigger Screen
    text: On iPad, Kanalphabet lets you practice the new alphabet while reading longer texts.
    image: /assets/apps/kanalphabet/screenshot-ipad.png
  - eyebrow: Mac
    title: Practice While You Work
    text: On the Mac, Kanalphabet brings the same reading practice to your desktop browsing.
    image: /assets/apps/kanalphabet/screenshot-macbook.png
  - eyebrow: Widgets
    title: Enforce Learning
    text: Kanalphabet has home screen widgets that let you practice directly from the home screen.
    image: /assets/apps/kanalphabet/screenshot-widget.png
    split-image-show: top
    split-image-show-ratio: 50

press:
  zip: https://github.com/Kankoda/Web/releases/download/press-material/kanalphabet-presskit-261219.zip
  about: |-
    Kanalphabet is an alphabet learner for iPhone, iPad, and Mac, that helps you learn new alphabets like Hiragana, Katakana, Greek, and Cyrillic, while reading in your own language.

    Instead of drilling flash cards, Kanalphabet replaces letters in texts that are written in your own language, while browsing the web. This lets you pick up a new alphabet naturally, one letter at a time. 
    
    Kanalphabet also has home screen widgets, that let you practice new alphabets directly from the home screen.
  features-intro: >-
    Kanalphabet is designed to let you learn a new alphabet by reading, not studying. Some of its most prominent features are:
  features-outro: >-
    Kanalphabet is available on the App Store for iPhone, iPad, and Mac.
  screenshots:
    - /assets/apps/kanalphabet/screenshot-iphone.png
    - /assets/apps/kanalphabet/screenshot-ipad.png
    - /assets/apps/kanalphabet/screenshot-macbook.png
    - /assets/apps/kanalphabet/screenshot-widget.png
---

<div class="split-list">
    {% for item in page.devices %}
    {% include kankoda/split/split-item item=item %}
    {% endfor %}
</div>
