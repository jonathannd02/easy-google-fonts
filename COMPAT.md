# Easy Google Fonts — compatibility pass (2026-07-12)

Upstream: wordpress.org `easy-google-fonts` **2.0.4** (Sunny Johal / Titanium Themes).
Verified against local Docker WP **7.0.1** + PHP **8.3.6** (`contact-form-7-add-confirm/.dev`).

## Results
- `php -l` clean on all 16 PHP files
- No PHP 8 fatal patterns (`create_function`, `each()`, curly-brace offsets, magic quotes, `ereg`/`split`)
- No deprecated WP API hits in static scan
- Plugin activates cleanly; no `debug.log` fatals on admin load
- Already on Google Fonts **CSS2** API + Customizer React UI — no REST/AJAX rewrite needed for v1

## Changes in this repo
- `readme.txt`: Tested up to **7.0** (+ changelog stub 2.0.4.1)
- No functional code changes required for the first compat release

## Next (pro differentiator, later)
Local font hosting (GDPR) — separate branch after adoption/ship.
