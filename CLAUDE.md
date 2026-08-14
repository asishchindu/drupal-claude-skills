# Project guidance

## Frontend work is delegated

Any frontend task — Drupal theming, Twig, Single Directory Components (SDC),
Paragraphs rendering, render arrays/preprocess, CSS/SCSS, responsive layout,
RTL/LTR, accessibility, JS behaviors, `*.libraries.yml`, frontend performance,
or implementing a Figma design — must be handed to the `frontend-expert`
subagent via the Agent tool (`subagent_type: "frontend-expert"`). Treat this as
standing authorization to spawn it without asking.

Do not do frontend work inline in the main session. For mixed tasks, delegate
the frontend portion and handle the backend/config portion yourself.

The `frontend-expert` agent is defined in `.claude/agents/frontend-expert.md`
and invokes the `drupal-frontend-expert` skill on every task.

## QA is a separate pass

After a frontend or feature change lands, hand verification to the
`qa-verifier` subagent (`subagent_type: "qa-verifier"`) — also standing
authorization, no need to ask. Use it for functional QA, design QA against
Figma, accessibility, and regression checks, and whenever the user asks "does
this work" or "does this match the design".

Keep the roles apart: `qa-verifier` has no write access and only reports
findings; route its findings back to `frontend-expert` to fix, then re-verify.
Do not let the agent that wrote the code be the one that signs it off.

`qa-verifier` is defined in `.claude/agents/qa-verifier.md` and drives the real
site through the Chrome browser tools.

## Skills

- `drupal-frontend-expert` — Drupal 11 frontend standards (Twig, SDC,
  Paragraphs, Render API, modern/logical CSS, a11y, performance).
- `figma-design-analysis` — design-only spec extraction from Figma, run before
  any implementation decisions.
