# Priority-Based Pod Scheduling in Kubernetes

When a node runs out of CPU, Kubernetes does not evict Pods at random. This repo configures three PriorityClasses on a local 3-node kind cluster and runs three staged experiments against the real scheduler: normal placement across tiers, queue order when one slot frees up, and native preemption of low-priority Pods. A Flask dashboard reads live cluster state and the recorded evidence from each run.

Built with Yashwanth Reddy.

Recorded outcomes (from `results/kind/kind-kind/`, `outcome.json` per run):

- **Preemption (PASS, 2026-11-21):** with both workers saturated, two high-priority Pods were scheduled only after low-priority Pods were preempted on both workers; medium-priority Pods kept running; an equal-priority probe stayed Pending.
- **Scheduling order (PASS, 2026-11-23):** a low-priority Pod created first and a high-priority Pod with identical CPU requests both sat Pending; when one slot freed, the scheduler placed the high-priority Pod.
- **Placement (2026-11-21):** 12 Pods, 4 per tier, all Running across the two workers when capacity allowed.

![Dashboard](screenshots/dashboard_preview.png)

## How it works

```mermaid
flowchart LR
    B[Browser] --> F[Flask dashboard<br/>dashboard/app.py]
    F -->|kubectl -o json| API[Kubernetes API server]
    F -->|fixed script whitelist| PS[PowerShell scripts<br/>scripts/*.ps1]
    PS -->|kubectl apply| API
    API --> S[kube-scheduler]
    S --> W1[worker 1]
    S --> W2[worker 2]
    PS --> R[results/kind/&lt;context&gt;/&lt;experiment&gt;/&lt;run-id&gt;/<br/>outcome.json, events, snapshots]
    F --> R
```

- **PriorityClasses** (`configs/priority-classes.yaml`): high=100000, medium=50000, low=10000, all `preemptionPolicy: PreemptLowerPriority`, none is the global default. A second set (`configs/order-priority-classes.yaml`) uses the same values with `preemptionPolicy: Never` so the queue-order experiment measures scheduling preference without victim selection.
- **Experiments** (`experiments/`, `scripts/run-*.ps1`): Experiment 1 places 12 Pods (4 per tier) with different CPU/memory requests. The scheduling-order experiment blocks a worker's CPU, queues two identical-request Pods at different priorities, then frees one slot. Experiment 2 saturates both workers with medium+low Pods, checks an equal-priority probe stays Pending, then submits high-priority Pods and records which low Pods the scheduler preempts.
- **Evidence, not screenshots of claims:** each run writes `outcome.json` (PASS / INCONCLUSIVE / FAIL with the scheduler's own messages), event CSVs, admitted Pod YAML, and API snapshots under `results/kind/`. A PASS requires the scheduler events and final Pod states to agree; anything else is reported INCONCLUSIVE.
- **Dashboard** (`dashboard/app.py`): Flask app bound to 127.0.0.1. Reads nodes, Pods, PriorityClasses, and events via `kubectl -o json`, computes requested vs allocatable CPU per node, and triggers only the whitelisted experiment scripts. No arbitrary command execution.

## Setup

Requirements: Windows 11, Docker Desktop (WSL 2, Linux containers, built-in Kubernetes disabled), kind, kubectl, Python 3.10+, PowerShell.

```powershell
git clone https://github.com/yash-srivas/k8s-priority-scheduling.git
cd k8s-priority-scheduling

$env:PRIORITY_KUBECTL_CONTEXT = 'kind-kind'
$env:PRIORITY_KIND_CLUSTER = 'kind'

python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r .\requirements.txt
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\setup.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\check-environment.ps1
```

`setup.ps1` creates the kind cluster from `kind-config.yaml` (1 control-plane, 2 workers) if needed, then applies `configs/namespace.yaml` and `configs/priority-classes.yaml`. On a fresh machine with no existing cluster, clear `PRIORITY_KUBECTL_CONTEXT` first so setup creates the default cluster.

Run the dashboard:

```powershell
.\.venv\Scripts\python.exe .\dashboard\app.py
# open http://127.0.0.1:5000  (set $env:PORT to change)
```

Or run experiments from the terminal:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\run-experiment-1.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\run-scheduling-order.ps1 -Stage Auto
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\run-experiment-2.ps1 -Stage Prepare
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\run-experiment-2.ps1 -Stage Equal
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\run-experiment-2.ps1 -Stage Preempt
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\run-experiment-2.ps1 -Stage Compare
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\cleanup.ps1
```

## Tech stack

Kubernetes (kind) · kubectl · PowerShell · Python · Flask · BusyBox (workload Pods)

## Key design decisions

- **Native scheduler only.** No custom scheduler or plugin — the point is to observe and record what the built-in scheduler does with PriorityClasses, including its own event messages as evidence.
- **Separate order-test classes with `preemptionPolicy: Never`.** Queue preference and preemption are different mechanisms; mixing them in one experiment would make the result unreadable.
- **Capacity-calibrated requests.** Experiment scripts size Pod CPU requests against the worker's actual allocatable CPU (8000m in the recorded run) so "Pending due to Insufficient cpu" is genuine, not staged.
- **PASS requires evidence.** Verdicts come from scheduler events plus final Pod states, scoped to the run's Pod UIDs. Missing or ambiguous evidence is INCONCLUSIVE, not a pass.
- **Dashboard runs a fixed script whitelist** and binds to localhost; it reads the cluster, it does not accept arbitrary commands.

## Limitations

- Windows-only: orchestration is PowerShell (`scripts/*.ps1`, `run.bat`); the dashboard shells out to `powershell.exe`. No bash equivalents yet.
- Workload Pods are BusyBox `sleep` containers — they hold resource requests but do no real work, so this measures scheduling decisions, not application behaviour under load.
- kind nodes share one Docker Desktop VM, so node capacities overlap; numbers do not transfer to multi-machine clusters.
- Scheduling latency in the exported CSVs is second-resolution (all zeros) — not usable as a latency metric.
- No automated tests and no CI; verification is the recorded run evidence in `results/`.
- Top-level CSVs in `results/` are exports from earlier runs on differently-named clusters; the per-run folders under `results/kind/` are the primary evidence.

## More detail

- [Manual Demonstration](docs/manual-demonstration.md) — the same experiments step by step with kubectl
- [Project Explanation](PROJECT-EXPLANATION.md) — concepts and walkthrough
- [Requirement Traceability](docs/requirement-traceability.md) — requirement-by-requirement evidence map
