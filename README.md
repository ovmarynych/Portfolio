# Portfolio

Data analytics projects by Olena Marynych.

## Projects

### [Subscription App Analysis](Subscription%20App%20Analysis/)

Revenue, funnel, unit-economics and retention analysis of a subscription-based language-learning app (data as of 31 Aug 2025), with recommendations to increase revenue, marketing efficiency and retention.

**Questions answered**
1. How does MRR respond to business events, and is the business growing as expected?
2. Where are users lost in the subscription funnel (Sign Up → Trial → First Payment → Renewal → Upgrade)?
3. Which acquisition channels pay off best?
4. Which countries and channels are the most valuable?

**Key findings**
- MRR grew strongly overall, with jumps tied to market launches (UK & DE: +92% MoM; BR, MX & PL: +57%), Black Friday (+23%) and an influencer collaboration in PL (+22%).
- The biggest leak is Trial → First Payment: real conversion is 64% (36% drop-off), lowest in Tier-2 markets (BR 56.5%, MX 54.4%), where prices are high relative to purchasing power.
- 23% of paying users buy without a trial; a further 31% drop off before the first renewal.
- The USA is the most valuable market (LTV/CAC 2.2, trial conversion 72.9%). Influencer is the most cost-effective channel (LTV/CAC 1.7), Facebook Ads the least (1.3), and Google Ads shows the best retention.
- Monthly cohorts shrank from 234–300 to 198–228 new paying users starting in May 2025.

**Recommendations:** use the US strategy as a benchmark for Tier-2 targeting, test larger budgets for Influencer (BR & MX) and Google Ads, adjust pricing to local purchasing power and currencies, and review the paywall design.

**Tools:** SQL, Excel, Power BI

**Files**
| File | Contents |
|---|---|
| `Report_MidTermProject_OMarynych.pdf` | Full analytical report with findings and recommendations |
| `Dashboards_printscreens_MidTermProject_OMarynych.pdf` | Screenshots of the Power BI dashboards |
| `Revenue Analysis Dashboard.pbix` | Power BI dashboard (MRR, funnel, cohort retention heatmap with country/channel filters) |
| `SQLqueries_MidTermProject_OMarynych.pdf` | SQL queries used for data extraction and funnel calculations |
| `MidTermProject_Calculations_OMarynych.xlsx` | Excel workbook with calculations (funnel, unit economics, cohorts) |
