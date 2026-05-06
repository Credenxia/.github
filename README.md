# Credenxia/.github

Organisation-wide defaults for every Credenxia repo. Files here are inherited automatically by every repo in the `Credenxia` GitHub organisation that doesn't have its own override.

## What's inherited

| Path | What it does |
|---|---|
| [`.github/ISSUE_TEMPLATE/`](./.github/ISSUE_TEMPLATE/) | The 5 issue templates every repo's "New Issue" page uses |
| [`profile/README.md`](./profile/README.md) | Renders on the public Credenxia organisation page |

## Issue templates

| Template | When to use | File |
|---|---|---|
| 🟢 Feature | New shippable work | [feature.yml](./.github/ISSUE_TEMPLATE/feature.yml) |
| 🐞 Bug | Existing thing broken | [bug.yml](./.github/ISSUE_TEMPLATE/bug.yml) |
| 🔥 Hotfix | Urgent prod bug — skips Release planning | [hotfix.yml](./.github/ISSUE_TEMPLATE/hotfix.yml) |
| 🛠️ Datafix | Data correction (DB / config), no code | [datafix.yml](./.github/ISSUE_TEMPLATE/datafix.yml) |
| 🧹 Chore | Refactor / deps / config / docs | [chore.yml](./.github/ISSUE_TEMPLATE/chore.yml) |

## Workflow

The full team workflow (definitions, roles, board layout, monthly cadence, retrospective) is documented in `credentry-website/docs/team-workflow.md` — see https://github.com/Credenxia/credentry-website/blob/main/docs/team-workflow.md.

## Override hierarchy

If a specific repo needs different templates, it can create its own `.github/ISSUE_TEMPLATE/` folder — repo-level always wins over org-level.

## Maintenance

When adding or changing a template here, every repo across the org picks it up immediately on the next "New Issue" click. Test the change in one repo first to be sure.
