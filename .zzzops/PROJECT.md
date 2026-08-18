# Project success charter

**Status:** complete
**Last reviewed:** 2026-08-18

## Overall goal
- Outcome: Build a free autonomous AI agent that can receive goals, break them into tasks, execute appropriate tasks using available tools, track progress, and continue until the goal is completed or human input is required.
- Primary beneficiaries: The project owner, who wants a personal AI assistant capable of handling multi-step work with less manual supervision.
- Why it matters: Turn ChatGPT into a practical semi-autonomous personal AI agent using free or available resources instead of paid AI-agent platforms.
- Time horizon: Initial working prototype release.

## Success metrics
| KPI | Why it matters | Baseline | Target / threshold | Evidence source | Review cadence |
| --- | --- | --- | --- | --- | --- |
| Autonomous task completion | Measures reduced need for step-by-step owner direction. | Not yet measured | At least 80% of tasks within each defined project goal complete without the owner manually directing each individual step. | Tracked task completion records for each defined project goal. | Per defined project goal |

## Project acceptance criteria
- [x] The agent can receive and store a defined goal.
- [x] It can break the goal into actionable tasks.
- [x] It can execute tasks using available tools and permissions.
- [x] It tracks completed and outstanding work.
- [x] It identifies when it is blocked or needs human input.
- [x] It does not make irreversible or out-of-scope decisions without approval.
- [x] The project can operate using free or available resources wherever possible.

## Value rubric
- `critical`: required for project acceptance, safety, or a binding deadline.
- `high`: materially moves a priority KPI or unlocks critical/high-value work.
- `medium`: useful measurable contribution with limited leverage.
- `low`: weak, speculative, cosmetic, or currently unmeasured contribution.

When KPIs conflict, prefer: Safety, scope, and required human approval override autonomy and the task-completion KPI.

## Constraints and non-goals
### Constraints
- Use free or available resources wherever possible.
- Use only available tools and granted permissions.
- Require approval for irreversible or out-of-scope decisions.

### Non-goals
- Replace owner oversight for major or irreversible decisions.
- Require paid AI-agent platforms.

### Unacceptable tradeoffs
- Irreversible or out-of-scope action without approval.
- Weakening safety, privacy, or authority boundaries to increase autonomy.

## Assumptions and open questions
- None recorded at initialization; add evidence-backed changes with history.

## Operating policy

- `[policy:backend]` **Canonical goal backend**: github_issues (customized from a ZzzOps default)
- `[policy:git_review_release]` **Git, review, and release**: Follow repository rules; otherwise use one branch per source-changing goal from the nearest authorized trunk and one Conventional Commit per verified sub-goal. Writable implementation waits until every dependency is complete; read-only investigation may prepare later work without claiming or starting it. (adopted from the recorded ZzzOps default)
- `[policy:execution_continuation]` **Execution and work continuation**: Continue across actionable goals under reviewed dependency and resource policy, and incorporate newly captured goals at the next safe checkpoint. (adopted from the recorded ZzzOps default)
- `[policy:verification_testing]` **Verification and testing**: Require artifact-appropriate observable evidence in small chunks; documentation and test cases need no recursive tests, while product behavior and reusable test infrastructure require direct verification. (adopted from the recorded ZzzOps default)
- `[policy:code_quality]` **Code-quality and refactoring boundaries**: Preserve behavior unless a goal explicitly authorizes a behavior change. (adopted from the recorded ZzzOps default)
- `[policy:dependencies_tooling]` **Dependencies, tooling, and generated artifacts**: Use project-native tooling; do not hand-edit generated or dependency-owned files. (customized from a ZzzOps default)
- `[policy:security_privacy_compliance]` **Security, privacy, secrets, and compliance**: Repository policy may tighten but never weaken ZzzOps safety and authority boundaries. (adopted from the recorded ZzzOps default)
- `[policy:documentation_style]` **Documentation and style**: Follow evidenced repository documentation, style, and user-communication conventions. (customized from a ZzzOps default)
- `[policy:deployment_resources]` **Deployment, environment, and resources**: Do not deploy without authority; choose bounded parallelism from the deterministic tracked-file repository size. (adopted from the recorded ZzzOps default)
- `[policy:automated_design]` **Automated design authority**: enabled (customized from a ZzzOps default)
- `[policy:autonomy_approval_parallelism]` **Autonomy, approvals, and parallelism**: Interview adaptively during goal capture; execute unattended by persisting consequential questions as durable blockers; refill valuable bounded work; use up to three worktree workers below 100 MB and read-only workers otherwise. (adopted from the recorded ZzzOps default)

Detailed rationale and review history: [PROJECT_AUDIT.md](PROJECT_AUDIT.md). Canonical policy state: [POLICY.json](POLICY.json).
