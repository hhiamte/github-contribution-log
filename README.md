# Contribution [#]: Verify license in Web UI dependencies

**Contribution Number:** 1
**Student:** Haithem Salmi
**Issue:** https://github.com/trinodb/trino-gateway/issues/984
**Status:** Phase II Complete

---

## Why I Chose This Issue

I chose issue #984 "Verify license in Web UI dependencies" because trino is a project that is based on Java, Typescript, and Shell all languages that I'm experienced in. Furthermore, the
issue itself is relatively straightforward, there is not a lot of debate regarding the implementation, and it is not a massive overhaul so I believe it would be a great first choice for a starting contribution. 

Specifically, I selected this issue because:
1. There is clear documentation on how to get started.
2. I have experience with dependency compliance and npm checks.
3. It, as mentioned, matches my existing Typescript experience. 

Going forward, I understand that the current goal is to add automated license checking to catch unwanted licenses so I will be wiring in that validation. 

I have left a comment on the issue asking to contribute on it. I have not received a response yet, but based on looking at other "good-first issue" labeled issues in trino's repository, it seems that 
these issues have still not been completed, but do get responses eventually, so there is reason to assume this one has not been either. I also noticed that the issue has a linked PR, but the issue appears to have been raised after the PR containing the current implementation, which suggests that the remaining work may still need to be completed.




---

## Understanding the Issue

### Problem Description

[In your own words, what's broken or missing?]

### Expected Behavior

[What should happen?]

### Current Behavior

[What actually happens?]

### Affected Components

[Which parts of the codebase are involved?]

---

## Reproduction Process

### Environment Setup

Project did not have a dev container. Instead, I went through TrinoDB's set-up documentation to get started. No real issues as the setup instructions were detailed and straightforward. I will say, however, pnpm was not installed pnpm was not installed globally and ran into some issues with that. 

Working branch: https://github.com/hhiamte/trino-gateway/tree/fix-issue-984





### Steps to Reproduce


1. Open 'webapp/package.json'
2. Check the available scripts.
3. Search the repo for license verification commands:
```bash rg -n "check:licenses|allowed-licenses|license.*pnpm|pnpm.*license|package-lock.*license|pnpm-lock.*license" webapp .github pom.xml gateway-ha/pom.xml```

4. Check how CI runs
5. Check how Maven runs the Web UI
6. Try to run the expected license verification script:

```bash npm --prefix webapp run check:licenses ```

**Expected:** The Web UI build should include an automated dependency license verification step. 

**Actual:** There is no Web UI license verification step.

### Reproduction Evidence

- **Commit showing reproduction:** [Link to commit in your fork]
- **Screenshots/logs:** [If applicable]
- **My findings:** [What you discovered during reproduction]

---

## Solution Approach

### Analysis

[Your analysis of the root cause - what's causing the issue?]

### Proposed Solution

[High-level description of your fix approach]

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** Trino Gateway has a Web UI in `webapp`. The issue asks to verify Web UI dependency licenses. Trino Gateway currently builds the Web UI but does not verify dependency licenses.

**Match:** Trino PR 27832 added an `allowed-licenses.txt` file and a `check:licenses` script that compares lockfile licenses against the allowlist. Gateway uses `pnpm-lock.yaml`, not `package-lock.json`, so the same idea needs to be adapted for pnpm.

**Plan:** 
1. Add an allowlist file for accepted Web UI dependency licenses.
2. Add a Web UI license-check script that reads `webapp/pnpm-lock.yaml`.
3. Extract unique dependency license values from the pnpm lockfile.
4. Fail the command if any license is not present in the allowlist.
5. Wire the check into the Web UI build path, likely by adding it to `webapp/package.json` and/or Maven's frontend plugin execution.
6. Keep the change scoped to Web UI dependency license validation.

**Implement:**  https://github.com/hhiamte/trino-gateway/tree/fix-issue-984

**Review:** I will self-review against `.github/CONTRIBUTING.md` and Trino's contribution process before opening a PR. The likely commit message is `Check Web UI dependency licenses`. Release notes should not be required because this is a build/check improvement, not a user-visible change.

**Evaluate:** Run the new license check and confirm it passes with the current lockfile. Then temporarily use a disallowed license case and confirm the check fails. 

---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
