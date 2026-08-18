# Executive Summary
- Service levels are strong, but the sample gives limited evidence about breach drivers. 163 tickets met the first-response SLA, so SLA comparisons by category or agent are not statistically useful.
- Technical issues create the largest workload. They account for 41 tickets (25%) and also 15.7% reopen rate, making them the clearest high-volume improvement opportunity.
- Repeat contact is the most actionable problem. Policy Inquiry has the highest category reopen rate at 25.0%, while In-App has the highest channel reopen rate at 17.1%
- Final-resolution reporting needs a data rule. All 36 unresolved tickets still contain Resolution Hours and CSAT Score; this report therefore limits those two metrics to 164 Resolved or Closed tickets.

# Technical Issues dominate incoming demand
Technical Issues represent one in four tickets, followed by Billing & Payments at 18.0%. Improving technical troubleshooting content and routing would affect the largest share of workload. The chart uses all 163 tickets.

# Ticket Volume by Issue Category
| Issue Category     | Tickets | Share of Tickets | Completed Tickets |
| ------------------ | ------: | ---------------: | ----------------: |
| Technical Issue    |      51 |            25.5% |                42 |
| Billing & Payments |      36 |            18.0% |                30 |
| Content Moderation |      26 |            13.0% |                21 |
| Account Access     |      25 |            12.5% |                21 |
| Delivery / Order   |      25 |            12.5% |                20 |
| Policy Inquiry     |      20 |            10.0% |                17 |
| Feature Request    |      17 |             8.5% |                13 |

# Repeat contacts cluster in Policy Inquiry and In-App support
Policy Inquiry records the highest category reopen rate at 25.0% (5 of 20 tickets). Technical Issues add more reopened tickets in absolute terms—8 of 51—because their volume is larger. At channel level, In-App reaches 17.1% and Phone 16.0%, compared with email at 8.1%.

These samples are small, so treat the rates as investigation priorities rather than proof of poor performance.

# Reopen Rate by Issue Category
| Issue Category     | Reopen Rate | Reopened Tickets | All Tickets |
| ------------------ | ----------: | ---------------: | ----------: |
| Technical Issue    |       15.7% |                8 |          51 |
| Billing & Payments |       11.1% |                4 |          36 |
| Content Moderation |        3.8% |                1 |          26 |
| Account Access     |       12.0% |                3 |          25 |
| Delivery / Order   |        8.0% |                2 |          25 |
| Policy Inquiry     |       25.0% |                5 |          20 |
| Feature Request    |       11.8% |                2 |          17 |

# Feature Requests take longest to complete
Among 164 completed tickets, Feature Requests average 6.32 resolution hours, the highest category result, versus 5.19 hours overall. Technical Issues average 5.43 hours but create more total workload because 42 completed tickets sit in that category.

A separate acknowledgement-and-routing workflow may be more suitable for Feature Requests than the standard support queue.

# Average Resolution Time by Issue Category
| Issue Category     | Average Resolution Time (Hours) | Completed Tickets | Median Resolution Time (Hours) | Average CSAT |
| ------------------ | ------------------------------: | ----------------: | -----------------------------: | -----------: |
| Technical Issue    |                            5.43 |                42 |                           5.08 |         4.14 |
| Billing & Payments |                            5.25 |                30 |                           4.61 |         4.17 |
| Content Moderation |                            5.51 |                21 |                           4.72 |         4.05 |
| Account Access     |                            4.82 |                21 |                           4.08 |         4.14 |
| Delivery / Order   |                            4.01 |                20 |                           3.14 |         4.15 |
| Policy Inquiry     |                            5.05 |                17 |                           5.31 |         4.00 |
| Feature Request    |                            6.32 |                13 |                           6.03 |         4.00 |

# Monthly Support Performance
Ticket volume ranges from 44 to 55 per month. Completed-ticket average resolution improves to 4.94 hours in April from 5.49 hours in March, while average CSAT settles at 4.07. With only four monthly observations and a small sample, this is a descriptive comparison rather than a reliable trend forecast.

# Monthly Support Performance
| Month    | Tickets | Completion Rate | Avg. Resolution Hours | Avg. CSAT | Reopen Rate |
| -------- | ------: | --------------: | --------------------: | --------: | ----------: |
| Apr 2026 |      55 |           83.6% |                  4.94 |      4.07 |       14.5% |
| Feb 2026 |      44 |           84.1% |                  5.01 |      4.14 |       15.9% |
| Jan 2026 |      51 |           78.4% |                  5.33 |      3.95 |       11.8% |
| Mar 2026 |      50 |           82.0% |                  5.49 |      4.29 |          8% |

# Recommended Next Steps 
1. Reduce Policy Inquiry reopenings. Introduce clearer answer templates, a short decision tree, and a final-response checklist that confirms the customer question was fully addressed.
2. Improve Technical Issue first-contact resolution. Identify the most common technical subtypes, create diagnostic scripts, and route complex cases to the right specialist earlier.
3. Separate Feature Request handling. Acknowledge quickly, capture the product request in a structured form, and close the support interaction while routing the request to the product backlog.
4. Review In-App follow-up friction. Compare message completeness, attachment support, and customer notification behavior with email, which has the lowest channel reopen rate.
5. Monitor outliers with median and percentile metrics. Six completed tickets exceed the IQR upper bound for resolution time; investigate the specific handoffs and complexity behind them without deleting them from operational reporting.

# Caveats and Assumptions
- The workbook contains 163 records and no staffing, queue backlog, subcategory, or cost data, so it supports descriptive findings but not causal conclusions.
- All 36 Pending or Escalated tickets have populated Resolution Hours and CSAT Score despite missing Resolved At. Completed-ticket filters are used to prevent these rows from distorting resolution and satisfaction measures.
- Agent-level rates have samples of only 17 to 34 tickets and should be used for coaching questions, not rankings.
- The report treats workbook timestamps as one consistent time zone because no time zone is documented.
