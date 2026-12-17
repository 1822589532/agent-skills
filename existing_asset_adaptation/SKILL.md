# Adapt an existing asset without breaking it

## Keep the original as the design baseline

- Treat the original asset as the design to preserve when the user asks you to adapt, port, or update it.

- Change only the elements compatibility or the request requires, such as a code, a size, or a format conversion.

- Redesign the look only when the user explicitly asks for a new design.

- Show the adapted asset beside the original in its real context before you call it finished, so drift from the original is visible.

## Validate the inside against the current baseline

- Compare the candidate asset with the current working version entry by entry before you recommend installing it.

- Check the internal structure that decides compatibility, such as entry inventory, dimensions, compression format, mipmap levels, and type or version markers.

- Treat a matching header, magic value, or file size as no proof of compatibility on its own.

- Name every internal difference you find and say whether it matches the current baseline or needs conversion.

- Convert the original content to the current specification instead of substituting newly drawn content when the original can be carried over.

## Install as a controlled trial

- Back up the working asset and record its hash before you replace it.

- Change one asset at a time so a failure points at one cause.

- Restore the backup and verify the hash when a trial fails, before you try the next candidate.

- Refuse to attribute a result when a restore, a reboot, and a relaunch all changed together, and rerun the trial with one change if the cause matters.

- Report which checks passed, which differences remain, and what only a live run can prove.

## Available connectors

- Search your agent's connector and skill catalogs for other connectors and related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector.

## Alternatives for better results

- Ask a second agent to diff the candidate against the current baseline independently when the format is unfamiliar or the first diff looks too clean.

- Keep the conversion settings that produced a working asset with the delivery, so the next version starts from a proven recipe.
