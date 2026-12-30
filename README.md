# Why control goes back to the driver in self-driving tests

A Power BI dashboard on California's public test reports. Companies that test self-driving cars there must report every time control goes back to the safety driver, with a written reason. The official word for this is a disengagement; here it is called a handover. In 2024 the driver took over in 91% of them and the car asked in 9%.

![Handovers by cause](causes.svg)

*Chart drawn from the same cleaned data as the dashboard.*

**Data:** California DMV 2024 [disengagement reports](https://www.dmv.ca.gov/portal/file/2024-autonomous-vehicle-disengagement-reports-csv/) and [mileage reports](https://www.dmv.ca.gov/portal/file/2024-autonomous-mileage-reports-csv/), December 2023 to November 2024.

| 2024 annual reports | |
|---|---|
| Handovers | 1,773 |
| Test miles | 3.9 million |
| Handovers per 1,000 miles | 0.45 |
| Started by the car, not the driver | 9% |

## What the reports show
- **Planning and driving was the largest named cause, at 36%.** The car chose a poor path, speed, gap or lane position.
- **Another 12% gave no clear reason.** Most of these are one repeated sentence about an "unwanted maneuver".
- **Some causes come mostly from one company.** Motional filed 84% of the software faults and Apple 94% of the prediction errors, so the chart partly shows who reports what.
- **The rate fell through the year, from about 1.0 to 0.1 per 1,000 miles, but that is not proof the cars got better.** Apple, Ghost Autonomy and Motional filed 54% of the handovers and none after May.

## How it was done
1. **Clean:** removed about 10,800 empty rows, made three date formats one, and made company, road and driver labels consistent.
2. **Group:** sorted the free-text reasons into 8 causes with ordered rules, where the first match wins. See [cause-grouping-rules.md](cause-grouping-rules.md).
3. **Check:** every company's row count matches the total in its own mileage report (sheet "Reconciliation").
4. **Show:** one Power BI page with filters by cause and report type.

## Do not use this to rank companies
They test in different places, with different cars, and each decides for itself when a driver should step in and how to describe it. The causes are the companies' own words, not an independent finding.

First-time filers (Beep and May Mobility) hand back control far more often, so they are kept separate from the main numbers.

## Files
- `power-bi/`: the Power BI project. Open `Self-driving handovers.pbip` in Power BI Desktop (Windows), set the "Data file" parameter to where you saved the workbook, then refresh.
- `data/`: the cleaned workbook, with the cause rules and the reconciliation
- `cause-grouping-rules.md`: the rules and the judgement calls
