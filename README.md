# GlowUp Marketing Campaign ROI Analysis

An Excel-based analysis of GlowUp's marketing campaigns to find which campaigns and channels paid back, and where next quarter's budget should go.

## Business Problem

GlowUp spent heavily on social media ads, influencer collaborations, email, and local events. Management needs to know which campaigns delivered returns and how to split the next quarter's budget.

## Project Objectives

- Find top campaigns by conversions and revenue
- Calculate ROI for every campaign
- Compare channels on conversions and cost per acquisition (CPA)
- Recommend a next-quarter budget split

## Dataset

**File:** `glowup_campaigns.csv`

| Detail | Value |
| --- | --- |
| Campaigns | 60 |
| Channels | 4 (Social Media, Influencer, Email, Events) |
| Audience segments | 4 (Gen Z 18-24, Millennials 25-34, Adults 35-44, Mature 45+) |
| Total spend | Rs. 78.7L |
| Period | Nov 2025 - Oct 2026 |

**Columns:** Campaign_ID, Campaign_Name, Channel, Month, Start_Date, Duration_Days, Target_Audience, Spend, Impressions, Clicks, Likes_Shares, Leads, Conversions, Revenue

## Data Cleaning

- **Missing Clicks (11 rows):** Leads x channel median clicks per lead
- **Missing Impressions (9 rows):** Clicks / channel median CTR

## Key Metrics

- **ROI** = (Revenue - Spend) / Spend x 100
- **CPA** = Spend / Conversions
- **Lead-to-customer rate** = Conversions / Leads x 100

## Tools Used

- Microsoft Excel (Pivot Tables, formulas, charts, dashboard)

## Dashboard Highlights

| Spend | Revenue | ROI | Leads | Conversions | CPA |
| --- | --- | --- | --- | --- | --- |
| Rs. 78.7L | Rs. 139.9L | 77.7% | 65,961 | 8,319 | Rs. 946 |

## Key Findings

1. **Highest ROI:** All top 12 campaigns are email. Welcome Series (Mar) leads at 811% ROI. 12 campaigns lost money (Rs. 18.0L spend, Rs. 5.1L net loss).
2. **Best channels:** Social Media drives the most conversions (4,029, 48%). Email has the lowest CPA (Rs. 225) and 543% ROI on only 3.9% of spend. Events have the highest CPA (Rs. 1,710) at 14% ROI.
3. **High leads, low conversion:** Celebrity Giveaway generated the most leads (9,124) but converted only 2.7%, with an ROI of -31%.
4. **Budget split:** Recommended mix is Email 10%, Social Media 52%, Influencer 20%, Events 18%.
5. **Improving ROI:** Oct-Nov return 134-159% ROI, while Gen Z takes 33% of spend for only 22% ROI. Ages 25-44 return 102-173%.

## Recommendations

| Channel | Current Share | Recommended Share |
| --- | --- | --- |
| Social Media | 44.4% | 52% |
| Influencer | 24.4% | 20% |
| Email | 3.9% | 10% |
| Events | 27.3% | 18% |

- Scale email automation and retargeting
- Pause Giveaways, College Fest, and Pinterest pins
- Build a seasonal budget calendar weighted to Oct-Nov
- Shift targeting toward ages 25-44
- Replace giveaways with product-led offers

**Estimated impact:** ROI from 78% to about 110% (about +Rs. 6.3L revenue per quarter) at the same Rs. 19.7L quarterly budget. This is an estimate based on stated assumptions.

## Repository Structure

```
GlowUp_Campaign_ROI_Analysis-Excel/
├── data/
│   └── glowup_campaigns.csv
├── GlowUp_Campaign_ROI_Analysis.xlsx
├── GlowUp_Campaign_ROI_Analysis.pptx
├── images/
│   └── dashboard.png
└── README.md
```

## How to Use

1. Download or clone the repository.
2. Open `GlowUp_Campaign_ROI_Analysis.xlsx` in Microsoft Excel.
3. Explore the dashboard and use the slicers/filters to view results by channel, month, and audience.

## Author

**Kuldeep Kumar**
[LinkedIn](https://www.linkedin.com/in/kuldeep-kumar-a82833269/) | [GitHub](https://github.com/Kuldeep225301) | [Portfolio](https://portfolio-profile-navy.vercel.app/)
