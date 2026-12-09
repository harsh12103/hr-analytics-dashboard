# HR Analytics Dashboard: Employee Attrition

**Business question:** Which employee groups should HR investigate first, and how can it avoid mistaking a large group for a high-risk one?

This Power BI portfolio project explores employee exits by department, compensation, age, tenure, education and job satisfaction.

## Dashboard preview

![Power BI HR dashboard with employee counts, attrition and workforce breakdowns](hr-analytics-dashboard.png)

## Dataset and approach

- **Unit of analysis:** Employee. The dashboard covers 1,413 employees and 229 flagged exits.
- **Tools:** Power BI, DAX, Power Query and Excel.
- The dashboard uses department and gender filters to explore attrition counts and workforce patterns. For a segment comparison, use that segment's employee count as the denominator.

## KPIs

| Metric | Definition | Result |
| --- | --- | ---: |
| Employees | Employees in scope | 1,413 |
| Exits | Employees flagged as having left | 229 |
| Attrition share | Exits / employees in the same scope | **16.21%** |

## What the dashboard shows

- **Research & Development had the largest exit count** among departments shown. This is where many exits occurred; it is not proof that an individual in R&D was more likely to leave.
- **Ages 26–35 and the lowest displayed salary band had the largest exit counts** in their respective breakdowns. Compare rates and group sizes before deciding these are the highest-risk groups.
- Tenure and job satisfaction give HR additional ways to explore where the pattern is concentrated.

## Business recommendation

Build a department comparison with three columns: headcount, exits and attrition share. Look for groups with both meaningful headcount and a high rate, then break them down by tenure and compensation. Use the result to choose where to review exit interviews or run manager check-ins, not to assign a cause.

## Limitations

The 16.21% is the share flagged as attrition in this dataset, not an annual turnover rate. The dashboard shows associations, not why employees left. Show denominators alongside rates, especially for small groups.

## How to review

Start with the overall attrition card, then look at department and tenure breakdowns. This repository currently includes the README and dashboard screenshot.

**Harsh Kumar** · [Portfolio](https://harsh12103.github.io/) · [GitHub](https://github.com/harsh12103)
