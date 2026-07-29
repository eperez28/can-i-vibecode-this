# Decision rubric

Use this rubric as structured judgment, not fake precision. Score each factor from 0 to 3 and explain the decisive factors in plain language.

## Buildability

| Factor | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Workflow narrowness | broad suite | several workflows | one main workflow | one tiny repeatable job |
| Data access | locked/proprietary | brittle access | partial export/API | open files or documented API |
| Integration burden | many critical integrations | several integrations | one optional integration | standalone |
| Reliability tolerance | failure is dangerous | failure is costly | failure is annoying | failure is easily reversible |
| Collaboration/network effects | core value | frequently needed | occasional | personal use |
| Maintenance stability | fast-moving dependency | regular upstream churn | modest upkeep | stable/local primitives |

High totals favor a build. A zero in data access or reliability tolerance can veto a build regardless of total.

## Economics

Estimate:

`first-year net value = avoided subscription cost - hosting/API costs - build-time value - expected maintenance`

Also show a cash-only view when useful, but label it clearly. Calculate:

`break-even months = upfront build cost / monthly net savings`

If the user treats building as recreation or learning, state that separately rather than silently valuing their time at zero.

## Verdict rules

- **Build** when the actual job is narrow, data is accessible, failure is reversible, and the maintenance-adjusted economics or personal utility are favorable.
- **Replace** when a maintained free/open-source product covers the job without adding unacceptable privacy, migration, or operational cost.
- **Keep** when the subscription's value depends on reliability, support, licensed content, network effects, security, regulated handling, or deep integrations.
- **Investigate** when price, usage, recurrence, exportability, or essential requirements are unknown.

## Red flags requiring a conservative verdict

- credentials, recovery codes, encryption keys, or irreplaceable backups;
- movement or custody of money;
- health, legal, tax, employment, or identity decisions;
- safety-critical alerts;
- adversarial security workloads;
- proprietary content or APIs required for the core job;
- a replacement whose failure could permanently lose data.

Prototype only behind an explicit non-production boundary when any red flag applies.
