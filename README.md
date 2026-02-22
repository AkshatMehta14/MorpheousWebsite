# Morpheus Website

Static marketing, support, and trust site for the Morpheus iOS app. Matrix theme (dark background, green text, minimal).

## Pages

- **index.html** – Home: value proposition, feature blocks (Journal, Morpheus chat, Analysis, Calendar)
- **support.html** – FAQ: sign-in, data, account deletion, AI usage, troubleshooting
- **privacy.html** – Privacy: what we collect, how we use it, where it’s stored, retention/deletion, cookies
- **terms.html** – Terms of Service: personal use, not professional advice, acceptable use, liability, changes
- **contact.html** – Contact: 4akshatmehta@gmail.com for app support and feedback
- **404.html** – Not-found page (used automatically by Netlify, Vercel, GitHub Pages)

## Run locally

```bash
python3 -m http.server 8000
# Open http://localhost:8000
```

Or open `index.html` directly in a browser.

## Deploy

The site is static HTML/CSS. Deploy the project root as-is.

- **Netlify**: Drag the folder into [Netlify Drop](https://app.netlify.com/drop), or connect a Git repo. Uses `netlify.toml` for publish directory and headers.
- **Vercel**: `vercel` in this directory, or connect repo. Uses `vercel.json` for clean URLs.
- **GitHub Pages**: Enable Pages on your repo, set source to this folder (or branch). Serves `index.html` at root; add a custom 404 in repo settings if needed.
- **Any static host**: Upload all files. Ensure `index.html` is the default document and that `404.html` is used for missing paths if the host supports it.

## Tech

- Plain HTML + one CSS file (`css/style.css`)
- No JavaScript (FAQ uses `<details>`/`<summary>`)
- Responsive, semantic HTML, skip link and focus states for accessibility
