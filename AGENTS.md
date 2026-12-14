# AGENTS.md: rules for AI in this project

<!-- HOW TO FILL THIS FILE
Write short, clear rules. AI reads this file before every task.
Replace every "Write here" line. Look at the assignment, Part 6, for examples.
Write rules about HOW to work. Do not write features here: features go in specs. -->

## 1. About the project

A web app for a welfare desk.
Volunteers use it to register families and distribute monthly ration.
The app helps manage family records, stock and ration distribution.

## 2. Tech and folders

- Next.js (App Router) with TypeScript. Tests with Vitest.
- `app/` contains Next.js pages and UI components.
- `lib/` contains business rules and utility functions.
- `tests/` contains Vitest test files.
- `specs/` contains feature specifications and acceptance criteria.

## 3. Commands

- Install: `npm install`
- Run the app: `npm run dev`, then open http://localhost:3000
- Run tests: `npm test`
- Check the build: `npm run build`

## 4. How we work

- Read the feature's spec, plan and tasks before starting.
- Work on one task at a time, then stop.
- Follow the task order written in `tasks.md`.
- Ask the user if requirements are unclear.

## 5. Code rules

- Keep business rules inside `lib/`.
- Write small functions with clear and meaningful names.
- Use TypeScript and follow the existing project style.
- Do not install new libraries without asking the user.

## 6. Testing rules

- Every acceptance criterion must have a test with its rule ID.
- Run `npm test` after every task.
- Never delete, skip or weaken tests just to make them pass.
- Test valid inputs, invalid inputs and important edge cases.

## 7. Git rules

- Create a separate branch for each feature or task.
- Never commit directly to the `main` branch.
- Commit after completing and checking each task.
- Use clear commit messages that describe the change.

## 8. Safety and data

- Use made-up data for development and testing.
- Never expose a family's full CNIC or private information.
- Never put API keys, passwords or secrets in source code.
- Ask before deleting files or changing important project settings.

## 9. A task is done when

- The task's requirements have been completed.
- Relevant tests have been written and passed.
- `npm test` passes successfully.
- `npm run build` completes successfully.
- The task is ticked in `tasks.md`.
- Changes are reviewed and committed on the correct branch.

## 10. Function names (do not change)

The lead's tests use these. They are written in `lib/ration-desk.ts`.
- Keep every name, input and output in `lib/ration-desk.ts`. Build the insides only.
- `lib/ration-desk.ts` holds the rules only. No React, no localStorage, no database code in it.
- If a change card adds a new input, add it to `lib/ration-desk.ts` and to this list.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->