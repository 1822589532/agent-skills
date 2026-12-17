# Run long batch work from a verified checkpoint ledger

## Set up the ledger before the first batch

- Count the full item set first and record the denominator, the item order, and a stable identifier or position for every item in a ledger file before touching the target.

- Check the target for its hard limits before starting, such as a maximum item count, a file size cap, or a rate limit, and split or trim the set up front when the denominator exceeds a limit.

- Choose a batch size small enough that one batch finishes and saves well inside a single run, and shrink it when the target slows down instead of pushing larger batches through.

- Record the starting state of the target, including how many items it already holds, so later counts can be reconciled against a known baseline.

## Verify and checkpoint every batch

- Save or commit after every batch, then re-read the target and confirm the saved count rose by exactly the batch size before starting the next batch.

- Mark a batch done in the ledger only after that re-read confirms it, and record the verified position, the saved count, and the time.

- Treat an unconfirmed batch as not done even when the interface looked successful, because unsaved ranges surface later as silent gaps.

- Check for duplicates and missing ranges whenever the saved count and the ledger disagree, and repair the exact range before continuing past it.

## Resume without waiting to be chased

- Resume from the last verified ledger position after any stall, timeout, or interrupted run, and re-verify the saved count first so the resume point rests on the target state rather than memory.

- Keep working through batches until the ledger denominator is reached or a real blocker needs the user, instead of stopping after one batch and waiting for a prompt to continue.

- Report progress from the ledger at natural checkpoints with the verified count over the denominator, the current rate, and any range still unverified.

- Name the exact blocker and the verified position when you must stop, so the user can see what is saved and what remains without asking.

## Finish with a full reconciliation

- Reconcile the final saved count against the ledger denominator and account for every item as saved, skipped with a reason, or failed with a reason.

- Spot check the first, middle, and last ranges in the target itself, since a correct total can still hide a duplicated range beside a missing one.

- Report completion only with the reconciled counts, and label any range you could not re-read as unverified rather than done.

## Available connectors

- Search your agent's connector and skill catalogs for other connectors and related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector.

## Alternatives for better results

- Prefer a bulk import, an API, or a file based route over item by item browser work when the target offers one, and keep the same ledger and reconciliation around it.

- Run a small pilot batch first when the target behaviour is unknown, and size the real batches from the pilot timing and save behaviour.
