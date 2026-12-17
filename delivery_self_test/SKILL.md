# Test a delivery yourself before you report it done

## Reproduce the user's path

- Run the exact path the user will run, starting from the same entry point and the same state the user starts from.

- Test the changed behaviour itself, not only that the build compiles or the file exists.

- Run the test on the same kind of machine and screen size the user will use when that changes the result.

- Check that the delivered file exists, opens, and has the expected size or hash before you report it delivered.

- Repeat the test after every rebuild, since a new build can reintroduce the fault the last build fixed.

## Prove the fix and label the rest

- Report the test result with the path you ran, the outcome you saw, and the file or version you tested.

- Report a fix as fixed only when the reproduced path passed after the change.

- Label every finding you did not test as untested and say only that a code read suggests it, never that it is confirmed.

- Stop at a gate only the user can pass and hand over the exact steps that are theirs, instead of claiming the work complete.

## Use a test only the fix can pass

- Check whether the symptom you saw also happens without the fix before you call the fix proved.

- Pick a check that changes between the unfixed build and the fixed build, such as the hash of the patched file in its live location or a log line only the fix writes.

- Capture the hash, version, or log line before any step that replaces or deletes it, such as a mode switch, a redeploy, or a cleanup.

- Treat a symptom the unfixed build also shows as no evidence at all, and say plainly that the test could not tell the builds apart.

- Name the exact value you captured and where you captured it when you report the result, so a later check can compare the same value.

## Available connectors

- Search your agent's connector and skill catalogs for other connectors and related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector.

## Alternatives for better results

- Ask a second agent to run the same user path independently when the first test passes too easily or the fault is hard to reproduce.

- Keep a short checklist of the user paths for the current delivery and work through it in order on each rebuild.
