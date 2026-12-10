# Vendored sources

## ponytail

- Repository: https://github.com/DietrichGebert/ponytail
- Vendored at commit: `ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10`
- Vendor date: 2026-12-10
- Paths taken: `skills/ponytail`, `skills/ponytail-audit`, `skills/ponytail-debt`
- Reviewer material merged into: `skills/requesting-code-review/code-reviewer.md`

Refresh it:

```bash
git fetch upstream-ponytail
git branch -f ponytail upstream-ponytail/main
git diff ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10 ponytail -- skills/ponytail skills/ponytail-audit skills/ponytail-debt
git checkout ponytail -- <the paths you want>
```

Do not `git merge` the `ponytail` branch into `personal`. The two histories are
unrelated and 21 top-level paths collide. Move files by path, keep this file's
commit hash current, and re-apply the edits listed in `NOTICE`.
