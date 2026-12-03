# GitHub Script practice

This repository puts the [Microsoft Learn GitHub Script exercise](https://learn.microsoft.com/en-us/training/modules/automate-github-using-github-script/3-use-github-script/) into practice with current GitHub Actions.

When an issue opens, [the workflow](.github/workflows/issue-triage.yml) checks out the repository and reads [the response template](.github/ISSUE_RESPONSES/comment.md). GitHub Script posts that text as an issue comment. A separate step adds `needs-triage` only when the new issue already has the `bug` label.

The workflow uses checkout v7 and GitHub Script v9, both pinned to commit hashes. It uses the default `GITHUB_TOKEN` with `contents: read` and `issues: write`. No account token is stored in the workflow.

## Project automation

The lesson's `github.projects.createCard` example uses the retired Projects Classic API. This practice uses the current project's built-in auto-add workflow instead.

The companion [private practice project](https://github.com/users/tyler-james-bridges/projects/7) selects `tyler-james-bridges/github-script-practice` and filters with `is:issue label:bug`. Native project automation adds matching issues to the board. GitHub Script handles the comment and triage label, not project insertion.

## Expected results

The script runs on `issues.opened`. For the bug case, attach the `bug` label when creating the issue. Enable project auto-add before creating either practice issue.

- A bug issue receives the template comment and `needs-triage`, and appears on the practice project.
- An issue without `bug` receives the same comment. Its triage step is skipped, and the issue stays off the project.

This is a practice adaptation of the Learn exercise, not a GitHub Skills template with an automated course grader.
