# State

The agent reads this file first, in every session. Keep it short and current:
it replaces "what were we doing?" at the start of each conversation.

Update it at the end of a work session. Delete what is finished.

## In progress

- Login validation: docs/specs/login-validation.md is drafted; approval pending.
  The login form exists in App.vue; its password visibility state currently
  sits outside script setup and needs to move inside when preserving the toggle.
- GitHub Pages: Docker install/build added to Actions; dist is ignored and
  untracked. Local install, build and bin/check passed. First Actions run
  after committing and pushing to main is still pending.

## Open questions

- Approve the login validation spec before implementation.
- Roles, branch and commit rules, release: the human fills them in by hand.

## Rejected proposals

Things the agent proposed and you refused. Writing them here stops the same
proposal from coming back in the next session.

- None yet.
