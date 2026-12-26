# Implementation and Testing Notes

## Provenance

- Course project: Group 7, Autonomous economy and taxation (Malmö University, 2026).
- Archived source: `multiagent_economy-trunk.zip`.
- Source revision recorded in the supplied archive: `051f24b870fb33ac6c82cb620248d8fe4196766e`.
- Main model: `HybridTemplate/HybridTemplate.nlogox`.
- Model version: NetLogo 7.0.3.
- Original code logbooks, libraries, test fixtures and historical files are unchanged. The original README has been retained separately.

## Structure of the Main Model

The model declares four breeds: firms, households, governments and machine-workers. Its `setup` procedure initializes shared state, the environment and agent groups. The `go` procedure invokes the agent-specific update, proactive and reactive behavior procedures and advances the tick counter. The observer periodically updates unemployment and economic conditions.

The main model includes the modules under `HybridTemplate/` and `HybridTemplate/libraries/`. It specifically includes `testlibrary/testcases.nls`, not the separate top-level `testcases.nls`. The legacy sample files `agentA.nls` and `agentB.nls` are retained in the archive but are not included by the main model.

## Reproducing Experiments

Open the main model in NetLogo Desktop 7.0.3. The simulation includes the `vid` and `bitmap` extensions. Keep the relative module paths intact.

For interactive experiments, initialize the model with **setup** and run it using **go**. The GUI includes input controls for machine fixed costs, machine maintenance and machine tax. Plots allow observation of the model's internal economy. Compare runs using explicitly recorded parameter values and random seeds if reproducibility matters.

The model defines the BehaviorSpace experiments `test-government`, `test-firm`, and `test-household`. They may be selected in BehaviorSpace or passed individually to the installed NetLogo headless runner. Example, from the repository root, replacing the executable path with the actual installation:

```bash
/path/to/netlogo-headless.sh \
  --model HybridTemplate/HybridTemplate.nlogox \
  --experiment test-firm \
  --table firm-results.csv
```

The provided GitHub Actions workflow targets the original `trunk` branch. Its branch-selection step recognizes the component PR heads `government`, `firm` and `household`; other branch names skip the experiment step. The workflow is preserved as originally supplied. A new portfolio repository using `main` does not automatically run this workflow on pushes to `main`.

## Historical Material

The [2026-03-07 template snapshot](../HybridTemplate/version%20control/20260307/) contains earlier sample agent files and a [short template recording](../HybridTemplate/version%20control/20260307/simulationvideo.mp4). The recording shows the early generic agent template, **not** the final economy model, and is retained for historical context only.

## Validation and Limitations

- The supplied ZIP passed archive integrity checks.
- All source modules referenced by the main model's `__includes` list are present.
- The model's XML structure and the names of its BehaviorSpace experiments were inspected.
- NetLogo was not available in the packaging environment. No claim is made that the model compiles, that tests pass, or that specific economic outcomes were reproduced.
- The model uses simplified rules to investigate relationships between automation, demand and taxation. It should not be treated as a calibrated representation of a real economy.

Before making the repository public, confirm permission from group members and the course to redistribute shared code and the course template/agent libraries. No new license has been assigned to the group's work.
