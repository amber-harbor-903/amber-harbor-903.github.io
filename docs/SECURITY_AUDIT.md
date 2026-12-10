# Security audit

2026-12-10. Scope: current tree, full git history (2 commits), the live site and the repo and Pages settings visible through the GitHub API. gitleaks and trufflehog are not installed, so history was checked by reading every diff (`git log -p --all`).

This file is public and served by Pages, so it holds no internal detail.

## Summary

No secrets, tokens, email addresses, phone numbers, postal addresses, internal hosts or links to private repos, in the tree or in history. Commit author is the GitHub noreply address. The site is two static HTML pages with no scripts, iframes, forms, fonts or third-party loads, so SRI does not apply. Nothing to rotate.

| ID | Severity | Finding | Status |
|----|----------|---------|--------|
| F1 | Low | Private local folder path in public git history | Open, needs Jordan |
| F2 | Low | No Content Security Policy | Fixed in this PR |
| F3 | Low | Public wiki is enabled | Open, needs Jordan |
| F4 | Low | Actions allow any third-party action | Open, needs Jordan |
| F5 | Info | Repo docs are published on the site | Accepted |
| F6 | Info | Pages: HTTPS enforced, no custom domain | OK |

## F1. Private local folder path in history (Low)

- Evidence: commit `5a44849` adds a `docs/STATUS.md` Log line naming a local Windows folder used for a history bundle. Commit `db16c9a` removed it from the tree, but it stays visible in public history.
- Impact: reveals a local folder name only. The folder no longer exists, and no secret or personal data is attached.
- Fix: none needed in the tree. Removing it from history means a force-push rewrite of `main`; not done here. Recommendation: accept it.

## F2. No Content Security Policy (Low)

- Evidence: neither page set a CSP or referrer policy. GitHub Pages cannot set response headers.
- Fix (this PR): a `<meta>` CSP on both pages, `default-src 'none'; style-src 'unsafe-inline'; base-uri 'none'; form-action 'none'`, and `<meta name="referrer" content="no-referrer">`. The pages only use inline styles, so nothing breaks. `frame-ancestors` cannot be set from a meta tag, so clickjacking protection is not possible on Pages; with no forms or actions on the site there is nothing to clickjack.

## F3. Public wiki is enabled (Low)

- Evidence: `has_wiki: true` (also `has_projects: true`). Public repo wikis can be edited by any GitHub user unless editing is restricted to collaborators, which would let someone host content under this account.
- Fix: Settings > General > Features, untick Wikis (and Projects). Settings change, left to Jordan.

## F4. Actions allow any third-party action (Low)

- Evidence: `allowed_actions: all`, `sha_pinning_required: false`. The only workflow is GitHub's own `pages-build-deployment`.
- Fix: Settings > Actions > General, allow only actions by GitHub (or disable Actions other than Pages). Settings change, left to Jordan.

## F5. Repo docs are published on the site (Info)

- Evidence: `.nojekyll` means every file is served, so `/CLAUDE.md`, `/docs/STATUS.md` and this file return 200.
- Impact: none today; their content is public in the repo anyway. Keep them free of internal notes, as `CLAUDE.md` already says.

## F6. Pages settings (Info)

- Source `main` `/`, legacy build, `https_enforced: true`, HSTS header present, `cname: null` (no custom domain, so no domain takeover risk). Secret scanning and push protection are on. `main` is not branch-protected, which is fine for a solo repo; the `github-pages` environment has a branch policy.
