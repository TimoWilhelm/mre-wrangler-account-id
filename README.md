# MRE non-interactive account selection

This repo contains 2 workers to demonstrate an issue with account selection.
The "account_id" field in the `wrangler.jsonc` is not working.

IMPORTANT: To replicate the error, you need to have a user with multiple Cloudflare accounts.

Also make sure to delete the wrangler cache in `node_modules/.cache/wrangler` between tests.

## Steps:

### Setup Account ID
You need to provide an account id. You can do a search and replace for `<YOUR_ACCOUNT_ID>`.

### Run without CLOUDFLARE_ACCOUNT_ID environment variable
- Run `npm run dev`
- If you open any of the worker urls in the browser it should show an error

### Run with CLOUDFLARE_ACCOUNT_ID environment variable
- Run `npm run dev-with-account-id`
- Now the url should be working
