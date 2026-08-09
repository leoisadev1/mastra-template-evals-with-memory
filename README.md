# Mastra Evals With Memory

This template shows three ways to run Mastra evals against an agent that has memory turned on, including observational memory in `thread` scope. All three scripts use Mastra evals primitives (`runEvals`, `createScorer`, `Dataset.startExperiment`). A deterministic mock model answers every call, so no API key is needed and runs are reproducible. Each script writes to a fresh temporary LibSQL database and cleans up after itself. This is a run-once demo: it runs the three scripts, prints the eval results, and exits.

## Deploy on Railway

1. Create a new Railway project from this repository.
2. Deploy. Railway installs dependencies and runs `pnpm ex:all` as the start command.
3. Open the deploy logs to see the eval results from all three scripts.
4. The process exits when the scripts finish. `restartPolicyType` is `NEVER`, so Railway does not restart it.
5. To run the evals again, redeploy the service.

No volume is needed. The scripts use temporary databases that live only for the run.

## Services

- **evals-with-memory** — run-once Node process that executes the three eval scripts and exits.

## Environment variables

| Name | Required | Description |
| ---- | -------- | ----------- |
| —    | —        | None. The mock model needs no API key, and storage is temporary. |

## Local development

```bash
pnpm install
cp .env.example .env
pnpm ex:all
```

Run one approach at a time:

```bash
pnpm ex:runeval-global    # runEvals with one shared thread for all items
pnpm ex:runeval-per-item  # runEvals looped, one thread per item
pnpm ex:dataset           # dataset.startExperiment with an inline task
```

## The three approaches

1. **`runEvals` with global `targetOptions.memory`** (`src/runeval-global.ts`). Pass `targetOptions: { memory: { thread, resource } }` once. Every data item runs against that thread. Use this when you want a single multi-turn conversation across items.
2. **`runEvals` once per item** (`src/runeval-per-item.ts`). `runEvals` does not support per-item agent options. Loop over the items, call `runEvals` once per item with its own `targetOptions.memory`, then aggregate the scores yourself.
3. **`dataset.startExperiment` with an inline task** (`src/dataset.ts`). The experiment runner does not pass memory options to the agent. Store `{ threadId, resourceId }` in each item's `metadata` and call `agent.generate(input, { memory: { ... } })` from an inline `task`.

## Notes

- Thread scope requires the thread to exist before observational memory reads it. Each script pre-creates threads with `memory.createThread(...)`.
- There is no HTTP server in this template. The output goes to the logs.
