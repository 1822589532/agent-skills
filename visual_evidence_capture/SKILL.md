# Verify rendered visual evidence before delivery

## Plan the capture before you promise files

- Decide which views, pages, shots, or layers the review needs and list them before you open the browser, launch the app, or assemble the document or video.

- Tell the user whether you will deliver real files or an in-session review before you start capturing.

- Pick the capture route that returned real files before and use it first.

- Send the capture and the review in one browser task when files do not persist, with the exact list of views and the exact checks for each view.

- Ask the reviewer to name each view it checked and each view it could not check.

## Inspect the actual render against the approved design

- Treat a passing build, an existing file, a present element, a zero count of broken references, a page count, duration, resolution, frame rate, file hash, readback match, and absence of a crash as proxy checks only, never as proof that the rendered result looks right or that a sequence is in order.

- Screenshot or render every page and every distinct state at the size and scaling the user will see, then compare each capture side by side with the approved mockup or agreed design.

- Check each capture for clipped or missing text, overlapping or obscured controls, misalignment, wrong icons, placeholder artwork, and defaults that still point at test paths or sample content.

- Check that promised progress, log, status, and time estimate elements are visible in the state where the user needs them, and that the estimate moves plausibly as work proceeds.

- Say plainly that the visual layout is unverified when you cannot render or screenshot the artifact, and hand over the exact views for the user to check instead of claiming it matches the design.

## Enumerate the whole surface and exercise its controls

- Treat a user screenshot as a sample of the surface rather than its full scope, and list every page, section, card, image, and control before you start fixing or verifying.

- Verify every listed image in the actual render, confirming it loaded, is not blank or a placeholder, and has a natural size at least as large as its display size so it is not upscaled into blur.

- Exercise the primary, cancel, and back controls in every phase where they appear, including loading, verification, and installation phases, because a control wired in one phase proves nothing about another phase.

- Report the denominator you checked, such as images verified out of images listed, and name every part of the surface you could not check.

- Count screenshot files against the view list, confirm each file exists and opens, and name any missing view plainly before you hand them over.

## Audit sequences, frames, and layered composites

- Render every page of a document assembled from screenshots or scans, read the printed page number or footer on each rendered page in order, and confirm the sequence has no gap, repeat, or disorder before delivery.

- Hash each rendered page and compare the hashes, then inspect near duplicates by eye, since a correct total can hide a repeated first page beside missing later pages.

- Check each assembled page at reading zoom for blur and for viewer toolbars, scroll bars, or overlays covering body text, and name any page that still carries such occlusion.

- Extract frames from generated or edited video at every shot and across each transition, then audit the frames against a written acceptance list for each shot, such as who or what appears, how many, and what action happens.

- Treat a generation prompt, a crop review claim, and a successful encode as no evidence about frame content, and keep the claim unverified until the extracted frames themselves pass the acceptance list.

- Compare a new version with the previous approved version side by side at matched pages, timestamps, or scenes for sharpness and quality before calling it improved, and keep the previous version restorable until the user accepts the new one.

- Render a composite with every dynamic layer switched on at final size, such as generated text over a base image, and check that the dynamic layer does not cover fixed branding, labels, or text that must stay visible.

- Reserve clear zones for dynamic content in the base artwork when the overlay position is known, and verify the reserved zone in the final render rather than in the base file alone.

- Report the sequence denominator you audited, such as pages or shots checked out of the total, the order and duplicate checks you ran, and every page, shot, or layer you could not inspect.

## Verify a mobile fix at phone size before you call it done

- Retest a phone layout or tap target fix at a phone viewport before you call it done.

- Repeat the exact interaction the user reported, such as tapping the button, instead of only checking the desktop view.

- Capture the phone size view as evidence and name the viewport you tested.

- Say plainly when you could not test at phone size, and leave the fix unconfirmed until the user checks it.

- Treat a repeat report as proof the first check missed the real cause, and name what the new check covers.

## Fall back without losing the review

- Give the user a short reshoot checklist with the exact views when no files can be saved.

- State plainly which items the reviewer could not confirm when screenshots never arrived.

- Do not promise files again until a route that saves them has been tested.

## Available connectors

- Search your agent's connector and skill catalogs for other connectors and related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector.

## Alternatives for better results

- Ask an external reviewer to work from the live public link when files cannot travel.

- Review the running artifact yourself first and send only the views that changed, while still enumerating the full surface behind them.

- Keep the view list short so a reshoot stays quick when a capture fails, without dropping states where controls change behaviour.
