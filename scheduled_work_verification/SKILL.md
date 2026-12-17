# Verify scheduled work

## Create with a verifiable schedule

- Record the interval, the trigger, the first run time, and the exact work the job will do before you call `cron.add`.

- Call `cron.add` with the schedule you recorded, and keep the returned job identifier for the verification step.

- Read the job back with `cron.list` or `cron.view` right after creation, and compare its schedule, trigger, and enabled state with the schedule you recorded.

- Fix a mismatch with `cron.update` or by removing and recreating the job, and read it back again before you tell the user the job is running.

- Treat a job with a manual trigger or no schedule as a single run only, and never describe it as recurring or continuous.

## Confirm a change or a stop

- Read the job back with `cron.list` or `cron.view` after every update, pause, or removal, and compare the listed state with the change you intended.

- Treat a job that still appears after a removal attempt as still present, and tell the user it was not removed instead of reporting a successful stop.

- Treat a failed `cron.view`, `cron.list`, `cron.stop`, or `cron.remove` call as an unverified state, and report what is unknown instead of assuming the intended change took effect.

- Report a job paused for a user only action as paused, name the action the user must take, and do not claim coverage continues while it is paused.

## Report only verified state

- Report the job identifier, the verified schedule, the trigger type, and the next run time when the listing provides one.

- Keep claimed state and verified state separate in your report, and name any part you could not verify.

- Correct a previous report in the same thread when verification shows the earlier claim was wrong, and state the corrected schedule or state plainly.

## Available connectors

- Search your agent's connector and skill catalogs for other connectors and related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector.

## Alternatives for better results

- Run one manual round first when the work is new, and enable recurrence only after that round shows the work and its output are correct.

- Match the recurrence interval to how fast the underlying data changes, so a job does not run far more often than its results can change.

- Merge overlapping jobs that watch the same source into a single job, so the user does not receive duplicate reports from two jobs doing the same work.
