# SNF-Provider-Site

Website for **Post-Acute Medical Services**, powered by AMA. Formerly Integrated Health Partners (IHP) and, before that, the SNF Provider Program. Renamed on the site 2026-12-09.

This is a static site (HTML, CSS and vanilla JavaScript) with no build step or dependencies. It follows the *Proposed Website Sitemap, Draft V1* and the homepage concept direction (modern, interactive design with strong service and outcomes sections).

## Pages

| File | Nav item | Sections (from the sitemap) |
| --- | --- | --- |
| `index.html` | Home | Hero → What Sets Us Apart (interactive services diagram) → How Our Model Works → Impact stats + testimonial → Executive Leadership → Partnership CTA |
| `about.html` | About Us | `#who-we-are`, `#commitment`, `#committees`, `#committee-impact`, `#leadership` |
| `our-model.html` | Our Model | `#integrated-care-model`, `#how-we-partner`, `#provider-coverage`, `#clinical-support` |
| `services.html` | Services | Expandable cards: `#primary-care`, `#medical-directorship`, `#psychological-care`, `#behavioral-health`, `#lab-diagnostics`, `#ancillary-services` |
| `outcomes.html` | Outcomes & Impact | `#program-metrics` (animated counters), `#clinical-outcomes` (charts), `#operational-impact`, `#success-stories` |
| `partnerships.html` | Partnerships | `#why-partner`, `#who-we-serve`, `#where-we-serve`, `#partnership-approach` |
| `contact.html` | Contact / Partner With Us | `#partnership-inquiries` (form), `#general-contact`, Provider Portal "coming soon" |

Linking to a service anchor (for example `services.html#behavioral-health`) opens that card automatically.

## Structure

```
assets/
  css/styles.css     All styles; design tokens (colors, radii, shadows) are at the top in :root
  js/main.js         Mobile nav, scroll reveal, counters, charts, carousels, service cards, form
  img/               Post-Acute Medical Services logo (color + white), mark, favicons
  img/photos/        Site photography (see below)
```

## Running locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploying

Any static host works, for example GitHub Pages (Settings → Pages → deploy from `main`, root folder), Netlify, Azure Static Web Apps or S3.

## Photography

Most photos are final, high-resolution images. The facility exterior is still cropped from the low-resolution mockup and should be replaced. To swap a photo, overwrite the file in `assets/img/photos/` with the same name (JPG, landscape unless noted).

| File | Used for | Recommended size | Current quality |
| --- | --- | --- | --- |
| `hero-clinician-resident.jpg` | Homepage hero, Our Model | 1928 × 816 (wide) | Final hero image provided |
| `svc-primary-care.jpg` | Primary Care card | 1536 × 1024 | Final image provided |
| `svc-medical-directorship.jpg` | Medical Directorship card, About → Who We Are | 1600 × 900 | Final image provided |
| `svc-wound-care.jpg` | Wound Care (Services, homepage orbit) | 1536 × 1024 | AI-generated placeholder; replace with a real photo when available |
| `svc-psychological-care.jpg` | Psychological Care card | 1536 × 1024 | Final image provided |
| `svc-behavioral-health.jpg` | Behavioral Health card | 1600 × 880 | Final image provided |
| `svc-lab-diagnostics.jpg` | Laboratory & Diagnostics card | 1536 × 1024 | Final image provided |
| `svc-ancillary-services.jpg` | Ancillary Services card | 1600 × 903 | Final image provided |
| `step-understand.jpg` | Model step 01, Our Model, inner pages | 1624 × 917 | Final image provided |
| `step-integrate.jpg` | Model step 02, Services "Every service, connected", Partnerships, Outcomes case | 1600 × 900 | Final image provided |
| `step-optimize.jpg` | Model step 03 (crop of the Ancillary photo) | 1000 × 532 | Final image provided |
| `facility-exterior.jpg` | Testimonial, Who We Serve, case studies | 2400 × 1200 | Soft, replace |
| `bg-interior-blur.jpg` | Background of the What Sets Us Apart section | 1536 × 1024 | Final image provided |
| `bg-facility-blur.jpg` | Blurred background in Impact + Testimonial | any (blurred) | OK |
| `leader-corby.jpg` | Corby headshot | 512 × 512 (square) | Final headshot provided; an 800px+ version would look sharper on large screens |
| `leader-arshad.jpg` | Dr. Arshad headshot | 512 × 512 (square) | Final headshot provided; an 800px+ version would look sharper on large screens |

## Other placeholders to replace before launch

- **Metrics:** all numbers (50+ facilities, 200+ providers, 25%, 95%, charts and case-study results) are illustrative. Corby to confirm which metrics can be published.
- **Leadership:** Corby and Dr. Arshad need full names, titles and bios. Additional leaders are TBD.
- **Testimonial and case studies:** placeholders.
- **Services:** each card shows "Service availability to be confirmed". Confirm which services are provided directly, which are coordinated through partners, and which are planned.
- **Contact details:** email, phone and address are "coming soon".
- **Contact form:** not connected yet. Set `FORM_ENDPOINT` in `assets/js/main.js` to a form handler (Formspree, HubSpot, an internal API, etc.). Until then the form validates input and shows a preview message without sending anything.
- **Social links** (LinkedIn, YouTube) in the footer and the **Privacy Policy / Terms of Use** links point to `#`.

## Open questions (from the sitemap draft)

1. Are all proposed service lines currently offered by Post-Acute Medical Services, or are some future capabilities?
2. Which clinical and operational outcomes can be published?
3. Who should be featured on the Executive Leadership page?
4. Which post-acute settings should Post-Acute Medical Services explicitly market to beyond SNFs?
5. What makes our model different from MedOne, Eventus and other competitors?
6. What is the ideal next action for a prospective owner-operator visiting the site?
7. Should provider recruitment or careers be included in the initial sitemap?
8. Which future portal capabilities should the website architecture accommodate?

## Brand (2026-12-09)
- Name: **Post-Acute Medical Services** (no abbreviation is used on the site).
- `assets/img/logo.png` (header), `logo-white.png` (footer), `mark-white.png` (homepage service diagram), `favicon.png`, `apple-touch-icon.png` and `og-image.jpg` are all made from the logo files the team supplied.

## Content from the 2027 overview deck (2026-12-09)
Source: *Post-Acute Medical Services Overview 2027* (PowerPoint from the team).
- **Service lines** (slide 4): Primary Care, Wound Care, Psychiatry, Laboratory Services, Ancillary Services. Used in the homepage diagram, the Services page, and every menu and footer. Details come from slides 8–9.
- **Homepage**: "Services designed for skilled nursing facilities" (slide 5).
- **Our Model**: Integrated Clinical Service Delivery (slide 7), Clinical Care & Provider Coverage (slide 8), Clinical Support, Quality & Intervention (slide 9).
- **About**: Our Commitment and Our Promise (slides 4, 14, 15), Governing Committees and what they drive (slides 11–12).
- **Partnerships**: Where We Serve (slide 13).

### To confirm with the team
1. Slide 13's map shades **Illinois** as coming soon, but its list says **Indiana**. The site uses the list (Indiana).
2. The deck's cover says "**AMA** Post-Acute Medical Services"; the logo supplied for the site says "Post-Acute Medical Services".
3. **Wound Care** and **Ancillary Services** have one-line descriptions only in the deck; their "What's included" lists are kept short. Add detail if available.
4. **Wound Care** photo is AI-generated; swap in a real photo of the team if one is available.
5. Outcomes & Impact numbers and case studies are still placeholders (the deck has no metrics).
