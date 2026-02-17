SAFETY EARLY WARNING SIGNALS & PDCA EFFECTIVENESS ANALYSIS
=============================================================


OVERVIEW
-------------------------------------------------------------

This project examines whether early safety warning signals and PDCA system effectiveness are associated with future safety incidents.

The focus is not prediction, but structured evaluation:

- Do warning signals appear before incidents?
- Does weak organisational learning contribute to repeat issues?

The analysis is:
- Time-aware
- Rule-based
- Aligned with PDCA / audit maturity thinking

All data used in this repository is simulated for analytical demonstration purposes.



DATA DESCRIPTION
-------------------------------------------------------------

Three datasets represent different layers of a typical safety management system.



1. MONTHLY SAFETY SNAPSHOT (OUTCOMES)
-------------------------------------------------------------

Represents what actually happened:

- Incidents
- Near misses
- NCRs
- Manhours

These are converted into:

- Rates per 100,000 manhours
- Severity bucket classification (0 / 1–2 / >2 incidents)

This provides a consistent outcome baseline across sites.



2. EARLY WARNING SIGNALS (LEADING INDICATORS)
-------------------------------------------------------------

Captures operational safety observations:

- Near misses
- Unsafe acts
- Overdue inspections
- Training gaps
- Equipment defects

Signals are aggregated monthly by site.

An ignored_signal_rate metric is calculated to measure response quality.

This separates:

Detection  →  Warnings observed  
Response   →  Warnings closed  



3. PDCA EFFECTIVENESS (SYSTEM LEARNING)
-------------------------------------------------------------

Derived from audit findings:

- PDCA phase of failure (Plan / Do / Check / Act)
- Repeat finding rate
- On-time action closure rate

Two composite indicators are created:

Do Dominance  
= Difference between execution-related and improvement-related findings.

Learning Gap  
= Repeat rate × delayed action rate  
  (Joint learning failure indicator)

This dataset captures system learning behaviour rather than incident volume.



ANALYSIS APPROACH
-------------------------------------------------------------

The analysis follows a structured sequence:

1. Prepare monthly outcomes  
2. Aggregate early warning signals  
3. Construct learning indicators  
4. Merge datasets at site × month level  
5. Apply one-month lag to outcomes  
6. Perform statistical validation  

Lagging outcomes ensures directional comparison:

"What happened AFTER system behaviour and warning signals?"



STATISTICAL VALIDATION
-------------------------------------------------------------

Group comparisons were tested using independent t-tests.


Signal Spike Effect

- Signal spike months showed slightly higher next-month incidents.
- The difference was not statistically significant (p ≈ 0.69).

Interpretation:
Abnormal signal volume alone does not strongly explain incident increases.



Ignored Signal Effect

- Months with high ignored signal rates (> 50%) showed significantly higher next-month incidents.
- This result was statistically significant (p ≈ 0.018).

Interpretation:
Response failure, rather than detection failure, is more strongly associated with adverse outcomes.

This was the most statistically robust finding in the analysis.



Learning Gap Effect

- Higher learning gap months showed moderately higher next-month incidents.
- The difference was not statistically significant (p ≈ 0.27).

Interpretation:
Learning failures may be interaction-driven rather than linearly predictive on their own.



PDCA Phase Correlation

- Linear correlations between individual PDCA phase proportions and next-month incidents were weak.

Interpretation:
System behaviour is likely more complex than a simple one-variable relationship.



KEY INSIGHTS
-------------------------------------------------------------

- Warning signals alone are not sufficient predictors of incidents.
- The strongest observable relationship was between ignored signals and future incidents.
- Organisational response quality appears more important than raw signal volume.
- PDCA imbalance and learning failures likely influence outcomes through interaction effects rather than direct linear relationships.



CONCLUSION
-------------------------------------------------------------

This analysis demonstrates that:

- Early warning systems generate meaningful signals.
- The quality and timeliness of response plays a larger role than detection volume.
- System learning behaviour is complex and not fully captured by single metrics.

Rather than proving simple predictive relationships, the study highlights the importance of validating assumptions with statistical testing.

The results emphasise that improving response discipline may be more impactful than increasing inspection intensity.
