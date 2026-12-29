---
name: ab-test-decision-report
owner: launifycorp
category: Product
description: Turns the results of a finished A/B test into a decision report. Checks first whether the test can be read at all (split mismatch, early stopping, missing users), then runs a script that tests the main metric for a worthwhile gain and each guardrail for a tolerable loss, including per-session metrics. Output: one outcome from a fixed rule table, intervals in plain words, options and open questions. A person decides whether to ship.
version: v1
license: MIT
updated: 2026-12-29
recommended: false
security_checked: true
url: https://emdly.com/skills/launifycorp/ab-test-decision-report
raw: https://emdly.com/raw/launifycorp/ab-test-decision-report.md
install: npx @emdly/cli add launifycorp/ab-test-decision-report
---

# A/B test decision report

This report goes to the person who decides whether a tested change ships. It must tell them three things: whether the test can be read at all, what the data proves and does not prove about each metric, and which decision the pre-agreed rule leads to. "Not significant" is never written as "no effect", and "no significant harm" is never written as "safe". Those two sentences cause most bad ship decisions.

The numbers come from a script, not from mental arithmetic. The agent recommends; a named person decides.

## When to use
- An A/B or A/B/n test has ended and someone asks "did it win?" or "can we ship it?".
- A testing tool shows a green "95% confidence" badge and the team wants a second look before rollout.
- Results are mixed: the main metric is up, something else is down or unclear.
- A test ended flat and the team must choose between dropping the idea and running longer.

**Do not use it for:**
- Before/after comparisons, or users who chose their own variant. Without random assignment the method has nothing to stand on. Say so and stop.
- Bandits or any test whose traffic split moved with the results. Pooled counts are biased there.
- Marketplace or social tests where one arm affects the other (shared stock, drivers, message threads). Users are not independent.
- Reading a Bayesian or always-valid sequential result from a testing tool. Use steps 1, 2, 6 and 7, and quote the tool's own interval instead of running the script's metric tests.

## Input
| Input | Required | If it is missing |
|---|---|---|
| Units assigned per arm and the planned split | Yes | Stop. Without it nobody can tell whether the arms are comparable. |
| What was randomized (user, account, device, session) | Yes | Ask. Do not infer it from the metric name. |
| Per-arm sums for each metric (six columns, step 3), or unit-level rows to build them | Yes | With only a count of converted units and assigned units, a conversion metric still works: `sum_y = sum_y2 = sum_yd = conversions`, `sum_d = sum_d2 = units`. For revenue or ratio metrics, ask for the sums. A mean without a variance cannot be tested. |
| Primary metric, chosen before launch | Yes | Ask who can confirm it. If nobody can, label every metric `exploratory`; the best possible outcome is then `RERUN TO CONFIRM`. |
| Start and end dates, planned sample or duration, who looked early and why it stopped | Yes | Write `stopping rule: (not stated)`. A win is then capped at `RERUN TO CONFIRM`. |
| Smallest lift worth shipping (`limit_pct` of the primary) | No | Leave it blank. The script uses 0, and the report says `minimum worthwhile lift: (not stated)`. |
| Tolerated loss for each guardrail (`limit_pct` of the guardrail) | No | Leave it blank. The verdict is `NO MARGIN SET`. Ask the metric's owner for the number **before** showing them the result. |
| Lift the test was sized for (`mde_pct`) | No | Leave it blank. The power figure is omitted. |

Ask for everything missing in one message. Never invent a margin, a plan or a date.

## Step 1: Freeze the plan before looking at results
Write `plan.csv` first. Changing a role or a limit after seeing the numbers turns the test into a search for a flattering metric.

- **Primary:** what the change was built to move. Usually one. The script splits the error budget across primaries × treatment arms, because each is another chance to win.
- **Guardrail:** what must not get worse. Its error budget is not split, because all guardrails must pass (Spotify Engineering, "Risk-Aware Product Decisions", 2024).
- **Everything else** is exploratory. List it in the report without a verdict.

If a role was changed after launch, keep the original role and note the change.

## Step 2: Check that the test can be read
Work through these in order. A `STOP` ends the analysis: publish the no-read report (second example) and no metric numbers, because a number shown once gets quoted forever.

| Check | How | Result |
|---|---|---|
| Sample ratio mismatch (SRM) | The script's chi-square test on **assigned** units | p < 0.0005 → STOP. This is the threshold Microsoft's platform uses. Never judge by eye: 50.6/49.4 is fine at 1,000 users and broken at 1,000,000. |
| Units in both arms | Count units with more than one arm | Over 1% of units → STOP [judgment]. Below that, remove them from all arms and report the count. |
| Whole weeks | End date − start date + 1 | Under 7 days → cap at `RERUN TO CONFIRM`. Microsoft advises at least a week because of weekday effects. Not a multiple of 7 → note which weekdays count twice. |
| Equal follow-up | Does the last user to enter have the full metric window? | If not, cut late entrants from **all** arms by entry date, never by behaviour. |
| Filters | List every exclusion (bots, outliers, staff) | A filter must not depend on the arm. Capping outliers inside each arm separately can push false positives to 43% (André 2021, cited in Kohavi et al. 2022). Cap on pooled data or not at all. |
| Early stopping | Compare the actual end with the plan | See the next table. |

**Early stopping.** Looking is harmless; stopping, or extending, because of what was seen is not. Checking after every observation and stopping at the first p < 0.05 gives 26.1% false wins instead of 5% (Evan Miller, "How Not To Run an A/B Test").

| What happened | Fourth argument to the script |
|---|---|
| Ran to the planned end, whatever was seen on the way | none (0.05) |
| Stopped or extended on results after 1 / 2 / 3 / 5 / 10 looks | 0.029 / 0.022 / 0.018 / 0.014 / 0.010 (Miller's table; between two rows, take the smaller number) |
| More than 10 looks, or nobody knows how many | none, and cap at `RERUN TO CONFIRM` |

**Finding the cause of an SRM.** It is a symptom, and the missing users are often the ones the change affected most. In a Microsoft example, a better variant looked worse because its most active users were filtered out as bots. Do not reweight or trim the arms back to balance. Check, in this order:
1. **One segment?** Add rows per browser, platform, country and entry day to `assigned.csv`. One failing segment with clean others points to a redirect, a crash or lost logging there.
2. **A trigger condition?** If the analysis covers only users who "saw" the feature, run the SRM test on everyone assigned. If that passes, the trigger is the fault: often control never logs that it would have shown the feature.
3. **From day one, or from a date?** A start date points to a deploy or a ramp-up. Pooling days with different splits also breaks the ratio by itself.
4. **More users in the new arm?** Often faster loading or more activity, so more of them get logged at all.

## Step 3: Build the sums per randomized unit
Sum up each **randomized unit** first, then aggregate. When users are randomized but the metric is per session, order or page view, rows from one user are not independent. Treating them as independent understates the error: in Deng et al. (2018) the naive standard error was 0.0052 where the true one was 0.0090. An ordinary z-test on clicks/sessions makes exactly this mistake.

For each unit, `y` is the numerator and `d` the denominator. Conversion or revenue per user: `d = 1`. Sessions with an error: `y` = failed sessions, `d` = sessions. Start from the assignment table, so that users who did nothing count as zeros. Starting from the events table silently drops them.

```sql
WITH per_unit AS (                 -- one row per assigned unit, zeros included
  SELECT a.arm, a.unit_id,
         COALESCE(SUM(e.failed), 0) AS y,      -- numerator
         COUNT(e.unit_id)           AS d       -- denominator; use 1 for per-user metrics
  FROM assignments a
  LEFT JOIN sessions e
    ON e.unit_id = a.unit_id
   AND e.started_at >= a.first_exposed_at
   AND e.started_at <  a.first_exposed_at + 7  -- same window for everyone (days)
  WHERE a.first_exposed_at <= :last_closed_date -- later entrants have no full window
  GROUP BY a.arm, a.unit_id
)
SELECT 'error_sessions' AS metric, 'all' AS segment, arm, COUNT(*) AS units,
       SUM(y) AS sum_y, SUM(y*y) AS sum_y2, SUM(d) AS sum_d, SUM(d*d) AS sum_d2, SUM(y*d) AS sum_yd
FROM per_unit GROUP BY arm;
```

Adapt names and date arithmetic to the database, and run it read-only. Cast to a decimal or float type if `y*y` could overflow. `units` must equal the assigned count in `assigned.csv`; the script warns when it does not. Apply the same entry cut-off to both files.

**Segments:** only those defined before exposure (device at entry, country, new or returning). A segment the change can influence, such as "users who opened the new page", compares different people. Write them as `dimension=value`.

## Step 4: Run the script
Save as `readout.py` and run `python3 readout.py assigned.csv plan.csv stats.csv`. The first arm in `assigned.csv` is the control. A `KeyError` means an arm or segment is missing from `stats.csv`; fix the file, not the script.

```python
"""Usage: python3 readout.py assigned.csv plan.csv stats.csv [alpha]   (no packages needed)"""
import csv, math, sys
from statistics import NormalDist
N = NormalDist()
rows = lambda p: list(csv.DictReader(open(p, newline="", encoding="utf-8")))

def chi2_p(x, df):                      # upper tail of the chi-square distribution
    q, k = (math.erfc(math.sqrt(x/2)), 1) if df % 2 else (math.exp(-x/2), 2)
    while k < df:
        q += (x/2)**(k/2) * math.exp(-x/2) / math.gamma(k/2 + 1); k += 2
    return q

def rate(r):                            # metric value and delta-method variance
    k, y, y2, d, d2, yd = (float(r[c]) for c in
        ("units", "sum_y", "sum_y2", "sum_d", "sum_d2", "sum_yd"))
    my, md = y/k, d/k
    vy, vd, c = y2/k - my*my, d2/k - md*md, yd/k - my*md
    m = my/md
    return m, (vy - 2*m*c + m*m*vd) / (k*md*md)

def compare(c, t):                      # relative change, its SE, p of the difference
    (mc, vc), (mt, vt) = rate(c), rate(t)
    se = math.sqrt(vt/mc**2 + mt**2*vc/mc**4)
    return mc, mt, mt/mc - 1, se, 2*(1 - N.cdf(abs(mt - mc)/math.sqrt(vc + vt)))

assigned, plan, stats = map(rows, sys.argv[1:4])
base_alpha = float(sys.argv[4]) if len(sys.argv) > 4 else 0.05
srm_failed = False
for seg in dict.fromkeys(r["segment"] for r in assigned):
    a = [r for r in assigned if r["segment"] == seg]
    n, w = sum(int(r["assigned"]) for r in a), sum(float(r["planned_share"]) for r in a)
    x = sum((int(r["assigned"]) - n*float(r["planned_share"])/w)**2 /
            (n*float(r["planned_share"])/w) for r in a)
    p = chi2_p(x, len(a) - 1)
    bad = p < 0.0005
    srm_failed |= bad and seg == "all"
    print(f"SRM {seg}: n={n} chi2={x:.3f} p={p:.3g} {'FAIL' if bad else 'ok'}")
if srm_failed:
    sys.exit("NO READ: sample ratio mismatch. Metric results withheld.")

size = {r["arm"]: int(r["assigned"]) for r in assigned if r["segment"] == "all"}
arms = [r["arm"] for r in assigned if r["segment"] == "all"]   # first row = control
wins = sum(m["role"] == "primary" for m in plan) * (len(arms) - 1)
for m in plan:
    get = {(r["segment"], r["arm"]): r for r in stats if r["metric"] == m["metric"]}
    sign = 1 if m["better"] == "up" else -1
    alpha = base_alpha/wins if m["role"] == "primary" else base_alpha
    z = N.inv_cdf(1 - alpha/2)
    z80 = z + N.inv_cdf(0.8)            # effect seen 80% of the time, in SEs
    for arm in arms[1:]:
        c, t = get[("all", arms[0])], get[("all", arm)]
        for r in (c, t):
            if int(r["units"]) != size[r["arm"]]:
                print(f"WARN {m['metric']} {r['arm']}: units {r['units']} != assigned {size[r['arm']]}")
        if rate(c)[0] <= 0:
            print(f"SKIP {m['metric']} {arm}: control is zero or negative, no relative change"); continue
        mc, mt, rel, se, p = compare(c, t)
        lo, hi = sorted((sign*(rel - z*se), sign*(rel + z*se)))   # + is always better
        limit = float(m["limit_pct"] or 0)/100
        extra = ""
        if m["role"] == "primary":
            v = ("HARM" if hi < 0 else "WIN" if lo >= limit else "WIN, SIZE UNPROVEN" if lo > 0
                 else "FLAT" if hi < limit else "INCONCLUSIVE")
            if m["mde_pct"]:
                mde = float(m["mde_pct"])/100
                need = math.ceil(2 * z80**2 * rate(c)[1]*float(c["units"]) / (mde*mc)**2)
                extra = f" needed_per_arm={need} power_at_mde={N.cdf(mde/se - z):.0%}"
        else:
            v = ("WORSE" if hi < 0 and lo <= -limit else "NO MARGIN SET" if not limit else 
                 "WORSE WITHIN MARGIN" if hi < 0 else "PASS" if lo > -limit else "UNPROVEN")
            if limit:
                extra = f" size_factor_to_prove={(z80*se/limit)**2:.1f}"
        print(f"{m['role']} {m['metric']} {arm}: {mc:.5g} -> {mt:.5g} rel={rel:+.2%} "
              f"better_by=[{lo:+.2%}, {hi:+.2%}] p={p:.3g} detectable={z80*se:.2%}{extra} => {v}")
        dims = dict.fromkeys(s.split("=")[0] for s, _ in get if s != "all")
        for dim in dims:                # Cochran's Q: do the segments really differ?
            e = [(s, *compare(get[(s, arms[0])], get[(s, arm)])[2:4])
                 for s in dict.fromkeys(s for s, _ in get) if s.startswith(dim + "=")]
            w = [1/x[2]**2 for x in e]
            mean = sum(a*x[1] for a, x in zip(w, e))/sum(w)
            q = sum(a*(x[1] - mean)**2 for a, x in zip(w, e))
            print("  " + "; ".join(f"{s} {r:+.2%} +/-{1.96*g:.2%}" for s, r, g in e) +
                  f" | differ? p={chi2_p(q, len(e) - 1):.3g} (needs < {0.05/len(dims):.3g})")
```

`better_by` is a confidence interval turned so that plus is always better, also for metrics where lower is good. `detectable` is the change the test would catch 80% of the time. Never compute "observed power" from the measured lift: it only restates the p-value (Kohavi et al. 2022).

**Few conversions or heavy tails.** The normal approximation needs roughly 355 × skewness² units per arm (rule of Kohavi et al. 2014, quoted in the 2022 paper). For a low conversion rate that works out at about 355 conversions per arm. Below that, also run Fisher's exact test on the converted / not-converted counts. For revenue below its own threshold, run a permutation test on unit totals. If the two methods land on different sides of the threshold, the verdict is `INCONCLUSIVE`.

## Step 5: Read each verdict literally
| Verdict | What is proven | Sentence to use |
|---|---|---|
| `WIN` | Whole interval is at or above the worthwhile lift | "Better by between X and Y." |
| `WIN, SIZE UNPROVEN` | Better than zero, but maybe by less than is worth shipping | "Better, but the gain may be as small as X." |
| `FLAT` | Any gain is smaller than the worthwhile lift | "We can rule out a gain of Z or more." |
| `INCONCLUSIVE` | Neither a worthwhile gain nor its absence | "The test could not tell. It fits anything from X to Y." |
| `HARM` / `WORSE` | Worse than control; for `WORSE`, possibly beyond the margin | "Worse by between X and Y." |
| `WORSE WITHIN MARGIN` | Worse, but less than the tolerated loss | "A real loss, inside the limit you set." |
| `PASS` | Loss beyond the margin is ruled out | "Any loss is smaller than the agreed Z." |
| `UNPROVEN` | A loss beyond the margin is still possible | "Not shown to be safe. It could be up to X worse." |
| `NO MARGIN SET` | Nothing, because nobody said what is acceptable | "Could be up to X worse. Is that acceptable?" |

**Before believing a WIN:**
- **Too good.** A lift above 3 × `mde_pct` [judgment] is a bug until shown otherwise (Twyman's law: a surprising figure is usually wrong). Check double-fired events, changed tracking and the filters first. Until that is done, cap at `RERUN TO CONFIRM`.
- **Low power.** With `power_at_mde` under 50%, a significant lift is badly exaggerated (Gelman and Carlin 2014, cited in Kohavi et al. 2022). State the direction only and give no size.
- **Barely significant.** p < 0.05 does not mean a 5% chance of being wrong. If one idea in ten really works, 22% of significant wins at 80% power are false (Kohavi et al. 2022, Table 2). For p between 0.01 and 0.05, add `replicate before building on this` [judgment, anchored on that table].
- **Forecasts.** Give the interval, never the point estimate times a year of traffic. Winning estimates run high because they were picked for winning.

**Segments.** Look only at the `differ?` line. "Significant on desktop, not on mobile" is not a difference between desktop and mobile. If `differ?` is at or above the printed limit, write `no evidence that segments differ`. If it is below, report it as an idea for the next test, never as a reason to ship to one segment now.

**Fading effect.** Build the primary's sums again for events in the first and second half of the test. If the second-half lift is under half of the first [judgment], write `effect may be fading` and recommend a holdback group. No threshold for this is established, and halves are noisy, so it never changes the outcome by itself.

## Step 6: Map verdicts to one outcome
Take the first row that matches, separately for each treatment arm.

| # | Situation | Outcome |
|---|---|---|
| 1 | A `STOP` in step 2 | `NO READ`: fix the cause and rerun |
| 2 | Any `HARM` or `WORSE` | `DO NOT SHIP` |
| 3 | A win, but a `RERUN TO CONFIRM` cap applies (Input table, step 2 or step 5) | `RERUN TO CONFIRM` |
| 4 | A win, and a guardrail is `WORSE WITHIN MARGIN` | `TRADE-OFF`: put gain and loss side by side; the owner of the harmed metric must agree. List any `UNPROVEN` guardrail next to it |
| 5 | A win, and a guardrail is `UNPROVEN` or `NO MARGIN SET` | `HOLD`: offer the three options below |
| 6 | `WIN`, all guardrails `PASS` | `SHIP` |
| 7 | `WIN, SIZE UNPROVEN`, all guardrails `PASS` | `SHIP IF CHEAP TO KEEP`: name the upkeep cost the owner must weigh |
| 8 | Every primary `FLAT` | `DROP`, unless there is a reason other than this metric |
| 9 | Anything else | `UNDECIDED`: more data or a bolder change; give `needed_per_arm` |

With several primaries, "a win" means at least one `WIN` or `WIN, SIZE UNPROVEN` and no `HARM`. This follows Spotify's published rule: at least one success metric better, every guardrail shown non-inferior, no sign of deterioration, no failed quality check.

**The three options for `HOLD`:**
- **Collect more:** total sample = current total × `size_factor_to_prove`. That assumes the true effect on the guardrail is zero; if it is really worse, more data will prove the harm instead. Fix the new end date now and count this as one look.
- **Staged rollout** with a control group kept, and a written stop value for the guardrail.
- **Accept the risk:** the metric's owner agrees in writing to the worst case shown.

**Two winning arms.** Beating control does not rank them. Rerun the script with only those two arms in both files. If neither wins, write `B and C are not distinguishable` and choose by cost.

## Step 7: Write the report
Keep it under 60 lines. Outcome first. Give every interval in relative terms and once in units people can picture, such as orders per 1,000 visitors. Use "confidence interval", not "95% probability that B is better".

> Thresholds above are defaults; report the thresholds you used.

## Output format
Deliver the report, plus `assigned.csv`, `plan.csv`, `stats.csv` and the raw script output, so that anyone can repeat it.

**Example input** (invented shop, shop.example.com). Users were split 50/50 between the old checkout and a one-page checkout. The plan: 153,600 users per arm for a 5% lift on a 4.0% purchase rate. The team's message: "p = 0.003, up 5.3%, errors not significant. Desktop is significant and mobile isn't, so let's ship to desktop today."

`assigned.csv`
```
segment,arm,planned_share,assigned
all,control,0.5,154329
all,one_page,0.5,153583
device=mobile,control,0.5,95740
device=mobile,one_page,0.5,95407
device=desktop,control,0.5,58589
device=desktop,one_page,0.5,58176
```
`plan.csv`
```
metric,role,better,mde_pct,limit_pct
purchase,primary,up,5,2
revenue_per_user,guardrail,up,,2
error_sessions,guardrail,down,,5
```
`stats.csv`
```
metric,segment,arm,units,sum_y,sum_y2,sum_d,sum_d2,sum_yd
purchase,all,control,154329,6101,6101,154329,154329,6101
purchase,all,one_page,153583,6393,6393,153583,153583,6393
purchase,device=mobile,control,95740,2921,2921,95740,95740,2921
purchase,device=mobile,one_page,95407,3040,3040,95407,95407,3040
purchase,device=desktop,control,58589,3180,3180,58589,58589,3180
purchase,device=desktop,one_page,58176,3353,3353,58176,58176,3353
revenue_per_user,all,control,154329,401411.22,46480395.36,154329,154329,401411.22
revenue_per_user,all,one_page,153583,412290.7,45744863,153583,153583,412290.7
error_sessions,all,control,154329,5625,5901,237178,492370,11697
error_sessions,all,one_page,153583,5794,6090,236737,492479,12063
```
Script output
```
SRM all: n=307912 chi2=1.807 p=0.179 ok
SRM device=mobile: n=191147 chi2=0.580 p=0.446 ok
SRM device=desktop: n=116765 chi2=1.461 p=0.227 ok
primary purchase one_page: 0.039532 -> 0.041626 rel=+5.30% better_by=[+1.68%, +8.91%] p=0.00325 detectable=5.17% needed_per_arm=152556 power_at_mde=77% => WIN, SIZE UNPROVEN
  device=mobile +4.44% +/-5.22%; device=desktop +6.19% +/-5.01% | differ? p=0.635 (needs < 0.05)
guardrail revenue_per_user one_page: 2.601 -> 2.6845 rel=+3.21% better_by=[-1.51%, +7.93%] p=0.176 detectable=6.75% size_factor_to_prove=11.4 => PASS
guardrail error_sessions one_page: 0.023716 -> 0.024474 rel=+3.20% better_by=[-6.98%, +0.59%] p=0.0928 detectable=5.41% size_factor_to_prove=1.2 => UNPROVEN
```

**Example report**
```
# One-page checkout: test report
Outcome: HOLD. Purchases went up, but the test does not show that errors stay within your limit.
Decision needed from: Head of Checkout. Decided: (not yet)

## Can the test be read? Yes
| Check | Result |
|---|---|
| Split 154,329 / 153,583, planned 50/50 | ok, p = 0.18 (limit 0.0005) |
| Users in both arms | 212 of 308,124 (0.07%), removed from both |
| Entry 2026-03-02 to 2026-03-22, 7-day window closed 2026-03-29 | 21 days, 3 whole weeks |
| Planned sample 307,200 in total | reached: 307,912 |
| Early stopping | dashboard viewed daily, ran to the planned end; threshold stays 0.05 |
| Filters | staff accounts, by account list, same in both arms |

## What the test shows
| Metric | Role | Control | One-page | Better by (95% CI) | Limit | Verdict |
|---|---|---|---|---|---|---|
| Purchase rate | primary | 3.95% | 4.16% | +1.7% to +8.9% | gain of 2% | WIN, SIZE UNPROVEN |
| Revenue per user | guardrail | 2.60 EUR | 2.68 EUR | -1.5% to +7.9% | loss of 2% | PASS |
| Sessions with an error | guardrail | 2.37% | 2.45% | -7.0% to +0.6% | loss of 5% | UNPROVEN |
| Support contacts | exploratory | (not supplied) | (not supplied) | — | — | — |

- Purchases: better, but the gain may be as small as 1.7%, just under the 2% you called
  worthwhile. Per 1,000 visitors that is 0.7 to 3.5 extra purchases (best estimate 2.1).
- Errors: not shown to be safe. "Not significant" (p = 0.09) is not the same as fine:
  the error rate could be up to 7.0% higher, and your limit is 5%.
- Desktop and mobile: no evidence that segments differ (p = 0.64). Desktop +6.2% and
  mobile +4.4% fit one common effect, so there is no case for shipping to desktop only.
- Fading effect: not checked, daily events were not supplied.

## Options
1. Collect more: about 1.2 x the current sample, 370,000 users in total. This settles the
   errors only if the true change is near zero; the trend so far points the wrong way.
2. Staged rollout with 10% kept on the old checkout. Stop value for errors: you set it.
3. Accept an error rate up to 7.0% higher, confirmed in writing by the owner of checkout errors.
Suggested: look at the error logs of the one-page arm first. A fixable bug beats all three.

## Questions
- Which error types rose? The export has only a count per session.

Thresholds used: SRM 0.0005, alpha 0.05, worthwhile gain 2%, loss limits 2% and 5%.
```

**Example of a refusal** (another invented test)
```
# New homepage banner: test report
Outcome: NO READ. The groups are not comparable, so no metric results are given.
| Group | control | new_banner | p | |
|---|---|---|---|---|
| All | 20,418 | 19,604 | 0.00005 | FAIL |
| Safari | 6,120 | 5,310 | below 0.000001 | FAIL |
| Other browsers | 14,298 | 14,294 | 0.98 | ok |
About 810 Safari users are missing from the new_banner arm. Other browsers are clean.
Next: check whether the banner script blocks or delays tracking in Safari, fix it, rerun.
Do not analyse "everyone except Safari" as a replacement: that group was chosen after the fact.
```

## Edge cases
- **No random assignment or no control.** Say "this is not an A/B test" and stop. Offer to describe the before/after change without a causal claim.
- **Only a dashboard screenshot.** Read off assigned units and conversions and run the conversion metric. Mark other metrics `cannot test: no variance supplied`.
- **Empty arm or a metric with zero events.** Report `no events recorded` and ask whether tracking worked. Zero events in one arm only is a tracking fault until shown otherwise.
- **Malformed file.** Duplicate unit rows, mixed currencies, or conversions above assigned units: name the rows and stop. Do not deduplicate by guess.
- **Units randomized by account.** Accounts are the units, users are `d`. With fewer than 200 accounts per arm [judgment], add a permutation test over accounts.
- **Uneven split such as 90/10.** The SRM test handles it. On skewed metrics the error rates of the tails drift: 5.4% instead of 2.5% on one side in the 2022 simulation. Add a permutation test for revenue.
- **Percentiles, such as p95 load time.** The script cannot test them. Use the share of loads over a fixed limit as the metric.
- **Zero or negative control value, such as profit.** The script prints `SKIP`. Report the absolute difference with a bootstrap over units.
- **More than 20 metrics or segments.** Give verdicts to primaries and guardrails only, and state how many others exist.

## Common mistakes and how to spot them
| Mistake | How it shows |
|---|---|
| Users with no activity were dropped | `WARN units != assigned`, or a conversion rate far above the usual one |
| Sessions tested as if they were users | `units` equals the session count, `sum_d` equals `units` on a per-session metric |
| Relative and absolute lift mixed up | 4.0% → 4.2% called "0.2% lift": it is 0.2 points, or 5% relative |
| Metric swapped after the fact | The report's primary is not the one in the test ticket |
| Lift added up across tests | A sum of point estimates from winners only; it overstates the total |

## Quality checklist
- [ ] `plan.csv` was written before the script ran, and any later role change is noted.
- [ ] SRM was tested on assigned units, not on active or converted ones.
- [ ] Every number in the report appears in the script output or the input, or is a simple product of two that do (per 1,000 visitors, total sample).
- [ ] No sentence says "no effect", "no impact" or "safe" unless the verdict is `FLAT` or `PASS`.
- [ ] Every `UNPROVEN` line states the worst case and the limit.
- [ ] The outcome matches the first fitting row in step 6.
- [ ] No segment result is used as a reason to ship.
- [ ] Missing facts read `(not stated)`, `(not supplied)` or `not checked`.

## Stop and hand back
Halt and name the person who decides when:
- **The change should go live, roll back or change traffic.** The agent never touches flags, splits or the running test. The product owner does, after an explicit yes.
- **A guardrail has no margin.** The metric's owner sets it. Choosing it after seeing the result is choosing the result.
- **The test affects prices, credit, hiring, health or safety, or shows harm to a protected or vulnerable group.** An average win does not settle it. Legal or the responsible lead decides.
- **Someone asks for a different metric, segment or cut-off to turn the outcome into a win.** Keep the original result in the report and record the request as exploratory.

## License
MIT
