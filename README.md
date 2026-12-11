# fix_bugs_bench
Reproducible comparison of Fortytwo Engine DeepSeek V4.1 Flash 1017 and GPT-6.2 Astra on 50 custom coding-fix tasks, measuring verified completion rates and API cost per completed task. Includes tasks, tests, solutions, methodology, and cost records.

## Methodology

We compared Fortytwo Engine DeepSeek V4.1 Flash and GPT-6.2 Astra on the same 50 custom development-fix tasks.

The suite contains ten small Python application workflows, each with five distinct injected defects: checkout calculations, tenant permissions, inventory reservations, payment webhooks, pagination, booking intervals, download paths, CSV imports, dependency scheduling, and ticket filtering.

This is a custom application-logic study—not SWE-bench or 50 independent production applications. The downloadable archive also includes a native DeepSeek baseline.

### Matched conditions

Each task started with fresh repository files and conversation history. Models received the same specification, visible reproduction example, and repository tools.

- Maximum reasoning: Fortytwo `xhigh`, documented as equivalent to `max`; Astra `max`.
- Maximum 12 model decisions per task.
- Maximum 8,192 generated tokens per call and 16,384 per task, including reasoning.
- Cumulative input-token stopping threshold: 131,072 tokens.
- Identical file-reading, editing, testing, and completion tools.
- Candidate code executed in an isolated environment with network access blocked.

### Completion criteria

A task counted as completed only when:

1. Its implementation passed every protected functional check.
2. Inputs remained unchanged.
3. The model added a passing regression case different from the visible reproduction.

Protected checks were not exposed to the models. Before inference, all 50 correct reference implementations passed, and all 50 defective starting versions failed.

Failed tasks and retries remain included in the cost calculation. Saved responses were reused when resuming interrupted tasks; completed paid decisions were not regenerated.

Runtime parallelism changed during recovery from credit throttling and slow requests, so overall run speed is not a controlled comparison.

## Results

| Model | Completed | Cost per completed task |
|---|---:|---:|
| Fortytwo Engine DeepSeek V4.1 Flash | 45/50 | $0.01241 |
| GPT-6.2 Astra | 50/50 | $0.11631 |

All five Fortytwo failures reached the per-call generation limit. These results measure completion under the stated limits, not unrestricted ability to solve the bugs.

## Cost accounting and caveat

Cost per completed task is:

    Total counted model cost across all 50 tasks / verified completions

This includes unsuccessful tasks and retries, not just successful attempts.

### Fortytwo Engine

The counted subtotal is $0.55857346, calculated from returned usage using these standard prices:

- Ordinary input: $0.30 per million tokens.
- Cached input reads: $0.014 per million tokens.
- Output: $1.20 per million tokens.

Cached input is subtracted from ordinary input before applying its separate rate. Reasoning is included in output once.

One request timed out before returning usage information. Its possible charge is excluded from the subtotal and the table above. Consequently, $0.55857346 is not a fully reconciled account charge.

The archive preserves the unresolved billing entry and its conservative uncertainty bound. The README table uses the known-usage subtotal, rather than the midpoint of that interval.

### GPT-6.2 Astra

The $5.8155092 total is actual OpenRouter API cost, summed from `usage.cost` across 272 received task calls, with the provider pinned to OpenAI.

It includes cache-write charges and reasoning tokens. It does not represent the cost of the assistant conversation used to organize this study.

Separate API preflight costs are excluded from both comparison rows:

- Fortytwo: $0.0001851.
- Astra: $0.00104.

## Reproduction instructions

### Requirements

- Python 3.12 or later.
- Docker.
- Funded Fortytwo and OpenRouter API credentials.
- Access to the model IDs used in the study.

Download and extract the release ZIP, then open a terminal in the extracted directory.

### 1. Build and start the execution sandbox

    docker build -t fixbench-sandbox .

    docker run -d \
      --name appworld-native_deepseek \
      --network none \
      --read-only \
      --memory 512m \
      --pids-limit 64 \
      --tmpfs /tmp:rw,noexec,nosuid,size=64m,mode=1777 \
      fixbench-sandbox

The container name is required by the supplied grader; it does not select the model.

### 2. Validate the task controls

    python grader.py

All correct references should pass, and all defective starting implementations should fail.

### 3. Configure credentials

    export FORTYTWO_API_KEY="YOUR_FORTYTWO_KEY"
    export OPENROUTER_API_KEY="YOUR_OPENROUTER_KEY"

Do not commit credentials to the repository.

### 4. Check API access and run fresh inference

    python portable_run.py preflight
    python portable_run.py

The supplied runner includes all three original profiles: Fortytwo DeepSeek, native DeepSeek, and Astra. Fresh inference incurs API charges.

The dataset seed fixes task order, not provider sampling. Outputs, completion counts, availability, and costs may differ between runs.

## Included artifacts

- `manifest.json`: starting repositories and visible examples.
- `private/hidden.json`: protected cases and reference implementations, released after evaluation.
- `protocol.json`: original settings and frozen hashes.
- `recorded-results/`: original per-task results.
- `solutions/`: submitted files and task tool traces.
- `receipts/`: usage and cost records.
- `astra-cost-breakdown.json`: detailed Astra billing reconciliation.
- `audit.json`: integrity checks and outstanding billing caveat.
- `runtime-events.json`: recorded operational changes.
- `report.md`: detailed methodology and accounting.
- `run.py`: original scored runner.
- `portable_run.py`: equivalent runner using environment variables for credentials.

Credentials and raw private model reasoning are not included.
