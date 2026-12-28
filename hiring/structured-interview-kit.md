---
name: structured-interview-kit
owner: launifycorp
category: Hiring
description: Turns a job's real duties into a structured interview kit: 4-6 weighted competencies, one question list with neutral probes, a written anchor for every rating level, a legal-risk screen and a timed script. After the interviews it checks the panel's ratings with a script and writes a debrief showing disagreements, missed must-haves and gaps too small to rank. People rate and decide; the agent never scores a candidate.
version: v1
license: MIT
updated: 2026-12-28
recommended: false
security_checked: true
url: https://emdly.com/skills/launifycorp/structured-interview-kit
raw: https://emdly.com/raw/launifycorp/structured-interview-kit.md
install: npx @emdly/cli add launifycorp/structured-interview-kit
---

# Structured interview kit

For a hiring panel that has to compare several people for one job and explain the choice later. This file does two jobs. Before the interviews it turns a job into a kit: weighted competencies, one fixed question list, a written description of every rating level, a timed script and a rating form. After the interviews it turns the panel's locked ratings into a debrief that shows where raters disagree, who misses a must-have, and which score gaps are too small to mean anything. People ask, listen, rate and decide. The agent never rates a candidate and never recommends a hire.

Why the effort pays: a 2022 re-analysis led by Paul Sackett put structured interviews first among common hiring methods for predicting job performance, at a mean validity of .42, with a wide spread between studies (as summarised by HumRRO). The spread is the point. A list of questions with no rating anchors is the weak end of it.

## When to use
- A role is approved and at least two candidates will be interviewed for it.
- "Write interview questions for a [role]" is the request, and the answers will be used to choose between people.
- An existing scorecard says "communication 1-5" with no text for what a 1 or a 5 is.
- Interviews are finished, ratings are in, and the panel meets to decide. Start at step 8.

Do not use it for grading take-home work, screening CVs, researching candidates online, reference calls, or performance reviews of current staff. Do not use it to score a recording or transcript: see Stop and hand back.

## Input

| Input | Required | If missing |
|---|---|---|
| Job title, level, and 5 or more real duties | Yes | Ask for them, with the two prompts in step 1. Do not derive duties from the title. |
| What is needed on day one, and what is taught later | Yes | Ask. Propose a split only if it is labelled `proposed - confirm`. |
| Country where the job is based | Yes | Build the kit, mark the question screen `country unknown`, and block release until answered. |
| Interview length and names or roles of raters | No | Use 60 minutes and 3 raters, and say so. Two raters is the minimum here [judgment: one rater leaves no disagreement to see]. |
| Other stages and what they test | No | Assume none. List any competency that a work sample would test better. |
| For the debrief: kit, one form per rater, evidence notes | Yes, for step 8 on | Without evidence notes, stop. See Edge cases. |

Candidates appear only as codes (C-01) and raters as P1, P2. If names arrive, replace them and leave the code list with the user.

## Part A: build the kit

### 1. Get the incidents, not the adjectives
Job adverts say "strong communicator". Nobody can rate that. Ask the hiring manager for:
- two moments in the last year when someone in this job did it very well, and what they did;
- two moments when it went wrong, what the person did, and what it cost.

These incidents become the situational questions and the top and bottom anchors. If the role is new, take incidents from the nearest existing role and mark the kit `anchors from a similar role - review after the first 3 interviews`.

### 2. Choose 4 to 6 competencies
The US Office of Personnel Management (OPM) says structured interviews typically assess 4-6. Keep a competency only if all three answers are yes:
1. Is it needed on entry? If it is taught in the first three months, drop it.
2. Does it trace to a named duty? Write the duty number beside it.
3. Can talk reveal it? Typing speed, code quality and writing are seen in a work sample. Send them there and say so.

Reject "culture fit", "passion", "energy" and "attitude" as competencies. Ask which behaviour the manager means and use that. If two competencies would be rated from the same answer, merge them.

### 3. Set weights and must-haves before anyone is interviewed
- Weights sum to 100. Each sits between 10 and 40 [judgment: under 10 cannot change an outcome, over 40 makes it a one-topic interview].
- At most 2 competencies are must-haves [house rule]. A must-have is one where a weak hire cannot be rescued by strength elsewhere. The bar is an average of 3.
- The hiring manager confirms weights in writing. After the first interview they are frozen, because later changes tend to follow a favourite.

### 4. Write the questions
Plan 5 to 7 questions for 60 minutes [judgment, from the timing in step 7]. Give each must-have at least one question, and give 2 questions to the heaviest competency.

| Type | Form | Use it when |
|---|---|---|
| Past behaviour | "Tell me about the last time you..." | Candidates can be expected to have done it. |
| Situational | "You are... This happens... What do you do?" | It is rare, or good candidates may come from another field. |

Mix both types. In the review by Levashina and colleagues (Personnel Psychology, 2014) both predict performance (.31 past behaviour, .26 situational in one meta-analysis), and they tend to measure different things: experience against job knowledge.

Each question must pass every line:
- It tests one competency. Split any question with two asks joined by "and".
- It cannot be answered with yes, no or an opinion.
- It asks for a specific case: the last, the hardest, the worst. OPM recommends such superlatives.
- A situational question holds a real conflict between two reasonable options. If the right answer is obvious, everyone gets a 4.
- It does not name the trait. "Tell me how you stay calm" tells the candidate what to act.
- It uses no internal jargon, tool name or acronym unless the advert required it.
- It works for someone whose experience came from a small firm, volunteering or a career break.

Attach to each question:
- **Up to 3 probes**, neutral and written in advance: one each for the situation, the action and the result. "What was your part?" is allowed. "Did you tell the customer?" is not, because it gives away the answer.
- **One fallback**, for past-behaviour questions only: a situational version for anyone who says "that has never happened to me". Use the same anchors and tick `fallback used`. Pressing a person who has no example invites an invented one.

### 5. Write an anchor for every level
Use one 5-level scale throughout. OPM accepts 3 to 7 levels; five leaves room for a true middle. Describe all five, not only the ends. In the 2014 review, interviews with anchored scales showed higher validity (.35 against .26), and one study found that anchoring every point resisted disability bias better than anchoring two.

| Level | Meaning | How to write it |
|---|---|---|
| 1 | Would cause harm, or no answer after the fallback | Take it from a real failure in step 1. |
| 2 | Partial: the key step is missing | Name the missing step. |
| 3 | Does the job | The full set of steps you would accept on day one. |
| 4 | Level 3 plus one named thing | Name that one thing. |
| 5 | Level 4 plus prevention or wider effect | Take it from a real success in step 1. |

Write level 3 first, then 1 and 5, then 2 and 4. Test each pair of neighbours: can you name the single observable thing that moves an answer up one level? If not, rewrite.

Anchors describe what was said, never how it was said. Do not use: good, strong, excellent, clear, confident, poor, weak, articulate, polished, impressive. Do not reward size: "managed 50 people" is a fact about an employer, not a level.

### 6. Screen every question, probe and fallback
Mark each `ok`, `rewrite` or `remove`. One failed line blocks release of the kit.

| If it touches | Verdict and replacement |
|---|---|
| Disability, health, medication, workers' compensation claims | Remove. In the US these may not be asked before a conditional offer (EEOC). You may ask everyone to describe how they would do a named task. |
| Sick days | Remove. State the attendance requirement and ask everyone if they can meet it. |
| "Will you need adjustments to do this job?" | Remove from the script. The invitation to interview may ask what is needed for the interview itself. |
| Pregnancy, children, childcare, marital status | Remove. State the hours or travel and ask everyone if they can meet them. |
| Age, graduation year | Remove, unless checking a legal minimum age. Ask about the qualification itself. |
| Race, religion, national origin, languages spoken at home | Remove. If a language is a duty, ask how they have used it at work. |
| Family medical history, genetic tests | Remove. No replacement. |
| Pay history, criminal record, union membership, politics | Mark `HR to confirm`. Rules differ by place; do not guess. |

The US lines come from EEOC guidance. For Great Britain, section 60 of the Equality Act 2010 bars health questions before an offer apart from listed exceptions, and government guidance counts questions about past sickness absence as health questions. For any other country write `local rules not checked - HR to confirm`. This is a screen, not legal advice.

Small talk can break the same rules. Give the panel two scripted openers and nothing about home, family, holidays or accent.

### 7. Assemble the kit and test it once
- **Timing for 60 minutes** [house rule]: opening 4, six questions at 7 each, candidate's questions 10, close 4. That totals 60. For another length, keep 18 minutes outside the questions and divide the rest by 7.
- **Same for everyone**: same questions, same order, same time, and the same raters where possible. Questions about one person's CV go to a separate call and get no rating.
- **What candidates are told**: the format, the length and the competency names, sent to all of them on the same terms.
- **Pilot**: one colleague who is not on the panel answers aloud. Rewrite any question that overruns 7 minutes, needs explaining, or draws an answer that fits no anchor.
- **Rating rules** printed on the form: note what was said, not what you thought of it; rate each question on its own, straight after the interview; give whole numbers; write the evidence next to the number; submit before speaking to anyone. OPM lets panels read their notes to each other before rating. This kit locks ratings first so that disagreement stays visible [judgment].

`NA` means the question was not asked. It never means a bad answer. No example even after the fallback is a 1, with the evidence `no example given`.

## Part B: run the debrief

### 8. Check, then calculate
Save the kit as `kit.csv` (`question,competency,weight,must_pass`; the competency weight is repeated on each of its questions; `must_pass` is `yes` or `no`) and the forms as `ratings.csv` (`candidate,rater,question,rating,evidence`). Read every evidence cell first. Evidence such as "great answer" or "not a fit" is an opinion: return it to the rater and wait. Then run:

```python
import csv, sys
from collections import defaultdict
from statistics import mean

kit = list(csv.DictReader(open("kit.csv", encoding="utf-8-sig")))
rows = list(csv.DictReader(open("ratings.csv", encoding="utf-8-sig")))
comp = {k["question"]: k["competency"] for k in kit}
weight = {k["competency"]: float(k["weight"]) for k in kit}
must = {k["competency"] for k in kit if k["must_pass"] == "yes"}
qs = defaultdict(list)
for q, c in comp.items():
    qs[c].append(q)
if not rows or len(comp) != len(kit) or any(k["must_pass"] not in ("yes", "no") for k in kit):
    sys.exit("STOP: no ratings, a repeated question, or must_pass is not yes/no")
if any(float(k["weight"]) != weight[k["competency"]] for k in kit) or abs(sum(weight.values()) - 100) > 0.001:
    sys.exit(f"STOP: weights must match within a competency and sum to 100: {weight}")

score, pool, seen = defaultdict(dict), defaultdict(set), set()
for n, r in enumerate(rows, 2):
    key = (r["candidate"], r["question"], r["rater"])
    if r["question"] not in comp or key in seen:
        sys.exit(f"STOP: line {n} has an unknown question or is a duplicate {key}")
    seen.add(key)
    if r["rating"] == "NA":
        continue
    if r["rating"] not in {"1", "2", "3", "4", "5"} or not r["evidence"].strip():
        sys.exit(f"STOP: line {n} needs a rating 1-5 or NA, and evidence")
    score[key[:2]][r["rater"]] = int(r["rating"])
    pool[r["question"]].add(r["rater"])

step = max(weight[c] / 100 / len(qs[c]) / max(1, len(pool[q])) for q, c in comp.items())
print(f"too-close band {2 * step:.2f}")
for cand in sorted({r["candidate"] for r in rows}):
    flags, cm = [], {}
    for c in weight:
        got = [score[cand, q] for q in qs[c]]
        if not all(got):
            flags.append(f"INCOMPLETE {c}")
            continue
        for q, s in zip(qs[c], got):
            if max(s.values()) - min(s.values()) >= 2:
                flags.append(f"DISCUSS {q} {s}")
            if set(s) != pool[q]:
                flags.append(f"MISSING RATER {q} {sorted(pool[q] - set(s))}")
        cm[c] = mean(mean(s.values()) for s in got)
        if c in must and cm[c] < 3:
            flags.append(f"BELOW BAR {c} {cm[c]:.2f}")
    for p in sorted({r["rater"] for r in rows}):
        mine = [score[cand, q][p] for q in comp if p in score[cand, q]]
        if len(mine) >= 4 and len(set(mine)) == 1:
            flags.append(f"FLAT {p} all {mine[0]}")
    total = sum(weight[c] * m for c, m in cm.items()) / 100
    shown = f"{total:.2f}" if len(cm) == len(weight) else "withheld"
    print(cand, shown, {c: round(m, 2) for c, m in cm.items()}, flags)
```

The script averages raters per question, questions per competency, then applies the weights. It stops on bad data. If Python is not available, do the same sums by hand for each candidate and show them.

| Flag | What to do |
|---|---|
| `DISCUSS` | Raters are 2 or more levels apart. Step 9. |
| `BELOW BAR` | A must-have averages under 3. Report it above the total. Do not reject anyone: the hiring manager decides. |
| `INCOMPLETE` | Nobody rated a question. The total is withheld. Offer that question in a short call with the same raters. |
| `MISSING RATER` | Someone who rated this question for others did not rate it here. Ask for the form, or report the gap. |
| `FLAT` | One rater gave the same number to every question. Ask them to recheck each one against the anchors. It may be right. |

**Too-close band.** This is how far a gap could move if one rater changed one answer by one level for each of two candidates. When two totals differ by the band or less, write `too close to rank`. It is a floor for noise, not a statistical test [judgment].

> Thresholds above are defaults; report the thresholds you used.

### 9. Settle disagreements with notes
For each `DISCUSS` flag, prepare one line: the question, the ratings, each rater's evidence, and the anchor text for the levels in dispute. In the meeting:
1. The rater with the fewest years in the company speaks first and the most senior person last [house rule].
2. Each reads their notes and points to an anchor. "I had a feeling" changes nothing.
3. A rating may change only because of something the candidate said. Log old value, new value and reason. Keep the original file.
4. If they still differ, keep both numbers. Never average a dispute away or push for agreement.

If the notes show both readings are fair, the anchor is at fault. Fix it for the next hiring round, not this one.

### 10. Write the debrief
Use the format below. Order candidates by code, never by total, so the page does not suggest a winner. Leave the decision box empty.

## Output format
Four files: `kit.md`, `kit.csv`, `debrief.md` and the ratings file, before and after discussion. All people and companies below are invented.

**Input:** "Customer support team lead at Harbour Lane (example.com), Ireland. Manages 6 agents. Duties: (1) coach agents weekly, (2) plan the daily queue, (3) take over escalated complaints, (4) report weekly numbers, (5) write help articles. Day one: 1 to 4. 60 minutes, 3 raters. Draft questions from the manager: 'Are you a people person?' and 'Do you have kids? We do late shifts.'"

```
# Interview kit: Customer support team lead, Harbour Lane
Status: BLOCKED until HR confirms local rules (Ireland: local rules not checked - HR to confirm)
Thresholds: scale 1-5, must-have bar 3, disagreement 2+ levels

| Competency | Duty | Weight | Must-have | Questions |
| Coaching | 1 | 30 | yes | Q1, Q2 |
| Prioritising | 2 | 30 | no | Q3, Q4 |
| Escalations | 3 | 25 | yes | Q5 |
| Using data | 4 | 15 | no | Q6 |
Not tested here: help articles (duty 5). Use a 20-minute writing sample.

## Script (60 minutes)
0-4    Opening. "Did you find the link all right?" "We ask everyone the same six
       questions and take notes, so we may look down. Take time to think."
4-46   Q1 to Q6, 7 minutes each
46-56  Candidate's questions (not rated)
56-60  Next steps and date. Thank you.

Q1 Coaching, past behaviour
"Tell me about the last time someone on your team kept making the same mistake."
Probes: What was happening? / What did you do first? / What changed afterwards?
Fallback: "An agent has sent the wrong refund form four times. What do you do?"
1  Blamed the person or did the work for them; no conversation took place
2  Told them it was wrong; did not look for the cause
3  Found the cause with the person and agreed one specific change
4  Level 3, and checked real work later to see if it held
5  Level 4, and changed the training or process so others avoid it

Q2 Coaching, situational
"Your fastest agent gets complaints about tone and says speed is what you measure.
Your targets do reward speed. What do you do?"
Probes: What would you say first? / What else could you do? / How would you know it worked?
1  Ignores the complaints because of the output, or goes straight to a warning
2  Raises tone in general terms; does not address the point about targets
3  Uses a real complaint as the example and agrees what must change
4  Level 3, and admits the target conflicts with the request
5  Level 4, and proposes a change to the target for the whole team

Q3 Prioritising, past behaviour
"Tell me about your worst day for incoming work. How did you decide what waited?"
Probes: What was waiting? / How did you choose? / What happened to the rest?
Fallback: "Two of six agents are off and the queue has doubled. Plan the morning."
1  Worked in order of arrival or by who shouted loudest
2  Chose priorities but cannot say by what rule
3  States a rule based on customer impact and followed it
4  Level 3, and told the people who had to wait
5  Level 4, and names what was dropped on purpose and what it cost

Q4 Prioritising, situational
"At 9:00 a sales director wants one client answered now. The same agent is halfway
through an outage affecting 40 customers. What do you do?"
Probes: What is the first thing you do? / What would change your mind? / Who hears about it?
1  Moves the agent because of the director's rank
2  Refuses or agrees without asking what the client needs
3  Keeps the outage first and gives the director a time
4  Level 3, and asks one question that could change the order
5  Level 4, and agrees a rule with sales for next time

Q5 Escalations, past behaviour
"Tell me about the hardest complaint you took over from someone else."
Probes: What had gone wrong? / What did you say and do? / How did it end?
Fallback: "A customer was promised a refund we do not offer. They call you."
1  Argued, or promised something they could not deliver
2  Apologised and passed it on; did not own the outcome
3  Established the facts, gave an honest answer and a date, and kept it
4  Level 3, and spoke to the first agent without blame
5  Level 4, and removed the cause of the complaint

Q6 Using data, past behaviour
"Tell me about a number in a report that made you change something."
Probes: What did it show? / How did you check it? / What happened next?
Fallback: "Reply time improved 30% and satisfaction fell. What do you look at?"
1  Cannot name a number or a change
2  Names a number; the change does not follow from it
3  Links one number to one decision
4  Level 3, and checked the number or its cause before acting
5  Level 4, and measured the result afterwards

## Question screen
| Item | Verdict | Reason |
| Q1-Q6, probes, fallbacks | ok | about work only |
| "Are you a people person?" | remove | opinion; Q1 and Q2 cover it |
| "Do you have kids? We do late shifts." | remove | family status; ask everyone: "The rota has two shifts a week until 22:00. Can you work them?" (yes/no, not rated) |
```

After three interviews (ratings shown as P1/P2/P3):

```
# Debrief: Customer support team lead
Panel P1, P2, P3. Bar 3. Too-close band 0.17. Order is by code, not by result.

| | Q1 | Q2 | Q3 | Q4 | Q5 | Q6 |
| C-01 | 4/4/4 | 4/3/4 | 3/3/4* | 4/4/4 | 4/4/4 | 3/3/2 |
| C-02 | 5/5/4 | 4/4/4 | 4/5/4 | 4/4/4 | 2/3/2 | 4/4/4 |
| C-03 | 3/3/3 | 3/3/4 | 4/3/3 | 3/3/2 | 4/3/4 | NA |

| | Coaching 30 | Prioritising 30 | Escalations 25 | Using data 15 | Total | Flags |
| C-01 | 3.83 | 3.67 | 4.00 | 2.67 | 3.65 | none left |
| C-02 | 4.33 | 4.17 | 2.33 | 4.00 | 3.73 | BELOW BAR: Escalations (must-have) |
| C-03 | 3.17 | 3.00 | 3.67 | - | withheld | INCOMPLETE: Using data; FLAT: P2 |

C-01 and C-02 differ by 0.08, inside the band: too close to rank.

* Rating changed: C-01 Q3, P3, 5 to 4. P3's notes show the waiting customers were
  told, and nothing about what was dropped, which level 5 requires.
  Total before the change: 3.70.

## Evidence behind the flags
- C-02 Q5: P1 "sent it to billing, did not hear how it ended". P2 "gave customer a
  date, not sure it was kept". P3 "handed to billing". Fits level 2 for two raters.
- C-03 Q6: not asked, time ran out. P2 rechecked all five ratings and kept them.

## For the hiring manager
1. C-02 has the highest total and misses a must-have. Does the bar stand?
2. C-03: offer a 7-minute call on Q6 with the same panel before comparing?
3. C-01 averages 2.67 on Using data. Can that be taught here?
Decision, name, date and reason: ______________________
```

## Edge cases
- **No duties, only a title.** Return the step 1 prompts and nothing else. A generic kit looks finished and will be used.
- **Ratings without evidence.** Print `Cannot debrief: [n] ratings have no evidence` and list them. A number nobody can explain cannot be discussed or defended. Do not ask raters to rebuild notes from memory after 48 hours [judgment]; mark those ratings `no contemporaneous evidence` and let the hiring manager choose whether to repeat the question.
- **Different scale or half points in old forms.** Do not convert. Ask the raters to re-rate from their notes with the anchors.
- **Interviews already started with another list.** Compare only questions that everyone was asked. List the rest as unrated.
- **One interviewer per topic, in sequence.** This works: the script counts raters per question. Put at least 2 raters on each must-have.
- **Raters changed midway.** `MISSING RATER` appears for those candidates. State which panel saw whom, and do not adjust scores for "strict" raters.
- **One candidate only.** Report ratings against the bar. No total, no band.
- **More than 15 candidates.** Run in batches of 15 with the same kit and give one joint table [judgment, for readability].
- **Candidate reveals health, family or belief unprompted.** Leave it out of the notes and the debrief. If it is an adjustment request, pass it to HR separately.
- **Interview held in the candidate's second language.** Rate content. Language counts only if it is a listed competency with its own anchors.

## Common failures

| Sign | Cause | Fix |
|---|---|---|
| Almost every rating is 3 or 4 | Neighbouring anchors differ only by adjective | Redo the neighbour test in step 5. |
| Total and gut feeling clash, and someone asks to change weights | Weights were never agreed | Refuse. Record the objection for the next round. |
| Q2 ratings copy Q1 for each person | Halo: one answer colours the next | Cover the numbers already given, reread the notes for this question only, then rate. |
| Everyone answers a situational question the same way | It has no real conflict | Replace it before the next hiring round. |
| Debrief text says "great energy" | An opinion got through step 8 | Send it back for what was said. |

## Quality check
- [ ] 4-6 competencies, each with a duty number; weights sum to 100; at most 2 must-haves.
- [ ] Every question has five anchors, up to 3 probes, and a fallback if it asks about the past.
- [ ] No banned word from step 5 appears in an anchor.
- [ ] Every question, probe, fallback and opener has a screen verdict; the country is named.
- [ ] Script minutes add up to the interview length.
- [ ] Debrief numbers are copied from the script output, and changed ratings show old value, new value and reason.
- [ ] No candidate name, ranking, hire advice or guess about personality appears anywhere.

## Stop and hand back
- **Asked to rate, rank or recommend candidates, or to score a recording or transcript.** Decline and offer the form. The panel rates. Evaluating candidates with AI is listed as high-risk in Annex III, point 4(a), of the EU AI Act; the date those duties apply was moved to 2 December 2027, so HR or counsel should check the current text. Never infer mood, honesty or confidence from a face or voice.
- **Asked for a question that screens out a protected group, or for a reason to reject someone already ruled out.** Refuse, and refer the request to HR.
- **A candidate complains, appeals or alleges discrimination.** Stop editing all files and hand them to HR or counsel.
- **Someone wants notes deleted.** Refer to HR. In the US, 29 CFR 1602.14 requires employers it covers to keep hiring records for one year, and longer once a charge is filed. Elsewhere HR sets the period.
- **The decision itself.** The hiring manager makes it, signs it and writes the reason. Do not send any result to a candidate.

## Sources
- OPM, *Structured Interviews* training slides (opm.gov): competencies, probes, scale, notes.
- Levashina, Hartwell, Morgeson, Campion (2014), *Personnel Psychology* 67, 241-293: anchors, question types, probing.
- HumRRO summary (2022) of Sackett, Zhang, Berry, Lievens, *Journal of Applied Psychology*: validity.
- EEOC, *Preemployment Disability-Related Questions and Medical Examinations*, and the small business pages on what not to ask.
- Equality Act 2010, section 60 (legislation.gov.uk), and its explanatory notes. 29 CFR 1602.14 (ecfr.gov).

## License
MIT
