[README.md](https://github.com/user-attachments/files/26436416/README.md)
# mrlongwell.com — GitHub Pages Migration

This repository hosts the replacement for [www.mrlongwell.com](https://www.mrlongwell.com), a personal site for sharing information with my students at Lenape Technical School and beyond. The site is being built here first; the domain will be repointed once the migration is complete.

Live preview: **https://eric15774.github.io**

---

## Site Structure

```
/
├── index.html          Home page — links to all course/resource pages
├── style.css           Shared stylesheet (all pages reference this)
├── cdl/
│   └── index.html      CDL course page
├── robotics/
│   └── index.html      Robotics course page (placeholder)
├── links/
│   └── index.html      Useful links (weather, news, education, etc.)
├── gridwork/
│   └── index.html      Gridwork spreadsheet app
├── booklet-maker/
│   └── index.html      Pocket Booklet Maker: lays out a small-page PDF 4-up for saddle-stitch printing
├── wellness/
│   └── index.html      Whole Person Wellness Check: self-assessment across four dimensions of personhood
└── ruler-problem/
    └── index.html      The Ruler Problem: simulation showing random sums converge to Euler's number e
```

---

## Tools

| Tool | Link | What it does |
|---|---|---|
| Gridwork | [eric15774.github.io/gridwork](https://eric15774.github.io/gridwork/) | Browser-based spreadsheet app |
| Pocket Booklet Maker | [eric15774.github.io/booklet-maker](https://eric15774.github.io/booklet-maker/) | Lays out a small-page PDF four to a side of letter paper for a folded, stapled booklet |
| Whole Person Wellness Check | [eric15774.github.io/wellness](https://eric15774.github.io/wellness/) | Interactive self-assessment across four dimensions of personhood (physical, emotional, intellectual, spiritual) |
| The Ruler Problem | [eric15774.github.io/ruler-problem](https://eric15774.github.io/ruler-problem/) | Simulation showing how random sums converge to Euler's number e |

---

## Page Status

| Page | Status | Notes |
|---|---|---|
| Home | ✅ Complete | Needs review |
| CDL | ✅ Complete | Migrated from Google Sites; needs review |
| Robotics | 🔲 Placeholder | Content to be added |
| Links | ✅ Complete | Migrated from Google Sites; links may need culling |

### Not migrated
The following pages from the original site were intentionally left behind:

- **CDL Permit Quiz** — to be reconsidered separately
- **CDL Links** — consolidated into the main CDL page
- **PrinTec** — course being retired after this academic year
- **Extra Credit** — not needed on the new site

---

## Design

- Clean, minimal — white background, simple sticky navigation
- Fonts: DM Serif Display (headings) + DM Sans (body) via Google Fonts
- No frameworks or dependencies beyond the stylesheet and Google Fonts
- All pages share `style.css` at the root

---

## Domain Cutover

When the site is ready to go live at `www.mrlongwell.com`:

1. Add a file named `CNAME` to the root of this repo containing:
   ```
   www.mrlongwell.com
   ```
2. At your domain registrar, update the DNS records:
   - Add a `CNAME` record pointing `www` → `eric15774.github.io`
   - Or use `A` records pointing to GitHub's IPs if you need the apex domain (`mrlongwell.com` without `www`)
3. In the GitHub repo settings under **Pages**, confirm the custom domain is set and wait for the SSL certificate to provision (usually a few minutes).

GitHub's official guide: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
