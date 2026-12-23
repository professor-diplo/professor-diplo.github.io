# Professor Diplo — official series website

A bilingual, dependency-free static landing page for an animated project in production. English defaults to `index.html`; Polish is `pl.html`. Language navigation uses ordinary links and works without JavaScript. No tracking, form, account or backend. Owner-approved public contact links are present; no unverified social links are published.

## Develop and publish

- Preview from this directory: `python -m http.server 8000`, then open `http://localhost:8000`.
- GitHub Pages: Settings → Pages → Deploy from a branch → `main`, `/ (root)`. Keep `.nojekyll`; use HTTPS and no custom workflows or paid services.
- The canonical URLs, alternates, Open Graph image and sitemap currently use `https://professor-diplo.github.io/`. Update both HTML files and the sitemap together if the public base changes.
- Edit matching sections in both HTML files. Keep anchor IDs synchronized. For a character add one `.character` article with approved portrait, localized alt text, role and concise description. For another episode add a section or page, its localized counterpart, navigation and sitemap entry. Add a language by copying the HTML, translating text and metadata, defining `lang`, updating every language switcher and hreflang, and listing the new URL in the sitemap.
- Recheck keyboard focus, contrast, language switching, local links, image crops, video play/pause, poster and share cards at desktop and mobile widths. Keep reduced-motion support. Improve later with an approved project contact/profile, more promotional clips and verified caption tracks.

## Media

The current 2D visual direction uses illustration concepts based on the 30-second 2D concept trailer, plus selected trailer frames. The MP4 preserves its original soundtrack and is not the pilot. Only optimized public derivatives are in this repository. Do not copy the full creative archive, original models, working scripts, internal notes, private links or credentials here. Video uses `preload="none"` and never autoplays. New illustration variants were prepared from the 2D reference; the original artwork and old site remain unchanged.

The gallery includes wide concept reinterpretations inspired by the 2D trailer. The four future-adventure cards are development concepts, not final episode footage or release announcements. All wide scene previews retain the complete 16:9 composition; captions must not obscure the art.
