# Deployment notes

These notes are for deploying this Astro site to Cloudflare Workers.

## Current stack

- Astro
- TypeScript
- `@astrojs/cloudflare`
- Wrangler
- Cloudflare Workers Static Assets

## Good docs to know

### Astro docs

- Astro Cloudflare deploy guide: https://docs.astro.build/en/guides/deploy/cloudflare/
- Astro Cloudflare adapter: https://docs.astro.build/en/guides/integrations-guide/cloudflare/
- Astro deployment overview: https://docs.astro.build/en/guides/deploy/
- Astro on-demand rendering: https://docs.astro.build/en/guides/server-side-rendering/

### Cloudflare docs

- Workers overview: https://developers.cloudflare.com/workers/
- Workers static assets: https://developers.cloudflare.com/workers/static-assets/
- Static assets binding: https://developers.cloudflare.com/workers/static-assets/binding/
- Static assets routing: https://developers.cloudflare.com/workers/static-assets/routing/
- Static site generation and 404 pages: https://developers.cloudflare.com/workers/static-assets/routing/static-site-generation/
- Custom domains: https://developers.cloudflare.com/workers/configuration/routing/custom-domains/
- workers.dev subdomain: https://developers.cloudflare.com/workers/configuration/routing/workers-dev/
- Workers Builds CI/CD: https://developers.cloudflare.com/workers/ci-cd/builds/
- Node.js compatibility: https://developers.cloudflare.com/workers/runtime-apis/nodejs/

## Deploy from local machine

```bash
npx wrangler login
npm run build
npx wrangler deploy
```

## Deploy with Cloudflare Workers Builds

Use this if the site is on GitHub or GitLab.

Cloudflare dashboard path:

```text
Workers & Pages -> Create -> Import repository
```

Use these settings:

```text
Build command: npm run build
Deploy command: npx wrangler deploy
Root directory: /
```

If the repo is inside a subfolder, set root directory to that folder.

## Current Wrangler config

This site has:

```jsonc
{
  "name": "bedirhan-site",
  "main": "@astrojs/cloudflare/entrypoints/server",
  "assets": {
    "directory": "./dist",
    "binding": "ASSETS"
  }
}
```

## Extra useful settings

### Custom 404 page

For static sites, Cloudflare recommends this if you make `src/pages/404.astro`:

```jsonc
"assets": {
  "directory": "./dist",
  "binding": "ASSETS",
  "not_found_handling": "404-page"
}
```

### HTML trailing slash behavior

Default is usually good:

```jsonc
"html_handling": "auto-trailing-slash"
```

Other choices:

- `force-trailing-slash`
- `drop-trailing-slash`
- `none`

### Custom domain

Best for production.

You can add it in Cloudflare dashboard:

```text
Worker -> Settings -> Domains & Routes -> Add -> Custom Domain
```

Or in Wrangler with routes and `custom_domain`.

## Notes

- Cloudflare recommends Workers for new projects.
- Cloudflare Pages support is removed from the new Astro Cloudflare adapter path.
- For a pure static Astro site, an adapter is not always needed. But this site uses the Cloudflare adapter so it is ready for Workers.
- `workers.dev` is good for testing and personal projects.
- Custom domain is better for production.
- Auto Minify can break client-side hydration. If that happens, disable Auto Minify in Cloudflare.
