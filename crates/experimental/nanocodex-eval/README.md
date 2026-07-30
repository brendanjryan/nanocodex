# nanocodex-eval

`nanocodex-eval` owns Nanocodex's VM-isolated benchmark lifecycle: task
loading, bounded scheduling, fresh attempts, canonical verification, resumable
jobs, typed events and outcomes, Harbor projection, aggregation, and matched
Codex comparison.

Every benchmark attempt runs tools and verification in a microVM. Native host
execution exists only inside focused crate tests. Harbor JSONL and ATIF are
output formats, not alternate runners.

## One task

```rust,no_run
use nanocodex_agent::{Nanocodex, OpenAi};
use nanocodex_eval::{Evaluator, Task, VmResources};

# async fn example() -> Result<(), Box<dyn std::error::Error>> {
let task = Task::load("tasks/write-greeting")?;
let resources = VmResources::builder("nanocodex", "runtime.ext4")
    .task(task.clone())
    .prepare()
    .await?;
let evaluator = Evaluator::builder(
    Nanocodex::builder(OpenAi::new(std::env::var("OPENAI_API_KEY")?)?),
    resources.backend().await?,
)
.output_directory(".nanocodex/evals")
.build()?;

let run = evaluator.task(task);
let mut events = run.events().subscribe();
let observer = tokio::spawn(async move {
    while let Some(event) = events.recv().await? {
        println!("{} {:?}", event.sequence, event.kind);
    }
    Ok::<_, nanocodex_eval::EvalEventStreamError>(())
});
let outcome = run.await?;
observer.await??;
println!("{:?}", outcome.outcome());
# Ok(())
# }
```

`EvalRun<T>` is independently awaitable and owns an optional event stream.
Every event carries a job ID, invocation ID, invocation-wide sequence, and—on
attempt events—typed attempt identity and ordering. Every invocation emits one
terminal event, including cancellation.

## Resumable sweep

Build a `Sweep`, then consume it exactly once with
`resume_incomplete(sweep)` or `fresh_run(sweep)`. The resulting evaluator is
bound to that manifest, so execution is simply `evaluator.sweep()` and cannot
accidentally receive a different workload.

See the compiled examples:

- `eval-task`: one VM attempt, independent events, and Harbor projection.
- `eval-sweep`: a resumable multi-agent sweep.
- `eval-differential`: matched Nanocodex-versus-Codex trials.

Set `NANOCODEX_BIN` and `NANOCODEX_VM_RUNTIME` when the default development
paths do not apply.

## Differential evaluation

Detailed comparison APIs live under `nanocodex_eval::differential`; detailed
VM APIs live under `nanocodex_eval::vm`. `DifferentialEvaluatorBuilder::prepare`
is async because it hashes and stages executables and loads retained memory
profiles before execution.

The scheduler is work-conserving across concurrency and memory limits. A task
larger than the memory target runs alone, differential arms release capacity
independently, image preparation overlaps across tasks, and draining stops new
admission while joining work already admitted.

### Execution topology

The unit of scheduling is a task lane. Different task lanes run in parallel,
up to the configured concurrency and measured host-memory limits. Coordinates
inside one lane run sequentially in profile and trial order. For a high-effort
`k=10` sweep whose profiles are code mode (CM) followed by code-mode-only
(CMO), the shape is:

```text
one host evaluator
│
├── task A lane ── prepare/reuse task image once
│   │
│   ├── CM1  ──┬── Nanocodex VM ──┐
│   │           └── stock Codex VM ├── atomic comparison.json
│   ├── CM2  ──┬── Nanocodex VM ──┤
│   │           └── stock Codex VM ┘
│   ├── ... sequentially through CM10
│   └── CMO1 ... CMO10 sequentially
│
├── task B lane ── same shape, running in parallel with task A
├── task C lane ── same shape, running in parallel when admitted
└── ...
```

The two arms of one coordinate run concurrently. Two coordinates for the same
task never overlap, so a task has at most one Nanocodex VM and one stock-Codex
VM live at once. This is a logical persistent lane, not a stateful persistent
guest: every arm gets a fresh writable overlay so filesystem or process state
cannot leak between benchmark trials.

### Disk and cache lifecycle

Prepared inputs are expensive and attempt mutations are disposable. Keep the
VM cache on durable storage and give each sweep its own output directory:

```text
NVMe
├── vm-cache/                         retained and shared across sweeps
│   ├── guest runtime
│   ├── content-addressed base images
│   ├── prepared task images
│   └── differential memory profiles
│
└── sweep-output/                     durable evidence for one exact manifest
    ├── differential-sweep.json
    ├── .differential-sweep.lock
    └── <task/profile/trial/id>/
        ├── progress.jsonl
        ├── nanocodex/.../*.upper.ext4  live writable overlay only
        ├── codex/.../*.upper.ext4      live writable overlay only
        ├── trajectories and verifier evidence
        └── comparison.json             atomic completion checkpoint
```

The immutable prepared image is reused; a writable `*.upper.ext4` contains only
one arm's changes. Normal completion, cancellation, and drop remove that
overlay. After a hard process or host failure, the next process acquires the
exclusive sweep lock and removes overlays from reportless interrupted
comparison directories before scheduling them again. Completed comparison
directories, diagnostic evidence, and shared cache entries are not removed.

### Exact resume behavior

`comparison.json` is the durable coordinate boundary and is published
atomically. Resume validates the sweep manifest, scans those checkpoints, and
filters the original ordered queue:

```text
before interruption
CM:  [1 ✓] [2 ✓] [3 ✓] [4 ✓] [5 ✓] [6 ✓] [7 interrupted] [8 pending] ... [10]
CMO: [1 pending] ......................................................... [10]

after restart
skip: CM1 ... CM6
run:  CM7 → CM8 → CM9 → CM10 → CMO1 → ... → CMO10
```

No VM checkpoint is restored. The interrupted coordinate starts in a fresh VM
from the reused prepared image; previously published coordinates do no model,
tool, VM, or verifier work again. A normal benchmark pass or failure is durable
evidence and is not retried merely because its score is zero. A missing report
is rerun at the same coordinate, a confirmed OOM retries that coordinate with
more memory, and retained infrastructure or runner failures use the configured
bounded replacement lineage.

Resume requires the same output directory and exact manifest identity: tasks
and their content digests, ordered profiles, trial count, model policy, and the
pinned Nanocodex and stock-Codex executables. Use a new output directory for a
different workload or binary build.

## CLI

```sh
nanocodex eval --suite /data/terminal-bench/tasks --trials 5
nanocodex eval diff \
  --suite /data/terminal-bench/tasks \
  --codex-bin /opt/codex/codex-x86_64-unknown-linux-musl
```

The CLI installs auth and observability, resolves reusable scheduling and VM
configuration, invokes this library, and renders results. Model execution,
scheduling, verification, persistence, and comparison remain library-owned.

Local retained state has one current schema. Resume requires an exact current
manifest; old run directories are not upgraded in place. Published Harbor
reading remains a separate interoperability boundary.

### StableBench v1

StableBench's checked-in tasks do not contain the pinned Tempo documentation
sidecar. The Tempo harness stages that immutable input immediately before a
run. To reproduce the suite revision introduced with StableBench v1, first
stage it from the Tempo evaluator checkout (the helper also fetches the docs
revision in `config/tempo-docs.lock.json`):

```sh
git -C /data/tempo-evals checkout 45d044ef
cd /data/tempo-evals
uv sync
uv run python - <<'PY'
from pathlib import Path
import shutil

from scripts.run_benchmark import docs_source, ensure_docs_bundle, stage_task_datasets

root = Path(".cache/nanocodex-stable-bench-v1")
shutil.rmtree(root, ignore_errors=True)
stage_task_datasets(root, ensure_docs_bundle(docs_source({})))
print((root / "tasks" / "tempo-v1").resolve())
PY
```

Use the printed directory as Nanoeval's suite. The Docs treatment gives both
arms the staged `docs.tempo.xyz` snapshot. The v1 GHCR images are amd64-only,
so run this revision on an x86_64 eval host:

```sh
nanocodex eval diff \
  --suite /data/tempo-evals/.cache/nanocodex-stable-bench-v1/tasks/tempo-v1 \
  --codex-bin /opt/codex/codex-x86_64-unknown-linux-musl \
  --stable-bench-v1 \
  --trials 5
```

On Apple Silicon, build the same image sources for Linux arm64 and publish
them through a loopback registry. Nanoeval resolves loopback HTTP registries,
so the images do not need to be published externally:

```sh
cd /data/tempo-evals
docker run -d --name nanoeval-registry -p 5100:5000 registry:2
docker build --platform linux/arm64 \
  --tag localhost:5100/stable-bench/agent:v1-arm64 \
  --file shared/global/docker/agent/Dockerfile .
docker build --platform linux/arm64 \
  --build-arg AGENT_IMAGE=localhost:5100/stable-bench/agent:v1-arm64 \
  --tag localhost:5100/stable-bench/verifier:v1-arm64 \
  --file shared/global/docker/verifier/Dockerfile .
docker push localhost:5100/stable-bench/agent:v1-arm64
docker push localhost:5100/stable-bench/verifier:v1-arm64
```

Rewrite only the generated task copies to those architecture-equivalent
images, leaving the checked-in benchmark and verifier untouched:

```sh
uv run python - <<'PY'
from pathlib import Path

suite = Path(".cache/nanocodex-stable-bench-v1/tasks/tempo-v1")
images = {
    "environment": "localhost:5100/stable-bench/agent:v1-arm64",
    "tests": "localhost:5100/stable-bench/verifier:v1-arm64",
}
for role, image in images.items():
    for dockerfile in suite.glob(f"*/{role}/Dockerfile"):
        lines = dockerfile.read_text().splitlines()
        index = next(i for i, line in enumerate(lines) if line.startswith("FROM "))
        lines[index] = f"FROM {image}"
        dockerfile.write_text("\n".join(lines) + "\n")
PY
```

The stock arm must also be a Linux arm64 Codex release, rather than the macOS
host executable. For example, extract the platform package for the release
being compared and pass its vendored ELF. Nanoeval also stages and hashes the
package's adjacent `codex-code-mode-host` when it is present:

```sh
mkdir -p /tmp/nanoeval-codex-linux-arm64
cd /tmp/nanoeval-codex-linux-arm64
npm pack '@openai/codex@0.146.0-linux-arm64'
tar -xzf openai-codex-0.146.0-linux-arm64.tgz
CODEX_BIN=$PWD/package/vendor/aarch64-unknown-linux-musl/bin/codex

cd /path/to/nanocodex
ulimit -n 10240
cargo run -p nanocodex-bin -- eval diff \
  --task /data/tempo-evals/.cache/nanocodex-stable-bench-v1/tasks/tempo-v1/transfer-with-memo \
  --codex-bin "$CODEX_BIN" \
  --stable-bench-v1 \
  --guest-memory-mb 4096 \
  --trials 1 \
  --concurrency 1 \
  --prepare-concurrency 1
```

Four GiB avoids the Node/npm heap pressure observed in this task's install and
typecheck cycle. Replace `--task` with `--suite` and raise the scheduler limits
for a complete sweep.

Add the exact Tempo MCP endpoint to both arms for the MCP treatment:

```sh
nanocodex eval diff \
  --suite /data/tempo-evals/.cache/nanocodex-stable-bench-v1/tasks/tempo-v1 \
  --codex-bin /opt/codex/codex-x86_64-unknown-linux-musl \
  --stable-bench-v1 \
  --stable-bench-mcp \
  --trials 5
```

Nanoeval runs the task-owned deterministic onchain verifier and records its
binary `correctness` reward. A fresh, tool-less Nanocodex session then grades
only the rubric-declared submission files and emits `quality`; failed
correctness skips the model judge and forces quality to zero. The task's
RewardKit/Anthropic quality judge is never invoked. The result retains the
complete verifier logs, the pre-verification ATIF trajectory, judge events,
raw judge output, and normalized named rewards for both arms.

Both agents default to `code_mode_only`. To run normal Code Mode on both arms,
select it explicitly:

```sh
nanocodex eval diff \
  --suite /data/terminal-bench-2.1/tasks \
  --codex-bin /opt/codex/codex-x86_64-unknown-linux-musl \
  --nanocodex-tool-mode code-mode \
  --codex-tool-mode code-mode
```

Mode lists pair positionally, with a singleton broadcast across the other
side. A two-treatment sweep therefore runs each of the four implementations
once per task and trial:

```sh
nanocodex eval diff \
  --suite /data/terminal-bench-2.1/tasks \
  --codex-bin /opt/codex/codex-x86_64-unknown-linux-musl \
  --nanocodex-tool-mode code-mode,code-mode-only \
  --codex-tool-mode code-mode,code-mode-only
```

Both commands use the same central CLI auth and model flags. Authentication
selection is, in order: `--api-key`, `--auth-file`, the default Codex auth
file, `OPENAI_API_KEY`, then the default auth-file path. Normal agent sessions
retain their standard defaults; eval defaults to medium thinking with web
search disabled unless the flags or a resumed invocation say otherwise.

The remaining command surface manages the same retained evidence:

```sh
nanocodex eval prepare --suite /data/terminal-bench-2.1/tasks
nanocodex eval task /data/terminal-bench-2.1/tasks/example --prompt
nanocodex eval inspect .nanocodex/evals/JOB --full
nanocodex eval compare .nanocodex/evals/JOB
nanocodex eval cleanup .nanocodex/evals/JOB --dry-run
nanocodex eval vm --help
```

`eval diff` writes interleaved live progress while both lanes execute and
retains the complete comparison, API exchanges, raw streams, derived ATIF,
verifier output, and final workspaces for offline reanalysis.

The ATIF summaries label their projection scope. Nanocodex lifecycle events
contain both the model-visible Code Mode call and its nested tools, while the
stock CLI stream exposes completed inner items. Those raw tool counts remain
available but are not treated as directly comparable. The API event-loop
comparison separately records the exact model-visible tool-call sequence for
both arms and uses that sequence for parity claims.
