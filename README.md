# Professor Diplo — official series website

A bilingual, dependency-free static landing page for an animated project in production. English defaults to `index.html`; Polish is `pl.html`. Language navigation uses ordinary links and works without JavaScript. No tracking, form, account or backend. No personal contact details or unverified social links are published.

## Develop and publish

- Preview from this directory: `python -m http.server 8000`, then open `http://localhost:8000`.
- GitHub Pages: Settings → Pages → Deploy from a branch → `main`, `/ (root)`. Keep `.nojekyll`; use HTTPS and no custom workflows or paid services.
- The canonical URLs, alternates, Open Graph image and sitemap currently use `https://techbob88.github.io/professor-diplo/`. Update both HTML files and the sitemap together if the public base changes.
- Edit matching sections in both HTML files. Keep anchor IDs synchronized. For a character add one `.character` article with approved portrait, localized alt text, role and concise description. For another episode add a section or page, its localized counterpart, navigation and sitemap entry. Add a language by copying the HTML, translating text and metadata, defining `lang`, updating every language switcher and hreflang, and listing the new URL in the sitemap.
- Recheck keyboard focus, contrast, language switching, local links, image crops, video play/pause, poster and share cards at desktop and mobile widths. Keep reduced-motion support. Improve later with an approved project contact/profile, more promotional clips and verified caption tracks.

## Media

The group and portraits derive from the approved Professor Diplo character artwork. World/observatory illustrations are selected concept art, not final episode footage. The short promotional MP4 preserves the original Polish audio and is not the pilot. Only optimized public derivatives are in this repository. Do not copy the full creative archive, original models, working scripts, internal notes, private links or credentials here. Video uses `preload="none"` and never autoplays. No third-party generated media were commissioned for this website.
