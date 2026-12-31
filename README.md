# Vélourcare Ortho

Official website of **Vélourcare Ortho** — digital orthodontic planning and clear aligner care. The site presents aligner treatment options for adults and kids, explains the treatment process, and lets visitors get in touch or start their smile assessment online.

🌐 **Live website:** [www.velourcareortho.com](https://www.velourcareortho.com)

## Features

- **Treatment pages** — dedicated pages for adult orthodontics, kids orthodontics, and Invisalign® clear aligners
- **How We Treat** — step-by-step overview of the digital treatment planning process
- **Before/after slider** — interactive comparison of treatment results
- **Patient testimonials** — case cards and reviews from treated patients
- **Blog** — articles and guides on clear aligners and orthodontic care, with individual post pages
- **FAQs** — answers to common questions about aligners, treatment, and care
- **Online enquiry form** — interactive contact/assessment form (powered by Formspree)
- **WhatsApp contact** — one-tap WhatsApp links for quick enquiries
- **SEO-ready** — per-page metadata, Open Graph/Twitter cards, sitemap, and robots configuration
- **Policy pages** — privacy policy, refund policy, and terms of service

## Pages

| Route | Description |
| --- | --- |
| `/` | Home — hero, treatments overview, results, testimonials |
| `/about-us` | About the clinic and team |
| `/adult-ortho` | Orthodontic treatment for adults |
| `/kids-ortho` | Orthodontic treatment for kids |
| `/invisalign` | Invisalign® clear aligner treatment |
| `/how-we-treat` | The digital treatment planning process |
| `/blogs` | Blog listing and individual articles (`/blogs/[slug]`) |
| `/faqs` | Frequently asked questions |
| `/contact` | Contact details and enquiry form |
| `/privacy-policy` | Privacy policy |
| `/refund-policy` | Refund policy |
| `/terms-of-service` | Terms of service |

## Tech Stack

- [Next.js 15](https://nextjs.org/) (App Router) with [React 19](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS 4](https://tailwindcss.com/)
- [Motion](https://motion.dev/) for animations
- [Lucide](https://lucide.dev/) icons
- [Formspree](https://formspree.io/) for form submissions

## Getting Started

**Prerequisites:** Node.js 18.18 or later

1. Clone the repository:

   ```bash
   git clone https://github.com/167AliRaza/velourcare-ortho.git
   cd velourcare-ortho
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env.local` file based on `.env.example` and fill in your values:

   ```bash
   NEXT_PUBLIC_SITE_URL="https://www.velourcareortho.com"
   FORMSPREE_FORM_ID="your-formspree-form-id"
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Run the production build |
| `npm run lint` | Type-check the project with TypeScript |

## Project Structure

```
src/
├── app/            # Next.js App Router routes (one folder per page)
│   ├── blogs/      # Blog listing and [slug] article pages
│   ├── contact/    # Contact page
│   └── ...         # Treatment, FAQ, and policy pages
├── components/     # Reusable UI components (Header, Footer, Hero,
│                   # BeforeAfterSlider, InteractiveForm, ...)
└── views/          # Page-level view components
public/
├── images/         # Site images and logo
└── favicon*        # Favicon and app icons
```

---

© Vélourcare Ortho. All rights reserved.
