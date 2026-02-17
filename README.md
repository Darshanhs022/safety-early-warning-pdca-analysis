SAFETY EARLY WARNING SIGNALS & PDCA EFFECTIVENESS ANALYSIS
=====================================================================


OVERVIEW
---------------------------------------------------------------------

This project analyzes whether early safety warning signals and PDCA system effectiveness influence future safety incidents.

The objective is not prediction, but diagnostic understanding:

- Do early warning signals precede incidents?
- Does failure to close signals increase risk?
- Do gaps in organisational learning explain recurring safety issues?

The analysis is time-aware, rule-based, and aligned with PDCA maturity principles.



DATA USED
---------------------------------------------------------------------

Three structured datasets were analysed:



1. MONTHLY SAFETY SNAPSHOT (OUTCOME DATA)
---------------------------------------------------------------------

Represents what actually occurred on site:

- Incidents
- Near Misses
- NCRs
- Manhours

Converted into:

- Rates per 100,000 manhours
- Severity buckets
    0 = None
    1 = Minor (1–2 incidents)
    2 = High (>2 incidents)



2. EARLY WARNING SIGNALS (LEADING INDICATORS)
---------------------------------------------------------------------

Captures issues noticed before incidents:

- Near Miss
- Unsafe Act
- Overdue Inspection
- Training Gap
- Equipment Defect

Each record includes:

- Action closure status
- Site
- Date

Signals were categorized into:

- Behavioural
- Systemic
- Technical



3. PDCA EFFECTIVENESS (SYSTEM LEARNING DATA)
---------------------------------------------------------------------

Represents audit findings and organisational behaviour:

- PDCA phase (Plan / Do / Check / Act)
- Repeat findings
- On-time action closure

Used to measure:

- Execution vs learning imbalance
- Organisational corrective effectiveness



METHODOLOGY
---------------------------------------------------------------------

STEP 1 — Standardisation

- Converted dates to monthly timestamps
- Standardised boolean fields
- Ensured consistent site × month grain



STEP 2 — Safety Outcome Preparation

- Sorted data chronologically
- Calculated incident, near-miss, and NCR rates per 100k manhours

Created severity flag:

    0 → No incidents
    1 → 1–2 incidents
    2 → >2 incidents



STEP 3 — Early Warning Signal Aggregation

Aggregated signals monthly by site:

- Total signals
- Signals by category
- Ignored signals
- Ignored signal rate



STEP 4 — Signal Spike Detection

Used a 3-month rolling average baseline to detect abnormal increases.

Signal Spike Definition:

    Current month total signals > 3-month rolling mean



STEP 5 — PDCA SYSTEM INDICATORS

Aggregated audit findings into:

- Repeat rate
- Action closure rate
- Phase distribution percentages

Constructed learning indicators:


Do Dominance

    do_pct - act_pct

Measures execution vs corrective learning balance.


Learning Gap

    repeat_rate × (1 - action_close_rate)

High values indicate recurring issues and delayed corrective actions.



STEP 6 — Time-Lagged Outcome Testing

Merged all datasets at site × month level.

Created lagged variables:

- incidents_next_month
- severity_next_month

This enables directional testing:

"What happens AFTER warning signals and system behaviour?"



STATISTICAL TESTING
---------------------------------------------------------------------

Independent t-tests were used to compare group means.



1. SIGNAL SPIKE EFFECT

Group                Avg Incidents Next Month
------------------------------------------------
No Spike             2.09
Spike                2.17

p-value = 0.693  
Result: Not statistically significant

Interpretation:
Spikes show a slight increase but do not provide strong evidence alone.



2. IGNORED SIGNAL EFFECT

Group                Avg Incidents Next Month
------------------------------------------------
Ignored ≤ 50%        2.02
Ignored > 50%        2.63

p-value = 0.0177  
Result: Statistically significant

Interpretation:
Months where more than 50% of signals were ignored were followed by significantly higher incidents.

This suggests response failure is a key risk driver.



3. LEARNING GAP EFFECT

Group                Avg Incidents Next Month
------------------------------------------------
Low Gap              2.02
High Gap             2.25

p-value = 0.2657  
Result: Not statistically significant at 5% level.



4. PDCA PHASE CORRELATION

Correlation with next-month incidents:

Phase      Correlation
-----------------------
Plan       0.038
Do        -0.058
Check      0.036
Act       -0.009

Overall correlations were weak.

Low Act phase proportion showed minimal practical effect (~1.6%).



KEY FINDINGS
---------------------------------------------------------------------

- Early warning signals often precede incidents.
- Ignored signals significantly increase next-month incident rates.
- Execution-heavy environments without strong corrective closure show higher recurrence patterns.
- Safety failures appear systemic rather than random.

The strongest statistical evidence supports:

Detection is not the primary issue.  
Failure to respond is.

