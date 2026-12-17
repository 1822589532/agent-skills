# Check the decisive financial figure

This amendment corrects `financial_planning` when a verdict turns on a threshold, an average, a pending order, or a position share. The base skill still supplies the rest of the method.

## Name the figure that decides the answer

- Write out the rule metric before giving a verdict. Name what it includes, the period it covers, and the threshold it is compared with.

- Compare the threshold with that metric, not with a nearby snapshot. A current balance does not settle a test defined on an average over past months, and a holdings total does not settle a test defined on total relationship value.

- Give a conditional answer when the decisive figure is not yet in hand. Say which figure would settle it, where the user can read it, and what each side of the threshold would mean, instead of stating that a fee will or will not apply.

- Separate the current verdict from the trend. A passing average with a falling balance is exempt now and at risk later, and the advice for each part differs.

## Value pending orders on their own terms

- Value shares a pending buy order would add at the order price when the question is the position share at execution. Valuing them at the screenshot market price answers a different question and overstates the share when the order sits well below the market.

- State any rebound scenario separately with its own price. Keep the share at execution, the share after a price recovery, and the share today as three labelled numbers.

- Name the denominator every time. Say whether a share is of holdings only, of net assets including cash, or of total assets, and use the post-trade denominator that matches that definition.

- Model simultaneous pending orders together. Show the cash left after all of them fill, not after the one under discussion alone.

## Trace pending money and verify the product

- Establish the funding source before adding a pending subscription or purchase to an account total. Money debited inside the same account moves between holdings and cash and leaves the total unchanged, while money arriving from outside raises it.

- Present both branches when the source is unknown. Do not record a buffer as restored until the source is confirmed.

- Check what the product actually is before assigning it a role. Verify its holdings, risk level, and fees from the product record rather than the label the user uses for it, especially when the size of a loss does not fit the claimed type.

- Match the product to the job it is being asked to do. A volatile equity portfolio cannot hold a balance above a fee threshold the way cash can, however suitable it may be as a long term holding.

## Show the arithmetic

- Show the numerator, the denominator, the price used, and the date of each input beside any percentage or threshold verdict. A reader should be able to recompute the result from the message alone.

- Recompute the figure independently before sending when it drives a recommendation. Check that the inputs are from the same date and currency, or say where they are not.

- Correct a wrong figure in the open and update every file that carried it. State what the earlier number valued and why the new one differs.

## Available connectors

- Search your agent's connector and skill catalogs for other connectors and related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector.

## Alternatives for better results

- Ask for the account detail screen that shows the defined metric when a screenshot shows only the snapshot balance. One extra figure settles the verdict instead of a conditional answer.

- List pending order scenarios at the order price, at the current price, and after a recovery. The spread shows how much of the risk is price movement rather than position size.
