# Deployment

On a fresh Ubuntu 24.04 or 26.04 server:

```sh
sudo API_DOMAIN=api.app-generator.example WEB_ORIGIN=https://app-generator.example ./infra/provision.sh
# add the printed deploy key to the apps repository (write access)
# put the Anthropic key into /etc/app-generator/anthropic.env
# put the Turnstile secret into /etc/app-generator/orchestrator.env
sudo ./infra/deploy.sh
```

`provision.sh` and `deploy.sh` install gVisor at a pinned release (`infra/install-gvisor.sh`). The browser check needs it and is skipped without it; `BROWSER_CHECK=off` in `orchestrator.env` switches the check off.

The website is a Vercel project with `web/` as its root directory and `VITE_API_BASE` and `VITE_TURNSTILE_SITEKEY` set.

Live data is optional too. Set `API_ORIGIN` in `orchestrator.env` to the address the API is reached at from outside (a fresh `provision.sh` does). Without it apps are built without live data.

The database gateway is optional as well: without it apps keep their data in the browser. It needs `infra/supabase-setup.sql` run once in the Supabase project, and the project's pooler address and role name in `infra/compose.yml`. The first deploy makes the role's password; `infra/gate-role.mjs` on the server then prints the statement that gives it to the database.

Accounts are optional. They need a Supabase project with e-mail login, its own SMTP provider and Turnstile as captcha. Set `SUPABASE_URL` and `SUPABASE_KEY` (the publishable key) in `orchestrator.env`, and `VITE_SUPABASE_URL`, `VITE_SUPABASE_KEY` and `VITE_TURNSTILE_LOGIN_SITEKEY` for the website, and add the project's `/auth/v1/` address to `connect-src` in `web/vercel.json`. Without these settings nobody can log in and everything else works the same.

## The start page's apps

```sh
# on the server, as the service user, with orchestrator.env loaded
node dist/showcase.js list
node dist/showcase.js pin <app id> --title "Feature voting" [--position 1]
node dist/showcase.js unpin <app id>
```

Only a published build with a receipt can be pinned. Pinning an app again brings its card up to date. An app that is taken off goes when its time is up, or within the hour if that has passed.
