# DoneStead website (static site)

Plain HTML/CSS/JS — no build step. Ready for Netlify (drag & drop or GitHub).

## Structure
```
index.html            homepage (inline CSS + JS)
404.html              "page not found" (Netlify serves it automatically)
pages/*.html          sub-pages (served at pretty URLs, e.g. /pricing/)
pages/thank-you.html  shown after the contact form is sent (/thank-you/)
css/donestead.css     shared styles for sub-pages
css/mobile.css        responsive layer (header, menu, tables, forms, logo plate)
js/nav-mobile.js      mobile menu
assets/logo.png       logo
favicon.png, apple-touch-icon.png
_redirects            pretty URLs -> /pages/*.html (Netlify)
netlify.toml          publish dir + basic security headers
robots.txt, sitemap.xml
```

## Deploy on Netlify
1. Push this folder to a GitHub repo (repo root = this folder).
2. Netlify -> Add new site -> Import from Git -> pick the repo.
   Build command: *(empty)* · Publish directory: `.`
3. Contact forms (homepage + /contact/) use **Netlify Forms** (`name="contact"`).
   Enable notifications: Site settings -> Forms -> Form notifications -> add e-mail.
4. Custom domain: Domain management -> add www.donestead.co.uk.

## Still to do before public launch
- Cookie banner (needed only if Google Analytics or other tracking is added).
- ICO registration number in the Privacy Policy once registered.
- Client / Pro login pages are "coming soon" placeholders.
