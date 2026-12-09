# HR Analytics Dashboard: Employee Attrition

**Business question:** Which employee groups should HR investigate first, and how can it avoid mistaking a large group for a high-risk one?

This Power BI portfolio project explores employee exits by department, compensation, age, tenure, education and job satisfaction.

## KPIs

| KPI | How to read it | Result |
| --- | --- | ---: |
| Total employees | Employees in the selected group | 1,413 |
| Exits | Employees flagged as having left | 229 |
| Attrition share | Exits / employees in the same group | **16.21%** |
| Monthly income | Income card for the current selection | 6.52K |

The 229 exits are calculated from the group totals and are not a separate card in the screenshot. The 16.21% is the share flagged in the dataset, not an annual turnover rate.

![HR KPI cards for monthly income, attrition rate and employee count](Screenshots/readme-kpi-cards.png)

## Charts and interpretation

### 1. Job satisfaction by role

This matrix shows satisfaction ratings 1–4 by job role. Compare the distribution within each role, accounting for role size, before flagging a pattern.

![Job satisfaction by role](Screenshots/readme-job-satisfaction.png)

### 2. Attrition by education field

The dashboard reports attrition percentages by education field. Verify the calculation and base employee counts before using the ranking to prioritize action.

![Attrition by education field](Screenshots/readme-education-field.png)

### 3. Attrition by department

Research & Development had 127 exits, Sales 90 and HR 12. Divide by each department’s headcount before deciding which one has the highest attrition rate.

![Attrition by department](Screenshots/readme-department.png)

### 4. Attrition by age group

Ages 26–35 had the largest exit count (111). That does not show that employees in that group were more likely to leave.

![Attrition by age group](Screenshots/readme-age-group.png)

### 5. Attrition by salary band

The lowest displayed salary band accounted for 158 exits. Check the number of employees in each band, then compare within similar roles or tenure groups.

![Attrition by salary band](Screenshots/readme-salary-band.png)

### 6. Attrition by years at company

The count peaks early in tenure. Compare it with the number of employees at each tenure level before treating early tenure as a risk factor.

![Attrition by years at company](Screenshots/readme-tenure.png)

## Dataset and approach

- **Unit of analysis:** Employee. The dashboard covers 1,413 employees and 229 flagged exits.
- **Tools:** Power BI, DAX, Power Query and Excel.
- The dashboard uses department and gender filters to explore attrition counts and workforce patterns. For a segment comparison, use that segment's employee count as the denominator.

## Business recommendation

Build a department comparison with three columns: headcount, exits and attrition share. Look for groups with both meaningful headcount and a high rate, then break them down by tenure and compensation. Use the result to choose where to review exit interviews or run manager check-ins, not to assign a cause.

## Limitations

The 16.21% is the share flagged as attrition in this dataset, not an annual turnover rate. The dashboard shows associations, not why employees left. Show denominators alongside rates, especially for small groups.

**Harsh Kumar** · [Portfolio](https://harsh12103.github.io/) · [GitHub](https://github.com/harsh12103)


## Project structure

```text
hr-analytics-dashboard/
├── Dataset/
│   ├── README.md
│   ├── HR_Analytics.csv
│   └── HR_DATA_LICENSE.txt
├── Screenshots/
│   ├── README.md
│   ├── hr-analytics-dashboard.png
│   ├── readme-kpi-cards.png
│   ├── readme-job-satisfaction.png
│   ├── readme-education-field.png
│   ├── readme-department.png
│   ├── readme-age-group.png
│   ├── readme-salary-band.png
│   └── readme-tenure.png
└── README.md
```

**Browse:** [Dataset](Dataset/) · [Screenshots](Screenshots/)

**Files:** [HR_Analytics.csv](Dataset/HR_Analytics.csv) · [HR_DATA_LICENSE.txt](Dataset/HR_DATA_LICENSE.txt).

The CSV has 1,480 source rows and includes repeated employee IDs. To reproduce the screenshot’s headline KPI, exclude rows with a blank `YearsWithCurrManager`, then count distinct `EmpID` for employees and for employees with `Attrition = Yes`: 229 / 1,413 = 16.21%. A [public copy of the same practice file](https://github.com/Amit380/HR-ANALYTICS-DASHBOARD-/blob/main/HR_Analytics.csv) and its accompanying MIT notice are credited here.

Original root-level data and image paths remain available for existing links.

## Full dashboard

![Full hr Power BI dashboard](Screenshots/hr-analytics-dashboard.png)
