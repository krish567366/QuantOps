# QuantOps for Jira

**Why is this release on hold, and what would move it to human review?** QuantOps follows blocking links in Jira, checks operational evidence and models a plan to clear known blockers. It runs on Atlassian Forge with read-only Jira access.

[Watch the 2:28 demo](https://www.youtube.com/watch?v=8qomuiOMl3I) · [Devpost project and installation link](https://devpost.com/software/quantops-release-readiness-for-jira) · [Security](SECURITY.md)

![QuantOps dashboard showing HOLD with 100% coverage and zero recorded controls](docs/dashboard.jpg)

## Why coverage and readiness differ

In the synthetic trading release KAN-4, QuantOps retrieved every issue it discovered. That gave it **100% coverage**. None of the three trading controls had qualifying evidence.

| What held the release | Count |
| --- | ---: |
| Unfinished issues, including the release | 6 |
| Missing release owner | 1 |
| Missing trading controls | 3 |
| **Hard stops** | **10** |

Both planning objectives selected ten actions. Simulating them reduced the heuristic score from 100 to 10 and cleared the modeled hard stops. The remaining points reflected elevated priority. A reviewer still has to verify the work. QuantOps cannot modify tickets, approve deployments or place trades.

## Try it on Jira Cloud

1. As a Jira administrator, follow **Install QuantOps for Jira Cloud** on the [project page](https://devpost.com/software/quantops-release-readiness-for-jira). Use a test site and review the requested permission.
2. Create an unassigned release task in progress. Link two open tasks to it using **is blocked by**. Give both tasks the same unfinished blocker.
3. Open **Apps → QuantOps Dashboard**. Enter your release key and select **Analyze**. You can also launch the release readiness panel from an issue.
4. Inspect **Dependency paths**. The shared blocker counts once. Compare the plan with the outstanding findings.
5. Assign the release in Jira and refresh the report. The ownership finding should clear. Other unfinished work still needs attention.

Use keys from your own site. The video uses synthetic records. The dashboard works independently of Rovo.

## Record evidence

Choose the trading, software or data policy. For trading, a completed, assigned dependency must carry the matching Jira label. The release's own labels do not count.

| Label | What a reviewer should verify |
| --- | --- |
| `evidence-nbbo` | Independent quote comparison and discrepancies |
| `evidence-reconciliation` | Fills, positions and balances against broker records |
| `evidence-risk-control` | Loss limits, kill switch and fail-safe tests |

A label records a claim. Review the supporting material before relying on it.

## Architecture

```mermaid
flowchart TD
  UI[Dashboard or issue panel] --> Bridge[Forge Bridge]
  Agent[Rovo actions] --> API[Forge API as user]
  Bridge --> Jira[Jira Cloud REST API]
  API --> Jira
  Jira --> Graph[Blocking links and issue evidence]
  Graph --> Rules[Policy checks]
  Rules --> Gate[Hold or human review]
  Rules --> Plan[What-if planner]
```

- [Graph and policy engine](src/frontend/risk.js) follows blocking links, deduplicates shared issues and reports paths. The dashboard stops at 30 issues or five dependency levels. Permissions and traversal limits constrain coverage.
- [Planner](src/frontend/planner.js) minimizes the sum of selected action weights for known resolvable hard stops. Unit weights favor fewer actions. Illustrative effort and delay weights express a different priority. Unknowns and cycles require manual investigation.
- [Scenario analysis](src/frontend/advanced.js) compares interventions and computes a SHA-256 snapshot fingerprint. Modeled percentages are illustrative. The fingerprint cannot establish authenticity.
- [Rovo handlers](src/index.js) read Jira as the requesting user. Live agent behavior requires separate verification on a Rovo-enabled site.

## Develop your own Forge app

Use Node.js 24, npm, the [Forge CLI](https://developer.atlassian.com/platform/forge/getting-started/) and a Jira Cloud development site you administer. Run commands from the directory containing manifest.yml.

```sh
npm ci
npm test
npm run bench
npm run bench:scale
```

Tests use synthetic fixtures and need no Jira credentials. Benchmarks exclude Jira network calls and Forge runtime overhead.

The manifest includes a placeholder app ID. Register your own copy once. Keep your local registration separate from the shared template.

```sh
forge login
forge register
forge lint
forge deploy --environment development
forge install --site YOUR-SITE.atlassian.net --product jira --environment development
```

For subsequent code changes, redeploy to the same environment. Check `forge install list` before reinstalling. If the dashboard is missing, verify the site, environment and global page module. A failed issue lookup can indicate missing Browse Projects permission.

## Source history

Krishna Bajpai built QuantOps for Codegeist 2026. This repository starts from the archived Forge prototype. The dashboard entry point was reconstructed from the recorded workflow after the archive was created. The production bundle has not been compared byte for byte. Validate a development deployment before promoting changes.
