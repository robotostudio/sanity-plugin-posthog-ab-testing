# Demo — reference implementation

A working Next.js app that implements the **entire runtime contract** from the
[root README](../README.md) — Prompts 1–5, already built and wired to a live
PostHog experiment and a real Sanity dataset.

If you are following the root README's copy-paste prompts to build your own
runtime, this is the answer key: every file the prompts tell you to create
exists here, finished.

| Prompt | Built here as |
| --- | --- |
| 1 — experiments API route | `app/api/posthog/experiments/route.ts` |
| 2 — shared runtime foundations | `lib/ab-testing.ts` |
| 3 — variant route + exposure tracker | `app/test/[variant]/[...slug]/page.tsx` |
| 4 — the proxy | `proxy.ts` |
| 5 — client bootstrap | `instrumentation-client.ts` |
| Appendix A — devtools overlay | `components/ab-test-devtools.tsx` |

## Setup

```bash
cp .env.example .env.local   # then fill in real values — see the table below
npm install
npm run dev                  # http://localhost:3000
```

Every variable in `.env.example` is required except `SANITY_STUDIO_ORIGINS`;
the file documents where each value comes from. Roboto team members can pull
the real values with [shelve](https://shelve.cloud) instead
(`shelve pull` — see `shelve.json`) rather than filling them in by hand.

Without `.env.local` the app still boots, but `/api/posthog/experiments`
returns a 500 (`POSTHOG_PERSONAL_API_KEY and POSTHOG_PROJECT_ID must be
configured`) and no variant assignment happens.

## What to look at

| Route | What it shows |
| --- | --- |
| `/` | Variant assigned by PostHog. **Deliberately re-rolls a fresh identity on every load** (see below) |
| `/a` | Always the white "A" control — rewrite to the control flag |
| `/b` | Always the black "B" variant — a real Sanity page |
| `/test/<base64url-flags>/<slug>` | The variant route the proxy rewrites to |
| `/api/posthog/experiments` | The Studio-facing experiments proxy (Prompt 1) |
| `/api/experiment-stats` | Live click/exposure counts behind the results panel |

The URL never changes for a visitor: `proxy.ts` **rewrites**, never redirects.

### One deliberate deviation from the root README

`proxy.ts` treats `/` as a "roulette": it forces a **fresh distinct id on every
request** so a demo audience sees the assignment flip between reloads. Real
implementations must not do this — it breaks sticky assignment. Every other
path keeps the normal sticky behaviour. If you are copying `proxy.ts` as a
starting point, drop the `isRoulette` branch.

Because of it, `/` is the wrong route for showing a *specific* variant on
purpose. Use `/a` and `/b`, which are deterministic.

### Devtools overlay

In development only, a floating **A/B [variant]** button opens a panel showing
the PostHog connection, distinct id, active experiment and bootstrapped flags,
plus controls to override a flag, clear overrides, and reset identity. Note
that a flag override cannot change the variant on `/`, because the roulette
re-rolls the identity server-side on every request.

## Notes

- Analytics events are dropped by posthog-js when it detects an automated
  browser, so headless E2E runs will not produce PostHog data.
- `next dev` prints a workspace-root warning because this app has its own
  lockfile inside the plugin repo. Harmless.
