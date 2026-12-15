# BYS Digital Website

Official marketing website for BYS Digital — a remote-first digital product and workflow automation studio.

## Pages
- `index.html` — homepage, services, illustrative demos, FAQs, and Netlify inquiry form.
- `success.html` — form submission confirmation page.
- `404.html` — branded page for missing URLs.
- `_headers` — baseline browser security headers.
- `privacy.html` — website privacy notice.
- `terms.html` — website terms of use.
- `robots.txt` and `sitemap.xml` — search engine crawl guidance.

## Deployment
The site is a static HTML website. Deploy the repository root as the publish directory on Netlify. Ensure Netlify Forms detection is enabled and redeploy after changing the form markup.

## Contact form
The homepage form is named `project-inquiry` and uses Netlify Forms. After deployment:
1. Open Netlify Forms and confirm `project-inquiry` is detected.
2. Submit a real test inquiry from the live website.
3. Confirm the submission appears in Netlify and the browser reaches `/success.html`.
4. Configure form notifications in Netlify if email alerts are required.

## Before launch
- Verify the live domain and canonical URL if a custom domain is connected.
- Configure Netlify email notifications for the `project-inquiry` form and confirm the recipient email.
- Submit a real test inquiry and verify it appears in Netlify Forms and reaches the inbox.
- Test the site at mobile, tablet, and desktop widths.
- Review privacy and terms text for the actual business setup and applicable law.
- Keep sample dashboards and interactive previews clearly labelled as illustrative until genuine client case studies are available.
- Add a custom domain and matching business email when available; update canonical, sitemap, and social image URLs at that time.
