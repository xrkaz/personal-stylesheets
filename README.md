# Manami for Nyaa

> A matte, nano, and minimal userstyle for [Nyaa](https://nyaa.si/).

Manami (`/ma'namiʔ/`, “nice” or “beautiful” in Hiligaynon) gives Nyaa a cleaner, denser interface while keeping torrent information easy to scan. It restyles the torrent list, navigation, search, torrent details, comments, forms, and supporting pages with one consistent theme.

![Version](https://img.shields.io/badge/version-4.1.0-193652)
![License](https://img.shields.io/badge/license-WTFPL-193652)

<p align="center">
  <img src="images/nyaa.si.v4.1.png" alt="Manami's dark torrent list on Nyaa" width="100%">
</p>

## Install

1. Install the [Stylus browser extension](https://github.com/openstyles/stylus#releases).
2. Install Manami from [UserStyles.world](https://userstyles.world/style/1397) or directly from the [userstyle source](https://raw.githubusercontent.com/xrkaz/nyaa-manami/master/nyaa.si.user.css).
3. Choose your preferred options in Stylus, then confirm the installation.

[![Install from UserStyles.world](https://img.shields.io/badge/Install-UserStyles.world-193652?style=for-the-badge)](https://userstyles.world/style/1397)
[![Get Stylus](https://img.shields.io/badge/Get-Stylus-2d7dd2?style=for-the-badge)](https://github.com/openstyles/stylus#releases)

## Features

- A cohesive dark theme for the torrent index, torrent details, user searches, comments, upload form, login, help, and rules pages.
- A compact, high-contrast torrent list with clearer seed, leech, trusted, and remake states.
- Optional row striping, status colors, hover highlighting, and compact table spacing.
- Restyled navigation, search controls, dropdowns, buttons, forms, panels, pagination, alerts, and Markdown previews.
- Default and compact comment layouts, configurable avatar shapes, and highlighted linked comments.
- Optional sticky navigation and a thin scrollbar for easier browsing through long result pages.
- Responsive table treatment for narrower screens and an optional wider desktop layout.
- Built-in Hanken Grotesk, Geist, and Inter font presets, plus support for a custom font.
- Detection of Nyaa's built-in dark theme, with an on-page prompt to disable it when it conflicts with Manami.
- Support for Nyaa and some of its mirrors.

## What's new in v4.1

- Hanken Grotesk is the new default typeface.
- A dedicated font picker makes it easy to switch between Hanken Grotesk, Geist, Inter, and a custom font.
- The stylesheet has been refactored around reusable helpers, keeping its visual behavior consistent and making future changes easier to maintain.

## Customization

Open Manami's configuration panel from Stylus to shape the theme without editing its source.

| Area | Options |
| --- | --- |
| Colors | Base color, automatic base-color regulation, and accent color |
| Background | No image, bundled presets, or a custom image URL |
| Glass effect | Panel opacity and background blur |
| Images | Saturation and brightness controls |
| Surfaces | Sharp or rounded corners, plus optional shadows |
| Torrent list | Default or compact density, stripes, status colors, and hover highlighting |
| Comments | Default or compact layout, with circle, square, or squircle avatars |
| Navigation | Sticky navbar and thin scrollbar toggles |
| Links | Lighten, underline, or both on hover |
| Layout | Optional desktop width override from 1280 px to 1900 px |
| Typography | Hanken Grotesk, Geist, Inter, or a custom font, with configurable weight and style |
| Extras | Show or hide explicit links and the userstyle attribution |

Background presets can be combined with translucent, blurred panels for a glass-like appearance, while the default configuration remains a simple matte theme.

## Compatibility

Manami is written for [Stylus](https://github.com/openstyles/stylus) and uses its Stylus preprocessor and configurable userstyle variables. For the intended appearance, leave Nyaa's own dark theme disabled; Manami will show a warning and recovery button if both themes are active.

## Source

The complete userstyle lives in [`nyaa.si.user.css`](nyaa.si.user.css) at the repository root. UserStyles.world is the recommended installation method; the raw source is also available for direct installation and review.

Automatic updates are enabled through the `@updateURL` embedded in the userstyle metadata. Stylus can check the repository's raw stylesheet and apply new releases without requiring a manual reinstall.

## License

[WTFPL](LICENSE)
