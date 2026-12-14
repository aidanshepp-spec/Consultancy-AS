# Triptyk — Consultancy and travel

A responsive consultancy and travel website built with Astro.

## 1. Update the site

- Edit the homepage and contact form in `src/pages/index.astro`.
- The shared header, footer, metadata, typography and visual system are in `src/layouts/SiteLayout.astro`.
- Brand assets, including the logo, favicon set and social preview image, are in `public/assets/`.
- The contact form uses Netlify Forms and returns to the Astro thank-you page.

## 2. Run locally

Install Node.js, then in this folder run:

```bash
npm install
npm run dev
```

Open the local address shown in your terminal.

## 3. Build

```bash
npm run build
```

Astro generates the production website in `dist/`.

## 4. Publish with Netlify

1. Push this project to a GitHub repository.
2. In Netlify, choose **Add new project** → **Import an existing project**.
3. Connect GitHub and select this repository.
4. Build command: `npm run build`
5. Publish directory: `dist`
6. Deploy.

Astro is normally detected automatically by Netlify.

## 5. Connect your GoDaddy domain

1. In Netlify, open your site's **Domain management**.
2. Choose **Add a domain you already own** and enter your domain.
3. Select the external DNS provider option if keeping DNS at GoDaddy.
4. Use the exact DNS records shown in Netlify's **Pending DNS verification** instructions.
5. In GoDaddy, open the domain's DNS management and add/update those records.
6. Keep existing MX, TXT and other email-related records unless you know they are no longer needed.
7. Wait for DNS propagation and verify the domain in Netlify. Netlify will provision HTTPS when DNS is correctly configured.

Do not change nameservers unless you intentionally choose to move DNS management to Netlify and have copied all existing DNS records first.
