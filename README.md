# GEMS Profino — lead-generation website

Built by **Foretek Solution and Services (OPC) Pvt Ltd** for GEMS Profino, a
loan expert and an authorised channel partner of Urban Money.
Provided complimentary; the domain is purchased by the client.

**Live:** <https://www.gemsprofino.com/>

Plain HTML, CSS and JavaScript. No build step, no dependencies, no framework.
Open `index.html` in a browser and it works.

---

## At a glance

**Tech stack:** semantic HTML5, one stylesheet (`assets/css/styles.css`, CSS
custom properties for every colour), one vanilla JavaScript file
(`assets/js/main.js`, no libraries), Google Fonts, Web3Forms for lead
delivery. Python scripts in `tools/` were used only to author shared page
markup.

**Features**

- **Loan pages** — home loan, loan against property, business loan and car
  loan, each a separate page targeting its own search keyword, with an FAQ.
- **EMI calculator** — `emi-calculator.html`, one estimate with a tab per loan
  type (deep-linkable, e.g. `#car`). Amount, tenure and rate are sliders; the
  standard reducing-balance formula `EMI = P·r·(1+r)^n / ((1+r)^n − 1)` runs
  in `emiFor()` in `main.js`, with total interest and total payable shown.
  "Check what I qualify for" carries the amount and loan type into the form.
- **Lead forms** — on the home, loan, contact, EMI calculator and partner
  pages. Client-side validation (name, 10-digit Indian mobile, loan type,
  consent), a honeypot field on the loan forms against bots, UTM/gclid capture, then a POST to
  the Web3Forms API, which emails the lead. Success goes to `thank-you.html`;
  failure shows an error with a WhatsApp fallback link.
- **SEO** — unique title, description and canonical per page, Open Graph tags,
  `sitemap.xml`, `robots.txt` (AI crawlers explicitly allowed, the thank-you
  page excluded), `llms.txt`, and schema.org JSON-LD: `FinancialService`,
  `WebSite`, `Service`, `FAQPage` and `BreadcrumbList`.
- **Tracking hooks** — GA4 / Google Ads / Meta Pixel events (`generate_lead`,
  `conversion`, `whatsapp_click`, `slip_apply`), switched on by pasting IDs into
  `CONFIG.tracking`.
- **WhatsApp contact**, privacy policy (DPDP Act 2023 draft), terms with a DSA
  disclaimer, security headers, accessible keyboard focus and reduced motion.

**Hosting (current):** a VPS — Caddy terminates HTTPS with automatic
certificates and proxies to nginx, which serves the files with the same
redirects and headers as `vercel.json`. Deploys pipe `git archive main` over
SSH to a script that keeps the previous version for one-command rollback. The
site was on Vercel first (see "Deploying" below); the Vercel preview hosts send
`noindex`.

---

## Status

Live since 23 September 2026 with real client content. Every `class="tbc"`
placeholder has been cleared, and the `PROTOTYPE` banner has been removed from
all pages.

**What the site deliberately does NOT publish**, on the client's instruction:

| Not published | Why |
|---|---|
| Interest rates | GEMS Profino does not set rates; the lender does. The EMI estimate takes a rate from the visitor instead. |
| Loan amounts, tenures, processing fees | Same reason. Quoting them would be a claim we cannot stand behind. |
| Eligibility criteria | The client lists none. Note that "everyone qualifies" must never be written either — that reads as guaranteed approval. |
| Named lenders and their logos | GEMS Profino reaches lenders through Urban Money and holds no logo licence. The site says "100+ banks & NBFCs". |
| Whether we charge a fee | Client asked that fees not be addressed. Terms states only that any amount payable is disclosed in advance. |
| Any track record | The business was registered 31 Aug 2026. Stats and testimonials were removed rather than invented. |

If any of these come back, they come back with a written figure from the
client — not an estimate.

Outstanding items are listed in `../CLIENT_ANSWERS.md`.

---

## Local preview

```bash
python -m http.server 5173
# then open http://127.0.0.1:5173
```

A plain file open (`file:///…/index.html`) also works, but relative links
behave better over HTTP.

---

## Files

```
index.html              Home — hero, loan sheet, FAQ, form (no calculator, no process since 28 Sep 2026)
emi-calculator.html     The only EMI calculator on the site — one slip, a tab per loan type
home-loan.html          ┐
property-loan.html      │ One page per product, each targeting its own
business-loan.html      │ search keyword ("home loan")
car-loan.html           ┘ (new + used merged 28 Sep 2026; old URLs redirect)
about.html              Company background
contact.html            Phone, WhatsApp, address, map, form
privacy-policy.html     DPDP Act 2023 draft — client must approve
terms.html              Terms and DSA disclaimer — client must approve
thank-you.html          Conversion page. noindex. Tracking fires here.

assets/css/styles.css   All styles. Every colour is a token in :root.
assets/js/main.js       All behaviour. All settings are in CONFIG at the top.
assets/img/             Logo and icons, extracted from the client's creative

tools/gen-loan-pages.py    OUT OF DATE, do not run: would overwrite hand edits
tools/gen-static-pages.py  OUT OF DATE, do not run: would overwrite hand edits

vercel.json             Caching and security headers
robots.txt  sitemap.xml  SEO
```

### About the generators

`tools/*.py` are one-time authoring tools, **not a build step**. The `.html`
files they produce are committed and can be edited directly. Run a generator
only when changing something shared by every page — the header, footer, or the
enquiry form — so the pages do not drift apart. Editing a generated page by
hand is fine; just remember a later regeneration would overwrite it.

---

## Changing the design

**Colours.** Edit only the `:root` block at the top of
`assets/css/styles.css`. Nothing else in the stylesheet hardcodes a colour, so
the whole site re-themes from those few lines.

The current palette was sampled out of the client's own logo rather than
guessed, which is why the logo PNG sits on the page background with no visible
seam:

| Token | Value | Role |
|---|---|---|
| `--forest` | `#04512F` | Logo green — buttons, links |
| `--gold` | `#CF9C35` | Logo gold — accents only |
| `--cream` | `#FFE7D1` | Page background, matching the creatives |
| `--ink` | `#14241B` | Body text |

If you change `--cream`, the logo will show a pale rectangle behind it —
`assets/img/logo.png` has a transparent background but was keyed out of a
`#FFE7D1` JPEG, so a very different background may reveal fringing. Ask the
client for the original logo file if the palette changes substantially.

**Fonts.** Archivo (headings), IBM Plex Sans (body), IBM Plex Mono (all rates,
amounts and EMI figures). Change them in `:root` and in the Google Fonts
`<link>` in each page's `<head>`.

---

## Going live — checklist

### 1. Enquiry delivery — done

`CONFIG.formKey` in `assets/js/main.js` holds a live Web3Forms access key,
registered to `gemsprofino@gmail.com`. Enquiries are delivered there by email.

The key is a **public** key by design — Web3Forms access keys are meant to sit
in client-side code, and it cannot be used to read past submissions. It is
committed deliberately.

Subject lines distinguish the two forms: the loan enquiry sends
`Website enquiry: <product> — <name>`, and partner.html sends
`Partner enquiry — <name>` via its hidden `enquiry_kind` field.

If the key is ever cleared, the form silently reverts to **demo mode**: it
validates, shows the thank-you page, and sends nothing.

### 2. Confirm the WhatsApp number
`assets/js/main.js` → `CONFIG.whatsapp` (currently `919841525074`, taken from
the creatives). All `tel:` call links were removed on 28 Sep 2026 on the
client's request — visitors reach the business by WhatsApp or the form only.

### 3. Rates — not applicable

The site publishes no rates, amounts, tenures or processing fees. The EMI
estimate has a rate slider the visitor sets themselves, and `CONFIG.startRate`
in `assets/js/main.js` only decides where that slider opens — it is not a claim.
Do not reintroduce a published rate without a written figure from the client.

### 4. Tracking
Each page has a commented-out block in `<head>`. Uncomment it and replace:

- `G-XXXXXXXXXX` — GA4 measurement ID
- `AW-XXXXXXXXX` — Google Ads conversion ID
- Meta Pixel ID, if Meta campaigns will run

`main.js` already fires events on every meaningful action, and no change is
needed there:

| Event | When |
|---|---|
| `generate_lead` | Enquiry form submitted successfully |
| `conversion` | Thank-you page loaded |
| `whatsapp_click` | Any WhatsApp button |
| `call_click` | Any phone link |
| `slip_apply` | "Check what I qualify for" on the estimate |

Every event carries the product, so spend can be attributed per loan type.
Mark `/thank-you.html` as the conversion destination in Google Ads.

### 5. Replace every placeholder
Find them all:

```bash
grep -rn 'class="tbc"\|PLACEHOLDER\|REPLACE_WITH' *.html assets/js/main.js
```

Remove the `tbc` class as each value is confirmed. The pages with the most
outstanding items are `index.html`, `contact.html` and `privacy-policy.html`.

### 6. Legal sign-off
`privacy-policy.html` and `terms.html` are drafts. The client must approve
both, and nominate a grievance officer as the DPDP Act requires. Google and
Meta will not approve finance ads without a reachable privacy policy.

### 7. Prototype banner — done

Removed from all pages on 23 September 2026. The `.proto-banner` rule is still
in the stylesheet, unused, in case a future staging copy wants it.

### 8. Update the domain
`https://gemsprofino.com` is assumed throughout — in `<link rel="canonical">`,
the Open Graph tags, `robots.txt`, `sitemap.xml` and the structured data in
`index.html`. If the real domain differs:

```bash
grep -rn 'gemsprofino.com' . --include=*.html --include=*.xml --include=*.txt
```

### 9. Structured data
`index.html` ends with a `FinancialService` JSON-LD block containing a
placeholder address. Fill in the real address and hours — this is what feeds
the Google Business Profile and local search results.

---

## Deploying

Vercel, from this repository:

1. [vercel.com/new](https://vercel.com/new) → import `abhi15072004/gems-profino`
2. Framework preset: **Other**. No build command, no output directory.
3. Deploy. Every push to `main` redeploys automatically, and pull requests get
   their own preview URL.

Add the client's domain under Project → Settings → Domains, then point the
registrar's DNS at the records Vercel shows. The client controls the domain, so
they will either need to add those records or grant registrar access.

---

## Accessibility and robustness

- Scroll reveal is progressive enhancement. An inline script in `<head>` adds
  a `.js` class, and only then does CSS hide the blocks it animates in — so if
  scripting fails, every block is simply visible. **Do not remove that inline
  script**, and do not hide content in CSS without the same guard.
- Keyboard focus is visible throughout, and `prefers-reduced-motion` disables
  all animation.
- The form validates without relying on native browser bubbles, so every error
  is announced in the page.
- Placeholder markers use both a colour tint and a dotted rule, so they do not
  depend on colour alone.

---

## Known limitations

- The logo was extracted from a WhatsApp JPEG. It is sharp enough at the sizes
  used here, but the original vector file would be better — particularly for
  print or a larger hero treatment.
- URLs keep their `.html` extension. This is deliberate and matches the
  canonical tags. Enabling `cleanUrls` in `vercel.json` later would also
  require updating every internal link and canonical.
- Web3Forms' free tier allows 250 submissions per month. If campaigns push
  past that, move to a paid tier or a small serverless function.

---

## A note on caching

`assets/css/styles.css` and `assets/js/main.js` are served with
`max-age=0, must-revalidate`, deliberately. Their filenames carry no content
hash, so caching them immutably would leave returning visitors on an old build
for up to a year — an edit to the stylesheet would simply never reach them.
ETags keep the revalidation cheap, and Vercel's CDN still serves from the edge.

If you ever add a build step that fingerprints filenames
(`styles.a1b2c3.css`), then — and only then — switch those back to
`max-age=31536000, immutable`.

Images are cached for a week. To change one immediately, rename the file and
update the reference rather than relying on cache expiry.

## Cache busting

Every page loads `styles.css?v=…` and `main.js?v=…`. After changing either file,
bump the `v=` value on all pages (one find-and-replace), or returning visitors
may keep the old file and see a broken layout.
