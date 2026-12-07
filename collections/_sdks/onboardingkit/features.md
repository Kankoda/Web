---
title: Features

description: OnboardingKit provides onboarding types, flows, screen templates, and views that let you create great onboarding experiences with Swift and SwiftUI.
---

{{ page.description }}

## Onboarding

[OnboardingKit](/sdks/onboardingkit) has an `Onboarding` type that determines *when* an onboarding should be presented. You can use it to present a sheet, a modal, a popover, a flow, or anything you want.

OnboardingKit keeps track of what the user has seen, so you don't have to. There are several onboarding types for different behaviors:

* **Regular** onboardings are presented right away, and only once.
* **Conditional** onboardings are presented when a condition returns true.
* **Delayed** onboardings are presented after a certain number of attempts.
* **Correct behavior** onboardings are presented until the user gets it right.
* **Sequences** present the first onboarding in a list that should be presented.
* **What's new** onboardings are only presented when there is something new to show.

Each onboarding can be inspected and reset, which makes it easy to test your onboardings during development.

## Flows

[OnboardingKit](/sdks/onboardingkit) has flows that can present many pages. A page flow lets the user navigate pages manually, with swipes, arrow keys, and edge taps, and shows a page indicator below the pages.

A slideshow automatically progresses through its pages, like a story. It shows a progress bar for each page, and lets the user tap to move back and forth, or long press to pause.

Both flows can render any pages you want, use an observable page state to navigate between pages, and can show buttons at the bottom that adapt to the current page.

## Screens

[OnboardingKit](/sdks/onboardingkit) has screen templates for the most common onboarding scenarios, like welcome, what's new, promo, and cover screens. You can present them as standalone screens, or as pages in a flow.

System screens are designed to fit into the Apple ecosystem, with a clean and informative design that feels like Apple's own screens. Stylized screens let you express a unique style and make a stunning first impression.

## USPs

[OnboardingKit](/sdks/onboardingkit) makes it easy to list the unique selling points that make your app great. Each USP can have a title, a text, and an icon, which can be an image or any custom view.

A USP list animates its items in one after another when it appears, which is a great way to present your app's features in a welcome screen or onboarding flow.

## What's New

[OnboardingKit](/sdks/onboardingkit) can tell your users what's new in your app after an update. A what's new onboarding is only presented when there are new items to show, and keeps being presented until the user has seen them.

The what's new screen template lists the new items in a clean, native design, and marks them as viewed when the user dismisses it.

## Views

[OnboardingKit](/sdks/onboardingkit) has views that can be used to build your own onboarding screens. It also has popovers that can present hints and tips from any view, on every platform that supports popovers.

## Styling & Localization

Every [OnboardingKit](/sdks/onboardingkit) screen and view can be styled with view modifiers that apply a style to the environment. This means that you can style a parent view, and have the style apply to all views within it.

All texts are localized string resources, which means that your onboarding experiences can use string catalogs, keyed resources, and markdown, and can be translated into any language your app supports.
