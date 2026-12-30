# FA Digital website

Six-page bilingual (English/Bahasa Melayu) static website.

## Preview
Open `index.html` in a browser or run a local static server.

## Before publishing
1. In `app.js`, find `const address='';` and enter your real business enquiry email address. The contact form currently opens the visitor's email app; it does not send directly from a server.
2. To enable the floating WhatsApp button, set `WHATSAPP_NUMBER` in `app.js` to your international-format number without + (for Malaysia, e.g. 60 followed by the number). The button is configured for 601154261347.
3. Review pricing, service scope and all business claims.
4. Add actual portfolio projects only with client permission.
5. Check brand/domain/trademark availability.
6. Replace SEO descriptions with page-specific content and add a domain-dependent sitemap when ready.

## GitHub + Cloudflare Pages
Create a **private** GitHub repository and push these files to its root. In Cloudflare Pages, connect the GitHub repository, choose a static/no-framework project, leave build command empty and set output directory to `/` (repository root). Cloudflare Pages deploys after pushes to the configured production branch. Do not publish the repository as public unless you intend to share the source.

No backend, customer database, live form submission or payment processing is included.

## V2 features
- Scroll-in motion (respects reduced-motion preferences)
- Interactive pricing estimator (indicative only)
- Concept showcase explicitly marked as concepts, not client work
- Floating WhatsApp button once a real number is configured
- Contact enquiry prefill from pricing estimator
