# Proof Visits landing page

Static site served by GitHub Pages from `main`:

- `index.html`: the landing page
- `terms.html`, `privacy.html`, `refund.html`: Terms of Service, Privacy Policy and Refund Policy, linked from the footer of every page. The landing page also links them in an agreement line next to the booking buttons and the booking form, and links the Refund Policy from the refund card and the refund FAQ.
- `assets/`: same-origin images used by the page
- `404.html`: not-found page (GitHub Pages serves it for any missing path; uses absolute `/proof-visits/` links)
- `robots.txt`, `sitemap.xml`: search engine basics
- `assets/shot-*.jpg|webp`: crops of the illustrations used as sample photos on the sample proof page
- `assets/apple-touch-icon.png`: home-screen icon
- `assets/fonts/`: self-hosted variable fonts (Fraunces, Inter, JetBrains Mono, all SIL Open Font License), so the page makes no third-party font requests

## Design

Dusk-and-golden-hour palette (dusk `#1b2230`, sage `#e8ece3`, pine `#1f4d3f`, amber `#f2a93b`, rust `#a8432c` for "not checked" only). Fraunces for display, Inter for text, JetBrains Mono only for real record data (timestamps, proof IDs, file fingerprints). The hero is a camera viewfinder with a live Pacific clock; it plays one shutter flash on load and none when the visitor prefers reduced motion.

## Promises the page makes

The page and Terms say every visit includes these, so each visit must actually do them: consent to recording asked on video at the start; date, Pacific time and meet point recorded; original files kept unedited for 90 days; a SHA-256 fingerprint listed for each original file (`shasum -a 256 *` on the files); the checker's name and a proof ID on the page.

## Booking and contact: email fallback

The Stripe Payment Links are not set up yet. Until they are, every booking button, the booking form and the contact link open an email to `hello@techbantu.us`:

- "Request a $49 visit" (header, hero and pricing) scrolls to the booking form.
- "Request a $29 page" opens an email with the subject "$29 AI disclosure page request".
- The booking form builds a "Proof Visit request" email whose body holds the entered fields, using a small inline script at the end of `index.html`. Without JavaScript, the form falls back to `action="mailto:hello@techbantu.us?subject=Proof%20Visit%20request"` with `method="post" enctype="text/plain"`, and a plain mailto link beside the "Request a visit" button always works.
- The footer contact link is `mailto:hello@techbantu.us`.

## Stripe placeholders

`#STRIPE_LINK_49` and `#STRIPE_LINK_29` are no longer used as links. They are kept only inside HTML comments in `index.html`, next to the element each one belongs to, with a note on how to switch back:

- `#STRIPE_LINK_49` (2 comments: the pricing button and the booking form). To switch the form back, set it to `action="<real $49 Stripe Payment Link>" method="get"`, remove `enctype`, and delete the inline mailto script.
- `#STRIPE_LINK_29` (1 comment: the $29 button).

Replace those `mailto:` hrefs and the form action with the real Stripe Payment Link URLs when they exist.

## Legal pages

The Terms, Privacy and Refund pages name TechBantu IT Solutions LLC as the operator, use December 16, 2026 as the date, give Murrieta, California as the location, and use `hello@techbantu.us` as the contact email. The Stripe placeholders above remain only inside HTML comments in `index.html`.

Commit to `main`; Pages redeploys in about a minute.
