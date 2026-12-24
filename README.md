<div align="center">

# FlashFlow

### Routing simulation and failure analysis for distributed systems

Compare load-balancing algorithms, reconstruct congestion, investigate
tail-latency failures, and reproduce distributed routing experiments
under controlled conditions.

[![CI](https://github.com/Ujjwaljain16/FlashFlow/actions/workflows/ci.yml/badge.svg)](https://github.com/Ujjwaljain16/FlashFlow/actions/workflows/ci.yml)
[![Go](https://img.shields.io/badge/Go-1.23.3-00ADD8?logo=go&logoColor=white)](go.mod)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[Dashboard](#dashboard) · [Quickstart](#quickstart) · [Architecture](#architecture) · [Algorithms](#routing-algorithms) · [Research](#research-findings) · [Benchmarks](#performance) · [Documentation](#documentation)

</div>

---

## Why did your routing system fail under pressure?

A routing algorithm consistently selects the fastest available server.

Traffic increases. Requests concentrate on that server. Its queue
grows. By the time the algorithm detects the slowdown, dozens of
additional requests are already waiting.

Average latency may still look competitive while the slowest requests
experience severe delays.

FlashFlow is a Go-based experimentation framework for investigating
these failure mechanisms.

It runs multiple routing policies against identical traffic,
topologies, and failure schedules, then reconstructs their decisions,
queue behavior, and latency outcomes.

```text
Run → Compare → Diagnose → Explain → Reproduce
```

## Dashboard

Explore routing experiments through an interactive local dashboard.

![FlashFlow experiment dashboard](docs/images/dashboard-overview.png)

| Policy comparison | Failure diagnosis |
|---|---|
| ![Compare routing policies](docs/images/dashboard-compare.png) | ![Diagnose routing failures](docs/images/dashboard-diagnose.png) |

<details>
<summary><strong>View the routing stress map</strong></summary>

![Routing stress map](docs/images/dashboard-stressmap.png)

The stress map explores how routing behavior changes across a
configurable experiment grid.

</details>

Dashboard results are computed by the same reporting engine used
by the command-line interface.

[Flagship experiment walkthrough](docs/StageArtifacts/Stage16-FlagshipDemo.md)

## Engineering highlights

| Area | Result |
|---|---|
| Virtual-time simulation | **~2.53 million events/second** |
| HTTP connection reuse | **3.06× throughput** at concurrency 100 |
| Routing strategies | **6 implemented algorithms** |
| Execution engines | Deterministic virtual time and real HTTP |
| Finite-capacity experiment | **4.7× mean latency difference** between EWMA and Adaptive (131.06 ms vs. 27.93 ms) |
| Statistical confirmation | 12 independent seeds for the finite-capacity comparison |
| Topology experiments | 3, 5, and 8 routing targets |
| Release validation | Tests passed across **23 Go packages** |
| Reproducibility | Flagship results identical except for the timestamp in a clean-checkout validation |

Each measurement comes from a specific experiment. Simulation event
throughput, HTTP request throughput, and routing latency are separate
measurements.

[Evidence ledger](docs/StageArtifacts/Stage16-ClaimLedger.md) ·
[Research synthesis](docs/StageArtifacts/Stage16-ResearchSynthesis.md)

## Quickstart

FlashFlow requires Go 1.23.3 or newer.

### 1. Clone the repository

```bash
git clone https://github.com/Ujjwaljain16/FlashFlow.git
cd FlashFlow
```

### 2. Launch the dashboard

```bash
go run ./cmd/dashboard
```

Open [http://127.0.0.1:7070](http://127.0.0.1:7070).

The dashboard binds to localhost by default and is intended for
single-user local experimentation.

### 3. Generate a routing failure report

```bash
go run ./cmd/flashflow report --policy ewma
```

The command runs a controlled routing experiment and produces a
diagnostic report with queue measurements, congestion behavior,
and the identified failure mechanism.

### 4. Explain the result

The report command saves a timestamped scenario JSON file and prints
the corresponding explanation command.

```bash
go run ./cmd/flashflow explain <report.json> --policy ewma
```

Replace `<report.json>` with the saved scenario report path printed
by the previous command.

### 5. Generate a stress map

```bash
go run ./cmd/flashflow stress-map --policy least-connections
```

### 6. Reproduce the flagship experiment

```bash
./scripts/reproduce-flagship.sh
```

This runs the flagship comparison across three independent seeds
using a five-target heterogeneous topology and a FlashCrowd workload.

Shell scripts require Bash. Windows users can run them through
Git Bash or WSL.

## Features

### Routing experimentation

- Six load-balancing strategies.
- Configurable target topologies.
- Heterogeneous service latency.
- Finite-capacity queueing.
- Controlled traffic generation.
- Failure injection.
- Cache-aware routing experiments.
- Reproducible random seeds.

### Failure diagnostics

- Traffic concentration analysis.
- Capacity threshold detection.
- Queue-depth reconstruction.
- Committed backlog measurement.
- Routing response delay.
- Recovery analysis.
- Tail-latency investigation.
- Mechanism-based failure classification.

### Statistical analysis

- Latency percentiles.
- Confidence intervals.
- Effect-size calculations.
- Multi-seed comparisons.
- Parameter tuning.
- Development and holdout validation.

### Experiment reproducibility

- Deterministic virtual-time execution.
- Counterfactual policy replay.
- Machine-readable JSON reports.
- Documented experiment configurations.
- Reproduction scripts.
- Trace identity and divergence validation.

## Architecture

FlashFlow separates routing decisions, execution, measurement,
statistical analysis, and diagnostic reporting.

```mermaid
flowchart TD
    A[Experiment Configuration] --> B[Experiment Engine]

    B --> C[Virtual-Time Engine]
    B --> D[Real HTTP Engine]

    C --> E[Routing Policies]
    D --> E

    E --> F[Target Selection]
    F --> G[Capacity and Queue Model]
    G --> H[Event Collection]

    H --> I[Metrics and Traces]
    I --> J[Statistical Analysis]
    I --> K[Counterfactual Replay]
    I --> L[Backlog Reconstruction]

    J --> M[Diagnostic Engine]
    K --> M
    L --> M

    M --> N[CLI Reports]
    M --> O[Interactive Dashboard]
    M --> P[JSON Artifacts]
```

### Core components

| Component | Responsibility |
|---|---|
| [`internal/vtime`](internal/vtime/) | Deterministic discrete-event simulation |
| [`internal/engine`](internal/engine/) | Experiment execution and real HTTP workloads |
| [`internal/proxy`](internal/proxy/) | Routing policy implementations |
| [`internal/netsim`](internal/netsim/) | In-process network degradation |
| [`internal/replay`](internal/replay/) | Counterfactual policy replay |
| [`internal/backlog`](internal/backlog/) | Congestion and queue reconstruction |
| [`internal/statistics`](internal/statistics/) | Percentiles, effect sizes, and confidence intervals |
| [`internal/tuning`](internal/tuning/) | Parameter search and validation |
| [`internal/report`](internal/report/) | Diagnostics and report generation |
| [`cmd/flashflow`](cmd/flashflow/) | Command-line interface |
| [`cmd/dashboard`](cmd/dashboard/) | Interactive experiment dashboard |

## Execution engines

FlashFlow supports two complementary execution environments.

### Deterministic virtual-time engine

The virtual-time engine advances through scheduled events, allowing
experiments to be repeated without relying on wall-clock timing.

```mermaid
flowchart LR
    A[Seeded Workload] --> B[Event Scheduler]
    B --> C[Request Arrival]
    C --> D[Routing Decision]
    D --> E[Queue or Service]
    E --> F[Completion Event]
    F --> B
```

Useful for:

- Large parameter sweeps.
- Controlled policy comparisons.
- Reproducible failure scenarios.
- Queueing analysis.
- Counterfactual replay.

The virtual-time engine reached approximately **2.53 million simulated
events per second** in its recorded benchmark.

[Virtual-time experiment](docs/StageArtifacts/Stage5.md)

### Real HTTP engine

The real execution engine uses Go's `net/http` implementation with
in-process network degradation.

It supports experiments involving real HTTP behavior, connection
reuse, concurrency, and timing variability.

| Property | Virtual time | Real HTTP |
|---|---|---|
| Execution clock | Simulated | Wall clock |
| Determinism | Seeded and repeatable | Subject to scheduling noise |
| HTTP execution | Simulated behavior | Real `net/http` execution |
| Policy comparison | Supported | Supported |
| Large experiment sweeps | Primary use case | More resource-intensive |
| Network conditions | Controlled model | In-process degradation |

The real engine is subject to operating-system scheduling and
wall-clock variation.

## Routing algorithms

FlashFlow implements six routing strategies, each representing a
different decision mechanism.

| Algorithm | Routing signal | Behavior |
|---|---|---|
| Round Robin | Rotation | Distributes requests sequentially |
| Weighted Round Robin | Static weights | Allocates requests according to configured proportions |
| Least Connections | Current in-flight requests | Selects a less-loaded target |
| EWMA | Smoothed historical latency | Prefers targets with lower estimated latency |
| Power of Two Choices | Two sampled targets | Compares two randomly selected candidates |
| Adaptive | Load, latency, cache, and cost | Combines multiple weighted decision signals |

### Adaptive routing

The Adaptive policy incorporates four scored signals.

```mermaid
flowchart LR
    A[Load] --> E[Weighted Scoring]
    B[Latency] --> E
    C[Cache Affinity] --> E
    D[Cost] --> E

    E --> F[Target Selection]
```

The scoring framework allows experiments with different routing
priorities and parameter configurations.

Controlled ablation experiments identified the load signal as an
important contributor to congestion resistance in the tested model.

Adaptive routing also produced poor tail-latency results in several
experiments. Its performance depends on workload and topology.

## Counterfactual replay

Comparing routing algorithms becomes difficult when every experiment
receives different traffic, failures, or initial conditions.

FlashFlow holds externally generated conditions constant while each
policy independently evolves its own internal state.

```mermaid
flowchart TD
    A[Shared Experiment Trace]

    A --> B[Round Robin]
    A --> C[EWMA]
    A --> D[Least Connections]
    A --> E[Adaptive]

    B --> F[Independent State A]
    C --> G[Independent State B]
    D --> H[Independent State C]
    E --> I[Independent State D]

    F --> J[Compare Outcomes]
    G --> J
    H --> J
    I --> J
```

| Held constant | Allowed to evolve independently |
|---|---|
| Request arrivals | Routing decisions |
| Traffic distribution | Queue depths |
| Failure schedule | Target utilization |
| Initial topology | Cache contents |
| Random seed | Observed response latency |

Full-trace identity and divergence tests verify that replayed
policies diverge only after their routing decisions differ.

This enables a direct comparison of how alternative routing decisions
change the outcome of the same experimental scenario.

## Failure diagnostics

FlashFlow reconstructs routing behavior from dispatch, completion,
and state-transition events.

The diagnostic engine currently recognizes four outcome classes.

| Classification | Interpretation |
|---|---|
| `ACUTE_COLLAPSE` | Concentrated overload and rapid backlog accumulation |
| `CHRONIC_COLLAPSE` | Persistent over-allocation and sustained queue pressure |
| `RECOVERY_LIMITED` | Recovery behavior dominates the observed outcome |
| `STABLE` | No classified collapse mechanism in the evaluated scenario |

### Example investigation

Generate a failure report for EWMA:

```bash
go run ./cmd/flashflow report --policy ewma
```

Example output, abridged from the documented experiment:

```text
FLASHFLOW FAILURE REPORT
---------------------------------------

Scenario
5 targets (15–75 ms)
Capacity = 1
FlashCrowd workload
8-second horizon

Policy
EWMA

Diagnostic classification
ACUTE_COLLAPSE

Peak queue                   95
Committed work               97

Primary mechanism
SMOOTHED-HISTORY LOCK-IN
```

The corresponding explanation reconstructs the routing decisions that
produced the backlog.

| Observation | Measured outcome |
|---|---|
| Most concentrated target | `edge-02` |
| Traffic concentration | 4.4× fair share |
| Capacity crossed | 2.488 s |
| Material traffic diversion | 2.698 s |
| Additional requests committed | 97 |
| Peak queue depth | 95 |

The policy continued assigning requests to a congested target while
its historical latency estimate adjusted.

By the time routing decisions changed, substantial work had already
accumulated.

### Counterfactual comparison

The same scenario produces different outcomes under alternative policies.

| Policy | Committed work | Classification |
|---|---:|---|
| EWMA | 97 | Acute collapse |
| Round Robin | 4 | Chronic collapse |
| Least Connections | 8 | Stable |

The comparison illustrates why a single backlog measurement cannot
fully describe every routing failure.

[Diagnostic methodology](docs/StageArtifacts/Stage17-DiagnosticTooling.md)

## Research findings

### 1. Routing failures have multiple mechanisms

The experiments identified two distinct patterns of congestion
under finite target capacity.

```mermaid
flowchart TD
    subgraph Acute[Acute Collapse]
        A[Traffic Concentration] --> B[Capacity Exceeded]
        B --> C[Delayed Traffic Diversion]
        C --> D[Committed Backlog]
        D --> E[High Tail Latency]
    end

    subgraph Chronic[Chronic Collapse]
        F[Structural Over-Allocation] --> G[Sustained Overload]
        G --> H[Persistent Queue Pressure]
        H --> I[High Tail Latency]
    end
```

| Property | Acute collapse | Chronic collapse |
|---|---|---|
| Primary behavior | Rapid traffic concentration | Sustained over-allocation |
| Queue dynamics | Rapid backlog accumulation | Persistent queue pressure |
| Useful diagnostic | Committed backlog | Time above capacity |
| Failure pattern | Delayed routing response | Continued allocation imbalance |

The experiments found that traffic concentration alone was
insufficient to explain all failures.

[Research synthesis](docs/StageArtifacts/Stage16-ResearchSynthesis.md)

### 2. Committed backlog helps explain acute collapse

Committed backlog measures work dispatched to a target between
the onset of congestion and a material reduction in the policy's
routing allocation.

```text
Capacity exceeded                 Traffic diverted
       │                                 │
       ▼                                 ▼
───────┼─────────────────────────────────┼────────► Time
       │                                 │
       └──── Additional committed work ──┘
```

In the tested topology-size experiments, committed backlog was the
strongest available retrospective severity measure for acute collapse.

The calculation depends on identifying the congestion episode that
contains the eventual peak queue depth.

Consequently, committed backlog is a post-experiment diagnostic.
It cannot be used directly as an online prediction signal in its
current form.

[Backlog experiments](docs/StageArtifacts/Stage15.md)

### 3. Finite capacity changes routing outcomes

The initial experiments used a flat latency model without queueing.

Under that model, routing traffic toward a historically fast target
carried little penalty for over-concentration.

Introducing finite target capacity changed the results substantially.

| Experiment | Finding |
|---|---|
| Flat model | Adaptive never won outright on raw mean latency in the eight-program sweep |
| Finite capacity, Capacity = 1 | EWMA mean latency reached about 4.7× Adaptive's (131.06 ms vs. 27.93 ms), and 8× its own flat-model figure |
| Confirmation | 12 independent seeds |
| Reported Cliff's delta | 1.000 |

The experiment demonstrates how modeling assumptions can alter
the apparent effectiveness of a routing strategy.

[Flat-model experiment](docs/StageArtifacts/Stage11.md) ·
[Finite-capacity experiment](docs/StageArtifacts/Stage12.md)

### 4. Mean latency can hide severe tail failures

The flagship experiment compared all six policies under a
heterogeneous FlashCrowd workload.

| Parameter | Configuration |
|---|---|
| Routing targets | 5 |
| Target latency range | 15–75 ms |
| Target capacity | 1 |
| Workload | FlashCrowd |
| Simulation horizon | 8 seconds |
| Independent seeds | 3 |
| Routing policies | 6 |

Despite competitive mean latency, Adaptive produced the worst p99
latency among the six policies in two of three seeds.

In the remaining seed, its p99 was within 0.3% of EWMA.
Adaptive never ranked in the safer half of policies by p99
across the three runs.

This finding motivated a deeper investigation into congestion
mechanisms and the relationship between routing decisions and
tail latency.

[Flagship experiment](docs/StageArtifacts/Stage16-FlagshipDemo.md)

### 5. A single utilization threshold does not generalize

An earlier experiment identified a routing transition around an
offered load ratio of approximately 0.89–0.97.

Subsequent experiments across different topology sizes invalidated
the idea that this threshold could explain all observed behavior.

At eight targets, EWMA lost outright to Round Robin in the
documented experiment.

The research subsequently focused on direct measurements of
congestion and committed work.

[Utilization analysis](docs/StageArtifacts/Stage13.md) ·
[Topology generalization](docs/StageArtifacts/Stage14.md)

## Performance

| Measurement | Recorded result | Evidence |
|---|---:|---|
| Virtual-time engine throughput | ~2.53M events/s | [Experiment](docs/StageArtifacts/Stage5.md) |
| HTTP keep-alive throughput improvement | 3.06× | [Experiment](docs/StageArtifacts/Stage2.md) |
| Keep-alive benchmark concurrency | 100 | [Experiment](docs/StageArtifacts/Stage2.md) |
| EWMA vs. Adaptive mean latency | ~4.7× at Capacity = 1 | [Experiment](docs/StageArtifacts/Stage12.md) |
| P2C and EWMA backlog separation | 8/8 vs. 0/8 seeds | [Experiment](docs/StageArtifacts/Stage15.md) |
| Topology sizes evaluated | 3, 5, 8 targets | [Experiment](docs/StageArtifacts/Stage14.md) |

The virtual-time throughput figure measures simulated events processed
per second. It should not be interpreted as HTTP requests per second
or production load-balancer capacity.

## CLI reference

### Generate a report

```bash
go run ./cmd/flashflow report --policy ewma
```

### Generate machine-readable output

```bash
go run ./cmd/flashflow report --policy ewma --json
```

### Explain a saved scenario

```bash
go run ./cmd/flashflow explain <report.json> --policy ewma
```

### Explore routing stress conditions

```bash
go run ./cmd/flashflow stress-map --policy least-connections
```

### Inspect command options

```bash
go run ./cmd/flashflow report --help
go run ./cmd/flashflow explain --help
go run ./cmd/flashflow stress-map --help
```

| Command | Purpose |
|---|---|
| `report` | Generate a routing failure report |
| `explain` | Reconstruct the mechanism behind a recorded result |
| `stress-map` | Explore routing behavior over a scenario grid |
| `--json` | Produce machine-readable output |

The stress-map grid is intended for exploratory analysis. Its results
are separate from the larger controlled research experiments.

## Reproducibility

FlashFlow records experimental configurations, random seeds,
measurement artifacts, and reproduction commands throughout its
research documentation.

### Validate the repository

```bash
go build ./...
go vet ./...
go test ./...
```

### Run the complete validation suite

```bash
./scripts/final-validation.sh
```

### Reproduce the flagship comparison

```bash
./scripts/reproduce-flagship.sh
```

The documented release validation used an isolated clean checkout.

| Validation | Recorded outcome |
|---|---|
| Repository build | Passed |
| Automated tests | Passed across 23 packages |
| Deterministic replay validation | Passed |
| Flagship reproduction | Identical output except timestamp |

Deterministic reproduction applies to the virtual-time engine under
matching machine, toolchain, configuration, and seed conditions.

Cross-hardware determinism is not guaranteed.

[Release audit](docs/StageArtifacts/Stage16.md) ·
[Public release audit](docs/PublicReleaseAudit.md)

## Technology stack

| Area | Technologies and techniques |
|---|---|
| Language | Go 1.23.3 |
| Networking | TCP, HTTP, Go `net/http` |
| Routing | Round Robin, WRR, Least Connections, EWMA, P2C, Adaptive |
| Simulation | Deterministic discrete-event simulation |
| Experimentation | Seeded workloads, fault injection, controlled replay |
| Queueing | Finite-capacity FIFO queues |
| Statistics | Percentiles, effect sizes, confidence intervals |
| Optimization | Parameter tuning and holdout validation |
| Diagnostics | Congestion reconstruction and mechanism classification |
| Interfaces | CLI, interactive dashboard, JSON reports |
| Continuous integration | GitHub Actions |

## Repository structure

```text
FlashFlow/
├── cmd/
│   ├── flashflow/          Diagnostic CLI
│   └── dashboard/          Interactive dashboard
│
├── internal/
│   ├── engine/             Experiment execution
│   ├── proxy/              Routing policies
│   ├── vtime/              Virtual-time simulation
│   ├── netsim/             Network degradation
│   ├── replay/             Counterfactual replay
│   ├── backlog/            Queue reconstruction
│   ├── statistics/         Statistical analysis
│   ├── tuning/             Parameter optimization
│   └── report/             Diagnostic reports
│
├── scripts/                Reproduction and validation
├── docs/
│   ├── images/             Dashboard screenshots
│   ├── StageArtifacts/     Experiments and research evidence
│   └── learning/           Technical learning material
│
├── .github/                Continuous integration
├── go.mod
├── SECURITY.md
└── LICENSE
```

## Research history

FlashFlow was developed across 17 documented stages, progressing
from network programming and HTTP proxying to controlled routing
experiments and failure diagnostics.

<details>
<summary><strong>Explore the research progression</strong></summary>

| Stage | Engineering or research focus |
|---|---|
| 1–10 | TCP, HTTP proxying, routing policies, caching, fault injection, simulation, replay, statistics, tuning, and dashboard |
| [11](docs/StageArtifacts/Stage11.md) | Adaptive routing under heterogeneous latency |
| [12](docs/StageArtifacts/Stage12.md) | Finite-capacity queueing and policy reversal |
| [13](docs/StageArtifacts/Stage13.md) | Offered load and routing behavior |
| [14](docs/StageArtifacts/Stage14.md) | Topology-size generalization |
| [15](docs/StageArtifacts/Stage15.md) | Committed backlog and congestion mechanisms |
| [16](docs/StageArtifacts/Stage16.md) | Evidence audit and release validation |
| [17](docs/StageArtifacts/Stage17-DiagnosticTooling.md) | CLI diagnostics and failure explanations |

The research history retains superseded hypotheses, corrections,
negative results, and experimental limitations.

</details>

## Scope and limitations

FlashFlow is a distributed routing experimentation framework.

- The finite-capacity model uses one FIFO queue per target.
- Real-world multi-resource scheduling is outside the current model.
- The diagnostic classifier uses heuristically calibrated thresholds.
- Committed backlog is a retrospective diagnostic.
- Cross-workload generalization remains imperfect.
- The cache-affinity latency mechanism remains unresolved.
- The real HTTP engine is subject to wall-clock timing variability.
- Some later experiment artifacts lack complete provenance manifests.
- The framework has not been evaluated against production traffic.

The diagnostic classifier's concentration and committed-work
thresholds were calibrated against previously observed experiment
outcomes. They require independent validation before being treated
as general system thresholds.

FlashFlow does not implement production traffic management,
packet-level simulation, reinforcement-learning-based routing,
Kubernetes orchestration, or OpenTelemetry integration.

[Scope and exclusions](docs/StageArtifacts/Stage16-ScopeFreeze.md)

## Documentation

| Resource | Description |
|---|---|
| [Flagship demonstration](docs/StageArtifacts/Stage16-FlagshipDemo.md) | End-to-end routing experiment |
| [Research synthesis](docs/StageArtifacts/Stage16-ResearchSynthesis.md) | Main findings and conclusions |
| [Evidence ledger](docs/StageArtifacts/Stage16-ClaimLedger.md) | Supported, limited, and retired claims |
| [Diagnostic tooling](docs/StageArtifacts/Stage17-DiagnosticTooling.md) | Classification, CLI, and calibration |
| [Experiment artifacts](docs/StageArtifacts/) | Complete engineering and research history |
| [Learning material](docs/learning/) | Supporting technical explanations |
| [Release audit](docs/PublicReleaseAudit.md) | Repository and experimental validation |
| [Scope](docs/StageArtifacts/Stage16-ScopeFreeze.md) | Evaluated alternatives and exclusions |

## Contributing

Contributions are welcome in simulation accuracy, routing strategies,
experimental validation, documentation, and diagnostic tooling.

For changes that affect experimental outcomes, include:

- Workload configuration.
- Random seeds.
- Reproduction commands.
- Before-and-after measurements.
- Relevant limitations and assumptions.

Run the following checks before submitting a pull request:

```bash
go vet ./...
go build ./...
go test ./...
```

## License

Distributed under the [MIT License](LICENSE).

Please report security concerns through the
[security policy](SECURITY.md).

---

<div align="center">

Built by [Ujjwal Jain](https://github.com/Ujjwaljain16)

[Dashboard](#dashboard) ·
[Research](docs/StageArtifacts/Stage16-ResearchSynthesis.md) ·
[Documentation](docs/StageArtifacts/)

</div>
