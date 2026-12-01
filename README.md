# Sales Data Analysis — Power BI Dashboard

An interactive Power BI report analysing a year of sales across product categories, sales channels, promotions and Nigeria's geopolitical zones.

![Sales Data Analysis dashboard](Sales_Analysis_Dasboard.png)

## Business questions
- Which products and channels generate the most profit?
- How much profit comes from promotions versus regular sales, and which promotions perform best?
- How does revenue move through the year?
- Which zones are the strongest and weakest performers?

## Dataset
- Sales transactions with product category, channel, promotion, zone, date, units, revenue and profit
- Source: practice sales dataset (not included in this repository)

## Dashboard features
| Element | Purpose |
|---|---|
| KPI cards | Total Profit, Total Revenue, Units Sold |
| Profit by Product Category | Ranks the six product categories by profit |
| Profit by Channel | Share of profit from Store, Online, Reseller and Mobile Outlet |
| Profit by Promotion | Regular sales vs. 10 promotions, sorted by profit |
| Monthly Revenue | Revenue trend January–December |
| Zonal Profit | Profit across the six geopolitical zones and the FCT |

**Interactivity:** Month, Product Category and Channel slicers filter every visual on the page.

## Key findings
- **$56.3M revenue, $32.4M profit, 251K units sold**, a profit margin of about **57.5%**.
- **Computers ($12.48M) and Cameras & Camcorders ($10.38M)** produce about **70% of total profit**. Music/Movies/Audio Books ($0.65M) and Audio ($0.59M) contribute very little.
- **Stores drive 57% of profit ($19M)**, followed by Online (21%), Reseller (13%) and Mobile Outlet (9%).
- **Promotions account for about two-thirds of profit.** Regular sales bring in $10.6M. **Ramadan is the strongest promotion at $4.9M**, and Summer is the weakest at $1.0M.
- **Revenue is lowest in February ($3.53M) and peaks in October–November (~$5.4M)**, then falls back to $4.19M in December.
- **North West is the most profitable zone ($6.3M).** The three northern zones together produce just over half of total profit. The FCT is lowest at $0.9M.

## Tools & skills
- Power BI Desktop
- Power Query (data cleaning and transformation)
- DAX measures
- Report design: KPI cards, slicers, data labels, sorted bar charts

## Next steps
- Add a Profit Margin % KPI card
- Compare promotions by profit per day, since campaigns run for different lengths
- Compare zones by profit per store or per state, for a like-for-like view of the FCT
- Investigate the December revenue drop

## Files
- `Sales_Analysis_Dasboard.png` — dashboard screenshot

The Power BI file and dataset aren't included in this repository for data-privacy reasons. They're available on request.
