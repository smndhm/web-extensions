# music-bridge

## 1.12.4

### Patch Changes

- 82f4b39: Updated dependency `vitest` to `5.1.0`.
- 5b75e77: Updated dependency `playwright` to `1.65.2`.
- f39ca66: Updated dependency `@dume/ds` to `0.11.0`.
- 7f21a95: Updated dependency `playwright` to `1.65.1`.
- d19c823: Updated dependency `@types/node` to `26.6.11`.
- 529dcbe: Updated dependency `vitest` to `5.1.1`.
- 26458e9: Updated dependency `@dume/ds` to `0.8.0`.
- cf31f4b: Updated dependency `vitest` to `5.1.2`.
- 7efcb29: Updated dependency `@types/node` to `26.6.12`.
- 2c84931: Updated dependency `playwright` to `1.65.0`.
- c0be8e4: Updated dependency `playwright` to `1.66.1`.
- 5b1acfb: Updated dependency `@types/node` to `26.6.10`.
- 291ded8: Updated dependency `typescript` to `7.1.2`.
- 30cede6: Updated dependency `@dume/ds` to `0.10.0`.
- ccd697f: Updated dependency `playwright` to `1.66.0`.
- da5c70e: Updated dependency `@types/node` to `26.6.7`.
- 17b555b: Updated dependency `@dume/dev-config` to `1.5.0`.

## 1.12.3

### Patch Changes

- 55eccd3: In Firefox, the options keep their margins: Firefox no longer adds its own styles to them, which took the margins away.
- ed5feef: Updated dependency `@types/node` to `26.6.6`.

## 1.12.2

### Patch Changes

- 1a50700: In French, a narrow no-break space between a word and `?`, `!`, `;` or `:`, and inside « »: the punctuation never starts a line.
- 7aed0c5: The options fit the browser's settings page: the whole width of its frame, the same margin on both sides, no empty space below.

## 1.12.1

### Patch Changes

- 745614f: @dume/ds 0.3.0, and a color of its own for each extension: magenta for Music Bridge, a discreet graphite for Deezer Link.
- 8109f81: @dume/ds 0.5.0, and no CSS of their own: their pages use the design system's classes and only set their color.
- db304f1: The link opened is read as the page starts, before the settings: TIDAL could already have changed the address to an artist's page, which the redirect service cannot find, and Music Bridge then said the music was not available.
- b7f5406: Updated dependency `wxt` to `0.21.5`.

## 1.12.0

### Minor Changes

- e59fc0a: The options are saved as they change, without a Save button: "Saved." shows under them for two seconds.

### Patch Changes

- c9da75f: The message Music Bridge shows on a music page when it cannot redirect it is @dume/ds' `<ds-banner>`: the same message, its colors from the design system's tokens, its text at 16px in the text's weight, its close button's hover rounded as the design system's buttons.
- c9da75f: The options page of Music Bridge and the moving page of Deezer Link take their style from @dume/ds, the design system of simon.duhem.fr: its tokens, base, field and button, in plain CSS. Sizes on the base 4, no more `font-size: 62.5%`, Sass nor normalize.css. Deezer Link's buttons are filled.
- fbc7d0e: Updated dependency `@dume/dev-config` to `1.4.0`.
- 3d1bc79: Updated dependency `sass` to `1.106.0`.

## 1.11.0

### Minor Changes

- 7965207: When the music is not on the chosen platform, the message links to the platform's search for it, with its artist and title: it may be there under another name, or too new for Odesli. When the music is not out yet, the message says when it comes out instead ("tomorrow, on October 23", "in 3 days", or its date from a week on).

## 1.10.0

### Minor Changes

- 9e47a9f: With Deezer and "Open links in the desktop app", Deezer's playlists, artists, podcasts, episodes and profiles also open in the Deezer app, as with Deezer Link. Music Bridge marks the pages it takes over, so that Deezer Link, if it is also installed, does not open the app a second time.

### Patch Changes

- 593b3e5: The redirect service is called at music-bridge.bricodage.fr, where its cache answers faster, and at music-bridge-redirect.smndhm.workers.dev when that domain cannot be reached.
- 6826043: The options page has a default language (English) before its script sets the browser's.
- 117c11b: Updated dependency `sass` to `1.105.2`.
- 715d098: Updated dependency `playwright` to `1.64.1`.
- 02d2589: Updated dependency `vitest` to `5.0.5`.
- 1ba255f: Updated dependency `jsdom` to `30.1.3`.

## 1.9.2

### Patch Changes

- bc22ea9: The options page and the message on the music page declare the language of their texts, English when the extension does not have the browser's language, so screen readers read them with the right voice.
- d9f9172: The message shown when a link cannot be redirected is announced more reliably by screen readers, in its own language, and closes with Escape.

## 1.9.1

### Patch Changes

- eb346eb: On Android, links open in the chosen platform's app again: the page goes through the redirect service, as before 1.9.0, instead of setting its address to the link, which Android does not hand to the app.

## 1.9.0

### Minor Changes

- d9bc3a7: When the music is not on the chosen platform, or the redirect service fails, the page stays open with a message ("Music Bridge could not find this music on Deezer") instead of an empty page, and the tab no longer closes.

## 1.8.1

### Patch Changes

- dd8c813: On Linux and iOS, the "Open links in the desktop app" options are hidden, as on ChromeOS and Android: Apple Music and Deezer have no Linux app, so their links used to go nowhere (and the tab closed).
  
  The "Open links in the desktop app" option now says the platform's app must be installed on the computer.
  
  A cleaner options page: a sentence saying what the extension does, the options in boxes with their help aligned, a clearer Save button, and visible keyboard focus. The credits read "Uses the Odesli API".
  
  Deezer first in the platforms list of the options, and in the store texts.

## 1.8.0

### Minor Changes

- 5527bac: The logo changes colors with each release.

### Patch Changes

- 9c1d9ea: On Android, the "Open in desktop app" options are hidden: Firefox itself offers to open the links in the platform's app.
- 9089125: Updated dependency `vitest` to `5.0.4`.

## 1.7.1

### Patch Changes

- a64a548: 128 px icon with transparent padding, as the Chrome Web Store asks.

## 1.7.0

### Minor Changes

- 35b9821: Available on Firefox for Android (142 and later).
- bf3df69: New option to close the tab once the app opens, for tabs opened for the link only.
- 48b1d3a: Drop Napster, and rewrite the description in English and French.

### Patch Changes

- ff1643a: Icons in 16, 32, 48 and 128 px, the same set for every extension.
- f6593d2: Open Deezer links with a regional language in the URL (`deezer.com/pt-br/track/…`) directly in the Deezer app.
- 9b48950: Updated dependency `@types/node` to `24.19.2`.
  Updated dependency `jsdom` to `30.1.2`.
  Updated dependency `normalize.css` to `8.0.1`.
  Updated dependency `sass` to `1.105.1`.
  Updated dependency `typescript` to `7.0.2`.
  Updated dependency `wxt` to `0.21.4`.
  Updated dependency `axe-core` to `4.14.0`.
  Updated dependency `selenium-webdriver` to `4.51.0`.
- 0db74ae: Updated dependency `@types/node` to `^24.0.0`.

## 1.6.0

### Minor Changes

- 65e5e5e: Rebuilt with WXT in the web-extensions monorepo: Manifest V3 on Chrome, Manifest V2 on Firefox.
  
  - Send the music link to the redirect service encoded once instead of twice.
  - Options page: no more HTML in translations, a heading for assistive technologies, the save confirmation announced in a polite live region, and the Odesli link telling it opens a new tab.
  - Ignore the "Open in desktop app" setting for platforms without app links.
  - Handle Tidal pages on tidal.com, where listen.tidal.com now redirects.
  - Handle Napster pages on play.napster.com, where Odesli now links.
  - Call the redirect service on Cloudflare Workers (music-bridge-redirect.smndhm.workers.dev) instead of music-bridge.bricodage.fr.

## 1.5.4

### Patch Changes

- d5db269: add package for build

## 1.5.3

### Patch Changes

- b4f939e: fix manifest build script

## 1.5.2

### Patch Changes

- 8304612: GitHub workflow to run test on push main
- 8304612: Do not close tab on app redirect and manage new Intl Spotify urls
- 8304612: mock version for manifest test

## 1.5.1

### Patch Changes

- Update Spotify match URL
