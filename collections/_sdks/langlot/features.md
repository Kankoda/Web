---
title: Features

description: The Langlot engine provides autocomplete, autocorrection, and next word prediction as the user types, in many languages.
---

{{ page.description }}

## Languages

[Langlot](/sdks/langlot) currently supports the following languages, with more on the way:

* English (US)

* Czech
* English (UK)
* French
* German
* Italian
* Polish
* Portuguese (Brazil)
* Portuguese (Portugal)
* Spanish
* Swedish

Each supported language has its own model file, and the engine can download files on-demand. This means that you only have to include the languages your app needs.

## Autocomplete

[Langlot](/sdks/langlot) suggests words as the user types, which helps them type faster and with fewer keystrokes. Suggestions are based on the text that the user has typed so far, and adapt to every new character.

The engine runs entirely on-device. This means that suggestions are fast, work offline, and never send what the user types to a server.

## Autocorrection

[Langlot](/sdks/langlot) can detect and correct misspelled words as the user types. It can suggest the most likely correction for a word, which you can apply automatically or present as a suggestion that the user can pick.

Corrections are based on language-specific dictionaries, which means that they understand spelling, accents, and special characters of each language.

## Next Word Prediction

[Langlot](/sdks/langlot) can predict the next word before the user starts typing it. This lets the user build entire sentences by just tapping suggestions, which makes typing faster and more effortless.