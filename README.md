# public-workflows

## betterleaks

The org ruleset `gitleaks-scan` runs [`betterleaks.yml`](.github/workflows/betterleaks.yml) on every pull request to the default branch. It scans each commit in the PR for secrets.

It reports only findings of medium or higher confidence. Low-confidence generic rules, such as `generic-password`, are skipped.

### When the check fails

**A real secret:** rotate it first, then remove it from the branch history.

**A false positive:** put a comment at the end of the line.

```js
const token = "dummy-token-for-tests"; // betterleaks:allow
```

The comment must be in the commit that added the line, because every commit is scanned. A later commit that only adds the comment does not fix the check. Amend the commit, or use fixup and rebase, or squash, then force-push.

**A file that cannot take a comment** (generated or binary): add the fingerprint from the job summary to `.gitleaksignore`, one per line.

- Do not create `.betterleaksignore`. When it exists, `.gitleaksignore` is ignored.
- Both files will change format in betterleaks v2. `betterleaks:allow` keeps working.

### Repo-level config

To tune the rules for one repo, add `.betterleaks.toml` (or `.gitleaks.toml`) at the repo root.

```toml
# Must come before [extend], or it is read as part of [extend].
filter = '''
filter.matchesAny(attributes["path"], [`^test/fixtures/`])
'''

[extend]
useDefault = true                    # without this, ALL built-in rules are dropped
disabledRules = ["some-rule-id"]
```

- Keep `useDefault = true`.
- Prefer narrow filters, such as a path plus a content check, over excluding whole directories. See the [filter docs](https://github.com/betterleaks/betterleaks/blob/main/docs/config.md).
- The PR's own copy of this file is used to scan that PR. Review changes to it (CODEOWNERS is a good fit).
