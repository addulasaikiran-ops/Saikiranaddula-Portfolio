# Sai Kiran Addula — Portfolio

A lightweight, responsive static portfolio for Sai Kiran Addula. It uses plain HTML, CSS, and JavaScript; no build step or framework is required.

## Repository layout

```
sai-kiran-portfolio/
├── index.html              # Portfolio page and project data
├── public/
│   ├── resume.pdf          # Public resume copy
│   └── portrait.webp       # Public portrait copy
├── assets/
│   └── portrait.webp       # Portrait asset copy
├── resume.pdf              # Root resume path used by the current page
├── vercel.json             # Static Vercel routing configuration
├── README.md
└── .gitignore
```

The portrait and resume are intentionally kept at the repository root as well as in the requested folders, so existing page URLs such as `/portrait.webp` and `/resume.pdf` continue to work without changing the current page.

## Run locally

Open `index.html` in a browser, or serve the repository root with any static file server.

## Deploy

- **Vercel:** Import this repository and select **Other** as the framework preset. Keep the project root at the repository root; there is no build command or output directory.
- **GitHub Pages:** Enable Pages from the `main` branch and `/(root)`.

## Contact form

The contact form currently contains the placeholder `YOUR_WEB3FORMS_ACCESS_KEY`. Replace it with a Web3Forms access key and submit a test before relying on the form. The email link remains available as a fallback.

## Portfolio sections

- Introduction and portrait
- Selected work: SportsLink, Sriram Travels, and Moog 1.0
- Education and technology stack
- Contact links and message form
