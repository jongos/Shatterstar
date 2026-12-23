![Shatterstar](docs/readme-banner.svg)

# Shatterstar

**Keep the Goal. Lose the Waste.**

[Live Site](https://jongos.github.io/Shatterstar/) · [Release v0.2.0](https://github.com/jongos/Shatterstar/releases/tag/v0.2.0)

Shatterstar is a review skill for AI agents. It helps teams simplify a product or implementation plan while preserving essential tasks, including rare actions like recovery.

It also challenges agent development plans: choose a simpler implementation when it meets the goal, justify storage and memory costs, and expose tradeoffs before resources are consumed.

## Put It to Work

- **Overlapping destinations:** assess whether several output views can become one useful place.
- **Crowded settings:** distinguish everyday choices from advanced controls without losing access.
- **Long onboarding flows:** defer optional questions while keeping interdependent decisions together.
- **Agent implementation plans:** compare reuse, bounded processing and smaller dependencies against unnecessary copies, caches, services and memory growth.
- **Feature retirement:** identify consumers, dependencies and replacement gaps before committing to removal.

You receive ranked proposals, task checks, tradeoffs and an experiment or rollback plan. Each proposal is compared with keeping or clarifying the current design.

## Install and Try It

[Download the v0.2.0 skill ZIP](https://github.com/jongos/Shatterstar/releases/download/v0.2.0/shatterstar-product-simplification-v0.2.0.zip) and extract it. Keep the references folder alongside SKILL.md.

Follow the [installation instructions](REFERENCE.md#installation) to add the complete skill folder to your agent. Supply tasks, interface artifacts and whatever evidence exists. Analytics are optional.

```text
Use $shatterstar-product-simplification to assess these duplicate output
views. Preserve retrieval, comparison, export and recovery. Compare
consolidation with keeping the views and clarifying their labels.
```

For a development review, try this prompt.

```text
Use $shatterstar-product-simplification to review our test plan.
Can we reuse inputs or replace full copies with small fixtures?
Estimate peak memory and retained disk usage. List what must be
kept for recovery and review. Do not delete anything.
```

For a [web app architecture review](skills/shatterstar-product-simplification/references/web-app-architecture.md), start with one operation. For a new build, ask for the simplest design that meets the workload and a way to test it. For an existing app, try this prompt.

```text
Use $shatterstar-product-simplification to audit opening a project list twice.
Trace what repeats from the database to the first usable screen. Compare a
bounded query with preparing results ahead of time. How would a new project
or revoked access change the answer? Report evidence and gaps only.
```

[Agent resource examples](skills/shatterstar-product-simplification/references/agent-resource-review.md) · [Storage lifecycle](skills/shatterstar-product-simplification/references/storage-lifecycle.md) · [Explore the fictional proposal](skills/shatterstar-product-simplification/references/fictional-output-views.md) · [Research foundations](skills/shatterstar-product-simplification/references/research.md)

## In the Hex Men Family

| Project | How It Complements This Work |
|---|---|
| [Dazzler](https://github.com/jongos/Dazzler) | Create and refine interfaces, documents and slides. |
| [Longshot](https://github.com/jongos/Longshot) | Test interface tasks and report reproducible findings. |
| [Style Science](https://github.com/jongos/style-science) | Connect design requirements to measurable checks and evidence. |
| [Spiral](https://github.com/jongos/Spiral) | Find gaps in workflow handoffs, ownership and recovery. |
| [Mojo](https://github.com/jongos/Mojo) | Make AI outputs clear and direct. |
| [Colossus](https://github.com/jongos/Colossus) | Audit workspace storage and review exact files before authorized cleanup. |

[Explore Hex Men](https://github.com/jongos/Hex-Men) for tools that complement your task.

## Further Reading

[Detailed project reference](REFERENCE.md) · [Landing page](docs/index.html) · [Page preview notes](REFERENCE.md#landing-page-source)
