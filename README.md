# Call Centre Performance Dashboard

An analysis of 5,000 inbound calls to a telecom support queue, exploring what the data can and cannot say about agent performance. Built with Python (pandas) for cleaning and Power BI for the dashboard.

![Dashboard](Dashboard.png)

## The data

- Source: PwC Switzerland's "Call Center Dataset" (client: PhoneNow, a telecom), built for PwC's Power BI virtual case experience. This copy came from a public GitHub re-upload: https://github.com/umairnaeem123/PWC-Virtual-internship
- One row = one inbound call. 5,000 rows, 10 columns.
- Period: 1 January to 31 March 2021, 90 distinct days with no gaps.
- 8 agents on one inbound queue, voice only.
- No licence is stated on the re-upload, so the data is kept local and attributed to PwC/Forage rather than redistributed.

## Questions the dashboard answers

1. How big is this dataset, and over what period?
2. How many agents handled the calls, and was the work spread evenly?
3. What is the mix of call topics?
4. What share of calls get resolved?
5. How long does a call take, and how long do customers wait before pickup?
6. How satisfied are customers?
7. When are the busiest hours?
8. How many calls go unanswered?
9. Does the answer differ by agent?

## Headline numbers

| KPI | Value | Base |
|---|---|---|
| Total inbound calls | 5,000 | all calls |
| Answered | 4,054 (81.1%) | all calls |
| Abandon rate | 18.92% | all calls |
| Resolution rate | 89.94% | answered calls only |
| Resolution rate (unfiltered) | 72.92% | all calls |
| Average talk time | 224.9 s (3:45) | answered calls |
| Average speed of answer | 67.5 s | answered calls |
| Average satisfaction | 3.40 / 5 | answered and rated calls |

The resolution rate has two honest versions. 89.94% is the fair one, measured only on calls someone actually picked up. Averaged over all 5,000 it drops to 72.92%, because a call nobody answered can never be resolved. The dashboard uses the answered-only measure and labels it.

## Findings

**Agent performance cannot be separated from noise.** Across all 8 agents, resolution rate runs 88.9% to 90.6%, average rating 3.33 to 3.47, average talk time 219 to 231 seconds. Call volume per agent is even too, 582 to 666. On a real floor these gaps would be meaningful; here they are too small to rank anyone on.

**Every call topic is the same size.** Streaming 1,022, Technical Support 1,019, Payment related 1,007, Admin Support 976, Contract related 976. Five topics inside 46 calls of each other. Real contact centres spike by topic with promotions and outages; an even split is the fingerprint of generated data.

**The arrival pattern is flat.** Between 9:00 and 17:00 call volume moves only from 499 to 594 calls per hour, about 19%. A real centre has a morning surge and a lunch dip. The steep drop at hour 18 is 14 calls in the first minute before the 18:00 close, not an hour of work, so the chart is filtered to hours 9 to 17 and the y axis starts at zero.

**Resolution and satisfaction do not move together.** Resolved calls average 3.40 and unresolved calls 3.43, a 0.03 difference on a 5-point scale (n = 3,646 vs 408). In real life a fixed problem raises the score. This is a descriptive difference only, and it is too small to support any claim about how the data were generated.

**Satisfaction is the one distribution with a real shape.** Ratings 1 to 5 are distributed 417, 396, 1,218, 1,180, 843. Customers cluster at 3 and 4, which is roughly how real surveys behave, unlike the flat topics and hours.

**Speed of answer is spread evenly, not clustered.** Waits run from exactly 10 to 125 seconds with a median of 68. Real queues bunch up short with a long tail of bad waits.

## Limitations

- Synthetic or anonymised sample, not a real contact centre's output. 5,000 calls over 90 days is about 55 calls a day for a team of 8, roughly 7 calls per agent per day, well below a real floor.
- Average talk time is talk only. Real AHT also includes hold time and after-call work, neither of which is in this data, so it is labelled average talk time, not AHT.
- The source metrics that actually drive a floor ranking are absent: average hold time, schedule adherence, absenteeism, conformance, and technician dispatch accuracy. No public dataset carries these.
- Abandon is inferred from Answered = N. Those rows have blank wait, talk time and rating.
- Satisfaction exists only for answered calls, so ratings cover 4,054 calls at most.
- Timestamps repeat in pairs, so intraday arrival curves are not realistic.
- No licence stated on the re-upload, so the file and dashboard are kept local.
- Because the data is flat on almost every axis, the dashboard can report KPIs but cannot explain why any of them move. The honest conclusion is that this sample supports reporting, not diagnosis.

## Files

- `analysis.ipynb` - the pandas notebook, question by question, with outputs.
- `Dashboard.pbix` - the Power BI dashboard file.
- `Dashboard.png` - a screenshot of the finished dashboard.
- The raw and cleaned CSVs are not included here, because the source re-upload carries no stated licence. `analysis.ipynb` reads `calls.csv`, which can be downloaded from the source link above.

## Tools

Python (pandas, matplotlib) for exploration and cleaning. Power BI Desktop for the dashboard: five KPI cards, calls by hour, calls by topic, agent scorecard table and satisfaction distribution.
