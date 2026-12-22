# Printed business card connection pages

Keep `https://inkpactful.com/connect/shaikh` and
`https://inkpactful.com/connect/tasmiha` alive; they are already encoded in the
business card QR artwork. Netlify rewrites these paths to the two HTML files.

- Pages: `connect-shaikh.html`, `connect-tasmiha.html`
- Contact downloads: `connect/shaikh.vcf`, `connect/tasmiha.vcf`
- Shared brand assets and tokens: `assets/brand/`; the new stylesheet is opt-in.
- Connection page layout: `connect.css`.
- Individual contact information is in each HTML page and matching vCard.
  Keep these in sync with the business cards; LinkedIn handles also appear in
  `site.js` for existing site footer links.
- `/book` uses the existing fit-call booking flow.
- No new analytics, trackers, forms, dependencies, or build steps.

Phase 2: adopt the new assets, tokens, and typography in the existing pages,
after review. Do not remove or repoint the permanent QR URLs in future redesigns.

Before printing: on the production domain, open both QR URLs, test the contact
downloads on iOS and Android, navigate email/LinkedIn/booking links, and scan
both physical-size card proofs. The pages use the approved conference brand
direction; the rest of the site remains unchanged except for the LinkedIn links.
