# AGENTS.md — 2Hands Production Website

## Project state

This directory is the production Astro website for `https://2handsacademy.com`. The site is already live. Treat changes as production changes, not prototype work.

- Repository: `https://github.com/AbdessamadBendada/2hands-academy.git`
- Production branch: `main`
- Hosting: Cloudflare Pages
- Default language: French
- English prefix: `/en/`
- Static output: `dist/`
- Server-side functionality: `functions/api/enquiry.js`

Read `../PROJECT-HANDOFF.md` before making material changes. Outstanding client confirmations belong in `../outputs/2hands-client-inputs-needed.md`, not on public pages.

## Non-negotiable product rules

- Preserve the approved warm, premium and restrained visual direction.
- Preserve the existing brand colors and font families.
- Keep hospitality as the primary offer and the Academy as the secondary pathway.
- Do not shorten or rewrite approved content merely to make layout easier without user approval.
- Do not publish internal placeholders such as “to confirm”, “coming soon” or “source needed”. Hide incomplete public elements and record the missing input internally.
- Do not make unsupported claims about certifications, awards, championships, editorial coverage, partnerships or outcomes.
- Do not use a client logo unless permission or prior approval is recorded.
- Preserve both languages and keep paired routes, labels, metadata and language switching synchronized.
- French remains the root/default language; do not restore a `/fr/` page tree.
- Preserve legacy redirects while search engines recrawl the former WordPress URLs.

## Architecture

- `src/pages/index.astro` — French homepage
- `src/pages/en/index.astro` — English homepage
- `src/pages/[...slug].astro` — static bilingual content routes sourced from `src/data/pages.ts`
- `src/data/site.ts` — route map, navigation and homepage/service content
- `src/data/pages.ts` — bilingual page definitions
- `src/data/testimonials.ts` — approved testimonial source
- `src/content.config.ts` — Astro blog collection schema
- `src/content/blog/` — bilingual blog articles; three published pairs are live as of 28 December 2026
- `src/data/blog.ts` — French and English blog route helpers
- `src/components/BlogRoute.astro` — shared conditional hub/article renderer
- `src/pages/conseils/[...slug].astro` and `src/pages/en/insights/[...slug].astro` — draft-safe bilingual routes
- `src/pages/[feed].xml.ts` — conditional bilingual RSS feed
- `src/components/` — page and shared UI components
- `src/layouts/BaseLayout.astro` — metadata, structured data, fonts and global shell
- `src/styles/` — global and page-specific styling
- `functions/api/enquiry.js` — Cloudflare Pages enquiry endpoint
- `public/_redirects` — legacy URL redirects
- `public/_headers` — production response headers
- `public/llms.txt` — concise machine-readable guide to the business and canonical content
- `scripts/finalize-build.mjs` — English 404 promotion and direct sitemap creation
- `scripts/audit-site.mjs` — production markup/link/SEO audit

## Routing

Canonical routes are defined in `src/data/site.ts`. Always use that route map for internal links and language switching.

French:

- `/`
- `/services/`
- `/services/diagnostic/`
- `/services/formation-equipe/`
- `/services/soin-signature/`
- `/services/accompagnement/`
- `/a-propos/`
- `/references/`
- `/formations/`
- `/contact/`
- `/politique-confidentialite/`

English equivalents live under `/en/`.

The blog is live. French articles are served from `/conseils/` and English from `/en/insights/`. Both hubs are linked from their homepage, included in the sitemap and carried in the single combined feed at `/rss.xml`. Routing stays draft-safe: hubs, articles, the feed and sitemap entries are generated only from non-draft articles, so the blog disappears cleanly if every article is unpublished.

Published pairs:

| `translationKey` | French | English |
| --- | --- | --- |
| `swedish-vs-deep-tissue-massage` | `/conseils/massage-suedois-ou-deep-tissue/` | `/en/insights/swedish-massage-vs-deep-tissue/` |
| `consistent-massage-quality-hotel-spa` | `/conseils/qualite-massage-constante-spa-hotelier/` | `/en/insights/consistent-massage-quality-hotel-spa/` |
| `massage-excellence-hotel-spas` | `/conseils/evaluer-excellence-massage-spa-hotelier/` | `/en/insights/assessing-massage-excellence-hotel-spas/` |

Paired articles are matched by `translationKey`, which drives reciprocal hreflang and language switching. Never publish one language of a pair without setting the counterpart's `translationKey` to match.

The massage-excellence pair was approved by Brooke and published in commit `efd7e2b` on 28 December 2026. It uses Brooke's firsthand assessment criteria and an anonymised thumb-use observation; it does not claim a measured post-intervention outcome. Both assessment service pages link back to the relevant language article. The older `brooke-article-review` branch remains a review artifact, not the production source of truth; share the canonical article URLs from `main` now.

## Forms and secrets

The enquiry forms post JSON to `/api/enquiry`. Preserve:

- Required privacy consent
- Honeypot handling
- Request-size and field-length limits
- Email validation
- HTML escaping
- `reply_to` set to the visitor’s email
- Separate hospitality and Academy subjects/details

Cloudflare runtime variables:

- `RESEND_API_KEY` — secret
- `ENQUIRY_TO_EMAIL` — recipient list, parsed as comma-separated. Must include `brookes2hands@gmail.com`. Additional inboxes are added in Cloudflare without a code change; every address is trimmed and validated, and invalid entries are dropped.
- `ENQUIRY_FROM_EMAIL` — `2Hands Website <enquiries@2handsacademy.com>`

All recipients sit in the `to` field, so each one sees the others. Use a `bcc` instead if an inbox must stay hidden. The endpoint returns `503 service_not_configured` when no valid recipient is configured, so a malformed list fails loudly rather than silently misdelivering.

Cloudflare applies variable changes only on the next deployment, and Production and Preview are configured separately. Set both, then redeploy and send a live test enquiry.

On 2026-12-15 the production value was found to be a leftover testing inbox rather than Brooke's address, so enquiries submitted before that date did not reach her. Verify this variable directly in Cloudflare rather than assuming the documented value is live.

Never commit real secret values or paste them into logs, issues, docs or screenshots. If the form is changed, test validation, successful delivery and failure messaging in both languages.

## SEO and indexing

Every indexable page must retain:

- One unique, non-empty `<title>`
- One meta description
- One canonical URL
- Exactly one `<h1>`
- English, French and `x-default` hreflang links
- Open Graph/Twitter metadata
- JSON-LD structured data
- Descriptive alt text and intrinsic image dimensions

Preferred sitemap: `/sitemap.xml`. Keep `/sitemap-index.xml` and `/sitemap-0.xml` available because Search Console previously processed the generated index.

Do not remove the `/home/` or `/fr/` redirects. Google sitelinks cannot be selected manually; redirects, canonical URLs, internal links and clear titles are the approved way to influence them.

The live `public/llms.txt` was deployed in production commit `348687c`. Keep it concise, factual and synchronized with canonical routes, verified services and language structure. Do not treat it as a sitemap, keyword dump or substitute for visible page content. Never add unverified claims, private information or internal planning notes.

## Blog and editorial publishing

The controlling internal references are:

- `../outputs/2hands-blog-seo-content-plan.md`
- `../outputs/2hands-blog-editorial-plan.csv`
- `../outputs/2hands-blog-launch-task-list.md`
- `../outputs/2hands-blog-topic-validation-2026-10-27.md`
- `../outputs/blog-content-hub/2Hands_Blog_Content_Hub.xlsx`
- `../outputs/blog-drafts/01-swedish-vs-deep-tissue-massage-approval-draft.md`
- `../outputs/2hands-seo-baseline-2026-12-26.md`
- `../SEO-TODO.md`

The blog remains hospitality-first, but the approved editorial programme now has three connected tracks: hospitality/spa management, massage education/careers and client treatment education. Hospitality supports the primary B2B position; learner and client topics support the Academy. Do not let the latter turn the site into a generic consumer massage blog.

The blog launch checklist is complete and the blog shipped. The content schema, draft-safe bilingual routing, shared templates, article/discovery SEO, conditional navigation/RSS and permanent automated QA are implemented and in production, and three approved bilingual pairs are published. Subsequent work is ordinary editorial publishing against the rules below, not infrastructure build-out.

Manual Morocco-oriented French and English SERP validation is complete for the original six hospitality clusters. Search Console exports and six Keyword Planner CSVs were reviewed on 26 December 2026; see the SEO baseline. The CSVs do not record location or language targeting, so do not call their estimates Morocco-specific until those settings are confirmed. Do not invent keyword difficulty, CPC or conversion rates. The 12 newer learner/client topics have not received equivalent validation. Evaluate search intent, available impressions, competitor quality and business value together. Low reported volume for one exact phrase does not rule out a commercially important B2B topic.

The Swedish-versus-deep-tissue and massage-excellence topics have been published in both languages and are no longer pending. The review drafts under `../outputs/` and the `brooke-article-review` branch are historical approval material; the live articles in `src/content/blog/` on `main` are authoritative. Future approval drafts follow the same path: collect Brooke's input, then author both languages naturally before publishing.

Current editorial pace is roughly one strong French/English hospitality article pair per month, based on Brooke's real practice. The next proposed pair compares announced assessment with a mystery visit; obtain Brooke's actual formats, confidentiality boundaries and examples first. Continue improving site SEO, while light outreach books Brooke's preferred in-person property meetings. LinkedIn and Instagram support that work with genuine practitioner content. See `../SEO-TODO.md` and `../outputs/2hands-seo-baseline-2026-12-26.md` for current priorities and measurements. The user confirmed on 26 December that enquiries reach Brooke, but reported only individual enquiries so far and no hotel or other B2B enquiries.

Topics involving Moroccan certification/regulation, earnings, current training prices, pain, medical conditions or lymphatic drainage require current authoritative research and careful claim boundaries. Never infer legal requirements, income figures, clinical outcomes or contraindications from Brooke's anecdotal experience alone.

Publishing requirements:

- French hub: `/conseils/`
- English hub: `/en/insights/`
- French articles: `/conseils/{french-slug}/`
- English articles: `/en/insights/{english-slug}/`
- Use the Astro content collection in `src/content.config.ts`.
- Exclude drafts from generated routes, hub listings, feeds and sitemaps.
- Do not publish an empty hub, sample post or internal placeholder.
- Publish paired French and English articles unless an exception is explicitly approved and its hreflang behavior is handled deliberately.
- Normally draft and approve the French article first, then create a natural English adaptation rather than a literal translation. An English expert-review draft may be used to collect Brooke's input, but it is not a publication exception: the final public pair must still be naturally authored and approved in both languages.
- Attribute articles to Brooke Wescott and link the byline to the correct language version of her profile.
- Obtain Brooke's approval for first-hand observations, terminology, examples and client-related evidence.
- Do not fabricate statistics, outcomes, case studies, quotations or professional claims.
- Give each article unique metadata, one H1, canonical and reciprocal hreflang links, Open Graph/Twitter metadata, `BlogPosting` and breadcrumb structured data, descriptive image alt text, intrinsic image dimensions and a relevant service CTA.
- Link articles to the most relevant commercial service and add reciprocal links from service pages only when the article materially helps the reader.
- Use genuine publication dates and change `updatedAt` only after a substantive revision.
- Validate both languages, structured data, internal links, mobile presentation and sitemap behavior before deployment.

## Privacy and tracking

- Privacy pages exist in French and English.
- Forms require explicit contact consent.
- Cloudflare Web Analytics is currently the only analytics noted in the policy and is treated as cookieless aggregate measurement.
- Do not add Meta Pixel, Google Ads tags, remarketing, session recording or optional cookies without first adding an appropriate consent mechanism and updating the policy.
- Do not invent CNDP registration details or a fixed retention period.

## UI behavior

- Keep the right-to-left mobile navigation and its restrained motion.
- Keep active navigation states route-specific; do not highlight both the services hub and a child page.
- Maintain reduced-motion behavior for all entrance animations.
- Avoid regressions in the full-height mobile menu, CTA hover states and body scroll locking.
- Eyebrows use short marks; unnumbered variants use a small dot.
- The homepage currently shows three testimonial cards in a static grid. Do not assume a carousel exists. If asked to test or change a “slider”, first identify the exact component and expected behavior.
- Verify significant visual changes at desktop and mobile widths.

## Development workflow

Use Node `>=22.12.0`.

```bash
npm install
npm run dev
npm run build
npm run audit
npm run preview
```

Before committing:

1. Inspect `git status` and preserve unrelated user changes.
2. Run `npm run audit`.
3. Check the built sitemap, redirects and 404 files in `dist/`.
4. Test both language versions and language-switch destinations.
5. Test header/mobile navigation, forms and changed interactions.
6. Run `git diff --check`.

For Cloudflare Pages:

- Build command: `npm run build`
- Output directory: `dist`
- Root directory: repository root
- Production branch: `main`

Automatic deployment is enabled. A push to `main` is a production deployment; verify the live custom domain after Cloudflare finishes.

## Git and workspace safety

- This website has its own Git repository at `website/.git` inside a larger business-growth workspace.
- Run Git commands from this directory or use `git -C website` from the parent.
- The surrounding workspace contains user-owned strategy, design and prototype files. Do not delete, reset or move them.
- The local checkout may be behind production. Fetch and compare with `origin/main` before making or pushing changes.
- Always `git fetch` and compare against `origin/main` before editing. In December 2026 the local `main` had drifted far enough that uncommitted worktree files were older than production and would have reverted live blog layout and `llms.txt` work if pushed. Treat `origin/main` as the source of truth and confirm a local file is genuinely newer before committing it.
- A clean way to ship a small change from a stale checkout: branch from `origin/main`, apply only the intended change, then push that branch to `main`. This avoids reconciling unrelated drift just to release one fix.
- Do not use destructive Git commands.
- Commit only files relevant to the requested change.

## Astro references

- Routing: https://docs.astro.build/en/guides/routing/
- Components: https://docs.astro.build/en/basics/astro-components/
- Assets: https://docs.astro.build/en/guides/images/
- Styling: https://docs.astro.build/en/guides/styling/
- Internationalization: https://docs.astro.build/en/guides/internationalization/
- Cloudflare Pages: https://docs.astro.build/en/guides/deploy/cloudflare/
