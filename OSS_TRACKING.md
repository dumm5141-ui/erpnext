# OSS contribution tracking

Upstream: https://github.com/frappe/erpnext

Tracking only; never merge this branch or base contribution PRs on it.

## Rules
- Verify upstream contribution and AI policies, instructions, PR template, CI and historical rejected PRs. Disclose AI assistance truthfully; respect assignment and approval rules.
- Select open, unassigned issues regardless of author association, without active competing PRs or claimed work; check timelines, comments, linked PRs and current code. Recheck before submission.
- One active upstream PR per organization. Independently base fixes on current upstream target; no stacked PRs. Minimal cohesive change with regression tests, no unrelated refactoring.
- Reproduce, run relevant tests and check fork CI without adding secrets. Record exact SHAs, commands, results and limitations. Do not claim unrun checks passed or submit if validation cannot be established.
- Review diff for scope, compatibility, style, test quality and security. Leave approval/merge to maintainers. Monitor own PR comments and CI and address substantive feedback; do not spam.
- Record issue selection, exclusions, PR links, reviews, CI, blockers and next steps here; no secrets or private details. Pursue an interview through appropriate hiring channels after accepted work.

## Log
- 2026-12-04: Upstream parent verified; tracking initialized. No new contribution submitted.

## 2026-12-04 — initial screening
- Initial open unassigned issue search identified collaborator-authored #69656 (payment email feedback), #67748 (missing available-for-use date), and other finance/accounting candidates. Review issue and PR timelines, scope and Frappe test environment; none selected.
- No implementation or PR submitted; initial scan only.

## 2026-12-04 — follow-up screening
- #69656 is open/unassigned, no comments or PR found during screening; inspected current payment_request.py, .js and test suite. Server enqueues without checking recipient; client labels request success as email sent. However .github/CONTRIBUTING.md and PR template explicitly require vouched users; dumm5141-ui is absent from .github/VOUCHED.td. Do not submit unless vouched. #67748 covered by #70038.

## 2026-12-04 — revised workflow
- User removed the maintainer-authorship eligibility restriction; all issue authors may qualify. Repository-specific approval, no duplicate/claimed work, independent PR base, tests and CI gates remain unchanged.
- The hourly schedule is read-only PR status notification; no repository writes, implementation, CI triggers, reviews or tracking updates from the schedule. Implementation, validation and PR creation are separate interactive work.
