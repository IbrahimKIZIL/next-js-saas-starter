# Contributing

Thanks for your interest in maintaining or improving this repository.

## Development Workflow
1. Create a focused branch from `main` (e.g., `chore/lint-cleanup` or `fix/auth-redirect`).
2. Install dependencies with `pnpm install`.
3. Keep changes scoped to a single issue, test, or documentation update.

## Checks Before Opening a PR
- Run TypeScript type checking: `pnpm exec tsc --noEmit`
- Run linting and formatting checks if configured in `package.json`.
- Verify database setup/migration steps do not require hard-coded secrets.

## Security & Hygiene
- Never commit `.env`, API keys, Stripe secrets, or production credentials.
- Document new environment variables in an example template without real values.
