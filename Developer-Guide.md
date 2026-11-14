# Frontend developer guide

## Local onboarding

- Step 1: Use a Node runtime compatible with the installed dependencies; Node 22 is the backend/project baseline.
- Step 2: Enable Corepack and use the frontend's declared Yarn 3.2.3 version and yarn.lock.
- Step 3: Obtain development environment values through the team's secure channel.
- Step 4: Configure both Medusa backend URL variables and the public publishable key.
- Step 5: Configure Contentful and Sanity to point to development content where possible.
- Step 6: Install dependencies and start the website on port 8000.
- Step 7: Start the backend on port 9000 or point to an approved test backend.

```powershell
corepack enable
yarn install --immutable
yarn dev
```

- Visit http://localhost:8000/in for the India storefront when that region exists.
- Backend CORS must allow the local origin.
- Do not create real payment/shipping requests while exploring a production-backed checkout.

## Environment map

| Variable | Purpose and boundary |
| --- | --- |
| MEDUSA_BACKEND_URL | Server/middleware Medusa API address |
| NEXT_PUBLIC_MEDUSA_BACKEND_URL | Browser-accessible mirror of Medusa API address |
| NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY | Public store API key for the intended sales channel |
| NEXT_PUBLIC_DEFAULT_REGION | Default region; set deliberately, since middleware fallback is us |
| NEXT_PUBLIC_SITE_URL | Canonical public website origin used for SEO and relay checks |
| NEXT_PUBLIC_BASE_URL | Existing helpers use this for several custom account endpoints; inspect consumers before changing |
| NEXT_PUBLIC_CONTENTFUL_SPACE_ID / ACCESS_TOKEN / ENVIRONMENT | Contentful delivery configuration; see exact names in Contentful Mapping |
| NEXT_PUBLIC_SANITY_PROJECT_ID / DATASET / API_VERSION | Sanity configuration; see exact names in Sanity Mapping |
| NEXT_PUBLIC_META_PIXEL_ID | Public Meta dataset/Pixel identifier |
| META_CAPI_RELAY_SECRET | Server-only shared secret for backend event relay |
| BREVO_API_KEY, BREVO_LIST_ID | Server-only newsletter integration |
| RECAPTCHA_SECRET_KEY | Server-side verification in customer actions |

- Use full variable names from the CMS mapping pages; slashes above abbreviate repeated prefixes only.
- NEXT_PUBLIC values may be exposed to browsers and are typically included at build time.
- Never put payment secrets, CMS management tokens, CAPI tokens or the relay secret in public variables.
- The SDK prefers NEXT_PUBLIC_MEDUSA_BACKEND_URL, while middleware reads MEDUSA_BACKEND_URL; set both consistently.

## Code map

| Area | Responsibility |
| --- | --- |
| src/app/[countryCode] | Country-aware pages and layouts |
| src/app/studio | Embedded Sanity Studio |
| src/app/api/search | Product search endpoint |
| src/app/api/meta/events | Server-side Meta relay |
| src/app/components | Shared page and integration components |
| src/modules | Product, cart, checkout, account, home and other feature UI |
| src/lib/config.ts | Medusa SDK setup |
| src/lib/data | Server actions and data access |
| src/lib/contentful.ts | Contentful client |
| src/lib/sanity.ts | Sanity queries and cache behavior |
| src/sanity/schemaTypes | Sanity document and content-block definitions |
| src/types | CMS and application TypeScript structures |
| src/styles/globals.css | Shared site styling |
| src/middleware.ts | Region routing and request handling |
| public | Static images and other assets |

## A safe page change

- Step 1: Identify the route, component and data source before changing UI.
- Step 2: Change the responsible component or CMS schema/query.
- Step 3: Preserve the existing product handle, region and variant behavior.
- Step 4: Check mobile and desktop, especially hero media, product galleries and sticky controls.
- Step 5: Check loading, missing-content and error states.
- Step 6: Run relevant checks and build locally.
- Step 7: Review the diff and obtain commit approval.

```powershell
npx tsc --noEmit
yarn build
```

- next.config.js currently ignores TypeScript build errors. A successful Next.js build alone is not a clean typecheck.
- package scripts reference Biome for lint/format commands; verify tool availability and existing baseline before treating those commands as a release gate.
- Avoid mixing npm/package-lock.json with the selected Yarn workflow.

## Code references

- [Package and scripts](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/package.json)
- [SDK setup](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/lib/config.ts)
- [Middleware](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/middleware.ts)
- [Next.js configuration](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/next.config.js)
