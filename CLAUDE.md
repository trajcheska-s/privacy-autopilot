# Project: Privacy Autopilot

Read SCOPE.md first. This file describes how to work in this repository.

## Stack
Next.js (App Router), TypeScript (strict), Tailwind CSS, Supabase, Anthropic API, Playwright, Storybook.

## Engineering principles
- Keep changes small and focused: one feature or fix per branch and pull request.
- Prefer simple, readable code over clever code.
- Do not add dependencies without a clear reason.
- Review each change for bugs, accessibility issues and missing loading, empty and error states.

## Code rules
- TypeScript strict mode, no `any`.
- Design tokens (color, type, spacing) are CSS variables. Do not hard-code values in components.
- Every data-driven component handles loading, empty, error and success states.
- Interactive elements work with the keyboard and show a visible focus state.
- Secrets live only in environment variables. Never commit `.env.local`.
- Calls to external APIs happen in server routes, not in the browser.

## Git
- Small commits with clear, descriptive messages.
- One branch per feature, merged through a pull request.

## Commands
Fill in as the project grows: dev, build, lint, test.
