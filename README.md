# Mitron Bank: New Credit Card Launch Analysis (Power Query, DAX, Power BI)

A four-page Power BI report that studies customer demographics and spending behaviour to recommend a target segment and features for a new Mitron Bank credit card.

**Tools:** Power BI Desktop, Power Query, DAX

## Dataset

| Table | Rows | Columns |
|---|---|---|
| `dim_customers` | 4,000 | customer_id, age_group, city, occupation, gender, marital status, avg_income |
| `fact_spends` | 864,000 | customer_id, month, category, payment_type, spend |

The spend data covers six months (May to October), 5 cities, 9 spend categories and 4 payment types.

## Steps

### 1. Define the problem
Mitron Bank wants to launch a new credit card. The questions are who to target and what the card should offer.

### 2. Load the data
Imported `dim_customers.csv` and `fact_spends.csv` using **Get Data > Text/CSV**.

### 3. Prepare the data in Power Query
- Promoted the first row to headers.
- Set data types: text for the descriptive columns, whole number for `avg_income` and `spend`.

### 4. Build the data model
Related `fact_spends[customer_id]` to `dim_customers[customer_id]` (many-to-one, single cross-filter direction).

### 5. Create DAX measures
Created a separate `Report measure` table to hold the measures.

```dax
Total Customers = DISTINCTCOUNT(dim_customers[customer_id])

Male Customers =
CALCULATE(DISTINCTCOUNT(dim_customers[customer_id]), dim_customers[gender] = "Male")

Female Customers =
CALCULATE(DISTINCTCOUNT(dim_customers[customer_id]), dim_customers[gender] = "Female")

Average Spends =
DIVIDE(SUM(fact_spends[spend]), DISTINCTCOUNT(fact_spends[month]))

Income Utilisation % =
DIVIDE([Average Spends], SUM(dim_customers[avg_income]), 0)
```

`Average Spends` is the average **total** spend per month. `Income Utilisation %` is that figure as a share of total monthly income.

### 6. Page 1: Demographic
- KPI cards: total, male and female customers.
- Column charts: customers by occupation and gender, and by age group and gender.
- Bar chart: customers by city.
- Donut chart: married vs single.
- Pie chart: breakdown by gender.

### 7. Page 2: Spend Insights
- KPI cards for spend, income and income utilisation.
- Combo charts of income, spend and utilisation % by month, city, occupation, age group, gender, marital status and payment type.
- Combo charts of spend and utilisation % by category.
- Line chart: monthly income vs spend.
- Bookmarks with a bookmark navigator to switch between two views.

### 8. Page 3: Key Customer Segments
Wrote up the priority segments, launch city, reward categories and underserved groups.

### 9. Page 4: Credit Card Feature Recommendations
Mapped each spend category to a card benefit and a target segment.

### 10. Add interactivity and design
- Slicers for gender, age group, city, occupation and marital status, synced across pages.
- "Clear all slicers" and "Back" buttons.
- Header bar, title, logo and icons.

## Key Customer Segments

Segments overlap (a customer can be both an IT professional and aged 25-34), so the shares do not add up to 100%. Income and spend figures are monthly totals for each segment.

| Segment | Profile | Market example | Recommendation |
|---|---|---|---|
| **Salaried IT professionals** (top priority) | 1,294 customers (~32%), income ~80M, spend ~41M, utilisation ~51% | HDFC Millennia and SBI Cashback reward online spending, with caps | Online shopping and electronics cashback, with a travel reward add-on |
| **Ages 25-34** (largest age group) | 1,498 (~37%), income ~78M, spend ~34M, utilisation ~44% | HDFC Millennia rewards Swiggy, Zomato, Flipkart and Myntra; Amazon Pay ICICI has no annual fee | Digital cashback on food delivery, shopping and entertainment |
| **Ages 35-45** | 1,273 (~32%), highest utilisation by age (~47%) | SBI SimplySAVE rewards groceries, dining and movies; Axis ACE rewards bill payments | Everyday cashback on groceries, bills and health |
| **Business owners** | 630 (~16%), income ~44M, utilisation only ~33% | HDFC and IDFC FIRST offer business cards | Business expense card with higher limits, EMI and yearly spend rewards |
| **Freelancers** (risk watch) | 784 (~20%), income ~27M, utilisation ~46% | IDFC FIRST WOW is issued against a fixed deposit | Entry-level cashback card with a controlled limit |
| **Ages 21-24** | 691 (~17%), income ~28M (lowest), utilisation ~41% | IDFC FIRST Millennia is a lifetime-free starter card | No-fee starter card with simple cashback |

## Supporting Findings

- **Launch city:** Mumbai has the most customers (1,078, ~27%) and the highest income, spend and utilisation (~51%). Delhi NCR follows at ~48%. Chennai is lowest (~31%).
- **Categories:** Bills (8.46% of income), Groceries (6.96%) and Electronics (6.42%) lead, followed by Health and Travel.
- **Underserved group:** Women are ~35% of customers, with ~40% utilisation against ~44% for men.
- **Payments:** Credit card is the largest channel (~36M a month), ahead of UPI (~23M) and debit (~20M), so a UPI-linked RuPay card can capture more spend.

## Recommendation

Build the card around everyday spends (bills, groceries, electronics, health), add travel, food and entertainment rewards, and give a simple base reward on everything else. Validate reward rates against cost and risk before launch.

## Market Benchmark (checked 30 December 2026)

| Card | What it offers | Lesson for Mitron |
|---|---|---|
| [SBI Cashback](https://www.tribemoney.ai/blog/sbi-cashback-card-devaluation/) | 5% online, 1% offline, each capped at ₹2,000 per statement cycle. ₹999 fee, [waived at ₹2 lakh spend](https://www.thefinancialeconomy.com/sbi-cashback-credit-card-review/) | Simple cashback works, but cap it |
| [HDFC Millennia](https://www.hdfc.bank.in/content/dam/hdfcbankpws/in/en/personal-banking/discover-products/cards/credit-cards/millennia-credit-card/pdf/faq-millennia.pdf) | 5% on 10 online merchants, 1% on most other spends | Reward the brands young professionals use |
| [Axis ACE](https://creditsmart.in/axis-bank-ace-credit-card/) | 5% on bills via Google Pay, 4% on Swiggy, Zomato and Ola (shared ₹500 cap), 1.5% elsewhere. [Reported closed to new applications](https://bankcreds.com/credit-cards/banks/axis-bank/) | Bill payments can be a headline benefit |
| [SBI SimplySAVE](https://www.sbicard.com/en/personal/credit-cards/simplysave-sbi-card.html) | 10 points per ₹150 (about 1.7%) on groceries, dining, movies and department stores. [₹499 fee](https://credsense.in/credit-cards/sbi-simplysave-credit-card/), waived at ₹1 lakh spend | A low-fee household card |
| [Amazon Pay ICICI](https://creditcardhunt.in/blog/amazon-pay-icici-credit-card-review-2026-the-honest-truth-after-two-big-changes) | No annual fee. 5% on Amazon for Prime members (3% otherwise), 2% at partner merchants, 1% elsewhere | A co-brand partner can drive usage |
| [Axis super.money RuPay](https://withupi.com/blog/best-rupay-credit-cards-for-upi-payments-in-india-2026) | 3% on UPI through the super.money app, 1% on other eligible spends, ₹500 cap, no fee | Credit on UPI is a growing feature |

Terms change often. Several issuers cut rewards or tightened caps during 2025-26.

## Proposed Card: Mitron Everyday (RuPay, UPI-enabled)

| Category | Share of spend in data | Proposed cashback |
|---|---|---|
| Bills | 19.8% | 3% |
| Groceries | 16.3% | 3% |
| Electronics | 15.0% | 2% |
| Health & Wellness | 12.4% | 2% |
| Food | 8.3% | 2% |
| Travel, Entertainment, Apparel, Others | 28.4% | 1% |

- **Cap:** ₹500 cashback per month.
- **Fee:** ₹499 a year, waived at ₹1 lakh annual spend.
- **Exclusions:** fuel, rent, wallet loads and government payments.
- **Launch:** Mumbai first, targeting salaried IT employees aged 25-45.
- **Later variant:** a premium travel card with lounge access for IT professionals and business owners.

**Cost check:** the average customer spends about ₹22,100 a month. If all of it went on this card, cashback would be about ₹460 a month (2.1% of spend). This is an illustration, not a profitability model. Rates need testing against interchange and interest income, credit losses and operating costs.

**Compliance:** follow the [RBI card directions](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=13027), including explicit customer consent, clear disclosure of charges and timely card closure.

## Low Areas: Offers to Win and Retain Customers

Utilisation is average monthly spend as a share of monthly income (overall: about 43%).

| Low area | Data | Market example | Offer to win | Offer to retain |
|---|---|---|---|---|
| Chennai | 31% utilisation, lowest city | [HDFC PIXEL Play](https://www.bankbazaar.com/credit-card-offers.html) waives the joining fee on ₹20,000 spend in 90 days | ₹500 voucher on ₹10,000 spend in 60 days; local grocery and retail tie-ups | Double cashback on one chosen category each quarter |
| Hyderabad | 593 customers (fewest), 36% utilisation | Same spend-linked welcome model | No joining fee; food delivery and electronics offers | Bonus for 3 consecutive active months |
| Government employees | 29% utilisation, 10% of customers | [SBI Shaurya](https://easemoney.in/credit-card/sbi-shaurya-credit-card/) for defence personnel; [salary-account packages](https://upstox.com/news/personal-finance/latest-updates/new-sbi-salary-account-package-for-central-government-employees-in-2026-full-list-of-benefits/article-187931/) | Pre-approved, no-fee card for salary account holders; grocery and bill cashback | Annual fee waiver, rail travel benefits |
| Business owners | 33% utilisation despite highest average income (about ₹70,000) | [HDFC BizPower and IDFC business cards](https://cardinsider.com/best-business-credit-cards-in-india/) | Business expense card with a higher limit | Milestone vouchers on annual spend, EMI on large purchases |
| Age 45+ | 35% utilisation, 13% of customers | Spend-linked fee waivers | Health and pharmacy cashback | Fee waiver and priority service |
| Age 21-24 | Lowest income (about ₹40,700) | [Lifetime-free starter cards such as IDFC FIRST Millennia](https://arthzo.com/best-lifetime-free-credit-cards-india/) | No-fee card with a low limit | Limit increases (with consent) after on-time payments |
| Women | 35% of customers, 40% utilisation vs 44% for men | [IDFC FIRST WOW](https://www.card24.ai/blog/best-credit-cards-for-women-india), a no-joining-fee card against a fixed deposit | Grocery, health and apparel cashback | Seasonal shopping offers |
| Apparel, Entertainment, Others | 6%, 8% and 3% of spend | Festive card offers on [Flipkart](https://cardexpress.in/articles/best-credit-cards-big-billion-days-amazon-great-indian-festival-2026) | Festival-season apparel and movie offers | Rotating monthly bonus category |
| May to July | Monthly spend ₹68-81M vs ₹116M in September | Milestone benefits, as on [IndiGo Axis](https://www.paisabazaar.com/axis-bank/indigo-axis-bank-credit-card/) | Launch with a summer welcome offer | Quarterly spend milestone to lift slow months |

The offers in the last two columns are proposals, not current bank offers, and their costs have not been modelled.







