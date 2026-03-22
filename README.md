# Mobile Money & Financial Inclusion in Ghana (2011–2021)
**By Eyram Banson**

---

## Project Overview
This project looks at how financial inclusion has changed in Ghana over the past decade, using data from the World Bank Global Findex survey. The central question is simple: has mobile money actually made a difference in getting more Ghanaians access to financial services?

The short answer is yes. But the full story is more interesting than that.

---

## Data Source
- **Source:** World Bank Global Findex Database 2025
- **Link:** https://databank.worldbank.org/source/global-findex-database
- **Period:** 2011, 2014, 2017, 2021 (2022 excluded as no Ghana data was available)
- **Coverage:** 162 countries, with focused analysis on Ghana, West Africa and Sub-Saharan Africa
- **Key metrics:** Account ownership, mobile money adoption, bank account ownership, savings behaviour

---

## Tools Used
- Python 3
- Pandas for data cleaning and analysis
- Matplotlib and Seaborn for static charts
- Plotly for the interactive global map
- Google Colab as the development environment

---

## Key Findings

### 1. Ghana's Mobile Money Growth is Extraordinary
| Year | Account Ownership | Mobile Money | Bank Account | Saved Money |
|------|------------------|--------------|--------------|-------------|
| 2011 | 29.4%            | N/A          | 29.4%        | N/A         |
| 2014 | 40.5%            | 13.0%        | 34.6%        | 55.3%       |
| 2017 | 57.7%            | 38.9%        | 42.3%        | 50.2%       |
| 2021 | 68.2%            | 59.7%        | 39.2%        | 68.6%       |

Total account ownership nearly tripled from 29% to 68% in just 10 years. Mobile money went from virtually nothing in 2011 to reaching 60% of Ghanaian adults by 2021. That kind of growth in financial access is rare anywhere in the world.

### 2. Mobile Money is Replacing Traditional Banking
Bank account ownership peaked at 42% in 2017 and fell to 39% by 2021, even as mobile money surged. For many Ghanaians, mobile money is not a supplement to their bank account. It has become the replacement.

The 2017 to 2018 banking crisis, during which several Ghanaian banks collapsed, accelerated this shift and likely explains the dip in savings behaviour visible in the 2017 data. When trust in formal banks broke down, mobile money stepped in.

It is worth noting that the decline in traditional bank accounts does not tell the full story. Major Ghanaian banks including GCB, Ecobank, Fidelity and Absa have responded by launching mobile apps and USSD banking services. The boundary between banking and mobile money is increasingly blurred.

### 3. Ghana Leads West Africa and Outperforms the Sub-Saharan Africa Average
**West Africa Mobile Money Ranking (2021):**
| Country       | Mobile Money Adoption |
|---------------|-----------------------|
| Ghana         | 59.7%                 |
| Cote d'Ivoire | 40.4%                 |
| Benin         | 36.7%                 |
| Liberia       | 36.3%                 |
| Mali          | 29.4%                 |
| Burkina Faso  | 24.7%                 |
| Guinea        | 21.5%                 |
| Nigeria       | 8.7%                  |

Ghana leads all of West Africa at 59.7%, more than double Cote d'Ivoire in second place. Ghana also sits 23 percentage points above the Sub-Saharan Africa average for mobile money adoption. By almost any measure, Ghana is a financial inclusion success story on the continent.

### 4. The Ghana vs Nigeria Story is Really About Regulation
Nigeria is Africa's largest economy, yet it has only 8.7% mobile money adoption compared to Ghana's 60%. The difference is not about wealth or technology. It comes down to regulation.

Ghana allowed telecoms to lead mobile money from the beginning. Nigeria's Central Bank restricted this to banks only for many years, which severely limited adoption. Ghana also launched a national mobile money interoperability system in 2018, allowing seamless transfers across MTN, Vodafone and AirtelTigo networks. Nigeria only opened mobile money fully to telecoms around 2021.

Ghana's experience shows that the biggest driver of financial inclusion is not the technology itself but the policy environment that allows it to reach people.

---

## Limitations
This analysis has a few important limitations worth being transparent about.

The Global Findex survey runs every three to four years, so it cannot capture what happened in between survey periods. The savings drop during the 2017 banking crisis, for example, is an inference based on context rather than monthly data.

The survey also relies on self-reported responses, which means actual usage patterns may differ from what people say they do. Someone might say they have a mobile money account but rarely use it actively.

Finally, this analysis focuses on account ownership rather than depth of usage. How often people transact, how much they save, and whether they are using credit and insurance products are equally important questions that this dataset only partially addresses.

---

## What I Would Do Next
If I were to extend this project, I would start by incorporating 2024 Findex data once it becomes available for Ghana. I would also break down the analysis by gender, income group and rural versus urban location, since the Findex dataset includes those demographic splits and financial inclusion is far from equal across those groups.

I am also interested in building a complementary analysis using Bank of Ghana monthly transaction data to show how the introduction of the e-levy in 2022 caused a measurable drop in mobile money usage. That real-world policy shock is a story the survey data cannot fully capture but the transaction data can.

---

## Files
- `mobile_money_analysis.ipynb` — Full Jupyter notebook with all code and charts
- `GlobalFindexDatabase2025.csv` — Raw dataset from World Bank Global Findex
- `findex_clean.csv` — Cleaned dataset (162 countries, 2011 to 2021)
- `findex_ghana.csv` — Ghana-specific dataset
- `README.md` — This writeup
- `chart1_ghana_journey.png` — Ghana's financial inclusion journey over time
- `chart2_west_africa_mobile.png` — West Africa mobile money ranking
- `chart3_wa_comparison.png` — Account ownership vs mobile money across West Africa
- `chart4_ghana_vs_ssa.png` — Ghana compared to the Sub-Saharan Africa average
- `chart5_global_map.html` — Interactive global mobile money map

---
*Data source: World Bank Global Findex Database. Analysis by Eyram Banson*
