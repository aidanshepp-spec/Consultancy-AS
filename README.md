# Elegant Personal Portfolio

A minimalist, responsive personal portfolio starter built with Astro.

## 1. Personalise the content

Open `src/pages/index.astro` and replace:
- `Your Name`
- `Your profession / field`
- The introduction and About copy (currently a general consultant-focused draft)
- Project titles, descriptions and dates
- Experience and education entries
- `Add your preferred contact email`
- Social profile URLs
- `[Your City]`

You can add a portrait or project images later.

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
