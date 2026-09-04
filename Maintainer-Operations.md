# Maintainer Operations

This page summarizes the current public-alpha repository operations.

Source check: [`docs/audits/2026-09-03-public-launch-check.md`](https://github.com/jeremylongworth-source/ChefSkills/blob/main/docs/audits/2026-09-03-public-launch-check.md)

## Repository Settings

- Repository: `jeremylongworth-source/ChefSkills`
- Visibility: public
- Default branch: `main`
- Wiki: enabled
- Issues: enabled
- Wiki editing: keep restricted to collaborators unless a deliberate governance change is made

## Branch Protection

`main` is protected with:

- required status check: `Validate ChefSkills`
- strict status checks
- one pull request approval
- stale review dismissal
- required conversation resolution
- linear history
- no force pushes
- no branch deletion

Admin enforcement is disabled so the maintainer can recover the repository when needed. Any release-relevant bypass should be documented.

## CI

Validation workflow:

- [`Validate`](https://github.com/jeremylongworth-source/ChefSkills/actions/workflows/validate.yml)
- runs on pull requests, pushes to `main`, and manual dispatch
- uses `actions/checkout@v7.0.1`
- uses `actions/setup-python@v7.0.0`
- runs `./scripts/validate-all.ps1`

## Security And Maintenance

Enabled:

- Dependabot alerts
- Dependabot security updates
- Dependabot automated security fixes
- Dependabot GitHub Actions version updates
- secret scanning
- secret scanning push protection

The repository currently has no package dependency manifest or lockfile, so dependency maintenance is limited to GitHub Actions.

## Release Workflow

1. Keep scope small and reviewable.
2. Run `.\scripts\validate-all.ps1`.
3. Run `gh skill publish --dry-run`.
4. Confirm GitHub Actions passes.
5. Update changelog and release notes.
6. Tag from a validated commit.
7. Publish with `gh skill publish --tag <version>` when the release should be installable through `gh skill`.
8. Publish or update the GitHub Release.
9. Record any launch-state changes in `docs/audits/`.

## Wiki Workflow

The GitHub wiki is a separate git repository:

```powershell
git clone https://github.com/jeremylongworth-source/ChefSkills.wiki.git
```

Commit wiki edits inside the wiki checkout and push them to make pages live.
