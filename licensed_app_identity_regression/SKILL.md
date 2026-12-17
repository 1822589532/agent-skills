# Check licensed app identity and license states

## Carry the predecessor invariants across

- List every identity and license failure the predecessor product already hit before writing the new app, and turn each one into a named regression check for the new app.

- Check which hardware value the device code actually reads in code, and reject unstable sources such as the first enabled network adapter address, the host name, or the user name as the primary identity.

- Prefer a stable hardware identifier such as the motherboard SMBIOS UUID, and keep a documented fallback chain for machines where that value is missing.

- Test placeholder and default UUID values explicitly, since many machines share them and a weak check can bind different computers to one identity.

- Send only a hash of the device identity to the server, and keep card codes, passwords, and tokens out of logs, files, and reports.

## Separate every license state

- Read the actual fields the backend returns and confirm the client parses each one, rather than assuming a successful login means the account is licensed.

- Exercise authorized, unauthorized, device mismatch, wrong product, and network failure as five distinct states, and confirm each shows its own message and next step.

- Treat a network or server error as unknown state, never as unauthorized, so a transient failure cannot lock out a paying user.

- Verify product isolation both ways when products share an account system, so a license for one product neither grants nor blocks the other.

## Test migration before users hit it

- Simulate a user bound under the old identity scheme and confirm the server migrates the binding when the old value matches, without a manual unbind.

- Simulate a genuine machine change where neither old nor new identity matches, and confirm the binding still blocks it.

- Change the network connection during testing and confirm the device identity stays identical, since network changes are the classic false mismatch trigger.

- Report which checks ran on a real machine and which only ran as unit tests, and label the undeployed or unverified remainder plainly.

## Available connectors

- Search your agent's connector and skill catalogs for other connectors and related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector.

## Alternatives for better results

- Add a deterministic deep link or test argument for each license state so screenshots and automated checks can reach every state without fragile coordinate clicks.

- Keep the identity and state checks as a runnable self test suite beside the app so every rebuild reruns them before delivery.
