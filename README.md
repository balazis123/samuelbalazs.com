# samuelbalazs.com

Personal portfolio, built with [Astro](https://astro.build) and hosted on Cloudflare Workers.

## Develop

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # outputs to ./dist
```

## Deploy

Every push to `main` is built and deployed by Cloudflare Workers Builds
(`npm run build`, then `npx wrangler deploy`). Config lives in `wrangler.jsonc`.

- https://samuelbalazs.com (www redirects here)
