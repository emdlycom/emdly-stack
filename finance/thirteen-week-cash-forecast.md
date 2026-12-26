---
name: thirteen-week-cash-forecast
owner: launifycorp
category: Finance
description: Builds a rolling 13-week cash forecast from the bank balance, open invoices, bills, payroll and tax dates. Dates receipts by how late each customer really pays, finds the exact day the balance drops under your floor, and runs two stress cases. Output: a sourced CSV ledger, a calculation script, and a one-page report with the low point, options with last dates to act, and open questions. Also explains last week's variance.
version: v1
license: MIT
updated: 2026-12-26
recommended: false
security_checked: true
url: https://emdly.com/skills/launifycorp/thirteen-week-cash-forecast
raw: https://emdly.com/raw/launifycorp/thirteen-week-cash-forecast.md
install: npx @emdly/cli add launifycorp/thirteen-week-cash-forecast
---

# Thirteen-week cash forecast

The reader is an owner or finance lead of a small company who has to know one thing by Monday noon: on which day does the bank account get too low, by how much, and what is the last day something can be done about it. The forecast is a dated list of real receipts and payments, rolled forward from the bank balance. It is true when every figure traces to an invoice, contract, calendar or bank line, when customers are expected to pay when they actually pay and not when the invoice says, and when a shortfall in the middle of a week cannot hide behind a healthy Friday balance.

## When to use
- Weekly, on the same day, to roll the forecast and explain what last week got wrong.
- Before committing to something that costs cash inside the next quarter: a hire, a deposit, a stock order, a tax instalment plan.
- When a large customer pays late, or the balance has dropped and nobody can say whether that is timing or trend.
- When a bank or investor asks for a short-term cash forecast and a person will review it before it goes out.

Do not use it for:
- Runway in months or burn trends. Use a burn-rate skill on the monthly P&L.
- Annual budgets, valuation or profit forecasts. Thirteen weeks of cash says nothing about margin.
- Moving money, paying suppliers or contacting customers. This skill reads and calculates. It executes nothing.

## Input

| # | Input | Required | If it is missing |
|---|---|---|---|
| 1 | Bank balance per account, with date and currency | Yes | Stop. Ask for it. A book balance or an undated figure is not a substitute. |
| 2 | Open customer invoices: number, customer, gross amount, due date, disputed or not | Yes, if the business invoices | Stop, unless all sales are card or cash; then use the payout rule in step 3. |
| 3 | Open supplier bills: number, supplier, gross amount, due date, including overdue ones | Yes | Build the receipts side only. Title the result `RECEIPTS ONLY` and give no low point. |
| 4 | Payroll dates, net pay and payroll taxes | Yes, if there are employees | Take the last 3 occurrences from the bank history, mark the rows `inferred from bank`, ask for confirmation. |
| 5 | 12 months of bank transactions | Strongly wanted | Skip the annual-item scan in step 4 and print `annual items not checked` under the headline. |
| 6 | Paid invoices of the last 12 months: customer, due date, paid date | Strongly wanted | Use the due date + 14 days for every customer [house rule] and print `payment lags assumed, not measured`. |
| 7 | Tax calendar: VAT or sales tax, corporate tax, with amounts | Yes, if registered | Never fill in a tax date or amount from memory. Look the date up on the tax authority's own site, or ask. For an unknown amount see Rules. |
| 8 | Loan schedule, leases, undrawn facilities and covenants | If they exist | Ask once. Unanswered: print `debt terms not supplied`. |
| 9 | Cash floor: the balance the company does not want to go under | No | Use one full month of net pay plus payroll taxes [house rule], and say that it was assumed. |
| 10 | Bank holidays inside the window | No | Ask or look up the bank's own list. Otherwise move weekend dates only and say so. |

Ask for everything missing in one message, then work with what you have and mark the gaps.

## Process

### 1. Fix the start and the opening cash
- Weeks run Monday to Sunday. Week 1 starts on the Monday of the current week. Write the date down as a constant, so that reopening the file tomorrow does not move the window.
- If the only balance is from later in the week, use it and leave out of week 1 everything the bank has already booked.
- Opening cash = bank balance at start of day 1 − payments already issued that have not left the account − cash the company may not spend (deposits held for customers, escrow, blocked guarantees).
- A payment subtracted here must not appear again as an outflow in week 1.
- An undrawn overdraft or credit line is not cash. Report it on its own line.

### 2. Measure how late each customer really pays
Due dates are the most common source of false comfort in a cash forecast. Replace them with observed behaviour.

- For each paid invoice in the last 12 months: `days late = paid date − due date`. Count early payment as 0. Leave out invoices that were disputed.
- Customer lag = median days late. Use the median, rounded up to a whole day, because one invoice paid 90 days late would drag a mean.

| Paid invoices for this customer | Lag to use |
|---|---|
| 3 or more | the customer's own median |
| 0 to 2 | the median of all paid invoices of all customers |

The cut at 3 is [judgment]: under three points a median is just one of the payments.

### 3. Date every receipt
Expected cash date = due date + lag, moved to the next business day if it lands on a weekend or bank holiday. Then apply the first row that fits:

| Situation | Treatment | Tier |
|---|---|---|
| Customer sent a remittance advice, or the bank shows the payment as pending | that date | committed |
| Undisputed invoice, expected date on or after the start date | expected date | expected |
| Expected date already passed, customer gave a new date in writing | the promised date | expected |
| Expected date passed by 1 to 30 days, no promise | start date + 14 days [house rule] | expected |
| Expected date passed by more than 30 days [house rule], or a written promise was already broken | no date, not in the balance | at risk |
| Any part disputed | the undisputed part follows the rows above only if the customer confirmed it will be paid; the rest has no date | at risk |
| Not yet invoiced, signed contract with a billing date | planned invoice date + terms + lag | expected |
| Quote, pipeline, verbal yes, unapproved grant or loan | not in the balance | excluded |

Further rules:
- Use gross amounts, tax included. The customer pays the gross figure and so do you.
- Subtract credit notes and deposits already received from the invoice they belong to.
- Card, marketplace and shop sales: take the weekly average of net payouts over the last 8 full weeks [house rule] and place it on the provider's payout day. With fewer weeks, use what there is and state the number. Payouts are already net of fees and refunds, so do not deduct those again. Adjust for season only when the same weeks of last year are supplied, and show the ratio.
- List `at risk` and `excluded` items by name with the amount. A reader who disagrees must be able to see what was left out.

### 4. Date every payment
Weekend and holiday payments move to the **previous** business day, receipts to the **next** one. The asymmetry is deliberate: it is the order in which money really moves against you. A tax authority may accept the next business day; apply that only if its own page says so.

Go through this closed list and write `none` where there is nothing:
1. Net pay, by actual pay date.
2. Payroll taxes and social contributions, on their own date. They are usually due on a different day than pay, so they get their own row.
3. VAT or sales tax for the closed period, from the return. If the return is not finished, estimate output tax minus input tax from the ledgers and mark it `estimate, confirm with accountant`.
4. Corporate tax and tax instalments.
5. Supplier bills, on the date the company's payment run will pay them.
6. **Overdue supplier bills.** Put them in week 1, unless the supplier agreed another date in writing. Leaving them out because the due date is in the past is a classic way to overstate cash.
7. Supplier cost of work already sold. If a contract is in the receipts, its materials and subcontractors must be in the payments.
8. Rent, leases, loan principal and interest.
9. Cards, software and direct debits that occurred in at least 3 of the last 4 months [house rule].
10. Annual and quarterly items: scan the bank history for the same 13 weeks of last year and list every payment of 5% of the cash floor or more [house rule] that is missing from this forecast. Typical finds are insurance, licences, bonuses, audit fees.
11. Purchases of equipment that are signed. Unsigned ones are `excluded`.
12. Owner drawings and dividends that are decided.

Depreciation, provisions and accruals never appear. They move no cash.

### 5. Look past the edge
List every payment of 25% of the cash floor or more [house rule] that falls in the four weeks after week 13. A forecast that ends on a good balance two weeks before a tax bill misleads its reader. These items are named and are not in the balance.

### 6. Write the ledger, then calculate
One row per cash movement, in `cash-ledger.csv`:

`id,cash_date,line,counterparty,amount,tier,source,rule`

- Receipts positive, payments negative, whole currency units. `cash_date` is the final date after all moves.
- `source` is the document: invoice number, contract, lease, bank date. `rule` says in a few words how the date came about. A row without a source is not allowed.
- No total is typed by hand. Run this script, which needs only the Python standard library:

```python
import csv, sys, datetime as d
# python cash.py ledger.csv OPENING FLOOR START [shift=14] [drop="Customer"] [holidays=2027-03-26,2027-03-29]
path, opening, floor, start = sys.argv[1], int(sys.argv[2]), int(sys.argv[3]), d.date.fromisoformat(sys.argv[4])
opt = dict(a.split("=", 1) for a in sys.argv[5:])
HOLIDAYS = {d.date.fromisoformat(x) for x in opt.get("holidays", "").split(",") if x}
def next_open(x):
    while x.weekday() > 4 or x in HOLIDAYS: x += d.timedelta(1)
    return x
events = []
for r in csv.DictReader(open(path, encoding="utf-8")):
    if r["tier"] not in ("committed", "expected"): continue
    day, amt = d.date.fromisoformat(r["cash_date"]), int(r["amount"])
    if amt > 0 and r["counterparty"] == opt.get("drop"): continue
    if amt > 0: day = next_open(day + d.timedelta(int(opt.get("shift", 0))))
    if day < start: sys.exit(f"{r['id']}: dated before the start date, fix the ledger")
    events.append((day, amt))
bal, low, first = opening, (opening, start), (start if opening < floor else None)
print("wk,starts,in,out,close,week_low")
for w in range(13):
    a = start + d.timedelta(7 * w); b = a + d.timedelta(6)
    week = sorted(e for e in events if a <= e[0] <= b)  # same day: payments before receipts
    wl = bal
    for day, amt in week:
        bal += amt; wl = min(wl, bal)
        if bal < low[0]: low = (bal, day)
        if bal < floor and first is None: first = day
    print(w + 1, a, sum(x for _, x in week if x > 0), -sum(x for _, x in week if x < 0), bal, wl, sep=",")
print("low", *low, "| first day under floor:", first)
```

It sorts payments before receipts on the same day, because the bank may do the same. If you cannot run code, build the running balance row by row in date order and show it in the report. Do not estimate it week by week.

### 7. Read the low point by day, not by week
- **Low point** = the lowest running balance on any day, with its date.
- **First breach** = the first day the balance is under the floor.
- Compare the weekly close with `week_low`. Where the close is above the floor and `week_low` is under it, name the day in the report. A table of Friday balances hides this case completely.

### 8. Run two stresses
| Run | Command option | What it answers |
|---|---|---|
| Slow payers | `shift=14` | Every receipt arrives 14 days later. Is one slow fortnight survivable? |
| Largest customer out | `drop="<name>"` | The customer with the largest total in the window pays nothing. |

Both are house conventions, not predictions, and no probability is attached to them. Payments stay as they are, because staff and tax do not wait. Report low point and first breach for each.

### 9. If there is a breach, list the options
Use only this closed list. For each option give the cash effect, the last day to act, and what the script says after changing that one row.

1. Chase a specific overdue invoice.
2. Invoice earlier, or ask for a deposit, on a named contract.
3. Ask a named supplier for a later date on a named bill.
4. Split an annual payment into instalments.
5. Postpone an unsigned or undecided purchase.
6. Draw on a facility that is already agreed. Show the balance with and without it.
7. Ask the tax authority for an instalment plan **before** the due date.

Last day to act = affected payment date − 10 business days [house rule: time to ask, negotiate and get it in writing]. For invoicing earlier it is the new invoice date itself.

Deferral is not saving. State where the money lands instead, and check that it does not create a new breach. Do not rank the options or pick one. Relations with a supplier or customer are not in the data.

Never list as an option: paying staff late, holding back payroll taxes, or paying a supplier late without telling them.

### 10. Weekly refresh
1. Save last week's ledger under its date and do not touch it again. Comparing against a changed forecast proves nothing.
2. Start from the new **bank** balance, not from last week's forecast close.
3. Explain the closed week. Each difference gets one type:

| Type | Meaning | What happens to the ledger |
|---|---|---|
| timing | right amount, other week | row moves to its new date, or leaves if it already happened |
| permanent | the amount differs, or it will never happen | correct the amount; no future row to "make up" for it |
| missed | real cash that had no row | add the row, and check whether it repeats |

4. Explain by name every line whose difference exceeds the larger of 10% of that line and 5% of the cash floor [house rule]. Sum the rest in one row.
5. The differences must add up exactly to actual close − forecast close. If they do not, find the missing item before going on.
6. A receipt that has slipped twice moves to `at risk`. Pushing it one week ahead every Monday keeps the forecast permanently green and wrong.
7. Drop the closed week, add a new week 13, repeat steps 2 to 9.

There is no reliable public benchmark for how accurate such a forecast should be in a small company. Do not quote one. Report the company's own error for week 1 over the last refreshes, once there are at least 4 of them [house rule].

> Thresholds above are defaults; report the thresholds you used.

## Rules
- Never invent an invoice, date, amount, tax deadline or facility. Unknown is `?`, and the row is listed under Questions.
- Payment with a known date and unknown amount: use the last actual amount of the same item and mark it `estimate`. With no earlier amount, give it the tier `unknown`, which the script skips, and print `low point excludes: <item>, amount ?` directly under the headline.
- One currency per ledger. Convert at a rate the user supplies and print rate and date. Transfers between the company's own accounts are left out.
- Say in the report that weeks 7 to 13 are directional: they show the shape and size of a low, not a promise for a given day. (Split as in Float's guide, see Sources.)
- Use 8 to 15 categories in the `line` column. One worth less than 2% of total outflow joins `other`. [judgment, anchored on practitioner guides that recommend 8 to 12 lines and ones that allow up to 30]

## Output format
Two files: `cash-ledger.csv` and `cash-forecast-YYYY-MM-DD.md`. The example is a fictional joinery company. Every figure in it comes from the ledger below and the script above.

**What was supplied:** bank balance 118,400 EUR on 2027-01-04, of which 15,000 is a customer deposit in escrow. Supplier transfer of 6,200 issued, not yet booked. Floor 40,000. Holidays 26 and 29 March. Days late on paid invoices:

| Customer | Days late | Lag used |
|---|---|---|
| Alder Retail | 9, 11, 12, 12, 14, 15, 19, 21 | 13 (own median, 8 invoices) |
| Birch Clinics | 0, 1, 2, 2, 3, 5 | 2 (own median, 6 invoices) |
| Cedar Hotels | 30 | 11 (median of all 15; one invoice is not a pattern) |
| Elm Studio | no paid invoices | 11 (median of all 15) |

**The ledger:**

```
id,cash_date,line,counterparty,amount,tier,source,rule
R1,2027-01-12,receipts,Alder Retail,38000,expected,A-101,due 2026-12-30 + own lag 13
R2,2027-01-18,receipts,Birch Clinics,24000,expected,B-201,due 2027-01-15 + own lag 2; Sunday to Monday
R3,2027-01-18,receipts,Elm Studio,5200,expected,E-501,overdue past expected date; start + 14 days
R4,2027-02-01,receipts,Cedar Hotels,31000,expected,C-301,due 2027-01-20 + portfolio lag 11; Sunday to Monday
R5,2027-02-11,receipts,Alder Retail,42000,expected,A-102,due 2027-01-29 + own lag 13
R6,2027-02-17,receipts,Birch Clinics,24000,expected,B-202,due 2027-02-15 + own lag 2
R7,2027-03-17,receipts,Birch Clinics,24000,expected,B-203,due 2027-03-15 + own lag 2
R8,2027-03-30,receipts,Alder Retail,36000,expected,contract AL-7,invoice 2027-02-12 + 30 days + own lag 13; Saturday then holiday to Tuesday
P1,2027-01-08,suppliers,Fern Timber,-12500,committed,S-11,payment run
P2,2027-01-15,payroll taxes,Tax authority,-14000,committed,payroll calendar,15th
P3,2027-01-20,debt service,Bank,-3200,committed,loan schedule,20th
P4,2027-01-22,suppliers,Gorse Electrical,-18000,committed,S-12,payment run
P5,2027-01-25,VAT,Tax authority,-21000,committed,Q4 return,due date from tax calendar
P6,2027-01-26,net payroll,Staff,-29000,committed,payroll calendar,26th
P7,2027-01-28,cards and software,Various,-2400,expected,bank history,28th
P8,2027-02-01,rent,Landlord,-6000,committed,lease,1st
P9,2027-02-05,suppliers,Fern Timber,-9500,committed,S-13,payment run
P10,2027-02-15,payroll taxes,Tax authority,-14000,committed,payroll calendar,15th
P11,2027-02-19,suppliers,Gorse Electrical,-16000,committed,S-14,payment run
P12,2027-02-19,debt service,Bank,-3200,committed,loan schedule,20th is Saturday; paid Friday
P13,2027-02-26,net payroll,Staff,-29000,committed,payroll calendar,26th
P14,2027-02-26,cards and software,Various,-2400,expected,bank history,28th is Sunday; paid Friday
P15,2027-03-01,rent,Landlord,-6000,committed,lease,1st
P16,2027-03-05,suppliers,Fern Timber,-14000,expected,materials for AL-7,payment run
P17,2027-03-10,annual items,Insurer,-8400,expected,bank 2026-03-10,found in 12-month scan
P18,2027-03-15,payroll taxes,Tax authority,-14000,committed,payroll calendar,15th
P19,2027-03-19,debt service,Bank,-3200,committed,loan schedule,20th is Saturday; paid Friday
P20,2027-03-25,net payroll,Staff,-29000,committed,payroll calendar,26th is a holiday; paid Thursday
P21,2027-03-25,cards and software,Various,-2400,expected,bank history,28th is Sunday; 26th holiday; paid Thursday
P22,2027-04-01,rent,Landlord,-6000,committed,lease,1st
X1,,receipts,Dogwood Homes,9500,at risk,D-401,disputed
X2,,receipts,Hazel Offices,60000,excluded,quote Q-19,unsigned
```

**The report:**

```
# Cash forecast, 4 January to 4 April 2027 (EUR)

UNDER THE FLOOR on Mon 15 March: 38,800, which is 1,200 short.
LOWEST on Thu 25 March: 28,200, which is 11,800 short of the 40,000 floor.
Nearest decision date: Fri 5 February (option B).

Opening cash 97,200 = bank 118,400 − issued, not booked 6,200 − escrow deposit 15,000
Undrawn facility: none supplied

| Wk | Starts | In | Out | Close | Lowest day |
|---|---|---|---|---|---|
| 1 | 4 Jan | 0 | 12,500 | 84,700 | 84,700 |
| 2 | 11 Jan | 38,000 | 14,000 | 108,700 | 84,700 |
| 3 | 18 Jan | 29,200 | 21,200 | 116,700 | 108,700 |
| 4 | 25 Jan | 0 | 52,400 | 64,300 | 64,300 |
| 5 | 1 Feb | 31,000 | 15,500 | 79,800 | 58,300 |
| 6 | 8 Feb | 42,000 | 0 | 121,800 | 79,800 |
| 7 | 15 Feb | 24,000 | 33,200 | 112,600 | 107,800 |
| 8 | 22 Feb | 0 | 31,400 | 81,200 | 81,200 |
| 9 | 1 Mar | 0 | 20,000 | 61,200 | 61,200 |
| 10 | 8 Mar | 0 | 8,400 | 52,800 | 52,800 |
| 11 | 15 Mar | 24,000 | 17,200 | 59,600 | 38,800 (under floor) |
| 12 | 22 Mar | 0 | 31,400 | 28,200 (under floor) | 28,200 (under floor) |
| 13 | 29 Mar | 36,000 | 6,000 | 58,200 | 28,200 (under floor) |
| Total | | 224,200 | 263,200 | | |

Check: 97,200 + 224,200 − 263,200 = 58,200.
Week 11 closes at 59,600 and looks fine. Payroll taxes leave on Monday 15 March,
Birch pays on Wednesday, and for two days the account is under the floor.
Weeks 7 to 13 are directional: the size of the March low matters more than the exact day.

Outflows: net pay 87,000 | suppliers 70,000 | payroll taxes 42,000 | VAT 21,000
| rent 18,000 | loan 9,600 | insurance 8,400 | cards and software 7,200

## Stress runs
| Run | Lowest balance | Day | First day under floor |
|---|---|---|---|
| Base | 28,200 | 25 Mar | 15 Mar |
| All receipts 14 days later | −500 | 26 Jan | 25 Jan |
| Alder Retail pays nothing (116,000) | −57,800 | 1 Apr | 26 Jan |

The base case is tight in March. If customers pay two weeks late, it is tight in
three weeks: on 26 January pay leaves the account the same day Alder's 38,000 is due in.

## Options (the owner decides)
| | Option | Last day to act | Lowest after | Where it lands |
|---|---|---|---|---|
| A | Ask Fern Timber to move 14,000 from 5 March to 2 April | 19 Feb | 42,200 on 25 Mar, no breach | paid in week 13 |
| B | Invoice Alder AL-7 on 5 Feb instead of 12 Feb | 5 Feb | 38,800 on 15 Mar | cash 22 March, not 30 March |
| C | Pay insurance in quarterly parts of 2,100, if offered | 24 Feb | 34,500 on 25 Mar | 6,300 due after week 13 |

Only A clears both dates alone. B fixes 25 March but not 15 March.

## Not in the balance
- At risk: Dogwood Homes D-401, 9,500, disputed since October.
- Excluded: Hazel Offices quote Q-19, 60,000, not signed.
- After week 13: Q1 VAT, due in late April, estimate 21,000 (last quarter's amount)

## Questions
1. Dogwood D-401: is any part undisputed, and has the customer confirmed paying it?
2. Elm E-501 (5,200) is past its usual date with no promise. Placed on 18 January. Is there a date in writing?
3. Q1 VAT: does the accountant expect more or less than the 21,000 estimate?

Overdue supplier bills: none. Corporate tax: none due in the window, per the tax calendar.
Signed equipment purchases: none. Dividends: none decided.
Thresholds used: floor 40,000 (supplied); own lag from 3 invoices; overdue cut 30 days;
stress 14 days; 10 business days to act; annual items from 2,000; after-edge items from 10,000.
```

**The refresh one week later**, as an addition at the top of the next report:

```
## Week 1 (4 to 10 January): forecast close 84,700, actual close 107,920

| Item | Difference | Type | What changed |
|---|---|---|---|
| Birch B-201 paid on 8 Jan instead of 18 Jan | +24,000 | timing | row removed from week 3 |
| Under the threshold (Fern freight 600, bank fee 180) | −780 | permanent, missed | bank fee added monthly |
| Total | +23,220 | | 107,920 − 84,700 = 23,220 |

The extra 23,220 is not good news for March: 24,000 of it was already in the forecast.
Lasting effect of week 1: −780.
```

### The refusal, when the opening balance does not hold

```
# Cash forecast: NOT ISSUED

The bank balance supplied is 118,400 on 4 January. The bank export ends on
31 December at 96,150, and no transaction between the two dates explains 22,250.
Every week would carry that error, and it is almost twice the March shortfall.

Needed: the bank export up to 4 January, or an explanation of the 22,250.
The ledger with 30 dated rows is ready and can be calculated as soon as this is settled.
```

## Edge cases
- **No breach anywhere.** Say so in the first line with the low point and its distance to the floor. Leave out Options. Do not go looking for a problem.
- **No customer invoices at all.** A shop or restaurant uses the payout rule only. Replace the largest-customer stress with the largest sales channel.
- **Invoice export without paid dates.** Lags cannot be measured. Use due date + 14 days for all and say it under the headline. Do not derive lags from open invoices: they contain only the ones nobody has paid yet.
- **Malformed export.** Dates that can be read two ways (03/04/2027), amounts with mixed separators: find a row that settles the format, such as a day above 12. If none exists, ask.
- **One invoice paid in parts.** Each agreed part is its own row. The remainder without a date is `at risk`.
- **More than 200 open invoices** [house rule]**.** Date the largest ones individually until they cover 80% of the amount [house rule], group the rest by customer lag and due week, and name the grouping in `source`.
- **Two companies, one owner.** One ledger each. A loan between them is a real payment in one and a receipt in the other, and only if it is agreed in writing.
- **The balance is already under the floor on day 1.** The first line says `UNDER THE FLOOR TODAY`. Do a day-by-day table for the first 14 days and give the weekly table after it.
- **The user calls the forecast too pessimistic** and wants due dates back. Show both low points next to each other. Keep the measured lag as the base case and say why.

## Typical mistakes and how to spot them

| Mistake | How to detect it |
|---|---|
| Forecast is green every week, the bank is not | Compare the last refreshes: the same receipt keeps moving one week ahead. Rule 6 in step 10. |
| Payroll counted, payroll taxes forgotten | Count the rows: each pay date needs a tax row, inside the window or listed after the edge. |
| VAT missing or net amounts used | Receipts must equal the gross invoice totals. A registered company with no VAT row in 13 weeks needs a stated reason, such as an annual return. |
| Payment counted twice | An issued transfer sits in opening cash and in week 1. Search week 1 for each issued payment by amount. |
| New contract in receipts, its costs nowhere | For each `contract` receipt, find the matching supplier or payroll row, or write why there is none. |
| A pay run missed | Count pay dates on the calendar. A fortnightly payroll has 6 or 7 runs in 13 weeks, not 3 months × 2. |
| Facility drawn to hide a breach | The headline balance must be without the facility. |

## Quality checklist
- [ ] Opening cash + total in − total out = closing balance of week 13, to the unit.
- [ ] Every ledger row has a source and a rule. No date falls on a weekend or supplied holiday.
- [ ] Every open invoice from the input is in the ledger exactly once: dated, at risk or excluded.
- [ ] All 12 payment types in step 4 are answered, with `none` where there is nothing.
- [ ] Low point and first breach are days, not weeks, and match the script output.
- [ ] Both stress runs are reported with their own low point.
- [ ] Each option was calculated by changing its row and running the script again.
- [ ] Nothing excluded or at risk is counted in any balance.
- [ ] The thresholds used are printed at the end of the report.

## Stop and hand back
Halt, say why in the first line, and name who decides.

- **The opening balance cannot be traced to the bank.** No forecast. The finance owner reconciles first.
- **The base case goes under zero on any day**, which means a pay, tax or supplier date cannot be covered. A stress run under zero is reported, it is not a stop. Give the date and the amount and stop there. The owner or directors decide with an accountant or insolvency adviser. Legal duties can change at this point: in the UK, for example, the Insolvency Service says that once insolvency is a possible outcome, directors must put creditors' interests first, and that trading on while insolvent can lead to personal liability. Do not judge whether the company is insolvent.
- **Somebody asks which supplier or employee should not be paid.** This is a legal and personal decision. List what is due and when, nothing more.
- **A loan covenant is broken in any week.** Name the covenant, the week and the figure. The finance owner speaks to the lender. Do not draft around it.
- **The forecast is meant for a bank, investor or court.** Mark it `DRAFT, not reviewed` until a named person has checked the assumptions. Never raise an assumption to reach a figure the recipient wants to see.
- **Spendable and held money cannot be told apart** (customer deposits, funds held for others). Ask before counting any of it.

## Sources
- Rolling weekly refresh, direct method, bank balance as anchor, 8 to 12 lines, 2% materiality: Accordion, "13-week cash flow forecasting: A practical guide for CFOs" (2026), accordion.com.
- No independent accuracy benchmark for small companies, later weeks are directional, up to 30 rows: Float, "13-week cash flow forecast", floatapp.com.
- Timing and permanent differences: Stout, "Projecting Cash Flow When There Is None", stout.com.
- Reserving issued payments once, excluding restricted cash, frozen prior forecast, weekly close is not daily solvency: Umbrex, "How to Build a 13-Week Cash Flow and Short-Term Liquidity Model", umbrex.com.
- Depreciation and irrecoverable debts are not cash: ACCA, "Cash budgets", accaglobal.com.
- Directors' duties: UK Insolvency Service, "Company health check: keeping your business on track", gov.uk.

## License
MIT
