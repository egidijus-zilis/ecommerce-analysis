# Q3. Are discounts worth it?

**Question:** Are discounts worth it? What do sale periods and coupons cost us, and do they bring more orders, new customers and customers who come back?

**SQL:** `sql/q03_discounts.sql`

**Period:** all data, 2024-01 to 2026-09. For the July sale check, 2024 is left out (launch year).

**Order groups:** each completed order is put in one group:
- **coupon:** the order has a coupon code.
- **sale:** no coupon, but at least one item has a discount.
- **full_price:** no discount.

**Expected** (written before SQL):
- Discounts bring new customers, and later they spend more than the discount cost us.
- Average order value (AOV) is higher during sale periods than outside them.

## Answer

**Are discounts worth it? Mostly no.** We gave about 25,400 € in discounts, and they lower the margin. In July I see no clear jump in orders or new customers from the sale, and customers who start with a coupon come back less often.

1. Discounts given: about 25,400 €. The discount takes about 9 points of margin in sale orders and about 6 points in coupon orders.
2. More orders: no clear sign. July (sale) is between June and August, so I see no extra jump in orders.
3. New customers: I see no jump in new customers in July. 90% of coupon orders are first orders, but this is because WELCOME10 is used almost only on first orders. It does not show that the coupon brought them.
4. Customers who come back: customers who start with a sale come back as often as others (30.0% vs 30.9%). Customers who start with a coupon come back less often (25.8%), and a test shows this is not chance.

Expected: Discounts bring new customers, and later they spend more than the discount cost us - **no**. New customers did not jump in July, and coupon customers come back less often. How much they spend later was not checked. AOV is higher during sale periods - **no**, July AOV is between June and August.

## 1. What do sale periods and coupons cost us?

| Group | Orders | Given as discount (EUR) | Net revenue (EUR) | Gross profit (EUR) | Margin | Margin if no discount |
|---|---|---|---|---|---|---|
| full_price | 6,674 | 0 | 433,402 | 172,696 | 39.8% | 39.8% |
| coupon | 1,799 | 11,391 | 104,364 | 37,031 | 35.5% | 41.8% |
| sale | 1,480 | 14,007 | 87,318 | 30,386 | 34.8% | 43.8% |

- Discounts given on kept items: about 25,400 €.
- "Margin if no discount" adds the discount back. Sale and coupon orders have products with a higher margin than full price orders, so the lower margin comes from the discount, not from the products. The discount takes about 9 points of margin in sale orders (43.8% → 34.8%) and about 6 points in coupon orders (41.8% → 35.5%).

## 2. Do discounts bring more orders?

Share of sale orders by month (months with the most sale orders):

| Month | Sale orders | Share of all orders |
|---|---|---|
| 2024-07 | 113 | 53.6% |
| 2024-11 | 99 | 25.1% |
| 2025-01 | 117 | 40.3% |
| 2025-07 | 109 | 34.3% |
| 2025-11 | 171 | 32.5% |
| 2026-01 | 151 | 38.9% |
| 2026-07 | 136 | 34.0% |

- Sales happen in July, November and January. In other months sale orders are 0-18% of all orders.
- In July 2025 the sale ran from 07-01 to 07-31 (daily data).
- July is used to check the effect, because it is not a busy season. In November and January the sale and the busy season happen at the same time.

July sale vs June and August:

| Month | Orders per day | New customers per day | AOV (EUR) | Margin | Sale discounts (EUR) |
|---|---|---|---|---|---|
| 2025-06 | 10.13 | 5.97 | 59.27 | 42.3% | 137.90 |
| **2025-07 (sale)** | **10.26** | **6.35** | **58.21** | **37.8%** | **1,044.12** |
| 2025-08 | 10.29 | 6.35 | 57.87 | 37.7% | 263.69 |
| 2026-06 | 11.37 | 6.13 | 69.65 | 38.0% | 97.50 |
| **2026-07 (sale)** | **12.90** | **6.77** | **66.81** | **34.9%** | **1,374.33** |
| 2026-08 | 13.26 | 7.13 | 64.73 | 39.7% | 317.61 |

- July is between June and August in orders per day and in AOV. In these months the business grows month by month, so July follows this growth. I see no extra jump in July. But the sale happens every July, so I can't compare with a July without a sale. If July would be weaker without the sale, the sale could still bring some orders.
- Sale discounts: in July the sale gave away about 1,000 € (2025) and about 1,400 € (2026) as discounts on kept items. Other months have a few sale orders too (about 100-300 €). This is the most the July sale could cost us. If the sale brought some extra orders, the real cost is lower. I can't say how much lower, because there is no July without a sale.

## 3. Do discounts bring new customers?

- **Sale: no clear sign.** New customers per day in July are between June and August, so I see no extra jump (table in part 2).
- **Coupons: the data can't show it.** Most coupon orders are first orders, but this is because of how the coupons are given, not proof that they bring new customers (see below).

Share of first orders (the customer's first order with us):

| Group | Orders | First orders | Share |
|---|---|---|---|
| coupon | 1,799 | 1,619 | 90.0% |
| sale | 1,480 | 930 | 62.8% |
| full_price | 6,674 | 3,757 | 56.3% |

By coupon:

| Coupon | Orders | First orders |
|---|---|---|
| WELCOME10 | 1,457 | 1,444 |
| AFF10 | 172 | 171 |
| EMAIL15 | 170 | 4 |

- Sale orders have a bit more first orders than full price orders (62.8% vs 56.3%). This does not mean that the sale brings new customers: new customers per day do not jump in July. I think new customers come anyway, and during a sale they simply buy discounted products.
- WELCOME10 is used almost only on first orders (1,444 of 1,457). But only 1,444 of all 6,306 first orders have it, so not every new customer uses it. The data does not say who gets it. AFF10 is also used almost only on first orders, but we can't tell if these customers would come without the partner. EMAIL15 is used almost only by customers who already bought before.

## 4. Do discounts bring customers who come back?

Customers grouped by the type of their first order:

| First order | Customers | Bought again | Repeat rate |
|---|---|---|---|
| full_price | 3,757 | 1,162 | 30.9% |
| sale | 930 | 279 | 30.0% |
| coupon | 1,619 | 417 | 25.8% |

- Customers who started with a sale come back about as often as customers who paid full price.
- Customers who started with a coupon come back less often.

Is the difference real or chance? I compared each group with full_price (two-proportion z-test):

| First order | Customers | Repeat rate | Full price | z | Different? |
|---|---|---|---|---|---|
| coupon | 1,619 | 25.76% | 30.93% | -3.82 | yes |
| sale | 930 | 30.00% | 30.93% | -0.55 | no |

- I made 2 tests, so I used a strict line: |z| ≥ 2.24 (Bonferroni, 0.05 / 2).
- Coupon customers come back less often, and this is not chance.
- Sale customers come back as often as full price customers. The small difference can be chance.

## Recommendations

1. **Next year, move the July sale to August.** The sale happens every July, so there is no July without a sale to compare with, and I can't say if it brings extra orders. With no sale in July, I can compare July with June (orders per day, new customers per day, gross profit) and check if this July/June ratio is lower than in the years with a July sale. June stays without a sale, so it is a fair base. Now the July sale gives away up to about 1,400 € a year in discounts (2026), and the test shows how much of this money brings extra orders. (parts 1, 2)
2. **Test WELCOME10 on half of new sign-ups.** Customers who start with a coupon come back less often (25.76% vs 30.93%, not chance), but the data does not say if the coupon brings new customers or only costs margin. Randomly give the code to half of new sign-ups, record who got it, and after 6 months compare both halves: first orders, repeat orders and gross profit per customer. (parts 3, 4)

## Limitations

- Only the July sale was checked for extra orders. In November and January the sale and the busy season happen at the same time, so they can't be separated.
- Coupons are used all year, so there is no period without them to compare with. Extra orders from coupons can't be measured.
- The sale happens every July, so there is no July without a sale to compare with. I can't say that the sale had no effect, only that I see no clear jump.
- In coupon orders, a 15% line can be a sale or EMAIL15. These lines are counted as coupon. A few lines in coupon orders have a smaller discount than the coupon or no discount, and the data does not explain why.
- What the coupons are for (welcome, email, partners) is guessed from their names. It is not written in the data.
- Repeat rate shows only if a customer bought again, not how much they spent.
