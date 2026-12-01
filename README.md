# Datta Research Group site

Four self-contained HTML pages (no build step, no Jekyll): `index.html`, `people.html`, `publications.html`, `service.html`, plus `images/` and `files/`.

## Put it at datta-research-group.github.io

1. On GitHub, create a new **organization** named `datta-research-group` (your avatar menu → Your organizations → New organization → Free). An organization is better than a second user account: you can add students as members later and the site survives if any one account changes.
2. In that organization, create a **public** repository named exactly `datta-research-group.github.io`.
3. Upload everything in this folder to the repository root, including the empty `.nojekyll` file (it tells GitHub Pages to serve the HTML as-is).
4. In the repository, open Settings → Pages. Under "Build and deployment", pick "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
5. The site appears at https://datta-research-group.github.io within a few minutes.

## One file to copy from the old repo

- `files/student-recruitment.pdf` — the recruitment guide linked from Join us.

`files/Gourav_CV.pdf` (November 2026) and `images/profile.jpg` are already included.

## Sponsor logos

The "Our funding partners" section on the home page shows each sponsor's name until you add its logo; as soon as a logo file is present, the tile switches to it. Drop PNG logos (transparent background, roughly 400 px wide) into `images/sponsors/` with these exact names:

| File | Sponsor | Where to get it |
|---|---|---|
| `nsf.png` | National Science Foundation | https://www.nsf.gov/policies/brand (award recipients are expected to use the official logo; download it there) |
| `nairr.png` | NAIRR Pilot | https://nairrpilot.org (ask NAIRR_Pilot@nsf.gov for the logo file if it isn't posted) |
| `onr.png` | Office of Naval Research | https://www.onr.navy.mil (media/branding page; federal logos are not public domain, so check its usage note or ask your program officer) |
| `afrl.png` | Air Force Research Laboratory | https://www.afrl.af.mil (same caution as ONR) |
| `va.png` | VA Advanced Platform Technology Center | ask the APT Center for its logo file |
| `amd.png` | AMD | AMD's brand page on amd.com (usage terms apply) |
| `cwru.png` | Case Western Reserve University | CWRU University Marketing and Communications brand site (logos are available to faculty) |

If a sponsor would rather not have its logo shown, just leave that file out and the tile keeps showing the name.

## Old site

`old-site-redirect.html` is optional. The people page links to https://godatta.github.io as your personal homepage, so only use the redirect if you decide to retire that page.

## Editing

- News: copy one `<li>` in the `#news` list in `index.html`.
- Papers: copy one `<li>` inside the right year block in `publications.html`; wrap group members in `<b>`.
- Service: copy one `<li>` in the right list in `service.html`.
- People: copy one `.person` block in `people.html`; add the photo as `images/people/<first-last>.jpg` (square, about 640×640). If a photo is missing, the page shows initials.
- Styling lives in the `<style>` block at the top of each page; the four copies are identical.
