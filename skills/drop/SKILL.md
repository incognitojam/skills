---
name: drop
description: Put a small site, visualisation or app online at its own subdomain on Cloudflare Workers so it can be shared by link. Use when the user says "drop", "deploy this", "put this online", "give me a link", or wants an HTML preview, experiment or local app hosted.
---

# Drop

A drop is one Worker per thing, on its own subdomain, created with a Worker
custom domain so Cloudflare makes the DNS record and certificate. Nothing is
shared between drops, so deleting one cannot break another.

## Where it goes

- Default: `<slug>.styal.link`, in the "Cameron Clough" Cloudflare account.
- Things for the Yinga friend group: `<slug>.ynga.tech`, in the Yngatech account.
  `greggs`, `leaderboard` and `disruptions` live there and show the usual shapes.
- Another domain only when the user names it. The Worker must be in the same
  account as the domain's zone; look the account ID up rather than guessing.

Pick a short lowercase slug and check it is not already a custom domain in that
account. Code that is already in a repository gets its `wrangler.jsonc` there.
Anything else, such as a single HTML file from a chat, goes in
`~/Developer/drops/<slug>/`.

## Shape

Use the least that works:

- Static files only: an `assets` directory and no `main`.
- Server logic: a TypeScript Worker with assets, adding D1, KV or a Durable
  Object only when it needs to keep state.
- Python: a Python Worker if its packages run there. Otherwise prefer porting a
  small server to TypeScript, and reach for Containers only for a real server
  that cannot move.

A drop cannot reach the user's machine: no Timeline, localhost services or local
files. Build a snapshot of what it needs into the assets, and treat that
snapshot as publishing it.

## Public or private

Decide before the first deploy. A drop is private when it holds personal data,
other people's messages, anything from Timeline, or credentials it calls out
with; ask when unsure. Private means a self-hosted Cloudflare Access app on the
exact hostname, attached to one of the account's reusable Access policies:

- `me`, in both accounts, lets in only the user. Use it unless told otherwise.
- `yngatech GitHub Org`, in the Yngatech account, lets in members of the
  `yngatech` GitHub org. Use it for drops meant for the friend group.

Add a new policy only for people the user names who fit neither. Create the
Access app before deploying so the hostname is never briefly open.

Set `"workers_dev": false` and `"preview_urls": false` on every drop, so the
`workers.dev` address cannot route around Access.

## Deploy and check

Set `account_id`, `compatibility_date` and the route
`{ "pattern": "<slug>.<domain>", "custom_domain": true }`, then run
`bunx wrangler deploy`. If Wrangler is not logged in, ask the user to run
`bunx wrangler login` themselves; it needs a browser.

Fetch the URL afterwards. A public drop should serve what you built; a private
one should redirect to the account's `cloudflareaccess.com` login. Give the user
the link and say whether it is public or private.

Deleting a drop removes the Worker and its Access app. Ask first.
