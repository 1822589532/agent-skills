# Operate files safely on remote hosts

## Confirm the target before you copy or write

- List the target directory on the remote host before you copy or write anything into it.

- Check existence separately from emptiness, since a missing directory and an empty directory can both report zero files.

- Create a missing target directory first and list it again to confirm it exists before you start the copy.

- Never start a copy when the target directory is missing, since the copy can treat the target as one file and overwrite each source file into it.

- List a directory the user names before you write test or mock files into it, and put mock files only in a test directory you created yourself.

## Delete only the paths you name

- Delete only full paths you name one by one in the command.

- Never run a recursive delete or cleanup across a shared tree.

- Move test files to a hold directory instead of deleting them when you need them out of the way.

- List the paths you plan to delete and read them back before you run the delete.

- Scan read only first and take a destructive step only after you have the explicit scope for it.

## Stop remote work on the remote host

- Stop a remote task by killing it on the remote host by its process id.

- Never assume killing your local connection stops the remote process.

- Verify the process id is gone on the remote host before you take the next step.

- Keep the remote process id in your notes from the moment the task starts so you can stop it later.

## Change plans only after the old task stops

- Stop the old task fully and confirm it has stopped before you dispatch a new plan.

- Name the old task and its process id when you report that it has stopped.

- Re-check the target state after a plan change before you run any copy or cleanup under the new plan.

## Available connectors

- Search your agent's connector and skill catalogs for other connectors and related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector.

## Alternatives for better results

- Copy to a staging directory first and move the files into place only after you verify the staged copy.

- Verify a large transfer by file count and a sampled hash before you report it complete.

- Prefer the launcher or tool native flow over a manual copy when one exists for the deployment.
