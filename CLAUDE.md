# RideshareRex.com

Jekyll site for ridesharerex.com, hosted on GitHub Pages. Moved from WordPress.com.

This repo is public. Keep access codes, home address details, insurance or
registration images, and guest information out of it.

## Decisions
- Current cars: Mitsu (2019 Outlander PHEV) and Loretto (2021 Toyota Sienna) only.
- No content about older cars (Lexi, Duke, Fjord, Betty) and no co-host offer.
- Modern, simple design: black background, light text, the logo's orange as the accent.
- Car rental information only. No blog, referrals or separate About page.
- Guests get the Bend pickup address by Turo message, never on the site.
- The owner plans to upgrade to GitHub Pro after the move, to make the repo private.
- Keep the old WordPress addresses working.
- Nothing is pushed until the owner has approved the local preview.

## Change log
Newest first. Add an entry for every change.

### 2026-12-27 (local only, not pushed)
- Started a redesign from the exported WordPress content.
- Added this file and excluded it from the published site.
- New layout and styles in `_layouts/default.html` and `assets/css/site.css`.
- New pages: home, Mitsu, Loretto, Extras, and one Guest guide that replaces the
  separate Turo step pages.
- Removed all blog posts, referrals, the co-host offer, and pages for older cars.
- Removed the insurance card images and information card pages.
- Removed the map and driving directions to the Bend pickup spot.
- Left out the lockbox video because it films the combination dials.
- Reduced the image library to the photos in use, resized, with location data stripped.
- Added the Mitsu timed climate video, compressed from the WordPress copy.
- Made light versions of the logo from the designer's vector file (`Logo-02.svg`).
- Redirected every old WordPress page and post address (`redirect_from` in page headers).

## Building
GitHub Pages builds this automatically with Jekyll. Plugins: redirect-from, seo-tag, sitemap.
