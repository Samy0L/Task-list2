# Workflow

How a change gets from an idea to the main branch. Read this before opening a
pull request or making a release.

## For each task

1. Write or update the spec in docs/specs/, starting from docs/specs/TEMPLATE.md.
2. Ask the agent for a plan first, then for the code.
3. Read the diff, run the project, run bin/check.
4. Write what happened in docs/ai-log.md.
5. Commit, push, open a pull request.

## Releases

GitHub Pages is deployed by `.github/workflows/static.yml` on pushes to
`main`, or manually through `workflow_dispatch`. The workflow starts the
Docker Compose app container, runs `yarn install --immutable` and `yarn build`,
stops the container, then uploads `dist/` and deploys it to GitHub Pages.
The install and build run as root inside the CI container because the
runner's workspace owner may differ from the local app user.

`dist/` is generated output and is ignored by Git. Commit source changes,
the lockfile and deployment configuration; the workflow generates the site.
