# Advantage Concrete — Website

Modern, lead-focused single-page site for Advantage Concrete (Hamilton, ON).
Built as a static site. No build step, no dependencies. Website by [RevMedia](https://www.revmedia.ca).

## Files

| File | Purpose |
|---|---|
| `index.html` | The site (all sections, SEO meta, structured data) |
| `thank-you.html` | Form confirmation page (form redirects here) |
| `404.html` | Branded not-found page (GitHub Pages serves this automatically) |
| `robots.txt` | Crawler rules + sitemap pointer |
| `sitemap.xml` | Sitemap incl. key images |
| `CNAME` | Custom domain for GitHub Pages (`concretehamilton.com`) |
| `favicon.png` | Browser tab icon (from the logo mark) |
| `assets/img/` | All optimized images, named by slot |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |

## Deploy on GitHub Pages

1. Create a repository and push all of these files to the root of the `main` branch.
2. In the repo: **Settings → Pages → Source: Deploy from a branch → main / (root)**.
3. Custom domain: the `CNAME` file is already set to `concretehamilton.com`. At your
   DNS provider, add the four GitHub Pages `A` records on the apex domain:
   185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153.
   Optionally add a `www` CNAME record pointing to `<your-github-username>.github.io`
   so `www.concretehamilton.com` redirects too. Then enter `concretehamilton.com`
   under Settings → Pages → Custom domain.
4. In Settings → Pages, tick **Enforce HTTPS** once the certificate is issued.

## Estimate form (IMPORTANT — one-time activation)

The form posts to FormSubmit and delivers to **advantageconcrete@ymail.com**.

The **first** submission after going live triggers an activation email from
FormSubmit to that inbox. Open it and click **Activate** once. Every submission
after that is delivered normally and the visitor is redirected to `/thank-you.html` on concretehamilton.com.

A honeypot field is included for spam protection. To change the destination
address later, edit the `action` URL in `index.html`.

## After launch (SEO checklist)

- Verify the domain in Google Search Console and submit `sitemap.xml`.
- Link the site from the Google Business Profile (this drives most local traffic).
- Keep adding real project photos to the Recent Work grid (`assets/img/work-*.jpg`).

## Swapping images

Every image is named by its slot (`hero.jpg`, `svc-driveways.jpg`, `work-1.jpg`, ...).
Replace the file in `assets/img/` with the same name and the site updates. Recommended
sizes: hero 1400px wide, service/work cards 800px, finish tiles 640px.
