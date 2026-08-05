# kernapp organization defaults

This repository contains the default community health files, issue forms,
pull request template, and public organization profile for the `kernapp`
GitHub organization.

## Important

- The repository must be **public** for organization-wide issue and pull
  request templates to apply.
- A repository can override these defaults by adding its own matching file.
- If a repository contains any file under `.github/ISSUE_TEMPLATE`, GitHub
  will use that repository-specific folder instead of the organization defaults.
- The issue forms add issues to `kernapp/1`, the organization project
  `kern — Summer MVP`.
- GitHub issue forms cannot directly populate arbitrary Project custom fields
  such as `Priority`, `Area`, `Effort`, `Sprint`, or `Release`. The selected
  values are therefore written into the issue body and must currently be copied
  to the Project fields manually.

## Included issue forms

- Feature proposal
- Bug report
- Implementation task
- Research / decision

Security vulnerabilities must not be reported through public issues. Follow
`SECURITY.md` instead.
