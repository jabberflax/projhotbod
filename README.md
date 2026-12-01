# Body Trend

A noise-filtered body-composition tracker: weight, body fat, fat mass, skeletal muscle, trunk fat and waist, smoothed into a trend with a noise band so day-to-day water weight doesn't look like progress. Imports Arboleaf scale exports, logs waist/period/noisy-day/DEXA entries by hand.

Originally a Claude Artifact (talking to Supabase through Claude's own MCP connector); this version is a plain static page that talks to Supabase directly with `supabase-js`, so it can run anywhere — e.g. GitHub Pages.

## One-time setup

1. **Expose the `body` schema to the API.** In the Supabase dashboard: **Project Settings → Data API → Exposed schemas** → add `body` → Save. (Needed once; without it the app gets "schema must be one of the following" errors.)
2. **Create your account.** Open the deployed page (or `index.html` locally) and use "Create account" with your own email + password. If your Supabase project has email confirmation on, confirm via the emailed link before signing in.
3. **Lock signups down.** After you've created your one account, go to **Authentication → Sign In / Providers → Email** and turn off "Allow new users to sign up". Right now, RLS grants *any* signed-in user full read/write on this data (`to authenticated using (true)`) — fine for a single-user app, but only as long as nobody else can create an account. Turning off signups is what actually enforces that.
4. Don't commit secrets: the Supabase URL and the **publishable** (`sb_publishable_...`) key in `index.html` are meant to be public — they only work because Row Level Security restricts what an authenticated session can touch. Never put a `service_role` key in this file.

## Running locally

It's a static file — just open `index.html`, or serve the folder with any static server (`npx serve .`).

## Deploying

GitHub Pages: push to a repo, then enable Pages (Settings → Pages → Deploy from branch) on `main` / root.
