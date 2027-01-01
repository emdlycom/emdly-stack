---
name: survey-preflight
owner: launifycorp
category: Research
description: Gets a survey ready before it is sent. Ties every question to a decision with a rule agreed in advance, repairs leading, double and unanswerable questions, and runs a script that checks branching, length and whether the expected answers are enough for each group. Output: a repaired questionnaire file, a preflight report with open questions, and a pretest sheet. A person approves the launch; nothing is sent.
version: v1
license: MIT
updated: 2027-01-01
recommended: false
security_checked: true
url: https://emdly.com/skills/launifycorp/survey-preflight
raw: https://emdly.com/raw/launifycorp/survey-preflight.md
install: npx @emdly/cli add launifycorp/survey-preflight
---

# Survey preflight

This skill turns a survey idea or a rough draft into a questionnaire that can go out, for the person who must act on the answers. Every question has to feed a named decision, every respondent has to be able to answer truthfully, and the number of expected answers has to be enough for the rule that was agreed before launch. A survey cannot be repaired after it is sent: a leading question or a group of nine people stays in the results.

A script checks the logic, the length and the sample. The agent judges the wording. A person approves the launch.

## When to use
- Someone says "let's send a survey" to customers, users, employees or event guests, with or without draft questions.
- A draft exists and someone asks "is this OK to send?".
- The last survey gave answers nobody could act on, and it is about to be repeated.
- A yearly survey needs changes without breaking the comparison with last year.

**Do not use it for:**
- Learning why people do something when you cannot yet list the likely answers. Interview people first; a survey only counts answers you already thought of.
- Something your own data already shows, such as how many accounts used a feature. Query the data.
- Validated scales (clinical, psychological, academic). Changing their wording voids them. Use them as published, under their licence.
- Petitions, lead capture or "surveys" that sell. AAPOR, the professional body for survey researchers, treats selling or fundraising under the guise of a survey as an ethics violation.

## Input
| Input | Required | If it is missing |
|---|---|---|
| The decision the answers will change, and who makes it | Yes | Ask: "What will you do differently if most people say yes, and if most say no?" If both answers are the same, stop and say the survey is not needed. |
| Who is asked, with the size of each group | Yes | Ask for the list or a count. Do not estimate it. |
| How people are reached: a list you pick from, or an open link | Yes | Ask. It decides whether a margin of error may be reported at all. |
| Response rate of a similar past survey, per group | No | Use the lowest rate the owner considers plausible, mark it `assumed`, and rerun the script at half that rate. There is no reliable universal figure; do not quote one. |
| Who can see single answers | Yes | Write `confidentiality: (not stated)` and hold the intro text until someone answers. |
| Questions repeated from an earlier survey | No | Ask once. Their wording, options and position are frozen (step 3). |

Ask for everything missing in one message.

## Step 1: Write the decisions and their rules first
Create `decisions.csv` before any question. Each row holds a decision, its owner, and the rule that turns an answer into an action.

- **Write the rule with numbers.** "Learn what users think of X" is not a decision. "Rewrite X if 30% or more of recent users call it difficult" is.
- **Leave a middle zone.** One cut-off makes 29% and 31% opposite outcomes, although the survey cannot tell them apart. Give a value for yes, a value for no, and what happens in between. Keep the two values at least twice the margin of error apart.
- **For "which one wins", state the required lead.** The margin of a *lead* between two options of one question is up to twice the margin of a single figure. The script prints it as `a lead counts above`.
- **Limit: 3 decisions per survey** [judgment]. More usually means two surveys.

The owner confirms the rules before launch. Rules written after seeing the results only confirm what somebody wanted.

## Step 2: Plan who is asked
Create `groups.csv` with one row for every group that will be reported separately.

- **Fix the unit.** If the rule says "accounts", invite one person per account. Three replies from one company are not three accounts.
- **Each group needs its own sample.** The margin for the whole survey does not apply to a part of it. AAPOR's example: 1,000 people give ±3 points, the 200 in one subgroup give ±6.9.
- **Small groups:** invite everybody. Under about 30 people [judgment], drop the survey and talk to them.
- **Open link, social media post, opt-in panel or pop-up:** use `optin`. People chose themselves, so the script prints no margin. AAPOR states that the margin of sampling error does not apply to such surveys. Report "of the 412 people who answered", never "of our customers".
- **A random pick or a full list still has a gap:** the margin covers chance only. If 12% answer, the other 88% may think differently. Plan now what you will compare between people who answered and people who did not (plan, age of account, activity).
- **Follow-ups raise answers** more safely than more invites when a group is already fully invited. Plan at most 2 reminders, only to people who have not answered [house rule].

## Step 3: Write or repair the questions
Put them in `survey.csv`, one row per screen item. `use` names the decision id, `SCREEN` (decides who may continue) or `GROUP` (splits the results). A question with no use is cut, even if it is interesting.

| Problem | Code in the script | Repair |
|---|---|---|
| Two questions in one: "fast and easy" | `TWO_IN_ONE` | Ask about one. Split only if both feed a decision. |
| Statement with agree / disagree | `AGREE_SCALE` | Ask for the thing itself: "How easy or difficult was it?" with easy-to-difficult options. Agreeing is a habit: across European Social Survey experiments, agree/disagree items measured clearly worse (Saris et al. 2010). If the format must stay, use 5 points, not 7 or 11 (Revilla et al. 2014). |
| One side named, or a flattering word | `PUSHING` | Name both ends: "how satisfied or dissatisfied". Remove adjectives about your own product. |
| "Would you use / pay for / recommend" | `HYPOTHETICAL` | Ask about the last real case: "When did you last…", "What did you use instead?" Or force a choice between options. Never report a "would use" share as expected demand. |
| "Often", "recently", "regularly" | `VAGUE` | Give a period and count: "in the last 30 days". Keep it short enough to remember: 30 days for routine acts, 12 months for rare, memorable ones [judgment]. |
| "Not", "never", "without" in the question | `NEGATIVE` | Turn it positive. "Disagree that it should not" loses people. |
| "Select all that apply" | `PICK_ALL` | If shares matter, use a yes/no grid. In a Pew experiment with 4,581 adults, yes/no gave figures 8 points higher on average and was judged more accurate. If only the ranking matters, pick-all is usable. If one winner is needed, ask for one. |
| Forced answer with no way out | `NO_EXIT` | Add "Not sure", "None of these" or "Does not apply", or make it optional. Forcing an answer raises the risk that people leave (AAPOR). |
| Fixed order of 4 or more unordered options | `FIRST_WINS` | Set `random`. On screens people favour the top of the list (Pew). Keep "None" and "Not sure" last. |
| Shuffled scale | `SCRAMBLED_SCALE` | Set `reverse`: half the people see it from the other end. |
| Open question after closed ones on the topic | `PRIMED_OPEN` | Move it before them. Otherwise people repeat the options they just read. |
| More than 25 words [house rule] | `LONG` | Move the setting into its own sentence, or cut it. |

**What the script cannot see. Check each question by hand:**
- **Can this person know?** Ask the admin about company size, not a trainee. Ask about their own work, not "your team's opinion".
- **Does everyone read the word the same way?** Replace internal feature names with what the person sees on screen. Say what counts: does "invoice" include drafts?
- **Is a likely answer missing?** Offered options crowd out the rest. Pew: 58% named the economy when it was listed, 35% when they had to think of it themselves. If you cannot list the main answers, ask openly in the pretest and build the list from the replies.
- **Are the options balanced?** Equal numbers of positive and negative points, every point labelled with words, 4 or 5 options for opinions (Pew). Facts may have more.
- **Is it embarrassing to answer truthfully?** Give permission in the question ("Many people skip this step…") only if it is true.
- **Repeated from last year?** Keep wording, options, order and the question before it unchanged, and write `TREND: <year>` in `keep`. To improve it anyway, show the old version to a random half and the new one to the other half for one round.

**Order:** screening question → easy and interesting → open question on the topic → general before specific → follow-ups → sensitive → age, size, role at the end. General before specific matters: 88% said they were dissatisfied with the country right after a question on the president, 78% without it (Pew, 2008).

**Intro text** has four facts: topic, honest length, who sees the answers, smallest group reported. Write "anonymous" only if nobody, including the survey tool, can link an answer to a person. A personal link, a stored e-mail or an IP address makes it "confidential" at most.

## Step 4: Build the files and run the script
Columns of `survey.csv`:
- `type`: `single`, `scale`, `multi`, `grid` (rows in `items`), `slider`, `number`, `open_short`, `open_long`, `text`
- `options`: separated by `|`. Add `[end]` after an option that finishes the survey.
- `order`: `fixed`, `random`, `reverse`. `required`: `yes` or `no`.
- `show_if`: `Q3=Both|Only approved invoices`, or `Q3!=Neither`. Join two conditions with `&`. Option texts must not contain `&` when used here.
- `keep`: the reason a finding stays, as `CODE: reason`. Separate several with `;`.

Save as `preflight.py`. It needs Python 3.8 or later and no packages, and it only reads the three files.

```python
"""Usage: python3 preflight.py survey.csv decisions.csv groups.csv random|optin [max_minutes]"""
import csv, math, re, sys
rows = lambda p: [{k: (v or "").strip() for k, v in r.items()}
                  for r in csv.DictReader(open(p, newline="", encoding="utf-8-sig"))]
survey, decisions, groups = map(rows, sys.argv[1:4])
mode, limit = sys.argv[4], float(sys.argv[5]) if len(sys.argv) > 5 else 10
if mode not in ("random", "optin"): sys.exit("fourth argument must be random or optin")
split = lambda s: [x.strip() for x in s.split("|") if x.strip()]
clean = lambda o: re.sub(r"\s*\[end\]$", "", o)
CLOSED = {"single": 1, "scale": 1, "multi": 2, "slider": 1.5}            # Pew points per question
OTHER = {"open_short": 5, "open_long": 8, "number": 1}
errors, warns, kept, seen = [], [], [], set()
Q, decided = {}, {d["id"] for d in decisions}
def points(q):
    if q["type"] == "grid": return 0.67*len(split(q["items"]))
    if q["type"] == "text": return len(q["text"].split())/50
    return {**CLOSED, **OTHER}.get(q["type"], 1)
def span(o):                                       # numeric range of an answer option, if any
    n = [int(x.replace(",", "")) for x in re.findall(r"\d[\d,]*", o)]
    if len(n) == 2: return n[0], n[1]
    if len(n) == 1 and re.search(r"\+|or more|and over", o): return n[0], math.inf
    if len(n) == 1 and re.search(r"under|less than|fewer than", o, re.I): return 0, n[0] - 1
    if len(n) == 1 and re.search(r"over|more than", o, re.I): return n[0] + 1, math.inf
    return (n[0], n[0]) if len(n) == 1 else None
for q in survey:                                   # structure
    i, opts = q["id"], [clean(o) for o in split(q["options"])]
    bad = lambda m: errors.append(f"{i}: {m}")
    q["conds"] = []
    if i in Q: bad("duplicate id")
    if q["type"] not in {**CLOSED, **OTHER, "grid": 0, "text": 0}: bad(f"unknown type '{q['type']}'")
    if not q["text"]: bad("empty text")
    if q["type"] in ("single", "scale", "multi", "grid") and len(opts) < 2: bad("fewer than 2 options")
    if len(set(opts)) < len(opts): bad("duplicate options")
    if q["type"] == "grid" and not split(q["items"]): bad("grid without items")
    spans = [s for s in map(span, opts) if s]
    for a, b in zip(spans, spans[1:]):
        if b[0] != a[1] + 1 and q["type"] == "single": bad(f"ranges overlap or leave a gap at {a[1]} / {b[0]}")
    for c in filter(None, re.split(r"\s*&\s*", q["show_if"])):
        m = re.fullmatch(r"(\w+)\s*(!?=)\s*(.+)", c)
        if not m: bad(f"cannot read condition '{c}'"); continue
        src, vals = Q.get(m[1]), set(split(m[3]))
        if not src: bad(f"condition uses {m[1]}, which is missing or comes later"); continue
        unknown = vals - {clean(o) for o in split(src["options"])}
        if unknown or src["type"] not in ("single", "scale", "multi"):
            bad(f"condition on {m[1]}: no such option {sorted(unknown)}"); continue
        q["conds"].append((m[1], m[2] == "=", vals))
    uses = set(q["use"].split())
    if q["type"] != "text" and not uses: bad("no decision uses this question: cut it or name the use")
    for u in sorted(uses - decided - {"SCREEN", "GROUP"}): bad(f"unknown decision {u}")
    Q[i] = q
for d in sorted(decided - {u for q in survey for u in q["use"].split()}): errors.append(f"{d}: no question informs this decision")
RULES = [("TWO_IN_ONE", r"\b(and|or)\b|\w/\w"), ("VAGUE", r"\b(recently|regularly|often|usually|frequently|generally)\b"),
         ("NEGATIVE", r"\bnot\b|n['’]t\b|\bnever\b|\bwithout\b"), ("HYPOTHETICAL", r"\bwould you\b|\bwill you\b"),
         ("PUSHING", r"\b(love|enjoy|great|easy|improved|better|excellent|important)\b|how satisfied are you|how much do you like")]
EXIT = r"don['’]t know|not sure|can['’]t say|prefer not|apply|none|other|neither"
for q in survey:                                   # wording and order: candidates for review, not verdicts
    if q["type"] == "text": continue
    opts, found = q["options"], [c for c, p in RULES if re.search(p, q["text"] + " | " + q["items"], re.I)]
    if re.search(r"\bagree\b", opts, re.I): found.append("AGREE_SCALE")
    found += ["PICK_ALL"]*(q["type"] == "multi") + ["LONG"]*(len(q["text"].split()) > 25)
    if q["required"] == "yes" and "SCREEN" not in q["use"] and not re.search(EXIT, opts, re.I): found.append("NO_EXIT")
    if q["type"] in ("single", "multi", "grid") and q["order"] == "fixed" and \
       len(split(q["items"] or opts)) > 3 and not span(split(opts)[0]): found.append("FIRST_WINS")
    if q["type"] == "scale" and q["order"] == "random": found.append("SCRAMBLED_SCALE")
    topics = set(q["use"].split()) - {"SCREEN", "GROUP"}
    if q["type"].startswith("open") and topics & seen: found.append("PRIMED_OPEN")
    if not q["type"].startswith("open"): seen |= topics
    for c in found:
        (kept if re.search(rf"\b({c}|TREND):\s*\S", q["keep"]) else warns).append((q["id"], c))
reached, states, later = set(), {(): (0, 0, ())}, {}            # walk every route through the logic
for n, q in enumerate(survey):
    for src, *_ in q["conds"]: later[src] = n
for n, q in enumerate(survey):
    new = {}
    for state, (lo, hi, path) in states.items():
        ans = dict(state)
        if all(s in ans and bool(ans[s] & v) == eq for s, eq, v in q["conds"]):
            reached.add(q["id"]); p = points(q)
            opts = split(q["options"]) if q["type"] in ("single", "scale", "multi") else []
            if q["id"] in later or any("[end]" in o for o in opts):
                picks = [(frozenset([clean(o)]), "[end]" in o) for o in opts]
                if q["type"] == "multi": picks.append((frozenset(clean(o) for o in opts), False))
            else: picks = [(None, False)]
        else: p, picks = 0, [(None, False)]
        for pick, end in picks:
            if end: continue
            a = {**ans, q["id"]: pick} if pick else ans
            key = tuple(sorted(((k, v) for k, v in a.items() if later.get(k, -1) > n), key=lambda t: t[0]))
            step = path + ((f"{q['id']}={'+'.join(sorted(pick))}",) if pick else ())
            o = new.get(key)
            new[key] = (min(lo + p, o[0]), *max((hi + p, step), o[1:])) if o else (lo + p, hi + p, step)
    states = new
for i in Q:
    if i not in reached: errors.append(f"{i}: no route reaches this question")
if not states: errors.append("nobody can finish: every route ends early")
mins = lambda p: p*15/85                            # Pew budget: 85 points = 15 minutes
for x in errors: print(f"ERROR  {x}")
for title, items in (("REVIEW", warns), ("kept", kept)):
    for i in dict.fromkeys(a for a, _ in items): print(f"{title:7}{i} {', '.join(c for a, c in items if a == i)}")
if states:
    lo, (hi, path) = min(s[0] for s in states.values()), max((s[1], s[2]) for s in states.values())
    print(f"LENGTH shortest {lo:.1f} pts = {mins(lo):.1f} min; longest {hi:.1f} pts = {mins(hi):.1f} min "
          f"(limit {limit:g}) {'OVER' if mins(hi) > limit else 'ok'}\n       longest route: {', '.join(path) or 'no branches'}")
moe = lambda n, N: 98*math.sqrt((N - n)/(N - 1)/n) if N > 1 else 0    # 95%, worst case 50/50, points
total, var, n_all, shares = sum(int(g["people"]) for g in groups), 0, 0, []
for g in groups:
    N, inv, rate, want = int(g["people"]), int(g["invited"]), float(g["rate_pct"])/100, g["max_moe"]
    if inv > N: print(f"ERROR  {g['group']}: more invited than people"); errors.append(g["group"]); continue
    n = math.floor(inv*rate + 1e-9); n_all += n; shares.append(n/N)
    line = f"GROUP  {g['group']}: {inv} of {N} invited, about {n} answers"
    if n: var += (N/total)**2*moe(n, N)**2
    if n < 5: print(line + " => TOO FEW TO REPORT"); continue
    if mode == "optin": print(line + ", no margin of error: people chose themselves"); continue
    line += f", +/-{moe(n, N):.1f} points, a lead counts above {2*moe(n, N):.1f}"
    if want:
        n0 = (98/float(want))**2; need = math.ceil(n0/(1 + (n0 - 1)/N) - 1e-9); ask = math.ceil(need/rate - 1e-9)
        line += f"; for +/-{want} need {need} answers = {ask} invites"
        line += " => OK" if n >= need else " => SHORT" if ask <= N else " => SHORT, not enough people at this rate"
    print(line)
exact = mode == "random" and shares and min(shares) > 0
print(f"TOTAL  about {n_all} answers" + (f", +/-{math.sqrt(var):.1f} points when weighted by group size" if exact else ""))
if shares and max(shares) > 1.1*min(shares): print("WEIGHT answers are not proportional to group size: weight the total, or report groups only")
cuts = [len(split(q["options"])) for q in survey if "GROUP" in q["use"].split()]
cells = math.prod(cuts)*len(groups)
if cells > 1 and n_all/cells < 5:
    print(f"PRIVACY groups and group questions make {cells} cells, {n_all/cells:.1f} answers each: people can be singled out")
print(f"RESULT {len(errors)} errors, {len(warns)} to review, {len(kept)} kept with a reason")
```

Run `python3 preflight.py survey.csv decisions.csv groups.csv random 5`. The last number is the longest time in minutes you promise (default 10).

- **`ERROR`**: fix every one. The survey does not go out with an error.
- **`REVIEW`**: a word pattern, not a verdict. Repair the question, or write a specific reason in `keep`. "It is fine" is not a reason. "Names both ends of one scale" is.
- **`LENGTH`**: uses Pew's budget, where 85 points equal 15 minutes. It was tuned on a paid American panel, so time the pretest too. Pew's own ceiling is 15 minutes. For unpaid customers plan 5 minutes or less [judgment]. Over the limit: cut the question whose decision matters least, do not shrink the font or merge questions.
- **`SHORT`**: too few answers for the margin you wanted. Invite more if the group has more people. If not, accept a wider margin and change the rule in step 1, or drop the group's own result.
- **`TOO FEW TO REPORT`**: fewer than 5 answers expected. Interview these people instead. Never publish their figure.
- **`WEIGHT`**: the plain total would mostly describe the group that answered most. Multiply each group's share by its part of all people, then add.
- **`PRIVACY`**: drop or coarsen a group question. Show no result for fewer than 5 people, which is the default in Microsoft Viva Glint, and no written comments where fewer than 10 answered. If only one group is hidden, hide the next smallest too, or it can be calculated from the total.

> Thresholds above are defaults; report the thresholds you used.

## Step 5: Prepare the pretest
The script cannot tell whether people understand a question. Write this sheet for a person to run with people from the target group, not colleagues:

1. The participant answers each question and thinks aloud.
2. After each key question ask: "What does *[term]* mean to you here?", "How did you get to that answer?", "Was there an answer you missed?"
3. Record each problem as: question, what the person understood, what was meant.

**How many people?** 5 to 15 per round is usual practice (Willis 2005, quoted in a University of Michigan guide, which itself recommends 25 to 30). A small round will not find everything: in Blair and Conrad's test, 5 interviews found under a quarter of the 210 known problems, 10 about a third, 20 half. So run two rounds of 5 with repairs in between, rather than one of 10 [judgment], and do not write "the survey was validated". One misunderstanding is enough to change a question; this is not a vote.

Then send the real survey to a random tenth of the list, at least 50 people [judgment], and wait two days. Stop and repair before sending the rest if:
- the median time is over the promised time,
- one question loses more than 5% of the people who reached it [judgment],
- "Other" or "None of these" passes 15% on a closed question [judgment], because an answer is missing,
- a branch that should have answers is empty.

If any wording changed, do not mix the early answers of that question with the later ones.

## Output format
Deliver five files: `survey.csv`, `decisions.csv`, `groups.csv`, `pretest.md` and `preflight_report.md`, with the script output at the end of the report.

**Example input** (invented invoicing tool Tallybird, tallybird.example.com). "We want to know what to build in Q2 and whether people hate the approval screen. We have 3,600 solo accounts, 600 team accounts and 14 enterprise accounts. About 12% answered last time. Here are six questions, can it go out on Monday?"

`groups.csv` (one contact per account)
```
group,people,invited,rate_pct,max_moe
solo,3600,1500,12,8
team,600,600,12,10
enterprise,14,14,12,
```
`decisions.csv` (after the owners confirmed the rules)
```
id,decision,owner,rule_before_launch
D1,Which one feature the team builds first in Q2,Head of Product,"Build the option most team accounts pick if it leads the next one by 22 points or more; otherwise decide on cost"
D2,Whether to rewrite the invoice approval screen,Design lead,Rewrite if 30% or more of recent approvers call it fairly or very difficult; leave it if 10% or fewer; in between watch five people approve an invoice
```
The team's draft, entered as it was sent:
```
id,type,text,items,options,order,show_if,required,use,keep
Q1,single,What is your company size?,,1-5 | 5-20 | 20+,fixed,,yes,GROUP,
Q2,scale,How satisfied are you with our fast and easy invoicing?,,Very satisfied | Satisfied | Neutral | Dissatisfied,fixed,,yes,,
Q3,scale,The approval screen is easy to use.,,Strongly agree | Agree | Neutral | Disagree | Strongly disagree,fixed,,yes,D2,
Q4,multi,Which features would you use?,,Bank statement import | Approval by phone | Recurring invoices | Dark mode,fixed,,yes,D1,
Q5,open_long,What takes the most time when you handle invoices?,,,,,yes,D1,
Q6,open_short,What is wrong with approvals?,,,,Q3=Disagree strongly,no,D2,
```
Script output for the draft, without the sample lines, which are the same below:
```
ERROR  Q1: ranges overlap or leave a gap at 5 / 5
ERROR  Q1: ranges overlap or leave a gap at 20 / 20
ERROR  Q2: no decision uses this question: cut it or name the use
ERROR  Q6: condition on Q3: no such option ['Disagree strongly']
REVIEW Q1 NO_EXIT
REVIEW Q2 TWO_IN_ONE, PUSHING, NO_EXIT
REVIEW Q3 PUSHING, AGREE_SCALE, NO_EXIT
REVIEW Q4 HYPOTHETICAL, PICK_ALL, NO_EXIT, FIRST_WINS
REVIEW Q5 NO_EXIT, PRIMED_OPEN
REVIEW Q6 PRIMED_OPEN
LENGTH shortest 18.0 pts = 3.2 min; longest 18.0 pts = 3.2 min (limit 5) ok
       longest route: no branches
RESULT 4 errors, 14 to review, 0 kept with a reason
```
`survey.csv` after repair:
```
id,type,text,items,options,order,show_if,required,use,keep
I1,text,"This survey is about how you handle invoices. It takes about 3 minutes. Your answers are confidential: two researchers can link them to your account, and we report only groups of five or more.",,,,,,,
S1,single,Which of these describes your part in invoicing at your company?,,I handle invoices in Tallybird myself | Only other people handle them [end] | Nobody here uses Tallybird any more [end],fixed,,yes,SCREEN,
Q1,open_short,What one thing takes the most time when you handle invoices? A few words are enough.,,,,,no,D1,
Q2,single,Which one of these would save you the most time?,,Bank statement import | Approval by phone | Recurring invoices | None of these | Not sure,random,,yes,D1,
Q3,single,Which of these did you do in Tallybird in the last 30 days?,,Only sent invoices | Only approved invoices | Both | Neither,fixed,,yes,D2,FIRST_WINS: four short facts and not opinions
Q4,scale,"Think of the last invoice you approved. How easy or difficult was it to approve?",,Very easy | Fairly easy | Neither easy nor difficult | Fairly difficult | Very difficult,reverse,Q3=Only approved invoices|Both,no,D2,TWO_IN_ONE: names both ends of one scale; PUSHING: names both ends of one scale
Q5,open_short,What made it difficult?,,,,Q4=Fairly difficult|Very difficult,no,D2,PRIMED_OPEN: follow-up to Q4 by design
Q6,single,How many people at your company use Tallybird?,,1 | 2-5 | 6-20 | 21 or more | Not sure,fixed,,no,GROUP,
```
Script output:
```
kept   Q3 FIRST_WINS
kept   Q4 TWO_IN_ONE, PUSHING
kept   Q5 PRIMED_OPEN
LENGTH shortest 9.7 pts = 1.7 min; longest 15.7 pts = 2.8 min (limit 5) ok
       longest route: S1=I handle invoices in Tallybird myself, Q3=Only approved invoices, Q4=Very difficult
GROUP  solo: 1500 of 3600 invited, about 180 answers, +/-7.1 points, a lead counts above 14.2; for +/-8 need 145 answers = 1209 invites => OK
GROUP  team: 600 of 600 invited, about 72 answers, +/-10.8 points, a lead counts above 21.7; for +/-10 need 83 answers = 692 invites => SHORT, not enough people at this rate
GROUP  enterprise: 14 of 14 invited, about 1 answers => TOO FEW TO REPORT
TOTAL  about 253 answers, +/-6.3 points when weighted by group size
WEIGHT answers are not proportional to group size: weight the total, or report groups only
RESULT 0 errors, 0 to review, 4 kept with a reason
```
`preflight_report.md`
```
# Invoicing survey: preflight report
Status: NOT READY TO SEND. 2 answers needed, pretest not run.
Errors 0, to review 0, kept with a reason 4. Length 1.7 to 2.8 minutes, limit 5.
## What changed from your draft
| Draft | Problem | Now |
|---|---|---|
| Q1 company size | 5 and 20 fit two options; asked first | Q6, at the end, no overlaps, optional |
| Q2 "fast and easy" satisfaction | no decision uses it, two things at once, flatters the product | removed |
| Q3 "is easy to use", agree/disagree | invites agreement; also shown to people who never approve | Q3 finds recent approvers, Q4 asks them how easy or difficult the last one was |
| Q4 "would you use", pick all | everyone would use everything; gives no winner | Q2, pick one, random order |
| Q4 option "Dark mode" | saves no time, so it cannot win a question about time | removed; tell us if it is a real candidate |
| Q5 open question | came after the list of features, so it would echo it | Q1, before the list |
| Q6 "what is wrong" | its condition never matched; assumed a problem | Q5, only for people who said difficult |
## Can the answers carry the decisions?
| Group | Invited | Expected answers | Margin | Verdict |
|---|---|---|---|---|
| Solo | 1,500 of 3,600 | 180 | ±7.1 points | enough for ±8 |
| Team | 600 of 600 | 72 | ±10.8 points | short of ±10, which needs 83 answers |
| Enterprise | 14 of 14 | 1 | — | too few to report: call them instead |
- D1 (what to build): works for team accounts only if one option leads by 22 points or more. A smaller lead is a tie, and your rule then decides on cost.
- D2 (approval screen): only recent approvers count. Their number is (not stated). With 100 approvers the margin would be about ±10 points, so 30% and 10% stay apart. With 50 it would be about ±14, too wide for this rule.
- About 88% will not answer. Compare plan and last login of both sides before trusting a total.
- Total across groups: weight by group size. Team accounts are over-represented.
## Needed from you
1. Product data: how many accounts approved an invoice in the last 30 days?
2. Head of Product: is ±10.8 for team accounts acceptable, or do we add a reminder?
## Before launch
- [ ] Pretest round 1 (5 people, pretest.md), repairs, round 2
- [ ] Test send to 212 accounts, check after two days
- [ ] Launch approved by: (nobody yet)
Thresholds used: limit 5 minutes, groups under 5 hidden, comments under 10 hidden, 95% margin.
```
`pretest.md`, two key questions shown
```
# Pretest sheet, round 1: 5 people who approve invoices, 20 minutes each. Participants: (not recruited yet)
Say first: "We are testing the questions, not you. Please think aloud while you answer."
| Question | Ask after the answer | It is a problem if |
|---|---|---|
| Q3 | "What did you count as approving?" | they include paying or only viewing an invoice |
| Q4 | "Which invoice did you think of?" | they rate approvals in general, or a colleague's |
Notes: question / what the person understood / what was meant
```
**Example of a refusal.** "Ask our 9 warehouse staff anonymously whether their supervisor treats them well." Answer: `Not prepared as a survey. With 9 people, single answers can be recognised, so "anonymous" would be untrue, and the answers concern one named person. Options: a talk led by someone outside the team, or an HR contact. HR decides.`

## Edge cases
- **No draft and no decision, only a topic.** Return three candidate decisions as questions. Write no survey questions yet.
- **Draft is a screenshot, PDF or form link.** Transcribe it into `survey.csv` and have the owner confirm that the branches match. If the logic is not visible, write `logic not supplied`.
- **Empty or malformed file.** Name the missing column or row and stop. Do not guess which decision a question was for.
- **More than 40 questions.** Do not repair them all. First map questions to decisions and return the cut list, then repair what is left.
- **Group sizes unknown.** Check wording, logic and length, and write `sample not checked: group sizes missing`. Do not call the survey ready.
- **Several languages.** Finish one version, then translate meaning, not words. Pretest each language; a scale that is balanced in one may not be in another.
- **Someone insists on a 0-10 "how likely are you to recommend" question.** Keep the published wording, mark it `TREND`, and add one question on the reason. It tracks change; it does not tell you what to fix.

## Common mistakes and how to spot them
| Mistake | How it shows |
|---|---|
| Survey used to confirm a choice already made | The owner cannot say which result would change the plan |
| Everything rated important | A list of "how important is…" items where all score 4 of 5; ask for one choice instead |
| Rule changed to fit the sample after launch | `decisions.csv` is newer than the first answer |
| Invites counted as answers | The plan says "we ask 600 people" and never mentions 72 |

## Quality checklist
- [ ] `decisions.csv` has a numeric rule, a middle zone or required lead, and an owner for every row.
- [ ] The final script run shows 0 errors and 0 to review, and its output is in the report.
- [ ] Each required lead is above the script's `a lead counts above` for that group.
- [ ] The intro states topic, length, who sees answers and the smallest group reported, and each is true.
- [ ] Missing facts read `(not stated)` or `assumed`. No group size or response rate was made up.
- [ ] The status is not "ready" while an answer or the pretest is missing.

## Stop and hand back
Halt and name the person who decides when:
- **The survey is ready to send.** The agent never sends invites, publishes a form or contacts participants. The owner launches it.
- **It asks about health, religion, ethnicity, sexuality, union membership, politics, abuse or money trouble, or may reach children.** The privacy or legal lead decides whether it may be asked. AAPOR advises a warning before such questions and a way to skip them.
- **Employees rate a manager, or answers could affect someone's job.** HR decides on the format and on who sees what.
- **The intro promises anonymity the setup does not give.** Hold the launch until the text or the setup changes.
- **Someone asks for wording that produces a wanted result.** Decline, offer the neutral version, and say why.

## License
MIT
