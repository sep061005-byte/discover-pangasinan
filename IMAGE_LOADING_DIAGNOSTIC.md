# GitHub Pages Image Loading Diagnostic

## Summary

The destination-card images fail because their paths are written as origin-root URLs (`/images/...`). On GitHub Pages, the site is hosted under `/discover-pangasinan/`, so the browser requests the wrong location.

No application code was changed as part of this diagnosis.

## Page and component responsible

The home page is [`app/pages/index.vue`](./app/pages/index.vue). Nuxt auto-discovers it as the `/` route, and it provides the destination data rendered by the cards. The project also has [`app/pages/contact.vue`](./app/pages/contact.vue); the pages folder is not empty.

[`app/components/DestinationCard.vue`](./app/components/DestinationCard.vue) receives an `image` prop and renders it as `<img :src="image">`. This component forwards the path it receives; it does not add the Nuxt base path.

## Image references

The destination data in `app/pages/index.vue` currently contains:

| Destination | Current path | Correct GitHub Pages URL |
| --- | --- | --- |
| Hundred Islands | `/images/hundred-islands.png` | `https://jaymarkk.github.io/discover-pangasinan/images/hundred-islands.png` |
| Cape Bolinao Lighthouse | `/images/bolinao-lighthouse.png` | `https://jaymarkk.github.io/discover-pangasinan/images/bolinao-lighthouse.png` |
| Balungao Hot Spring | `/images/balungao-hot-spring.png` | `https://jaymarkk.github.io/discover-pangasinan/images/balungao-hot-spring.png` |

All three corresponding files exist in `public/images/`. The correct deployed URLs returned HTTP 200 when checked. The matching origin-root URLs, such as `https://jaymarkk.github.io/images/bolinao-lighthouse.png`, returned HTTP 404.

The other image reference is the hero background in [`app/components/HeroSection.vue`](./app/components/HeroSection.vue). It builds its URL from `useRuntimeConfig().app.baseURL`. The deployed HTML contains `/discover-pangasinan/images/balungao-hot-spring.png` for that background, so the hero implementation is correct.

No other image references or CSS image backgrounds were found in the application source.

## Root cause and configuration

[`nuxt.config.ts`](./nuxt.config.ts) sets `app.baseURL` to `/discover-pangasinan/`. The deployed HTML uses this prefix for Nuxt-generated assets and the hero image, confirming the base configuration is active.

The card paths start with `/`. A leading slash resolves from the domain root, not from the configured project subpath. Nuxt does not automatically prepend `app.baseURL` to arbitrary strings passed through component props, so the resulting card requests omit `/discover-pangasinan/`.

The deployed HTML confirms that the card images are emitted with `/images/...` paths.

## Navigation paths

[`app/components/Navbar.vue`](./app/components/Navbar.vue) contains root-relative links:

- `/` for the logo and Home
- `/#destinations`
- `/#culture`
- `/#about`
- `/contact`

These paths also bypass the GitHub Pages project subpath. Internal links written only as `#destinations`, `#culture`, or `#about` are relative fragment links and do not have this issue.

## Recommended minimal fixes

1. In `app/pages/index.vue`, build the three image paths using the configured base URL, following the pattern already used in `HeroSection.vue`.
2. In `app/components/Navbar.vue`, make internal navigation base-aware, preferably by using Nuxt route links for the home, section, and contact routes.
3. Keep `nuxt.config.ts`, `HeroSection.vue`, and `DestinationCard.vue` unchanged; their current behavior is not the cause of the card-image failure.

## Files that would need changes

For the image issue and the related navigation paths:

- `app/pages/index.vue`
- `app/components/Navbar.vue`

No changes are indicated for the image files, Nuxt configuration, hero component, destination-card component, or GitHub Actions deployment workflow.
