# Guard dlclist counts and registrations

## Count every entry once and case-insensitively

- Count dlclist entries with a case-insensitive comparison, since the same name in different cases is one entry.

- Count the file again from disk after every write and compare the new total with the old total plus the entries you intended to add.

- Pass every entry to add or remove as an explicit argument, and never rely on a default that can add entries you did not name.

- Read back each added entry by name after the write and confirm it is present in the file.

- Stop and recheck the arithmetic when the count moves by more than the entries you named.

## Check the pack on disk before you register it

- Confirm the pack directory exists and its dlc.rpf file is present before you add its registration.

- Treat an empty directory as not deployed, since registration alone cannot put a missing pack into the game.

- Keep a backup of dlclist and update.rpf before you write, and record the backup path and hash.

- Verify the backup exists and reads back before you change the live file.

- Re-export the list after the change and confirm the total and the named entries match what you intended.

## Available connectors

- Search your agent's connector and skill catalogs for other connectors and related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector.

## Alternatives for better results

- Test a small dlclist change on a copy first when the live list is large and a wrong total is hard to undo.

- Keep a snapshot of the known good total beside the backup so the next change starts from a verified number.
