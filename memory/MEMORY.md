# StartupRobos Long-term Memory

> This file is auto-updated by nightly_consolidation.
> Manual edits are also allowed.
> This is a blank template. Each instance fills it in; do not commit operator details to the upstream template repository.

## Project Overview
- StartupRobos: AI CXO multi-agent startup platform
- Infra: Next.js + Vercel + Supabase
- Repository: Robo-Co-op/StartupRobos (formerly launchpad)

## Current 3 Businesses
1. <<Business 1>>
2. <<Business 2>>
3. <<Business 3>>

## Pivot Log

## Agent Setup
- CEO: Opus (daily 9:00 JST heartbeat)
- CTO/CMO/COO/CFO: Sonnet (daily 21:00 JST heartbeat)
- Research: Haiku (on-demand)
- Coordinator: Sonnet (main session)

## Key Decision Log

## Lessons Learned
- Supabase anon key + RLS = auth.uid() null → use service role key instead
- Next.js server component: no need for fetch('/api/...') → call Supabase directly
- export const dynamic = 'force-dynamic' prevents static pre-rendering
