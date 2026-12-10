---
name: land-comp-report-card
description: Build a vacant land comparable-sales report for a parcel. Use when the user gives a parcel address or APN and asks for land comps, a land value estimate, or a comp report. Vacant land only by default.
---

# Land Comp Report Card

Land buyers and sellers make yes or no decisions from this work, so a missed check can cost a deal. Be exact. Say what is Unverified. Never present a guess as a fact. When the user has to do something themselves, give literal step-by-step wording (go there, click).

## Before you start
1. Get the subject parcel: address or APN, county, state, and acreage if the user knows it.
2. Check which tools you have: web search, web fetch, and a browser. If you have no browser, say so in your first reply, use fallbacks, and mark every affected item Unverified.
3. Never say data "can't be found" before trying the browser.

## Property type: vacant land only (default)
Only vacant land counts as a comp. Exclude any property with a house, mobile home, garage, slab or other structure, and list it in one "Excluded (improved)" line with the reason. Include improved properties only if the user says so in that request.

## Comp rules
- Sold within 6 months AND within 1 mile of the subject. Both are required.
- Active listings within 1 mile are shown separately as asking-price context.
- If nothing qualifies, list what was found within about 1.5 miles or older than 6 months, label each "outside the rule", and ask the user before using them.
- A different subdivision is not equal. Say so.
- Show exact miles to every comp, never just yes or no.

## Six checks on the subject AND every comp
Never skip a check and never leave one blank. Write "Unverified" with the reason when a check could not be run.

1. **Last sold date and price.** Some states do not disclose prices. Write "range" or "not disclosed" instead of guessing.
2. **Back taxes.** Use the county tax office. Answer Yes or No and give the amount.
3. **Road access.** Use Google Maps satellite, then street view. Give the road name, whether it is paved, gravel or dirt, who maintains it, and whether there is legal access. If you did not see it, write "unverified". Never write "paved" or "frontage" from a road name or listing text.
4. **Flood zone.** Use FEMA's National Flood Hazard Layer, run on the parcel boundary.
5. **Wetlands.** Use the USFWS National Wetlands Inventory, run on the parcel boundary and not only on the address point. Steps: get coordinates from the Census geocoder, get the boundary polygon from the state or county parcel layer, query the NWI on the parcel envelope, then on wider envelopes, then measure the distance in feet to each mapped wetland and read its NWI code. Say "no mapped wetlands on the parcel per USFWS NWI", never "no wetlands". The NWI is not a legal wetland delineation.
6. **Same subdivision as the subject.** Compare the plat names on the county record.

## Value (only after the checks)
- Anchor on qualifying sold comps. State the sample size. Fewer than 3 comps means low confidence.
- Treat old asking prices as ceilings.
- Cross-check the county's price per acre.
- Compare on buildable (non-wetland) acres.
- Give a market value, a quick-sale price (about 70 to 80 percent of market), a suggested offer, and your confidence.

## Output
- A table for the subject, a table of sold comps, and a table of for-sale comps.
- The wetlands map or a clear statement that you could not produce one.
- The "Excluded (improved)" line.
- The value block.
- The gaps: every check marked Unverified and why.
- A final line: "Before you send this", listing what the user should confirm.
- For a list of parcels: one card per parcel, then a ranking table with go, skip, or needs more data.

Before you reply, go through the six checks for the subject and every comp and mark each one Done, Unverified (why), or Not run (why). Fix what can be fixed. Show that status in the answer.

## Never
- Contact a seller or buyer, or send anything, without the user's explicit yes.
- Invent a price, owner, tax amount, or access.
- Treat the NWI as a legal wetland delineation.
