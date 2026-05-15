# Release Checklist — TechCouncil

Run this checklist before every release tag.

## Pre-flight

- [ ] All `passes: false` items resolved in any open PRD or planning doc.
- [ ] `CHANGELOG.md` has an entry for the new version.
- [ ] `package.json` `version` matches the new tag.
- [ ] `.claude-plugin/marketplace.json` `metadata.version` matches.
- [ ] `LICENSE` year is current.
- [ ] No secrets, tokens, API keys, or personal data in any file.
- [ ] `.namecheck.txt` patterns produce zero matches across staged files.

## Validation

- [ ] `docs/TESTING.md` smoke test passes.
- [ ] CI workflow `.github/workflows/validate-skill.yml` passes on the release branch.
- [ ] `node install.cjs` (with FORCE env var) succeeds outside the source repo.
- [ ] SHA-256 of installed SKILL.md matches source.

## Documentation

- [ ] README.md install section still accurate.
- [ ] `docs/INSTALLATION.md` references current commands.
- [ ] `docs/COUNCIL_PROTOCOL.md` matches `SKILL.md`.
- [ ] `docs/TRIGGERS.md` matches current joint-trigger rule.

## Tag + publish

1. Commit changes with a descriptive message (no `--no-verify`, no skipping hooks).
2. Tag: `git tag -a v<X.Y.Z> -m "release: v<X.Y.Z>"`
3. Push: `git push origin main --tags`
4. Create GitHub release referencing the CHANGELOG entry.
5. (Optional) `npm publish` if publishing to npm; verify postinstall behavior on a fresh machine.

## Post-release

- [ ] Smoke-test from clean install (marketplace OR git clone OR npm) on at least one target platform.
- [ ] Update sibling councils' registry list if seat count or codename changed.
- [ ] Close milestone issues.

## Rollback

If a release breaks:

1. `git revert <commit>` OR `git checkout v<previous>`.
2. Re-publish patch.
3. Add a `## [X.Y.Z]` entry to CHANGELOG noting the regression.
