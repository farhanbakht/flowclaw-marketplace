# land-comps

Builds a vacant land comparable-sales report for a parcel.

It applies strict comp rules (vacant land only, sold within 6 months, within 1 mile) and runs six checks on the subject parcel and every comp: last sale, back taxes, road access, flood zone, wetlands, and same subdivision. Anything it could not verify is marked Unverified instead of guessed.

## Install

```
claude plugin marketplace add farhanbakht/flowclaw-marketplace
claude plugin install land-comps@farhanbakht-plugins
```

Or from inside Claude Code:

```
/plugin install land-comps --marketplace farhanbakht/flowclaw-marketplace
```

## Use

Start Claude Code and type:

```
/land-comps:land-comp-report-card 123 Example Rd, Sample County, FL
```

## Notes

- It works best when Claude can use a browser, because the road access, flood and wetlands checks need live maps.
- Wetlands results come from the USFWS National Wetlands Inventory. That is not a legal wetland delineation.
- It never contacts sellers or buyers on its own.

By Farhan Bakht, FlowClaw AI (https://flowclawai.com).
