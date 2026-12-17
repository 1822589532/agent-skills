# Find which game archive copy actually loads

## Enumerate every copy before you edit

- Search for every same-name copy of the asset with the archive tool index or global search before you name a source.

- Treat a raw string scan of archive files as incomplete evidence when directory tables may be encrypted or compressed.

- List each copy with its archive path and the pack or folder that contains it.

- Export the asset from each plausible copy and record its size, entry count, dimensions, format, and mipmap levels.

- Assume copies with the same name can carry different specifications until the exported files prove otherwise.

## Prove which copy the game loads

- Determine the effective copy from the load order and from which packs are actually deployed in the live folder at launch.

- Check deployment presence on disk instead of treating a registration entry as proof that a pack loads.

- Treat an unchanged archive size or modification time as no proof that a write did or did not land, since padding can absorb a size change.

- Verify a write by re-exporting the asset from the archive and comparing its hash or content with what you wrote.

- Run a canary trial with an unmistakable marker in the smallest and safest candidate pack when the effective copy is still uncertain.

- Change one candidate at a time and name the visible result that would prove that candidate is the loaded copy.

## Edit only the proven copy

- Parse the actual header and system segment size from the exported original before any in-place rebuild, and never assume a standard offset.

- Check whether each entry is full frame or a strip with a content sub-rectangle before you place new content on its canvas.

- Verify that every untouched entry is byte-identical after a rebuild before you deliver the archive.

- Prefer one write to a small proven pack over repeated writes to a large shared package.

- Stop after the first failed trial, restore the clean baseline, and verify the game loads on that baseline before the next attempt.

- Treat results gathered on a possibly corrupted package as no evidence, and say so plainly instead of building the next diagnosis on them.

- Report the copies found, the evidence for the effective copy, and what only a live run can still prove.

## Available connectors

- Search your agent's connector and skill catalogs for other connectors and related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector.

## Alternatives for better results

- Read the existing asset adaptation skill when the task also changes the asset content, so design fidelity and internal validation stay covered.

- Ask a second agent to review the copy list and load order independently when the first search finds only one copy but an edit has no effect.
