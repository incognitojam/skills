---
name: drop
description: Put a small site, visualisation or app online at its own subdomain on Cloudflare Workers so it can be shared by link. Use when the user says "drop", "deploy this", "put this online", "give me a link", or wants an HTML preview, experiment or local app hosted.
---

# Drop

A drop is one Worker per thing, on its own subdomain, created with a Worker
custom domain so Cloudflare makes the DNS record and certificate. Nothing is
shared between drops, so deleting one cannot break another.

## Where it goes

- Default: `<slug>.styal.link`, in the `incognitojam` Cloudflare account.
- Things for the Yinga friend group: `<slug>.ynga.tech`, in the Yngatech account.
  `greggs`, `leaderboard` and `disruptions` live there and show the usual shapes.
- Things for the user's family: `<slug>.clough.dev`, in the `incognitojam` account.
- Another domain only when the user names it. The Worker must be in the same
  account as the domain's zone; look the account ID up rather than guessing.

Pick a short lowercase slug and check it is not already a custom domain in that
account. Code that is already in a repository gets its `wrangler.jsonc` there.
Anything else, such as a single HTML file from a chat, goes in
`~/Developer/drops/<slug>/`.

A drop built from data that will be refreshed keeps its generator in the repo
whose code or data it uses. The site folder it writes goes in
`~/Developer/drops/<slug>/` or a tracked folder in that repo, never in a
worktree's `.scratch/`, which disappears with the worktree. Write down how to
regenerate and redeploy it in one place, such as a README beside the
`wrangler.jsonc`.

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

## Visibility

Decide before the first deploy, and ask when unsure.

- **Unlisted**, the default: experiments, visualisations, and aggregates such
  as counts, rankings, usernames and avatars, including aggregates from
  Timeline. Serve `X-Robots-Tag: noindex` (a `_headers` file does this for
  static assets) and a `robots.txt` that blocks search engines but allows
  link-preview bots: Discordbot, Twitterbot, facebookexternalhit, Slackbot and
  TelegramBot. The header is what keeps the drop out of search: a zone with
  Cloudflare's managed robots.txt on puts its own rules, including an
  allow-all for every crawler, in front of the drop's. Unlisted only keeps a
  drop out of search. The link spreads wherever it is pasted, and subdomains
  show up in certificate logs and DNS scanners, so use it only for things a
  stranger could see.
- **Public**: only when the user wants it to be found.
- **Private**: anything holding other people's actual words or something that
  could rebuild them, such as raw messages, transcripts or a Markov chain
  trained on them; private details such as addresses, health or money; and
  credentials it calls out with.

Private means a self-hosted Cloudflare Access app on the exact hostname,
attached to one of the account's reusable Access policies:

- `me`, in both accounts, lets in only the user. Use it unless told otherwise.
- `yngatech GitHub Org`, in the Yngatech account, lets in members of the
  `yngatech` GitHub org. Use it for drops meant for the friend group.

Add a new policy only for people the user names who fit neither. Create the
Access app before deploying so the hostname is never briefly open. Access also
blocks link-preview crawlers, so a private drop pasted into Discord shows only
a login page. Say so when choosing private for something meant for a group chat.

Set `"workers_dev": false` and `"preview_urls": false` on every drop, so the
`workers.dev` address cannot route around Access or `noindex`.

## Link previews

When a drop is meant to be shared in chat, give it `og:title`, `og:image` with
`og:image:width` and `og:image:height`, `twitter:card` set to
`summary_large_image`, and `theme-color`. Make the image from the same data as
the page, at a URL that changes when the image does. Keep the embed to the
title and image, with little or no description.

Check it by fetching the page and its image with a `Discordbot` user agent.
Discord caches previews per URL, so after an update, reshare the link with a new
query such as `?v=N`.

## Deploy and check

Set `account_id`, `compatibility_date` and the route
`{ "pattern": "<slug>.<domain>", "custom_domain": true }`, then run
`bunx wrangler deploy`. If Wrangler is not logged in, ask the user to run
`bunx wrangler login` themselves; it needs a browser.

Fetch the URL afterwards. An unlisted drop should serve what you built with its
`noindex` header, and a public one without it; a private one should redirect to
the account's `cloudflareaccess.com` login. Give the user the link and say which
visibility it has.

Deleting a drop removes the Worker and its Access app. Ask first.
