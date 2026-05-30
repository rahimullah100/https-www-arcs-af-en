# ARCS Homepage Redesign Audit

Source reviewed: https://www.arcs.af/en/  
Review date: 2026-05-28  
Output built: `index.html`, `styles.css`, `script.js`, and local images in `assets/images/`.

## Original Website Strengths

| Strength | Rating | Why it is good | What we did in the redesign |
| --- | ---: | --- | --- |
| Real humanitarian photography | 9/10 | The original site uses authentic field, service, and news images that build trust. | Downloaded and reused original ARCS images locally, including logo, hero photos, news photos, jobs image, and media image. |
| Frequent news updates | 8/10 | The homepage shows current posts, including May 2026 updates. | Kept latest news near the top and rewrote the cards for faster scanning. |
| Useful public contact details | 8/10 | Email, phone, social links, and address are available. | Moved contact details into both the top bar and a high-contrast contact section. |
| Broad content coverage | 7/10 | News, vacancies, videos, social media, publications, and organizational links are present. | Grouped content into clear sections: services, news, vacancies, media, and contact. |
| Multilingual intent | 7/10 | The site links to Pashto and Dari versions. | Preserved language links in the header and made them easier to notice. |
| Search is available | 6/10 | A search form exists for deeper content discovery. | Simplified the navigation so users need search less often on the homepage. |

## Original Website Weaknesses

| Weakness | Rating | Why it hurts usability | What we did in the redesign |
| --- | ---: | --- | --- |
| Broken text encoding | 2/10 | Some English-page labels and vacancy cards show garbled characters, which hurts trust and readability. | Replaced broken visible labels with clean English labels and documented the issue. |
| Crowded navigation | 3/10 | Long dropdown menus contain repeated, unclear, and misspelled items. | Reduced the main navigation to the most common public tasks. |
| Weak first-screen message | 4/10 | The original hero is mostly an image carousel without a strong mission statement or task path. | Added a clear brand headline, short public-service message, and primary actions. |
| Placeholder image technique | 4/10 | Several cards use background images with placeholder image tags, making accessibility and image meaning weaker. | Used real local `img` elements with descriptive alt text for content images. |
| Inconsistent language and spelling | 4/10 | Labels such as "Advertisment", "Trining center", and mixed-language cards reduce polish. | Standardized labels and rewrote section headings in clear English. |
| Information hierarchy | 5/10 | Important actions like help, jobs, services, and contact compete with many other items. | Added quick-action blocks and reorganized content around user goals. |
| Mobile clarity risk | 5/10 | Dense menus and long card text can be difficult on small screens. | Built responsive grids, a compact mobile menu, and shorter card summaries. |
| Visual consistency | 5/10 | Sections use many similar cards and competing styles, so scanning takes effort. | Created a consistent card system, spacing scale, and color hierarchy. |

## Local Original Images Used

The redesign uses downloaded ARCS originals from `assets/images/`:

- `01-logo-main.png`
- `02-hero-clinic.jpg`
- `07-media-relief-to-recovery.jpg`
- `08-news-qurbani-kabul.jpg`
- `09-news-livelihood-nangarhar.jpg`
- `10-news-flood-badakhshan.jpg`
- `11-jobs-nurse.jpeg`
- `13-footer-logo.png`

Additional original homepage banner images were also downloaded locally for future use, including `03-hero-aid-delivery.jpg`, `04-hero-community.jpg`, `05-hero-volunteers.jpg`, and `06-hero-support.jpg`.

## Summary Of What Changed

The redesign keeps the original site's strongest assets: real ARCS identity, real humanitarian imagery, news freshness, language access, and public contact details. It improves the experience by creating a clearer first screen, simpler navigation, accessible local images, better mobile layout, readable public notices, and a cleaner content order focused on what visitors most likely need.
