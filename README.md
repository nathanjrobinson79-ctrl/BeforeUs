# Before Us

A responsive, multi-page genealogy and family-history consulting website built with HTML, CSS and vanilla JavaScript. No build step or package installation is required.

## Run locally

Open `index.html` in a browser, or serve this folder with a local static server:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Push the site files to the repository's `main` branch.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Wait for the Pages deployment to finish. The project site URL will be shown in the Pages settings.
5. Test the live home page and every navigation link. Add a custom domain in Pages settings if desired, then configure the DNS records requested by GitHub.

The site includes `.nojekyll` and a custom `404.html`. The `CNAME`, sitemap, robots directive and canonical URLs are configured for `https://www.beforeus.com.au/`; if the production host changes, update them together. Keep HTTPS enabled.

## Deploy to a commercial static host

The site has no build step: its publish directory is the repository root, and the entry page is `index.html`.

1. In the hosting provider's dashboard, connect the GitHub repository and select the production branch.
2. Set the publish/output directory to the repository root. Leave build and install commands empty.
3. Configure the provider's custom-domain DNS instructions and enable HTTPS before sharing the site.
4. If the provider offers a not-found or error-page setting, select `404.html`.
5. After deployment, test all ten pages, responsive navigation and the form on the provider's domain. Confirm the configured canonical host and sitemap match the live HTTPS domain.

## Enquiry form

The contact form submits directly from the page to FormSubmit's AJAX endpoint, which delivers enquiries to `beforeusancestry@gmail.com`. FormSubmit may require the email owner to confirm the address when the first enquiry is submitted. The form endpoint is public and contains no credentials.

Leave FormSubmit's default CAPTCHA protection enabled. Configure and test the provider's spam controls, email delivery and data handling before relying on the form. The privacy notice should reflect the provider's current practices and the business's retention arrangements.

Do not request sensitive identity documents or detailed information about living relatives in the initial enquiry. Collect only what is needed and agree on a secure transfer method before sharing research materials.

## Google Analytics 4

Analytics is inactive until a GA4 web stream is created and its Measurement ID is configured. To enable it, replace the empty `GA4_MEASUREMENT_ID` value in `assets/js/analytics.js` with the stream ID (format `G-XXXXXXXXXX`), then deploy the updated site. The shared loader will add Google Analytics to every page only when the ID is valid. Confirm activity in the GA4 Realtime report, and update the privacy notice and review any applicable consent requirements before activation.

## Before launch

- The provided business contact email is `beforeusancestry@gmail.com`. Verify any other public business details and replace the privacy/form setup notices with the actual business and service information.
- Confirm service scope, availability, turnaround estimates, pricing and applicable terms. Package descriptions intentionally do not promise a fixed price or result.
- The primary production domain is `https://www.beforeus.com.au/`. The `CNAME`, sitemap, robots directive and canonical URLs use this host.
- Check that image-hosting choices, form-provider terms and the privacy statement suit the business. The hero image is stored locally in `assets/images/hero-writing.jpg`.
- Check the deployed site on current desktop and mobile browsers, and submit a test enquiry after form setup.

## Site pages

- `index.html` — Home
- `about.html` — About Us
- `services.html` — Genealogy Services
- `packages.html` — Research Packages
- `family-trees.html` — Family Trees
- `family-histories.html` — Family Histories
- `records.html` — Historical Records
- `faq.html` — Frequently Asked Questions
- `contact.html` — Contact
- `privacy.html` — Privacy Policy
