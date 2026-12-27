---
name: saas-access-review
owner: launifycorp
category: Security
description: Runs a periodic user access review across a company's SaaS tools. Matches every account to the HR list, flags leavers, movers, unused, unknown and ownerless robot accounts, and assigns an independent reviewer to each row. Output: a decision ledger, two scripts that check completeness and prove removals from a second export, and a report with evidence for the auditor. People make every decision, and nothing is removed without a yes.
version: v1
license: MIT
updated: 2026-12-27
recommended: false
security_checked: true
url: https://emdly.com/skills/launifycorp/saas-access-review
raw: https://emdly.com/raw/launifycorp/saas-access-review.md
install: npx @emdly/cli add launifycorp/saas-access-review
---

# SaaS access review

This review answers one question for a security lead, IT admin or auditor: does every account that can sign in to our tools today belong to someone who should still have it, at the role they need? It is finished only when three things are true. The account lists are proven complete, a person other than the account holder decided every row, and a second export proves the removals happened. You prepare, chase and verify. People decide.

## When to use
- The quarterly or half-yearly user access review is due for SOC 2, ISO 27001, PCI DSS or a customer contract.
- Someone left or changed teams and nobody is sure which tools they can still open.
- A company without identity governance software wants a first full list of who has access to what.
- An auditor rejected the last review for missing accounts, self-approval or unproven removals.

Do not use it to offboard one person today (follow your leaver checklist, it is faster), to investigate a suspected break-in, or to design roles from scratch.

## Input
Build four CSV files with exactly these headers. Dates are `YYYY-MM-DD`. Leave unknown cells empty, never guess them.

| File | Headers | Source |
|---|---|---|
| `people.csv` | `email,name,aliases,status,type,start,end,role_changed,manager` | HR or payroll, not the identity provider |
| `systems.csv` | `system,owner,backup,privileged_roles,sso,console_count` | You and the system owners |
| `nonhuman.csv` | `system,account,purpose,owner` | Engineering, IT, finance |
| `accounts.csv` | `system,account,role,state,created,last_activity,activity_known,login,mfa` | An export from each tool itself |

- `status` is `active`, `leave` or `left`. Keep a person `active` until their end date has passed. `type` is `employee` or `contractor`. `aliases` and `privileged_roles` are separated by semicolons.
- `role_changed` holds only a change made since the last closed review. Older changes were already judged.
- `state` is `enabled` or `disabled`. `activity_known` is `no` when the tool does not report activity. `login` is `sso` or `local`. `mfa` is `yes`, `no` or empty.
- `accounts.csv` has one row per account per role. An account with two roles has two rows.

| Missing | Do this |
|---|---|
| HR list | Stop. Without it nobody can be recognised as a leaver. An identity provider export is not a substitute, because a missed leaver is still active there. |
| Export from one tool | Review the others and list the tool under "Not reviewed". Never write that it is clean. |
| System owner | Ask who pays for the tool. Until someone is named, list it under "Not reviewed". |
| `nonhuman.csv` | Start it with headers only. Robots then show as `UNMATCHED`, and naming them is part of the review. |
| Last closed review date | Fill every known `role_changed` and call this a baseline review. |

## Step 1: Fix the scope and the snapshot
1. List the tools. Start from the identity provider's app list, then add what it cannot see: tools found in card and invoice records, and tools people sign in to with a password.
2. Put a tool in scope if it holds customer data, money, source code, production systems, staff records, or the power to create accounts elsewhere. Write one line for each tool left out and why.
3. Choose one snapshot date. Export everything within 2 working days of it. [house rule]
4. Agree the rhythm:

| Situation | Longest gap between reviews |
|---|---|
| You follow CIS Controls v8.1 | Quarterly for user, admin and service accounts (Safeguards 5.1 and 5.5) |
| PCI DSS v4.0.1 applies | Six months for user accounts, vendors included (7.2.4). Application and system accounts follow your own risk analysis (7.2.5.1) |
| Your own policy or a contract names a period | That period, if shorter |
| None of these | Quarterly for privileged roles, six months for the rest [judgment, anchored on the two rows above] |

NIST SP 800-53 AC-2 leaves the period to the organisation. Do not quote it as requiring quarterly reviews.

## Step 2: Export and prove the lists are complete
A review of an incomplete list proves nothing about the missing accounts. For each tool:
1. Export from the tool's own admin console or API with a read-only role. The identity provider shows who should have access, not who has it.
2. Clear every filter. Include guests, external collaborators, suspended users, pending invitations, API users and bots.
3. Read the total shown in the console and enter it as `console_count`. Never copy the row count of your export into that column, because the check would then always pass.
4. Save the raw export unchanged, with who ran it, when, and the filters used.

Activity dates mislead in tool-specific ways. Check these before trusting `last_activity`:

| Tool | Trap | What to do |
|---|---|---|
| Microsoft Entra ID | `lastSignInDateTime` also records failed attempts, so a password-guessing attack can make a dead account look alive | Use `lastSuccessfulSignInDateTime`. It has no data from before December 2023, so treat an empty value as unknown |
| AWS IAM credential report | `password_last_used` ignores access keys. `no_information` can mean never used. The report covers only the first two keys and may be up to four hours old | Take the latest of the password and both key dates. List other credentials separately |
| GitHub Enterprise Server | The dormant list ignores use of tokens and SSH keys, and Git operations on private repositories | Check the audit log before calling a developer or a bot dormant |
| Any other tool | "Last seen" may mean last email opened or last invitation sent | Read the vendor's definition. If there is none, set `activity_known` to `no` |

## Step 3: Build the ledger
Save this as `build_ledger.py` next to the four files. Run `python3 build_ledger.py SNAPSHOT_DATE [DORMANT_DAYS]`. It reads the files, writes `ledger.csv` and changes nothing else.

```python
import csv, sys
from datetime import date

SNAP = date.fromisoformat(sys.argv[1])
DORMANT = int(sys.argv[2]) if len(sys.argv) > 2 else 45

def rows(f):
    with open(f, newline="", encoding="utf-8-sig") as h:
        return [{k: (v or "").strip() for k, v in r.items()} for r in csv.DictReader(h)]

def day(s):
    return date.fromisoformat(s[:10]) if s else None

people, by_mail = {}, {}
for p in rows("people.csv"):
    p["email"] = p["email"].lower(); p["manager"] = p["manager"].lower()
    people[p["email"]] = p
    for m in [p["email"]] + p["aliases"].lower().split(";"):
        if m.strip(): by_mail.setdefault(m.strip(), set()).add(p["email"])
systems = {s["system"]: s for s in rows("systems.csv")}
registry = {(n["system"], n["account"].lower()): n for n in rows("nonhuman.csv")}

def gone(p):
    end = day(p["end"])
    return p["status"] == "left" and (end is None or end <= SNAP)

def works(mail):
    return mail in people and people[mail]["status"] == "active"

def above(mail):
    chain, m = [], people[mail]["manager"] if mail in people else ""
    while m in people and m not in chain:
        chain.append(m); m = people[m]["manager"]
    return chain

def pick(candidates, subject):
    ok = [c for c in candidates if c != subject and works(c)]
    free = [c for c in ok if subject not in above(c)]
    if free: return free[0], ""
    if ok: return ok[0], "reviewer reports to subject"
    return "NONE", "no independent reviewer"

out, seen, count = [], set(), {}
for a in rows("accounts.csv"):
    if a["system"] not in systems: sys.exit(f"{a['system']} is missing from systems.csv")
    s, acc = systems[a["system"]], a["account"].lower()
    key = (a["system"], acc, a["role"])
    if key in seen: sys.exit(f"duplicate row {key}: fix the export before continuing")
    seen.add(key); count.setdefault(a["system"], set()).add(acc)
    owners = [s["owner"].lower(), s["backup"].lower()]
    priv = a["role"].lower() in s["privileged_roles"].lower().split(";")
    reg, hits = registry.get((a["system"], acc)), by_mail.get(acc, set())
    who = next(iter(hits)) if len(hits) == 1 and not reg else ""
    p, last, made = people.get(who), day(a["last_activity"]), day(a["created"])
    f = []
    if a["state"] != "enabled": f.append("DISABLED")
    if reg:
        f.append("NONHUMAN")
        if not reg["purpose"] or not works(reg["owner"].lower()): f.append("NO_OWNER")
    elif len(hits) > 1: f.append("AMBIGUOUS")
    elif not p: f.append("UNMATCHED")
    else:
        end = day(p["end"])
        if gone(p): f.append("LEFT")
        elif end and end < SNAP: f.append("END_PASSED")
        elif p["type"] == "contractor" and not end: f.append("NO_END_DATE")
        if end and last and last > end: f.append("USED_AFTER_EXIT")
        if p["status"] == "leave": f.append("ON_LEAVE")
        if day(p["role_changed"]) and made and made < day(p["role_changed"]): f.append("MOVED")
        if day(p["start"]) and made and made < day(p["start"]): f.append("OLDER_THAN_HIRE")
    if priv: f.append("PRIVILEGED")
    if a["login"] == "local" and s["sso"] == "yes" and not reg: f.append("LOCAL_LOGIN")
    if a["mfa"] == "no" and not reg: f.append("NO_MFA")
    if a["activity_known"] != "yes": f.append("ACTIVITY_UNKNOWN")
    elif last is None:
        if made is None or (SNAP - made).days > DORMANT: f.append("NEVER_USED")
    elif (SNAP - last).days > DORMANT: f.append("DORMANT")
    F = set(f)
    if "DISABLED" in F: prop = "none, already disabled"
    elif "LEFT" in F: prop = "remove now"
    elif "END_PASSED" in F: prop = "remove unless extension is confirmed"
    elif F & {"UNMATCHED", "AMBIGUOUS"}: prop = "identify, else disable"
    elif "NO_OWNER" in F: prop = "name an owner, else disable"
    elif "ON_LEAVE" in F: prop = "suspend until return"
    elif F & {"DORMANT", "NEVER_USED"}: prop = "remove"
    elif F & {"MOVED", "OLDER_THAN_HIRE", "PRIVILEGED", "NO_END_DATE", "ACTIVITY_UNKNOWN"}: prop = "decide, reason required"
    else: prop = "decide"
    if "DISABLED" in F: rev, note = "-", ""
    elif reg and "NO_OWNER" not in F: rev, note = pick([reg["owner"].lower()] + owners, "")
    elif F & {"LEFT", "UNMATCHED", "AMBIGUOUS", "NO_OWNER"}: rev, note = pick(owners, who)
    elif priv: rev, note = pick(owners + above(who), who)
    else: rev, note = pick(above(who) + owners, who)
    out.append(dict(id=f"R{len(out)+1:03d}", system=a["system"], account=acc, person=who or "-",
        role=a["role"], last_activity=a["last_activity"][:10] or "-", flags=" ".join(f) or "-", proposal=prop,
        reviewer=rev, reviewer_note=note, decision="", reason="", decided_by="", decided_on=""))

if not out: sys.exit("accounts.csv has no rows")
with open("ledger.csv", "w", newline="", encoding="utf-8") as h:
    w = csv.DictWriter(h, out[0].keys()); w.writeheader(); w.writerows(out)
for n, s in systems.items():
    got, want = len(count.get(n, ())), int(s["console_count"])
    print(f"{n}: {got} of {want} accounts", "complete" if got == want else "INCOMPLETE")
print(f"{len(out)} rows, {sum('DISABLED' not in r['flags'] for r in out)} need a decision")
```

If any tool prints `INCOMPLETE`, go back to step 2. Do not send a single row of that tool to a reviewer until the counts match or the difference is explained account by account.

The dormant limit is 45 days by default (CIS Safeguard 5.3). PCI DSS treats an account as inactive after 90 days without use (PCI SSC FAQ 1066). Use the limit in the company's policy if it has one.

> Thresholds above are defaults; report the thresholds you used.

| Flag | Meaning | What the reviewer must settle |
|---|---|---|
| `LEFT` | HR says the person is gone | Nothing. Remove now |
| `USED_AFTER_EXIT` | Activity after the end date | Go to Stop and hand back |
| `END_PASSED` | Contract date passed, HR still says active | Is there a signed extension? If so, HR corrects the date |
| `NO_END_DATE` | Contractor with no end date | Get a date, or the account never expires |
| `UNMATCHED`, `AMBIGUOUS` | No person, or several, for this login | Who is it? Try personal addresses, old surnames, vendors |
| `NO_OWNER` | Robot account with no purpose or no working owner | Name an owner, and replace any secret the old owner knew |
| `MOVED` | Account is older than the person's last role change | Does the new job need this tool at this role? |
| `OLDER_THAN_HIRE` | Account existed before the start date | Rehire, former contractor, or a login passed between people? |
| `LOCAL_LOGIN` | Password login on a tool that has single sign-on | Disabling the person centrally will not close this door |
| `ACTIVITY_UNKNOWN` | The tool does not report use | The reviewer needs another proof of need |
| `NO_MFA`, `PRIVILEGED`, `NEVER_USED`, `DORMANT`, `ON_LEAVE`, `DISABLED` | As named | Follow the proposal column |

## Step 4: Get real decisions
1. Handle `LEFT` rows first, on the snapshot day. CIS Safeguard 6.2 asks for accounts to be disabled immediately on termination. The system owner still records the decision.
2. Send each reviewer only their own rows, riskiest first: privileged, unmatched, moved, dormant, then the rest. If one reviewer has more than 50 rows, split the batch. [house rule]
3. Explain each role in plain words. "Admin: can export all customers and delete the workspace" gets a decision. "Admin" gets a click.
4. Use this message. A human sends it, or confirms that you may:

   > Subject: 7 accounts need your decision by 12 October
   >
   > Hi Mira, you own CodeHost and Cloud, so you are the person who can tell whether these 7 accounts are still needed. Two need care: a login we cannot match to anyone, and a deploy robot whose owner has left. For each row please answer keep, remove, suspend, or change to a named role. Where the table asks for a reason, one sentence about the current work is enough. If you are unsure, say so and I will find out more. Rows without an answer stay open. They are not approved.

5. Write the answers into the ledger: `decision` is `keep`, `remove`, `suspend` or `change:new role`. Fill `reason`, `decided_by` (their email) and `decided_on`. When a robot account gets a new owner, update `nonhuman.csv` too, or the next review flags it again.
6. Remind after 3 working days. After 5, pass the open rows to the system owner's manager. [house rule]

Rules for disputed rows:

| Situation | Rule |
|---|---|
| "Keep it, they might need it" | Not a reason. Ask which task in the next 30 days needs it. No answer means remove, and access can be requested again |
| Reviewer is the account holder | Not valid. The script picks someone else. Use that person |
| `reviewer reports to subject` | Usually the founder or CEO. Ask for a second signature from a board member, outside accountant or auditor. If there is none, record the gap in the report |
| `NONE` as reviewer | Name an independent reviewer before continuing |
| Reviewer passes the row to a colleague | Allowed. Put the word "delegate" and the name in `reason` |
| Manager says keep, system owner says remove | The lower role applies until the security lead decides |
| Shared login | Prefer named accounts. If the tool cannot do it, list the people who know the password and change it whenever one leaves (NIST SP 800-53 AC-2 k) |
| Emergency admin account | Dormant is normal. Keep it if it has an owner, MFA and an alert on use, and explain every use since the last review |
| Dormant account of a manager who "needs visibility" | Offer a read-only role or a scheduled report |
| One person can both create a supplier and approve its payment | Ask finance to split the roles. This is separation of duties (NIST SP 800-53 AC-5), and login data will not show it |

Never fill in a decision yourself, even an obvious one. The value of the record is that a person who knows the work made it.

## Step 5: Remove safely
Prepare a removal list and get one explicit yes from the system owner before anything changes. If you have admin tools, act only on the rows in that approved list. Then, for each account:

1. **Check what depends on it.** Look for scheduled jobs, integrations, API keys, shared calendars, and forms or reports the account owns. Move them to a new owner first.
2. **Check it is not the last admin.** Confirm that two other working people can administer the tool.
3. **Disable, do not delete.** CIS Safeguard 6.2 notes that disabling may be needed to preserve audit trails. In Google Workspace, a deleted user can be restored for only 20 days, and Vault retention rules and holds stop applying to that user's data.
4. **Close every door.** End active sessions, revoke personal tokens, SSH keys and connected apps, remove local passwords, and remove the group that would grant the access again.
5. **Replace shared secrets** the person knew.

Privileged roles are removed on the day of the decision, everything else within 5 working days. [house rule]

For a robot account, disable it, watch for failures for 14 days, then remove it. [judgment, long enough to catch weekly jobs but not monthly ones, so ask about month-end jobs]

## Step 6: Prove it and close
Export every tool again, with the same filters, into `accounts_after.csv` (same headers as `accounts.csv`). A closed ticket is not proof. Save this as `close_review.py` and run `python3 close_review.py SNAPSHOT_DATE`:

```python
import csv, sys
from collections import Counter

def rows(f):
    with open(f, newline="", encoding="utf-8-sig") as h:
        return [{k: (v or "").strip() for k, v in r.items()} for r in csv.DictReader(h)]

SNAP, bad, todo, stats, tally = sys.argv[1], [], [], {}, Counter()
ledger = rows("ledger.csv")
after = {(a["system"], a["account"].lower(), a["role"]): a for a in rows("accounts_after.csv")}
live = {k for k, a in after.items() if a["state"] == "enabled"}
known = {(r["system"], r["account"], r["role"]) for r in ledger}
for r in ledger:
    if r["proposal"].startswith("none"): continue
    d, by, k = r["decision"].lower(), r["decided_by"].lower(), (r["system"], r["account"], r["role"])
    kind = d.split(":")[0]
    if kind not in ("keep", "remove", "suspend", "change") or (kind == "change" and not d[7:]):
        bad.append(f"{r['id']} no valid decision"); continue
    tally[kind] += 1
    if not by or by == r["person"]: bad.append(f"{r['id']} decided by nobody or by the account holder")
    elif by != r["reviewer"] and "delegate" not in r["reason"].lower(): bad.append(f"{r['id']} decided by someone other than the reviewer")
    if r["decided_on"] < SNAP: bad.append(f"{r['id']} decision date missing or before the snapshot")
    if kind == "keep" and r["proposal"] != "decide" and len(r["reason"]) < 15: bad.append(f"{r['id']} kept without a reason")
    stats.setdefault(by, Counter())[kind] += 1
    now = after.get(k, {})
    if kind == "keep":
        if k not in live: todo.append(f"{r['id']} {r['account']} was kept but is gone or disabled")
        elif "NO_MFA" in r["flags"] and now["mfa"] == "no": todo.append(f"{r['id']} {r['account']} kept, MFA still off")
        continue
    if k in live: todo.append(f"{r['id']} {r['account']} on {r['system']}: {d} NOT DONE")
    if now.get("last_activity", "")[:10] > r["decided_on"]: todo.append(f"{r['id']} {r['account']} USED AFTER DECISION")
    if kind == "change" and not any(x[:2] == k[:2] and x[2].lower() == d[7:].strip() for x in live):
        todo.append(f"{r['id']} {r['account']} does not hold the new role")
for k in sorted(live - known): todo.append(f"NEW {k[1]} on {k[0]} as {k[2]}: not in this review")
print("Decisions:", ", ".join(f"{n} {k}" for k, n in tally.items()))
for by, c in stats.items():
    n = sum(c.values())
    print(f"{by}: {c['keep']} of {n} kept", "RE-CHECK A SAMPLE" if n >= 10 and c["keep"] == n else "")
print("\n".join(["Record problems:"] + (bad or ["none"]) + ["Open actions:"] + (todo or ["none"])))
print("CAN CLOSE" if not bad and not todo else "CANNOT CLOSE")
```

- `NOT DONE` most often means a sign-on group added the user back. Fix the group, not only the account.
- `USED AFTER DECISION` goes to Stop and hand back.
- `NEW` rows were created since the snapshot. Match each to an access request, or treat it as unapproved.
- `RE-CHECK A SAMPLE` means someone kept all of 10 or more rows. Ask a second person to judge 5 of them, flagged ones first. If they disagree on any, the whole batch is reviewed again. [house rule] Do not set a target for removals, because it teaches people to remove at random.

Write the report only when the script prints `CAN CLOSE`, or mark it `INTERIM` and list what is open.

## Output format
Deliver the raw exports, `ledger.csv`, `accounts_after.csv` and this report. The example is complete and uses invented people. The snapshot is 2026-10-05.

The first run stopped on a missing account:

```
CodeHost: 7 of 7 accounts complete
CRM: 5 of 6 accounts INCOMPLETE
Cloud: 4 of 4 accounts complete
16 rows, 15 need a decision
```

The CRM export had hidden external users. The missing account was a former auditor with an admin role. After the new export the ledger had 17 rows. Six of them, before and after the decision:

| id | account | role | flags | proposal | decision | reason |
|---|---|---|---|---|---|---|
| R002 | petra@example.com | member | - | decide | keep | - |
| R003 | omar@example.com | member | LEFT USED_AFTER_EXIT | remove now | remove | Left on 2026-08-14 |
| R007 | ci-deploy | admin | NONHUMAN NO_OWNER PRIVILEGED | name an owner, else disable | keep | Petra Lind is the new owner, deploy key replaced 2026-10-07 |
| R009 | lena@example.com | agent | MOVED DORMANT | remove | remove | Moved to finance on 2026-07-01 |
| R013 | audit@partner.example | admin | UNMATCHED PRIVILEGED LOCAL_LOGIN NO_MFA DORMANT | identify, else disable | remove | Audit ended in June 2025 |
| R016 | backup-job | writer | NONHUMAN ACTIVITY_UNKNOWN | decide, reason required | keep | Restore test on 2026-10-01 used its backup |

The first closing run found one removal that had not happened: `R009 lena@example.com on CRM: remove NOT DONE`. A sign-on group kept adding her back. The final report:

```
# Access review, Q4 2026
Status: CLOSED 2026-10-16 | Snapshot: 2026-10-05 | Dormant limit: 45 days
Result: 17 rows in 3 tools. 10 kept, 5 removed, 1 suspended, 1 was already disabled.

## Needs your attention
1. omar@example.com was used on CodeHost on 2026-08-27, 13 days after Omar Reyes
   left. Passed to the security owner on 2026-10-05. Not assessed here.
2. An external auditor kept admin rights in the CRM after the audit ended in June 2025.
   No one was responsible for ending external access. Proposed owner: Jonas Weld.
3. Two of the five removals were for people whose work with us had already ended.
   The review caught them, the leaver process did not. Owner for a fix: (not stated).

## Completeness
| Tool | In export | In console | Second export |
| CodeHost | 7 | 7 | 2026-10-16 |
| CRM | 6 | 6 | 2026-10-16 |
| Cloud | 4 | 4 | 2026-10-16 |

## Removed or suspended, all confirmed in the second export
| id | Tool | Account | Role | Decided by | Decided on |
| R003 | CodeHost | omar@example.com | member | mira@example.com | 2026-10-05 |
| R005 | CodeHost | ada@example.com | member | mira@example.com | 2026-10-06 |
| R006 | CodeHost | jweld@mail.example | member | mira@example.com | 2026-10-07 |
| R009 | CRM | lena@example.com | agent | ada@example.com | 2026-10-06 |
| R013 | CRM | audit@partner.example | admin | jonas@example.com | 2026-10-06 |
| R010 | CRM | iris@example.com | agent, suspended | jonas@example.com | 2026-10-06 |

## Exceptions
| id | Exception | Accepted by | Ends |
| R005, R011 | Ada Brandt's access was decided by people who report to her | (not stated) | next review |

## Not reviewed
- Payroll: no admin export received. Its state is unknown, not clean.

## Sign-off
Security lead: ____________ Date: ____________
```

## Edge cases
- **Export will not open or headers differ.** Map the columns by hand and record the mapping. If the role column is missing, the tool cannot be reviewed. List it under "Not reviewed".
- **An export is empty.** Suspect a permission problem or a filter. A tool in use has at least one admin.
- **Two people share a name, or someone returned after leaving.** Match by email or staff number, never by name alone. For a rehire, use the new start date. Old access then shows as `OLDER_THAN_HIRE`.
- **The tool shows only names.** Ask its owner to match names to emails, and keep that list as evidence.
- **Nested groups or custom roles.** Expand each group to people. For a custom role, list what it can do and add it to `privileged_roles` if it can export data in bulk, change permissions, move money or delete the workspace.
- **More than 2,000 rows.** Finish privileged, external and robot accounts first and report that part as `INTERIM`. [house rule]
- **The snapshot is more than 30 days old when decisions arrive.** Export again and rebuild. Carry over only decisions for rows that did not change. [house rule]
- **Rebuilding overwrites `ledger.csv`.** Copy the old file first when it holds decisions.
- **Nothing to remove.** Possible in a small team. Say what was checked, and have a second person judge 5 kept rows.

## Quality check
- [ ] Every tool in scope is either proven complete or listed under "Not reviewed".
- [ ] `console_count` was read from the console, not from the export.
- [ ] No row was decided by the account holder or by you.
- [ ] Every kept privileged, moved, unmatched or robot row has a reason about current work.
- [ ] Every removal is confirmed by the second export, not by a ticket.
- [ ] Kept + removed + suspended + changed + already disabled equals the number of ledger rows.
- [ ] The report names the snapshot date and the dormant limit.
- [ ] It says what the review did not cover. It never says the company is compliant.

## Stop and hand back
- **`USED_AFTER_EXIT` or `USED AFTER DECISION`.** Tell the security owner the same day, before contacting the person or their manager. Have the account disabled and keep the logs. State the account, tool and dates only. A forgotten phone or a scheduled job can cause this, so do not call it a breach or accuse anyone.
- **An unknown account has a privileged role.** The security owner decides within the day whether this is an incident.
- **The person is under legal hold, investigation or notice.** HR or legal decides the timing. Do not mention the case in the ledger or in reviewer messages.
- **A removal could stop production, payroll or payments.** The system owner picks the time and stays available.
- **Someone asks you to backdate a decision, drop a row or mark an open removal as done.** Refuse, and tell the person who signs the review.
- **Someone asks whether this passes the audit.** Their auditor decides that. Offer the evidence.

Exports contain staff data. Keep them where only the reviewers and the auditor can read them, and give each reviewer only their own rows.

## License
MIT
