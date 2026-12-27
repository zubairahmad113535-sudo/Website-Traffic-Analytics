# Website Traffic Analytics & Conversion Funnel Analysis

## Project Overview

This project analyzes website traffic and customer behavior for **Zephyrlink Fibre**, a fictional broadband service provider.

The goal is to understand how visitors interact with the website, compare traffic sources, evaluate conversion performance, identify funnel drop-offs, and provide actionable business recommendations.

The analysis covers website sessions from **September 1 to November 30, 2026**.

## Project Objectives

- Analyze overall website performance.
- Calculate bounce rate and average session duration.
- Compare traffic sources based on sessions, conversions, and revenue.
- Analyze pageviews per user across monthly cohorts.
- Evaluate the conversion funnel.
- Compare funnel performance across devices.
- Identify the most common unsuccessful exit pages.
- Provide data-driven business recommendations.

## Tools & Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset Information

The project uses two datasets:

1. `zephyrlink_web_sessions.csv` – Website session information, including traffic source, device, pages viewed, session duration, funnel progress, conversions, and revenue.
2. `zephyrlink_funnel_steps.csv` – Records of individual funnel steps reached by website sessions.

**Main dataset:** 10,524 website sessions.

## Key Performance Indicators (KPIs)

| Metric | Result |
|---|---:|
| Total Sessions | 10,524 |
| Total Orders | 865 |
| Total Revenue | ₹1,402,735 |
| Bounce Rate | 40.80% |
| Average Session Duration | 141.17 seconds |
| Average Engaged Session Duration | 238.46 seconds |
| Pages per Session | 3.30 |
| Overall Conversion Rate | 8.22% |

## Key Analysis & Findings

### 1. Traffic Source Analysis

Compared Organic, Direct, Ads, and Social traffic based on sessions, bounce rate, conversion rate, total orders, revenue, and revenue per session.

- Direct traffic achieved the highest conversion rate at approximately 9.95%.
- Social traffic had the lowest conversion rate at approximately 4.32%.

### 2. Customer Cohort Analysis

Grouped users by the month of their first website visit.

| Cohort | Pageviews per User |
|---|---:|
| September | 4.65 |
| October | 4.60 |
| November | 4.12 |

September users had the highest average pageviews per user. November's lower result should be interpreted carefully because the cohort had less time for repeat visits.

### 3. Conversion Funnel Analysis

Analyzed six funnel stages:

1. Landing
2. Plans
3. Availability Check
4. Plan Selected
5. Checkout
6. Order Placed

The largest drop-off occurred between **Availability Check and Plan Selected**, with a drop-off rate of approximately **52.54%**.

### 4. Exit Page Analysis

Analyzed exit pages for unsuccessful sessions only, excluding completed orders.

| Exit Page | Exit Share |
|---|---:|
| /check-availability | 28.58% |
| /plans | 24.63% |
| / | 13.75% |
| /offers | 10.82% |
| /blog/fibre-vs-cable | 8.24% |
| /plans/select | 7.63% |
| /checkout | 6.35% |

The availability-check page had the highest share of unsuccessful exits.

## Business Recommendations

1. **Improve the availability-check experience:** Simplify the checking process, clarify coverage information, and make the next step easier to understand.

2. **Improve plan selection:** Display plan prices, internet speeds, and benefits clearly to help visitors choose a suitable broadband plan.

3. **Improve social media traffic quality:** Refine social media targeting, use relevant advertisements, and direct visitors to suitable broadband plan pages.

## Visualizations

The analysis includes:

- Conversion rate by traffic source.
- Pageviews per user by cohort.
- Funnel conversion comparison by device.
- Most common unsuccessful exit pages.

## Important Limitations

- The dataset is fictional and created for analytics practice.
- The analysis covers only three months.
- November users have a shorter observation period for repeat visits.
- Traffic source represents the source of a visit and may not represent the original customer acquisition channel.
- Findings show patterns in the available data and do not prove causation.

## Conclusion

This project demonstrates how Python can be used to analyze website performance, understand customer behavior, identify conversion barriers, and develop practical business recommendations.

The analysis highlights opportunities to improve the availability-check process, simplify plan selection, and improve the quality of social media traffic.

---

**Project Type:** Data Analytics  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn  
**Dataset:** Zephyrlink Fibre Website Traffic Analytics
