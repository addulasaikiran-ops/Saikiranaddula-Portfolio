# Sai Kiran Addula — Portfolio (GitHub Ready)

Obsidian Noir portfolio. Static build — no build step needed.

## Structure — upload all of this to GitHub

```
portfolio/
├── index.html              <- main site (Obsidian Noir Rebuild + Magic effect)
├── public/
│   ├── resume.pdf          <- one-page resume, Download Resume links here
│   └── portrait.webp       <- tight crop, WebP, 800px
├── assets/
│   └── portrait.webp       <- backup copy
├── vercel.json              <- Vercel static config
├── README.md
└── .gitignore
```

## What each file does
- `index.html` — entire portfolio: Hero, Work (SportsLink / Sriram / Moog), About + Skills badges, Contact, Case Studies, Marquee, Magic hover, Filters.
- `public/resume.pdf` — must be at this path. Button in site links to `/resume.pdf`.
- `public/portrait.webp` — hero portrait. If missing, hero hides image block (no placeholder).

## Contact form
- Form uses Web3Forms. You MUST set your key:
  1. Go to web3forms.com → Get Access Key (free)
  2. In `index.html`, find `YOUR_WEB3FORMS_ACCESS_KEY` and replace it
  3. Deploy, then send yourself a test message to confirm email arrives
- Honeypot: `botcheck` checkbox + hidden `honeypot` field are already in the form.
- Mailto fallback: addulasrihari@gmail.com

## Deploy on Vercel (free)
1. Create GitHub repo `portfolio`
2. Upload ALL files above (drag folder or `git push`)
3. vercel.com → New Project → Import `portfolio` → Framework: Other / Static → Deploy
4. You get `https://portfolio-xxx.vercel.app`

## Deploy on GitHub Pages (free)
1. Same repo → Settings → Pages → Branch: main, Folder: / (root) → Save
2. You get `https://<username>.github.io/portfolio`

## Custom domain
- Vercel → Project → Settings → Domains → Add `saikiran.dev`
- Copy DNS records to your domain provider (GoDaddy / Cloudflare)
- Wait 10-30 mins

## Still need from you (if you change them later)
- Real screenshots: `public/shots/sportslink.jpg`, `sriram.jpg`, `moog.jpg` — site hides image block if missing
- Web3Forms access key (see above)

## ZIP CONTENTS (this zip)
- sai-kiran-portfolio-github.zip unzips to:
  portfolio/ (or directly if you unzip at root)
  ├── index.html
  ├── public/resume.pdf + portrait.webp
  ├── assets/portrait.webp
  ├── vercel.json
  ├── README.md
  └── .gitignore
