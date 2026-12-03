# Pebble & Pine — Board review and investment plan to 2032

My entry for **Round 1 of the Power BI Dataviz World Championships**. The brief: pick one hotel brand from the PillowKey group, review where it stands, and recommend how to invest a **$145M** budget through 2032, with at least one growth initiative.

I picked **Pebble & Pine**, a family-resort brand with 45 resorts across 3 regions, and built the report around one question the Board will ask: *is this the best plan, and why?*

![Cover](images/00-cover.png)

---

## The story in eight pages

| Page | What it answers |
|---|---|
| **Cover** | Where the brand stands in four numbers |
| **Summary** | The recommendation on one page: invest $51M in four projects, keep $94M for renovations |
| **Brand at a glance** | Revenue is up to $1,089M, but margin fell from 32.2% (2022) to 28.2% (2025) — lowest of the group's four brands |
| **Where profit leaks** | Costs, not demand: staff cost per room night, channel fees and a loss-making Q4 |
| **Guests** | Room-condition complaints are rising, and 16 resorts are due a renovation (~$281M) |
| **The 10 options** | The ten proposed projects ranked by long-run value, and the rule used to pick them |
| **Our plan** | When the money comes back (2033), the works timeline and the profit it adds (+$11M a year by 2032) |
| **Risks & trade-offs** | All 498 project mixes that fit the budget — none is both safer and more valuable than the plan |

![Summary](images/01-summary.png)

---

## The recommendation

- **Fund 4 of the 10 projects for $51M**: revenue management, kids club upgrades, Black Forest cabins and the Muskoka water park.
- **Keep $94M as a renovation reserve** for the resorts guests are already complaining about.
- **Expected result:** +$77M long-run value, +$11M extra profit a year by 2032, money back by 2033.
- **If demand is weak:** the plan still adds +$14M.

The rule: fund a project only if it beats the 8% cost of money **and** adds more value than it could lose if demand is weak.

---

## Pages

| | |
|---|---|
| ![Brand at a glance](images/02-brand-at-a-glance.png) | ![Where profit leaks](images/03-where-profit-leaks.png) |
| ![Guests](images/04-guests.png) | ![The 10 options](images/05-the-10-options.png) |
| ![Our plan](images/06-our-plan.png) | ![Risks & trade-offs](images/07-risks-and-trade-offs.png) |

---

## How it's built

- **Design:** graphite & teal palette, one font (Inter), page backgrounds designed in Figma, few visuals per page with detail on hover.
- **KPI cards:** HTML Content measures — one consistent card system across every page, with a hover panel for the detail.
- **Charts:** Deneb (Vega-Lite) for the cash path, works timeline, project ranking and the 498-mix scatter; native visuals elsewhere.
- **Investment engine:** DAX measures over the project cash-flow table — NPV to 2032 and long-run at 8%, payback year, Low / Expected / High demand cases, and a calculated table of every project mix that fits the budget.
- **Cover:** an animated background (GIF) behind the headline figures.

Built with the [Power BI Modeling MCP server](https://marketplace.visualstudio.com/items?itemName=analysis-services.powerbi-modeling-mcp).

---

## Open it

Download [`PebblePine_Board_Report.pbix`](PebblePine_Board_Report.pbix) and open it in Power BI Desktop. The HTML Content and Deneb visuals load from AppSource the first time.
