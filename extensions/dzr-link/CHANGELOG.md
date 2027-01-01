# dzr-link

## 1.5.3

### Patch Changes

- 5b75e77: Updated dependency `playwright` to `1.65.2`.
- f39ca66: Updated dependency `@dume/ds` to `0.11.0`.
- 7f21a95: Updated dependency `playwright` to `1.65.1`.
- 26458e9: Updated dependency `@dume/ds` to `0.8.0`.
- 2c84931: Updated dependency `playwright` to `1.65.0`.
- c0be8e4: Updated dependency `playwright` to `1.66.1`.
- 291ded8: Updated dependency `typescript` to `7.1.2`.
- 30cede6: Updated dependency `@dume/ds` to `0.10.0`.
- ccd697f: Updated dependency `playwright` to `1.66.0`.
- 17b555b: Updated dependency `@dume/dev-config` to `1.5.0`.

## 1.5.2

### Patch Changes

- 745614f: @dume/ds 0.3.0, and a color of its own for each extension: magenta for Music Bridge, a discreet graphite for Deezer Link.
- 8109f81: @dume/ds 0.5.0, and no CSS of their own: their pages use the design system's classes and only set their color.
- b7f5406: Updated dependency `wxt` to `0.21.5`.

## 1.5.1

### Patch Changes

- c9da75f: The options page of Music Bridge and the moving page of Deezer Link take their style from @dume/ds, the design system of simon.duhem.fr: its tokens, base, field and button, in plain CSS. Sizes on the base 4, no more `font-size: 62.5%`, Sass nor normalize.css. Deezer Link's buttons are filled.
- fbc7d0e: Updated dependency `@dume/dev-config` to `1.4.0`.

## 1.5.0

### Minor Changes

- 6826043: Last version: Deezer Link is replaced by Music Bridge. On update, a page explains how to move (install Music Bridge, choose Deezer and "Open links in the desktop app", remove Deezer Link). Deezer Link no longer opens the Deezer app on a page Music Bridge already takes over.

## 1.4.1

### Patch Changes

- 10e72ab: Shorter description, with fewer repetitions of Deezer.
- d49cd24: Renamed to Deezer Link, in every language.
- a64a548: 128 px icon with transparent padding, as the Chrome Web Store asks.

## 1.4.0

### Minor Changes

- 6ea4211: Translate the extension name and description into French.

### Patch Changes

- bf35dce: Open Deezer links without a language in the URL (`deezer.com/track/…`) in the app too: they used to lose the start of their path.
- ff1643a: Icons in 16, 32, 48 and 128 px, the same set for every extension.
- 9b48950: Updated dependency `@types/node` to `24.19.2`.
  Updated dependency `jsdom` to `30.1.2`.
  Updated dependency `normalize.css` to `8.0.1`.
  Updated dependency `sass` to `1.105.1`.
  Updated dependency `typescript` to `7.0.2`.
  Updated dependency `wxt` to `0.21.4`.
  Updated dependency `axe-core` to `4.14.0`.
  Updated dependency `selenium-webdriver` to `4.51.0`.

## 1.3.0

### Minor Changes

- Rebuilt with WXT: Manifest V3 on Chrome, Manifest V2 on Firefox, with the addons.mozilla.org add-on ID and a data collection declaration (none).
- New Deezer heart icons.

### Patch Changes

- Close the Deezer tab again on Firefox after redirecting to the desktop app: the Firefox check was case-sensitive since 1.2.0.
