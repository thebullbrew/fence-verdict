# The Fence Verdict

![App preview](assets/preview.png)

![Vintage banner](assets/banner.jpg)

**Live:** https://thebullbrew.github.io/fence-verdict/
**Repo:** https://github.com/thebullbrew/fence-verdict

## What it does

A fence-repair judge for homeowners and landlords. Four roads are priced honestly in present value over your hold: **repair & hold** (including a replacement in the year the repair dies, if your hold outlives it), **replace it** (install + removal, minus the neighbour's share and a resale credit scaled by the life left at sale), **remove it** (removal only — then every month of privacy and pet containment you gave up is charged back), and **patch & pray** (cheapest on paper, priced with expected incident costs).

Seals: REPAIR IT / REPLACE IT / TAKE IT DOWN / PATCH & PRAY / CLOSE CALL — plus two overrides: **VERIFY THE SPLIT** when a neighbour share is entered but not yet agreed (an unagreed 50% counts as $0, as it should), and **REPLACEMENT IN INSTALMENTS** when more than half the fence is rotten and "repair" wins on paper. Includes a break-even replace-quote solver ($/ft where replacing beats repairing), a replace-quote sensitivity table, four presets (The Grandmother House, Rental Turnover, Privacy for the Dogs, Chain-Link Cheap), saveable cases, and a copyable summary.

## The method

- Repair NPV = quote now (net of agreed neighbour share) + upkeep; if the hold outlives the repair, add a discounted replacement at that year, its remaining upkeep, minus resale credit for the life left in that second fence at sale.
- Replace NPV = (install + removal) net of the agreed neighbour share + upkeep − resale credit (recovery % × install cost × life left ÷ total life), discounted.
- Remove NPV = removal + the present value of your monthly privacy/pet value over the whole hold.
- Patch NPV = DIY cost + higher upkeep + expected yearly incident cost + half the privacy value (a failing fence only half-contains).

## Design

Dark old-money aesthetic, variation 7 — Hunter's Lodge: deep hunter-green ground `#0E1A11`, lodge panels `#16241A`, ivory text, antique gold `#B49A5B`, leather-brown `#8A5A33` stitched dashed borders and ◆ ornaments, heavy serif display type.

## How to run

Open `docs/index.html` in any browser, or serve `docs/` from any static host. Installable as a PWA; works offline after first load. No backend, no accounts, no data leaves your device — saved cases live in localStorage.

*Estimates only, not contractor or legal advice. Fence-line and cost-share rules vary by state and town.*
