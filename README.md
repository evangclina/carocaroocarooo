# carocaroocarooo Portfolio
Official Ceramic website repository for carocaroocarooo

A responsive, bilingual (Spanish/English) portfolio and catalog website built for the ceramic brand carocaroocarooo. This site pairs Next.JS with Sanity Headless CMS so that the client can manage collections, pieces and site content without touching the codebase. 

**Live Site:** carocaroocarooo.com
**Client:** carocaroocarooo

---
## Key Feautures: 
- **Dynamic Collection Pages:** Organized Catalog pages for each ceramic collection, dynamically generated from CMS data.
- **Headless CMS Integration:** Custom Schemas allowing the client to add, edit, delete, and organize pieces and collections.
- **Bilingual Support (i18n):** Full Spanish (`esp`) and English (`eng`) localization using `next-intl`.
- **Piece-Specific Inquiry Flow:** Direct email inquiry buttons tied to individual ceramic pieces, backed by **Resend** to send structured inquiries straight to the client business email.
- **Responsive Design:** Clean, minimal editorial layout optimized for both desktop and mobile browsing.

---

## Tech Stack 

- **Framework:** Next.js (App Router)
- **Styling:** Tailwind CSS
- **CMS:** Sanity Studio
- **Email / Inquiries:** Resend
- **Internationalization:** `next-intl` (ESP/ENG)
- **Deployment:** Vercel 

---
## Architecture & What I Learned
- **Client-First CMS Modeling:** Designed Sanity schemas around how the business actually organizes its works (collections -> individual pieces) so updating the site feels intuitive for a non-technical owner.
- **Multi-Language Content:** structured localized routed and content fallbacks between Spanish and English to keep navigation and metadata consistent across languages.
- **Transactional Inquiry Flow:** Integrated **Resend** so piece-specific inquiries carry context (such as the selected ceramic piece) directly into the client's inbox instead of relying on a bare `mailto:` link.
