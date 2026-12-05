# Dentexa Sites: preview first, publish after review

[Back to portfolio](../README.md)

**Role:** Founder and web product lead  
**Focus:** Mobile preview, browser compatibility, and publishing workflow

Dentexa Sites lets dentists preview website designs with their own name before requesting a personalized site. The preview is the first interaction that needs to work reliably. If it goes blank after a slow load or a back gesture, the visitor loses the design they were comparing.

## What we built

1. **Personalized preview:** A dentist enters their name and explores designs in the browser.
2. **Website request:** Once they have a preference, they can request a site based on that design.
3. **Review and publication:** The team reviews the requested site before it goes public. The preview and the published site have separate purposes.

## What testing changed

We tested the preview on mobile, including the in-app browsers used by Facebook and Instagram. The tests surfaced differences in touchscreen gestures, back navigation, keyboard behavior, and slower loading conditions.

One change was to keep the previous preview visible while the next result was being prepared instead of showing a blank state. We also adjusted interactions around the on-screen keyboard and tested how the flow behaved with slower uploads. The design goal was simple: the dentist should be able to keep comparing options, even when the browser or network is slow.

This case study describes the shipped workflow and the problems tested. It does not include customer previews, account information, private test artifacts, or source code.
