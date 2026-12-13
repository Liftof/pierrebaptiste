# Link previews

The homepage, About, and Writing index share `assets/link-previews.js`
and `assets/link-previews.css`. Destination matching ignores query strings and
trailing slashes. Existing links and navigation keep their native behaviour.

The cards use desktop captures, the original PIBOUM share image, the Modular
Systems album cover, and SVG illustrations for the seven essays, navigation,
and contact links. Image provenance is in `sources.json`. All artwork is
served locally. Privacy controls have no preview.

Images load on intent, after a short hover delay or keyboard focus. A failed
image falls back to the local flower illustration. Each card has its own
entrance transform and a complementary paper colour. The album cover stays
square and uncropped. Escape dismisses the card without changing focus. Cards
remain available when hovered, close on pointer scrolling or disclosure changes,
and stay within the viewport. Touch scrolling and one-tap navigation are native.
CSS and every animated SVG honour `prefers-reduced-motion`.

To check the feature, serve the repository with `python3 -m http.server 4175`
and open `/scripts/check-link-previews.html`. The browser checks links on the
homepage, About, and Writing pages. It also checks lazy loading, fast switching, keyboard dismissal, a 390px viewport,
hover intent, re-entry, hoverable cards, scrolling, and touch behaviour. Desktop
and touch checks were run in Chrome. `node scripts/build-preview.cjs` also
verifies that the buildless preview packages the new assets.
