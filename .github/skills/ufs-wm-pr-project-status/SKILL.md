---
name: ufs-wm-pr-project-status
description: Recommend or update UFS Weather Model pull-request status in ufs-community project 70 based on developer state and PR-review prerequisites.
---

# UFS WM PR Project-Board Status

Use this skill for pull requests in `ufs-community/ufs-weather-model` that are tracked by project 70 at `https://github.com/orgs/ufs-community/projects/70/`.

Use `ufs-wm-pr-review` to determine whether review prerequisites pass or remain incomplete. This skill translates those results, PR state, branch, and discussion evidence into a project-board status recommendation.

Do not change project fields, add labels, edit the PR, or post comments unless the user explicitly requests the action. A recommendation must identify the current status, recommended status, evidence, and reason for any status change.

## Review-status code review

When a PR is in `Review`, or a code manager requests a review, use the combined Copilot review procedure in `ufs-wm-pr-review`: the assistant must review the actual WM and linked subcomponent code diffs, recursively. A GitHub-requested WM-only Copilot review is not a substitute.

The project status may remain `Review` while the combined review is ongoing or until blockers are resolved. After the combined review is complete, route the PR to `Schedule` only when every applicable review criterion passes; otherwise route it back to `Pre-testing required`, `Waiting for reviews (subcomponent)`, `Review`, or `Not Ready` based on the specific unmet requirement.

## Status priority

Evaluate status rules in this order. The first applicable rule determines the status:

1. **Production**: Any open or draft PR targeting a `production/*` branch goes in the Production category. Use the exact branch target from GitHub.
2. **Draft**: A draft PR goes in Draft, even if its review prerequisites are otherwise incomplete.
3. **Not Ready**: If the PR is open and the developer explicitly says in PR discussions that they are still working on the PR, use Not Ready.
4. **Evaluating**: Use Evaluating for a new PR whose status cannot yet be determined because its information is incomplete. A common example is an incomplete PR template.
5. **Pre-testing required**: Use Pre-testing required when the PR lacks uploaded regression-test logs required for the next testing step.
6. **Waiting for reviews (subcomponent)**: Use Waiting for reviews (subcomponent) when one or more linked subcomponent PRs lack the required number of maintainer/code-manager approvals.
7. **Review**: Use Review for final pre-checks and PR-specific details that remain before scheduling.
8. **Schedule**: Use Schedule only after every applicable PR-review criterion has been completed.

Status priority means Production and Draft generally override later review rules. For example, a production-branch PR is Production even if it is also in draft, and a draft PR is Draft before review-readiness routing. An open PR with an explicit developer "still working" statement is Not Ready unless it is already Production or Draft.

## Review-result routing

Map `ufs-wm-pr-review` outcomes to board status as follows:

- **Incomplete PR template or combined-PR details:** Evaluating until the template and PR details are sufficiently complete to evaluate all remaining criteria.
- **Developer says work is continuing:** Not Ready.
- **Missing regression log:** Pre-testing required. This includes no valid `RegressionTests_<machine>.log` for `gaeac6`, `gaeac7`, `ursa`, `hercules`, `orion`, `wcoss2`, or `nimbus`.
- **Insufficient maintainer reviewers in any subcomponent PR:** Waiting for reviews (subcomponent).
- **Component PRs approved, but final PR details or checks remain:** Review.
- **All applicable review criteria pass:** Schedule.

Before assigning Schedule, verify all applicable items from `ufs-wm-pr-review`, including:

- hashes and recursive `.gitmodules`
- staged or accessible input data
- maintainer approvals for all subcomponent PRs
- Copilot review
- ORTs where required
- WM and subcomponent CI
- valid machine log
- `test_changes.list`
- component and commit-message information
- combined-PR description details
- complete PR template
- labels
- baseline-date reminder, if applicable

The CCPP CI exception does not itself make Schedule eligible. It is only an allowed reason for an otherwise specific CCPP CI failure and must be explicitly documented.

## Evidence gathering

For a single PR or a batch, collect:

- PR number and URL
- target branch
- draft state
- relevant PR discussion statements
- current project status
- PR-template and review checklist summary
- subcomponent PR approval evidence
- CI and regression-log evidence
- input-data and commit-message evidence
- any documented exceptions

Do not infer a developer's continuing-work statement from silence or ordinary implementation activity. Require an explicit statement in PR comments or discussion.

Do not infer insufficient subcomponent approval from missing visible GitHub role metadata alone. Mark it blocked if maintainer permissions or required counts cannot be verified.

Do not treat pre-existing repository logs or invalid log names as uploaded PR evidence.

## Recommendation format

For one PR:

```text
Current status:
Recommended status:
Decision: CHANGE or NO CHANGE
Reason:
Evidence:
- ...
Risks or unverifiable items:
- ...
```

For a batch:

```text
| PR | Current | Recommended | Decision | Reason |
|---|---|---|---|---|
| #123 | Review | Schedule | CHANGE | All checklist items pass |
```

End with a short list of items requiring a developer or code-manager follow-up.

If a board status change cannot be determined, recommend `Evaluating` only when the PR information is genuinely incomplete. Otherwise mark it `UNABLE TO DETERMINE` and explain the missing evidence.
