# What this app is

The reference implementation of the runtime contract in the
[root README](../README.md) — a Next.js app that runs a live PostHog A/B test
against Sanity pages. It is the finished version of that README's Prompts 1-5;
see `README.md` in this folder for the file-by-file map.

Load-bearing files: `proxy.ts` (rewrites, never redirects),
`instrumentation-client.ts` (PostHog bootstrap), `lib/ab-testing.ts` (shared
keys/helpers), `app/test/[variant]/[...slug]/page.tsx` (variant route),
`app/api/posthog/experiments/route.ts` (Studio-facing proxy).

`proxy.ts` deliberately re-rolls the visitor identity on `/` so a demo audience
sees the variant flip between reloads. That is demo-only and must not be copied
into a real implementation.

Requires `.env.local` (see `.env.example`).

<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->
