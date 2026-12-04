# Privacy Autopilot: Scope (v0.1)

## One sentence
A web app that watches an email address for data breaches, has an AI agent propose remediation steps, and lets the user approve, reject, retry or undo each step, with a clear history of everything that ran and why.

## Why this project
Automation works best when people can see what it did and why. This project explores how an AI agent can propose actions while the user stays in control, with real data, live status, failures, approvals and clear explanations.

## Users
A privacy-conscious person who wants things handled for them but does not want a black box.

## Core screens
1. **Setup**: add an email to monitor, choose how much the agent may do on its own vs. needs approval.
2. **Activity feed**: every check and action, with status (queued, running, needs approval, done, failed), timestamps and a plain-language reason.
3. **Approval detail**: one proposed step, what the agent found, why it suggests this, approve / reject / edit.

## States every screen must handle
Loading, empty, error, partial failure, success, long text, offline/slow.

## Real data
- Breach lookup: a real breach API (candidates: XposedOrNot free API; Have I Been Pwned needs a paid key). Confirm current terms, rate limits and response format before committing to one.
- Agent: LLM API (Claude) that reads breach results and proposes steps. It only proposes; the user approves.

## Out of scope for v1
Real account takeover or deletion actions, payments, multi-user teams, mobile app.

## Definition of done (v1)
- Live on a public URL
- Real breach data for a real email
- Agent proposals with approve / reject / retry / undo
- Accessible by keyboard, tested with VoiceOver
- At least one Playwright end-to-end test
- Short case study written

## Stack
Next.js + TypeScript + Tailwind, Vercel, Supabase (database and auth), Claude API, Playwright, Storybook (later).
