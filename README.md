# cola.vin

Static site for https://alex.cola.vin, served by Cloudflare Workers static assets.

- Site files live in `public/` (no build step).
- `wrangler.jsonc` configures the deploy; Cloudflare runs `npx wrangler deploy` on every push to `main`.
- `cola.vin` redirects here via a Cloudflare Redirect Rule.
