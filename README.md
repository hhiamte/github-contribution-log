# Contribution [#]: Verify license in Web UI dependencies

**Contribution Number:** 1
**Student:** Haithem Salmi
**Issue:** https://github.com/trinodb/trino-gateway/issues/984
**Status:** Phase IV Complete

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

Trino Gateway has a Web UI in `webapp`, but its JavaScript dependency licenses were not being verified automatically. That means a future Web UI dependency with an unwanted or incompatible license could be added without the build catching it. The issue asks for a guardrail similar to the related Trino PR, where the build checks dependency licenses against an allowlist.

### Expected Behavior

The Web UI build should run an automated license verification step. If all installed Web UI dependencies use allowed licenses, the check should pass. If a package has a missing or disallowed license, the check should fail and print the package name and license so the dependency can be reviewed before merging.

### Current Behavior

Before my change, `webapp/package.json` had scripts for `dev`, `build`, `lint`, and `preview`, but no `check:licenses` script. Maven already runs the Web UI build through `gateway-ha/pom.xml`, but that build only ran `tsc && vite build`; it did not verify dependency licenses. Searching the repo also did not find an existing allowlist or license-check command.

### Affected Components

The main affected component is the Web UI under `webapp`. The specific files involved in the fix are `webapp/package.json`, `webapp/allowed-licenses.txt`, and `webapp/scripts/check-licenses.js`. The Maven build in `gateway-ha/pom.xml` is also relevant because it already runs `pnpm run build`, so wiring the check into the Web UI build makes Maven and CI run it automatically.

---
ano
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

- [x] Test case 1: Ran `corepack pnpm@10.27.0 --dir webapp run check:licenses` and confirmed the new automated license check passes.
- [x] Test case 2: Temporarily removed `MIT` from `webapp/allowed-licenses.txt` and confirmed the license check fails with a list of disallowed packages.
- [x] Test case 3: Restored `MIT` to the allowlist and confirmed the license check passes again.

### Integration Tests

- [x] Integration scenario 1: Ran `corepack pnpm@10.27.0 --dir webapp run build` and confirmed the new license check runs first as part of the Web UI build path.
- [x] Integration scenario 2: Ran `corepack pnpm@10.27.0 --dir webapp run lint` to check existing Web UI lint behavior.

### Manual Testing

I ran the new license verification command:

```bash
corepack pnpm@10.27.0 --dir webapp run check:licenses
```

It passed with:

```text
Verified licenses for 477 Web UI dependencies.
```

I also ran:

```bash
corepack pnpm@10.27.0 --dir webapp run build
```

The new license check ran first and passed, then the build failed on an unrelated local PostCSS configuration outside the repository:

```text
Cannot find module '@tailwindcss/postcss'
Require stack:
- /Users/haithemsalmi/postcss.config.mjs
```

I also ran:

```bash
corepack pnpm@10.27.0 --dir webapp run lint
```

Lint failed on existing Web UI issues unrelated to my change:

- `webapp/src/components/dashboard.tsx` has two React hook rule errors.
- `webapp/src/components/TimezoneContext.tsx` has one fast-refresh warning.

---

## Implementation Notes

### Week [X] Progress

Implemented the planned license verification fix locally. I added an allowlist, added a license-check script, wired the check into the Web UI build script, and committed the implementation locally.

What I built:

- Added `webapp/allowed-licenses.txt`, an allowlist of accepted Web UI dependency licenses.
- Added `webapp/scripts/check-licenses.js`, a Node script that validates installed Web UI package licenses.
- Updated `webapp/package.json` to add `check:licenses` and run the checker before `tsc && vite build`.

Files modified:

- `webapp/package.json`
- `webapp/allowed-licenses.txt`
- `webapp/scripts/check-licenses.js`

Key commit:

- `5804180 Check Web UI dependency licenses`

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** `webapp/package.json`, `webapp/allowed-licenses.txt`, `webapp/scripts/check-licenses.js`
- **Key commits:** `5804180 Check Web UI dependency licenses`
- **Approach decisions:** I used a plain JavaScript script so the check can run directly with Node before the Web UI build. I put it in `webapp/scripts/` because it is build tooling, not React application code. I used `allowed-licenses.txt` to match the pattern from the related Trino PR. Because pnpm's lockfile does not record licenses, the script checks installed package manifests under `webapp/node_modules/.pnpm`.

---

## Challenges Faced

- `webapp/pnpm-lock.yaml` does not include license metadata, so directly copying the linked Trino npm lockfile approach would not work. I solved this by reading each installed package's `package.json` under `webapp/node_modules/.pnpm`, where license metadata is available after `pnpm install`.
- `pnpm licenses list --json` failed locally with `ERR_PNPM_MISSING_PACKAGE_INDEX_FILE`, so I avoided depending on that command and wrote a small local checker instead.
- Calling `pnpm run check:licenses` from inside `build` was brittle when pnpm was not available as a global shell command. I solved this by making the build script call Node directly: `node scripts/check-licenses.js && tsc && vite build`.
- The tools that helped were `rg` for codebase searches, `corepack pnpm@10.27.0` to match the Maven-configured pnpm version, and the related Trino PR #27832 as an implementation reference.

---

## Branch Link

Direct link to my working branch on my fork:

https://github.com/hhiamte/trino-gateway/tree/fix-issue-984

## Pull Request

**PR Link:** https://github.com/trinodb/trino-gateway/pull/1138

**PR Description:** This pull request adds automated license verification for Trino Gateway's Web UI dependencies. It adds an allowed license list, a Web UI license-check script, and wires the check into the Web UI build path so dependency license issues can be caught before merging.

**Maintainer Feedback:**
- No maintainer feedback has been received yet. I will monitor the pull request and respond to review comments professionally. If changes are requested, I will update my branch, push the fixes, and reply with a clear summary of what changed.

**Status:** Awaiting review

**Phase IV Complete.**

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

The hardest part was adapting the related Trino implementation to Gateway's pnpm setup. The Trino PR checks license metadata from `package-lock.json`, but Gateway uses `pnpm-lock.yaml`, and that lockfile does not record package license metadata. I solved this by checking installed package manifests under `webapp/node_modules/.pnpm`, where each dependency's `package.json` contains its license field.

Another challenge was making the command reliable in the existing build flow. Running `pnpm run check:licenses` from inside the `build` script failed locally when pnpm was not available as a global shell command, so I changed the build script to call Node directly with `node scripts/check-licenses.js && tsc && vite build`. That keeps the build independent of a nested pnpm shell call.

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
