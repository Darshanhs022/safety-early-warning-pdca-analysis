SAFETY EARLY WARNING SIGNALS & PDCA EFFECTIVENESS ANALYSIS
=========================================================

OVERVIEW
--------

This project looks at whether early safety warning signals and PDCA system
effectiveness influence future safety incidents.

The focus is NOT on prediction, but on understanding:

- whether warning signs tend to appear before incidents, and
- whether gaps in organisational learning explain why issues repeat.

The analysis is time-aware, rule-based, and aligned with PDCA / audit
maturity thinking.


DATA DESCRIPTION
----------------

Three datasets are used, each representing a different part of the safety
system.


1. MONTHLY SAFETY SNAPSHOT (OUTCOMES)
------------------------------------

This dataset represents what actually happened:

- Incidents
- Near misses
- NCRs
- Manhours

These are converted into rates and severity buckets to allow fair comparison
across sites.


2. EARLY WARNING SIGNALS (LEADING INDICATORS)
---------------------------------------------

This dataset captures what was noticed early:

- Near misses
- Unsafe acts
- Overdue inspections
- Training gaps
- Equipment defects

Each signal has an associated action closure status, which allows analysis of
ignored warnings.


3. PDCA EFFECTIVENESS (SYSTEM LEARNING)
--------------------------------------

This dataset reflects organisational learning behaviour derived from audit
findings:

- PDCA phase of failure (Plan / Do / Check / Act)
- Whether findings are repeated
- Whether corrective actions were closed on time

This dataset helps explain WHY problems persist, not how many occur.


ANALYSIS APPROACH
-----------------

The analysis follows a step-by-step logical flow, keeping datasets separate
until meaningful indicators are created.


STEP 1 — PREPARE MONTHLY SAFETY OUTCOMES
---------------------------------------

- Data is sorted by site and month
- Incident, near-miss, and NCR rates are calculated per 100,000 manhours
- A simple incident severity flag is created:

    0 → No incidents
    1 → 1–2 incidents
    2 → More than 2 incidents

This provides a stable outcome baseline.


STEP 2 — AGGREGATE EARLY WARNING SIGNALS
---------------------------------------

- Raw signal types are grouped into:
    - Behavioural
    - Systemic
    - Technical

- Signals are aggregated monthly by site:
    - Total signals
    - Signals by category
    - ignored_signal_rate (signals not closed)

This helps separate detection from response.


STEP 3 — DETECT SIGNAL SPIKES
-----------------------------

To identify abnormal increases in warnings:

- A 3-month rolling average of total signals is calculated per site
- A signal_spike flag is created when current signals exceed this baseline

This mirrors practical early warning logic without relying on complex models.

Observation:
Signal spikes occurred intermittently rather than continuously, which suggests
meaningful variation rather than noise.


STEP 4 — MEASURE PDCA SYSTEM BEHAVIOUR
-------------------------------------

Audit findings are converted into monthly system indicators:

- Distribution of findings across PDCA phases
- Repeat finding rate
- On-time action closure rate

From these, two learning indicators are constructed:

Do Dominance:
- Difference between execution-related failures and improvement-related failures
- High values indicate strong execution focus but weaker corrective learning

Learning Gap:
- Joint indicator combining:
    - repeated problems, and
    - delayed corrective actions
- High values occur only when problems repeat AND fixes are delayed


STEP 5 — COMBINE DATA AND APPLY TIME LAG
---------------------------------------

- All datasets are merged at site × month level
- Safety outcomes are lagged by one month to avoid same-month correlation

This allows analysis of:
"What happened AFTER the warnings and system behaviour?"


KEY FINDINGS
------------

1) Early warning signals precede incidents
------------------------------------------

Months flagged with signal_spike = TRUE showed higher average incidents and
severity in the following month compared to non-spike months.

This suggests that warning signs are often present before outcomes worsen.


2) Ignored signals are strongly associated with worse outcomes
--------------------------------------------------------------

Months with a high ignored signal rate (> ~50%) were followed by:

- higher incident counts
- higher severity categories

This indicates that response failure, rather than detection failure, is a key
risk driver.


3) PDCA imbalance explains repeat failures
------------------------------------------

Sites/months with BOTH:

- high do_dominance, AND
- high learning_gap

showed higher recurrence of incidents in subsequent months.

This confirms that issues persist when:

- execution outpaces learning, and
- corrective actions are delayed.


CONCLUSION
----------

The analysis shows that safety failures are largely systemic rather than
accidental.

- Early warning signals are present
- The main weakness lies in delayed response and weak learning loops
- PDCA "Act" phase effectiveness plays a critical role in preventing repeat
  incidents

Improving organisational learning speed can have a greater impact than adding
more controls or inspections.
