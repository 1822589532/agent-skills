# Third-party job application

## Verify the posting before you apply

- Open the listing in the live browser and confirm it is still accepting applications. Aggregator mirrors and cached posts can stay indexed long after a role closes.

- Prefer the employer's own careers page or the named recruiter's site over an aggregator's one click button when both exist, and record which route you used.

- Read the form's required fields, expected formats and screening questions before entering anything.

## Register and fill with confirmed facts

- Create site accounts only with credentials the user entered through the secure credential flow. Never reuse a password the user posted in chat and never invent one yourself.

- Ask the user for every fact the resume does not contain, such as salary figures, notice period, allowances and postal code. State the currency and unit for each number you collect.

- Fill exactly what the user confirmed and say plainly when you chose a default, such as a district the site's location field required.

## Report only what the site confirmed

- Treat an on-page success banner as a claim, not proof. Open the site's own applications or applied jobs list and confirm the submission appears there before telling the user it went through.

- When the site errors after submit, report the state as uncertain, name the error, and schedule a recheck. Never announce success to cover an uncertain outcome.

- When a non-interactive control blocks automation, such as a custom file upload button, hand off to the user once with the direct link and the exact remaining steps. Stop trying new workarounds once the block is clear.

## Hand off interactive challenges as a live session

- Allow at most three automated attempts when a CAPTCHA or hCaptcha blocks the submit step. Server-side rejection means the solver is defeated, and each new attempt can expire the challenge and reset your progress.

- Finish all automated attempts before you ask the user to step in. Never interleave the two, because a challenge that expires whenever the user opens the browser turns every handoff into a restart.

- Hand the block off as the live browser session with the form filled and the challenge visible, not a bare link, because a link loses the filled state. Tell the user the challenge is theirs to solve and you will take the session back to finish the submit.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for registration verification codes and application confirmation emails.

- Search your agent's connector and skill catalogs for other connectors and related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector.

## Websites

- Recruiting platforms and employer career pages for the posting at hand, reached through `browser.browse`. Carry the exact job URL, the applicant's confirmed details and the resume file into the browser task, and verify the outcome in the site's applications page rather than trusting a success banner or search snippet.

## Alternatives for better results

- Write to the employer or recruiter directly when the listing publishes a hiring contact. Most postings on large platforms do not, so this applies rarely.

- Hand the final steps to the user with a direct link when the site resists automation. One clean handoff beats repeated technical attempts that never land.