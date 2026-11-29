12-Evaluation and Development
# Evaluation and Development

The repo has two distinct kinds of evidence: benchmark rollouts evaluate task outcomes with models and workspaces, while automated tests check implementation contracts. They differ in cost, external dependencies, and reproducibility.

- [Benchmark Harness](12.1-Benchmark-Harness.md)
- [Testing and Delivery](12.2-Testing-and-Delivery.md)

The [evaluation README](../evaluation/README.md), [Development.md](../Development.md), and [.github/workflows](../.github/workflows) describe the supported workflows.

## Code checks and rollout checks

```mermaid
flowchart LR
    C["Source change"] --> U["Unit and contract tests"]
    C --> I["Runtime and UI integration checks"]
    C --> R["Configured benchmark rollout"]
    U --> G["Build and CI checks"]
    I --> G
    R --> O["Outcomes, patches and metrics"]
```

[evaluation/utils/shared.py](../evaluation/utils/shared.py) manages the data and worker lifecycle of model-driven evaluations. [tests](../tests), the frontend suites and CI exercise code contracts and package-specific build jobs instead. A rollout can fail because external data, model or workspace setup changed; a unit test should not need the same volatile infrastructure unless it is explicitly a boundary test.

Defaults come from the [core schema](../openhands/core/config/openhands_config.py) and are illustrated in the [template](../config.template.toml).

| Key | Default | Effect |
| --- | --- | --- |
| `core.runtime` | `docker` | Selects the runtime before benchmark or test overrides. |
| `core.max_iterations` | `500` | Sets the shared controller iteration limit. |

Benchmark drivers can replace those defaults, choose a fixture image or apply a benchmark-specific limit. For a new benchmark, implement the dataset/instance adapter; for a code regression, add a test that fails at the changed interface. Do not count a green benchmark inference process as evidence every individual case solved its task.
