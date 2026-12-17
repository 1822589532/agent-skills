# Change game assets and archives safely

## Find the copy that actually loads

- Search for every same-name copy of the asset with the archive tool index or global search before you name a source.

- Treat a raw string scan of archive files as incomplete evidence when directory tables may be encrypted or compressed.

- List each copy with its archive path and the pack or folder that contains it.

- Export the asset from each plausible copy and record its size, entry count, dimensions, format, and mipmap levels.

- Assume copies with the same name can carry different specifications until the exported files prove otherwise.

- Determine the effective copy from the load order and from which packs are actually deployed in the live folder at launch.

- Check deployment presence on disk instead of treating a registration entry as proof that a pack loads.

- Treat an unchanged archive size or modification time as no proof that a write did or did not land, since padding can absorb a size change.

- Verify a write by re-exporting the asset from the archive and comparing its hash or content with what you wrote.

- Run a canary trial with an unmistakable marker in the smallest and safest candidate pack when the effective copy is still uncertain.

- Change one candidate at a time and name the visible result that would prove that candidate is the loaded copy.

## Adapt the original and validate its inside

- Treat the original asset as the design to preserve when the user asks you to adapt, port, or update it.

- Change only the elements compatibility or the request requires, such as a code, a size, or a format conversion.

- Redesign the look only when the user explicitly asks for a new design.

- Show the adapted asset beside the original in its real context before you call it finished, so drift from the original is visible.

- Compare the candidate asset with the current working version entry by entry before you recommend installing it.

- Check the internal structure that decides compatibility, such as entry inventory, dimensions, compression format, mipmap levels, and type or version markers.

- Treat a matching header, magic value, or file size as no proof of compatibility on its own.

- Name every internal difference you find and say whether it matches the current baseline or needs conversion.

- Convert the original content to the current specification instead of substituting newly drawn content when the original can be carried over.

## Guard dlclist counts and registrations

- Count dlclist entries with a case-insensitive comparison, since the same name in different cases is one entry.

- Count the file again from disk after every write and compare the new total with the old total plus the entries you intended to add.

- Pass every entry to add or remove as an explicit argument, and never rely on a default that can add entries you did not name.

- Read back each added entry by name after the write and confirm it is present in the file.

- Stop and recheck the arithmetic when the count moves by more than the entries you named.

- Confirm the pack directory exists and its dlc.rpf file is present before you add its registration.

- Treat an empty directory as not deployed, since registration alone cannot put a missing pack into the game.

- Keep a backup of dlclist and update.rpf before you write, and record the backup path and hash.

- Verify the backup exists and reads back before you change the live file.

## Edit and trial one change at a time

- Back up the working asset or archive and record its hash before you replace or edit it.

- Parse the actual header and system segment size from the exported original before any in-place rebuild, and never assume a standard offset.

- Check whether each entry is full frame or a strip with a content sub-rectangle before you place new content on its canvas.

- Verify that every untouched entry is byte-identical after a rebuild before you deliver the archive.

- Prefer one write to a small proven pack over repeated writes to a large shared package.

- Change one asset at a time so a failure points at one cause.

- Stop after the first failed trial, restore the backup, verify its hash, and verify the game loads on that clean baseline before the next attempt.

- Treat results gathered on a possibly corrupted package as no evidence, and say so plainly instead of building the next diagnosis on them.

- Refuse to attribute a result when a restore, a reboot, and a relaunch all changed together, and rerun the trial with one change if the cause matters.

- Report the copies found, the evidence for the effective copy, the checks that passed, the differences that remain, and what only a live run can still prove.

## Rule out overlays outside the archive

- Stop iterating archive copies when a write is verified by re-export and hash yet the visible result does not change, since something outside the archive may be drawing over it.

- Inventory the game root and plugin folders for addon, ASI, DLL, and shader replacement packs before the next archive write, and list which of them can touch the surface you are changing.

- Treat a visible element as possibly procedural rather than a texture when no archive copy explains it, since a replacement shader can detect a target texture and draw its own mark over it.

- Isolate one candidate pack at a time by a reversible rename, relaunch, and screenshot the same scene, then restore it before testing the next candidate.

- Name the side effect of each isolation, since disabling a whole pack also disables everything else it provides and that state is a diagnosis, not a fix.

- Keep the original pack backed up with its hash recorded before you patch any binary inside it, and keep the rollback path explicit.

- Recompute any embedded header hash or checksum the format carries after a binary patch, and treat a black or empty result as a sign to check that hash before changing the patch itself.

- Verify the patched pack in a live launch with a screenshot of the target surface and a check that the rest of the scene still renders, and label any mode or scene you did not test as unverified.

## Prove audio is heard in the target player

- Compare the replacement with the original asset that occupied the slot before you encode, including container generation, audio codec, track flags, sample rate, and channel layout, since a matching extension can still carry a codec generation the player ignores.

- Treat a present audio track, a non-silent waveform, loudness figures, a matching hash, a readback match, screenshots, and absence of a crash as proxy checks only, never as proof the target player outputs the sound.

- Capture the actual output during a live launch, through loopback recording or the process audio session level, and analyse it in time segments against the expected start, fade, handoff, and end.

- Prove the capture route itself first with a known audible baseline, such as the original asset restored in the same slot, so a silent capture can be told apart from a broken recorder.

- Treat an empty or zero-byte capture as failed verification rather than a pass, and keep the result labelled unverified until a working capture or the user hearing it in place settles it.

- Check the neighbouring sound the new audio must hand off to, and report any silent gap, overlap, or double playback by segment instead of claiming a clean handoff from file timings alone.

- Stop re-encoding into the same container when the slot ignores that codec generation, and switch to the native format or a sidecar player only with its start delay, volume, skip, pause, and focus behaviour named as verified or unverified.

- Re-capture after any later change to delay, volume, or track content, since the verified capture belongs to the exact settings that produced it.

## Available connectors

- Search your agent's connector and skill catalogs for other connectors and related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector.

## Alternatives for better results

- Ask a second agent to review the copy list and load order independently when the first search finds only one copy but an edit has no effect.

- Ask a second agent to diff the candidate against the current baseline independently when the format is unfamiliar or the first diff looks too clean.

- Test a small dlclist change on a copy first when the live list is large and a wrong total is hard to undo.

- Keep a snapshot of the known good dlclist total beside the backup so the next change starts from a verified number.

- Keep the conversion settings that produced a working asset with the delivery, so the next version starts from a proven recipe.
