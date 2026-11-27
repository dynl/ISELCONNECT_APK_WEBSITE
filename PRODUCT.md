# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- **Primary users:** Electric cooperative residents and field linemen using Android smartphones.
- **Situation & job:** Most visitors arrive by tapping a link in Facebook or Messenger or scanning a QR code on their phone. Many residents are non-technical and need a fast, trustworthy way to download the official Android `.apk` and get through Android's sideload installation prompts without confusion or abandonment.

## Product Purpose

ISELCONNECT's download website exists to distribute the official ISELCONNECT Android application directly outside the Google Play Store. Success means a visitor on an Android phone can immediately verify the page is official, download `ISELCONNECT.apk` over mobile data, and complete installation—including enabling "Allow from this source" when prompted—so they can open the app to report issues, check account status, and stay connected.

## Positioning

The single official, direct-download mobile portal for ISELCONNECT: zero app-store friction, zero account login required on the web, live package size and latest repository update visibility, and step-by-step sideload guidance built specifically for Android users arriving from social links and QR codes.

## Operating Context

- **Access pattern:** Opened almost exclusively on Android phones, frequently inside Facebook or Messenger in-app browsers (where direct `.apk` downloads sometimes stall and users need guidance to open in Chrome) or via mobile Chrome after scanning a QR code.
- **Hardware & network:** Must remain lightweight and fast on entry-level / low-end Android devices and slow or intermittent mobile data connections.
- **Distribution ritual:** Residents and linemen download `ISELCONNECT.apk`, locate it in their notification shade or Downloads folder, clear Android's unknown-sources confirmation, and install.

## Capabilities and Constraints

- **Direct APK hosting:** Serves `/app-debug.apk` as `ISELCONNECT.apk` and checks package size dynamically via a `HEAD` request without forcing a download upfront.
- **Live update metadata:** Reads the latest commit summary and date from the public GitHub repository `dynl/ISELCONNECT_APK_WEBSITE` (`api.github.com`), degrading gracefully when unavailable or rate-limited.
- **Purely static site:** No backend server, no authentication, and no user accounts on the website itself.
- **Mobile-only priority:** Designed first and foremost for mobile viewports and touch interaction; desktop visits are incidental.
- **Explicitly undecided:** External cooperative support channels (hotline numbers, official Facebook page link, help desk) are not confirmed yet and must not be invented. Minimum supported Android OS version and formal semantic version numbering are not specified in the repository and must not be fabricated.

## Brand Commitments

- **Fixed identity:** Official **ISELCONNECT** name and wordmark (`src/assets/ISELCONNECT.png`) are binding and must be preserved accurately.
- **Voice:** Plainspoken, reassuring, direct, and official—written so non-technical residents immediately understand why Android shows a sideload warning and what to tap next.

## Evidence on Hand

- `src/assets/ISELCONNECT.png` — Official ISELCONNECT wordmark with utility pole and lineman illustration.
- `public/app-debug.apk` — Distributable Android APK package served directly by the site.
- `public/favicon.svg` — Site emblem.
- Live GitHub commit feed (`dynl/ISELCONNECT_APK_WEBSITE`) — Real latest-update message, commit link, and date.
- **Absences not to fabricate:** No testimonials, download counts, Play Store ratings, app screenshots, minimum Android version numbers, SHA-256 verification claims, or cooperative hotline/support contacts exist yet; do not invent them.

## Product Principles

1. **Immediate mobile action:** On every phone screen, downloading the official APK is the primary job and must require minimal friction and zero guesswork.
2. **Earn trust before asking for permissions:** Because sideloading triggers Android security warnings, clarity about official identity and why the warning appears is core to conversion.
3. **Guide through the full install, not just the download:** Downloading the file is only half the task; clear, plain-language steps from notification shade to login complete the job.
4. **Stay lean for real mobile networks:** Keep the site static, lightweight, and resilient on low-end phones, slow data, and in-app browsers.
5. **Stay strictly factual:** Only show real package metadata, live update info, and verified organization details.

## Accessibility & Inclusion

- Plain, jargon-free language suitable for non-technical residents unfamiliar with APK sideloading.
- Comfortable touch targets, clear visual contrast, readable type on small Android screens, and full respect for `prefers-reduced-motion` and assistive technologies.
