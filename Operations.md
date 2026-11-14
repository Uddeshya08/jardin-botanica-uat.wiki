# Frontend deployment, SEO and troubleshooting

## Hosting and releases

- Project context identifies Vercel as storefront hosting; its live project settings were not inspected for this documentation.
- Step 1: Review and approve the code change.
- Step 2: Build using the repository's package manager/lockfile and configured environment.
- Step 3: Confirm the Vercel project points to the intended repository and production branch.
- Step 4: Review the deployment log for install and build failures.
- Step 5: Check the deployed homepage, product, cart and checkout.
- Step 6: Compare frontend backend-URL settings with the intended Medusa environment.
- Frontend and backend deploy independently. A frontend deploy does not apply backend migrations or Swarm flags.

## Content update versus code release

| Change | Where to do it | Follow-up |
| --- | --- | --- |
| Product price, stock, variants | Medusa Admin | Verify region, sales channel and cart price |
| Product editorial copy | Contentful | Publish entry/references; verify handle and flags |
| Homepage sections | Sanity Homepage | Publish; allow cache refresh |
| Journal article | Sanity blog/blogTemplate1 | Publish; check category/slug links |
| Page SEO | Sanity pageSeo | Match pageSlug; allow SEO cache refresh |
| Homepage share image | First Sanity hero slide | Verify rendered metadata and social preview |
| Layout or business interaction | Frontend source | Build, preview and deploy |
| Backend secrets/jobs | Swarm service/deployment configuration | Restart/roll service and check health |

## Performance and visual checks

- Step 1: Test a production build for representative timings; development mode behaves differently.
- Step 2: Check the largest visible hero image/video and its poster.
- Step 3: Confirm below-fold media does not unnecessarily delay the first screen.
- Step 4: Check layout stability at mobile and desktop sizes.
- Step 5: Inspect network failures and image host configuration before increasing image quality or adding preloads.
- Step 6: Check product selection/cart behavior after any rendering optimization.
- next.config.js allows media from Contentful, Sanity and listed store/backend hosts. New media domains require reviewing that allowlist.
- src/lib/util/hero-media.ts centralizes hero image/poster handling.
- Sanity queries use explicit cache policies; Contentful helpers do not all share that same policy. Do not assume one cache duration for every page.

## Link previews

- Step 1: Check the actual shared URL, including /in versus the root URL and any redirects.
- Step 2: Inspect rendered Open Graph and Twitter image URLs.
- Step 3: Confirm the image is publicly accessible and represents banner 1.
- Step 4: Distinguish page metadata from a social application's cached preview.
- Root and country-prefixed URLs can have separate cached previews.
- Clearing a phone cache does not prove a platform has fetched new metadata.
- There is no guaranteed WhatsApp refresh interval documented by this repository.

## Troubleshooting

| Symptom | First checks |
| --- | --- |
| Browser requests localhost in production | NEXT_PUBLIC_MEDUSA_BACKEND_URL and rebuild |
| Region routing fails | MEDUSA_BACKEND_URL, publishable key, region configuration |
| Product absent | Medusa visibility/channel/region plus Contentful handle |
| Product copy absent | Contentful type, key, publish status and active flag |
| Homepage edits absent | Sanity project/dataset, singleton document ID, publish state and cache |
| Journal article missing | Document type, slug/category and publication |
| Image does not load | Asset URL, public access and Next.js remotePatterns |
| Newsletter fails | BREVO_API_KEY and configured list |
| Meta browser works but Server missing | Relay secret, backend switches, migrations and jobs |
| Build passes but types fail | Build ignores type errors; run standalone TypeScript check |
| Vercel dependency install fails | Node engine compatibility and the effective lockfile/package manager |

## Operations boundaries

- Backend Loki archive does not contain frontend Vercel logs.
- CMS changes may need cache refresh but usually do not require a backend release.
- Do not expose server-only values while sharing Vercel settings or request logs.
- Current runtime/dependency versions are recorded in source; dependency upgrades are separate reviewed changes.

## Code references

- [Image/configuration rules](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/next.config.js)
- [Hero media utility](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/lib/util/hero-media.ts)
- [SEO builder](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/lib/seo.ts)
- [Homepage metadata](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/app/%5BcountryCode%5D/%28main%29/page.tsx)
