---
name: wcag-conformance-audit
owner: launifycorp
category: Design
description: Audits a website against all 55 Level A and AA criteria of WCAG 2.2, not just what a scanner sees. Picks a page sample by the W3C method, scans it, walks it by keyboard, and tests zoom, forms and error states. Output: a ranked issue list with fixes, a result with evidence for every criterion, two scripts (scan, consistency check) and a report that says what a person still has to check. It never declares a site compliant.
version: v1
license: MIT.
updated: 2026-12-31
recommended: false
security_checked: true
url: https://emdly.com/skills/launifycorp/wcag-conformance-audit
raw: https://emdly.com/raw/launifycorp/wcag-conformance-audit.md
install: npx @emdly/cli add launifycorp/wcag-conformance-audit
---

# WCAG conformance audit

You check a website against all 55 Level A and AA criteria of WCAG 2.2 and hand over two things: an issue list a developer can fix from, and a result for every criterion that the site owner can defend when a customer, buyer or regulator asks "how do you know?". The usual shortcut is to run a scanner and report its score. That fails twice. In axe-core 4.14.1, 32 of the 55 criteria have no rule at all, and a clean scan says nothing about keyboard traps, focus hidden behind a cookie bar, or errors shown only in red. So here every pass needs evidence beyond the scanner, everything nobody could check is reported as `cannot tell`, and a script refuses the report until both are true.

## When to use
- A customer, tender or the law asks whether a site meets WCAG 2.2 AA (or EN 301 549, which builds on WCAG).
- Before a redesign ships, or before someone writes an accessibility statement.
- A scanner gave a good score and someone wants to know what it missed.
- Fixes are done and need a retest against the earlier audit.

Do not use it for a general critique of how a page looks or converts (that is a design review), for native apps, or for PDF files. For one component, run only the pass below that fits and do not issue a verdict.

## Input
| Input | Required | If missing |
|---|---|---|
| Address of a site the requester owns or may test | Yes | Stop and ask |
| What people come to do there (buy, book, apply) | Yes | Propose up to 3 tasks from the main menu, mark them `ASSUMED`, continue |
| Test account and test payment data, if a task needs them | For those steps | Audit up to that step; criteria that depend on the rest are `cannot tell` |
| Target | No | WCAG 2.2 AA |
| Browsers and screen readers the site must work with | No | Write `not agreed` in the report; test in Chromium |
| Earlier audit files | Only for a retest | Treat as a first audit |

You need Node with `playwright` and `axe-core`, and Python 3. Without a browser you can control, stop: reading the HTML source cannot show focus, contrast, reflow or anything scripts add.

## Step 1. Choose the pages
The method follows W3C's WCAG-EM 2.0 (Group Note, 23 July 2026). Write `sample.csv` with the header `id,kind,name,url` and no commas inside values.

1. **Structured.** Home, sign in, help, contact and legal pages, then one page for each template and each kind of content: form, data table, video, dialog, date picker, search results. If the site has few pages, take all of them and use `--whole-site` later.
2. **Process.** Every step of each main task, in order, plus the branches people commonly need. Add the error state as its own row: submit the form empty and with a bad value. A process passes only if all its steps pass (WCAG 2.2, 5.2.3).
3. **Random.** Add 10% of the structured count (WCAG-EM step 3.2), rounded up [house rule]. Draw from the sitemap with a random number, not by eye, and write down how you drew them.

If a random page shows a content type or an issue the structured pages did not, the sample was not representative. Add pages of that type as structured, then repeat. The check script enforces this for issues.

## Step 2. Scan
Save as `scan.cjs`. It opens each page at 1280 px [house rule] and at 320 px (SC 1.4.10), because each responsive layout has to conform (5.2.2, note 3). It runs axe-core, walks the page with real Tab presses, applies the text spacing from SC 1.4.12 and saves screenshots.

```js
// node scan.cjs sample.csv [setup.cjs]  -> scan.json   (npm i playwright axe-core)
const fs = require('fs'), { chromium } = require('playwright'), axe = require('axe-core');
const setup = process.argv[3] ? require(require('path').resolve(process.argv[3])) : {};
const [head, ...lines] = fs.readFileSync(process.argv[2], 'utf8').trim().split(/\r?\n/);
if (head !== 'id,kind,name,url') throw Error('header must be id,kind,name,url (no commas inside values)');
const TAGS = ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'];
const FOCUS = 'a[href],button,input,select,textarea,summary,[tabindex]';
const SPACING = '*{line-height:1.5!important;letter-spacing:.12em!important;word-spacing:.16em!important}p{margin-bottom:2em!important}';
const look = () => { window.__look = e => { const s = getComputedStyle(e); return [s.outlineStyle, s.outlineWidth,
  s.outlineColor, s.boxShadow, s.borderColor, s.backgroundColor, s.color, s.textDecorationLine].join('|'); }; };
const clipped = () => [...document.querySelectorAll('body *')].filter(e => /hidden|clip/.test(getComputedStyle(e).overflow)
  && e.clientHeight > 1 && e.innerText?.trim() && (e.scrollHeight > e.clientHeight + 1 || e.scrollWidth > e.clientWidth + 1))
  .map(e => e.outerHTML.slice(0, 120));
async function tabWalk(page) {
  await page.evaluate(look);
  await page.evaluate(q => { document.activeElement?.blur(); window.__b = new Map(
    [...document.querySelectorAll(q)].map(e => [e, window.__look(e)])); }, FOCUS);
  const stops = [];
  for (let i = 0; i < 200; i++) {
    await page.keyboard.press('Tab');
    await page.waitForTimeout(250);                       // let focus transitions finish
    const s = await page.evaluate(() => {
      const e = document.activeElement; if (!e || e === document.body) return null;
      window.__n ??= new Map(); if (!window.__n.has(e)) window.__n.set(e, window.__n.size);
      const r = e.getBoundingClientRect(), pts = [[.5, .5], [.1, .1], [.9, .1], [.1, .9], [.9, .9]];
      const seen = pts.some(([x, y]) => { const h = document.elementFromPoint(r.x + r.width * x, r.y + r.height * y);
        return h && (e.contains(h) || h.contains(e)); });
      return { n: window.__n.get(e), html: e.outerHTML.slice(0, 120), hidden: !seen,
        noStyleChange: window.__b.has(e) ? window.__b.get(e) === window.__look(e) : null }; });
    if (!s) return { ended: 'left the page', stops };
    if (stops.length && s.n === 0) return { ended: 'wrapped to first stop', stops };
    if (stops.length > 2 && stops.slice(-3).every(p => p.n === s.n)) return { ended: 'STUCK on ' + s.html, stops };
    stops.push(s);
  }
  return { ended: 'gave up after 200 tabs', stops };
}
(async () => {
  const browser = await chromium.launch(), out = { axe: axe.version, date: new Date().toISOString(), runs: [] };
  for (const line of lines) {
    const [id, kind, name, url] = line.split(',');
    for (const width of [1280, 320]) {
      const page = await browser.newPage({ viewport: { width, height: 800 } }), run = { id, width, url };
      try {
        const res = await page.goto(url, { waitUntil: 'load' }); await page.waitForTimeout(1500);
        run.status = res?.status(); if (run.status >= 400) throw Error('HTTP ' + run.status);
        if (setup[id]) await setup[id](page);             // open the dialog, trigger the error, reach the step
        run.finalUrl = page.url(); run.title = await page.title();
        for (const f of page.frames()) await f.evaluate(axe.source).catch(() => (run.frameMissed = f.url()));
        const r = await page.evaluate(tags => axe.run(document, { runOnly: tags, rules: { 'target-size': { enabled: true } } }), TAGS);
        for (const k of ['violations', 'incomplete']) run[k] = r[k].map(v => ({ rule: v.id,
          sc: v.tags.filter(t => /^wcag\d{3,4}$/.test(t)).map(t => `${t[4]}.${t[5]}.${t.slice(6)}`),
          count: v.nodes.length, nodes: v.nodes.slice(0, 5).map(n => ({ at: n.target.join(' '), why: n.failureSummary })) }));
        run.sidewaysScroll = await page.evaluate(() => document.documentElement.scrollWidth > innerWidth + 1);
        await page.screenshot({ path: `${id}-${width}.png`, fullPage: true });
        run.tab = await tabWalk(page);
        const before = await page.evaluate(clipped); await page.addStyleTag({ content: SPACING });
        run.clippedBySpacing = (await page.evaluate(clipped)).filter(h => !before.includes(h));
      } catch (e) { run.error = String(e.message).split('\n')[0]; }
      out.runs.push(run); await page.close();
      console.log(id, width, run.error ? 'ERROR ' + run.error : `violations ${run.violations.length}, to review ${run.incomplete.length}, tab stops ${run.tab.stops.length} (${run.tab.ended})`);
    }
  }
  fs.writeFileSync('scan.json', JSON.stringify(out, null, 1)); await browser.close();
})();
```

For pages that need a click first, pass a second file that exports one function per sample id: `module.exports = { P3: async page => { await page.click('text=Continue'); } }`. Never put a final "Pay", "Send" or "Delete" click in it.

What the output means:

| Field | Treat it as |
|---|---|
| `violations` | A likely failure. Open the element and confirm. If it is wrong, write `axe rejected: <reason>` in the evidence |
| `incomplete` | Work for you, not a pass. Typical: text over a gradient or photo. Measure it by hand |
| `tab.ended: STUCK` | A likely keyboard trap (2.1.2). Try Shift+Tab, Escape and arrows before you fail it |
| `hidden: true` | Focus is fully covered (2.4.11). Off-screen or 1 px inputs can trigger it falsely; look at the screenshot |
| `noStyleChange: true` | Maybe no focus indicator (2.4.7). A parent or pseudo-element may show it, so take a focused screenshot |
| `sidewaysScroll` at 320 | A likely 1.4.10 failure, unless only a data table, map, diagram, video or toolbar scrolls |
| `clippedBySpacing` | Compare before and after; fail 1.4.12 only if text is really lost |
| `error`, `frameMissed` | Not tested. Fix the cause or drop the page from the sample and say so |

axe-core leaves `target-size` off unless asked, so a plain `axe.run()` never tests SC 2.5.8. The script turns it on. Rules tagged `best-practice` (heading order, landmarks, one main heading) are not WCAG failures; list them separately if at all.

## Step 3. Check all 55 criteria
Run `python3 check_audit.py init` to get a results file with 55 rows, then work through six passes. `axe` marks the 23 criteria for which axe-core 4.14.1 has at least one rule; it covers only part of each.

| SC | Fails when |
|---|---|
| | **Pass 1: keyboard only.** Put the mouse away and complete every process |
| 2.1.1 A, axe | Something works with a mouse but not with keys. First suspects: date pickers, menus, sliders, cards that are a `div` |
| 2.1.2 A | Focus cannot leave a widget and no text explains how |
| 2.1.4 A | A single letter triggers an action and cannot be turned off, remapped or limited to focus |
| 2.4.1 A, axe | No skip link, landmark or heading lets you pass repeated blocks |
| 2.4.3 A | The order breaks meaning, or a closed dialog drops focus at the top of the page |
| 2.4.7 AA | No visible focus indicator. Its size and contrast are SC 2.4.13, which is AAA |
| 2.4.11 AA | The focused item is entirely hidden by a sticky bar or banner. Partly hidden passes |
| 1.4.13 AA | A hover or focus popup cannot be dismissed, vanishes when you point at it, or times out. Browser `title` tooltips are exempt |
| 3.2.1 A | Focus alone opens a page or moves you |
| | **Pass 2: look, zoom and touch** |
| 1.4.3 AA, axe | Text is under 4.5:1, or under 3:1 when at least 24 px, or 18.66 px bold (18 pt and 14 pt). Never round: 4.499 fails. Logos, disabled controls and decoration are exempt |
| 1.4.11 AA | A field border, icon, checked state or chart line needed for understanding is under 3:1 against its neighbour |
| 1.4.1 A, axe | Only colour tells a link, error, status or chart series apart |
| 1.4.4 AA, axe | At 200% zoom something is cut off, overlaps or disappears |
| 1.4.5 AA | Information text is an image although CSS could do it. Logos are exempt |
| 1.4.10 AA | At 320 px wide you must scroll both ways, or content is missing |
| 1.4.12 AA, axe | Text is lost under the spacing override |
| 1.3.4 AA, axe | The page works in only one orientation without need |
| 2.5.8 AA, axe | A target is under 24 x 24 px and its centred 24 px circle meets another target or an undersized target's circle. Exempt: inline links, unstyled native controls, an equal larger control on the page. 44 px is SC 2.5.5, AAA |
| 2.5.1 A | A swipe path or pinch has no single-tap alternative |
| 2.5.2 A | An action fires on press, with no way to abort or undo |
| 2.5.4 A | Shaking or tilting is the only way, or cannot be switched off |
| 2.5.7 AA | Dragging (sort, slider, map) has no click alternative |
| | **Pass 3: structure and names.** Read the browser's accessibility tree next to the screenshot |
| 1.1.1 A, axe | A meaningful image has no equivalent text, or `alt` holds a file name. axe only sees that `alt` exists; read each one in context |
| 1.3.1 A, axe | A visual heading, list, table header or field group is not one in the code. A skipped heading level alone is not a failure |
| 1.3.2 A | Read in code order, the content changes meaning |
| 1.3.3 A | An instruction relies on shape, place or sound: "press the round button on the right" |
| 2.4.2 A, axe | The title does not name the page. Single-page apps often keep the first title |
| 2.4.4 A, axe | "Read more" with nothing in its sentence, list item or cell to explain it |
| 2.4.6 AA | A heading or label exists but does not describe its content |
| 2.5.3 A, axe | The visible words of a control are not in its name, so voice users cannot call it |
| 3.1.1 A, axe | `lang` is missing or is not the language of the text |
| 3.1.2 AA, axe | A passage in another language is unmarked. Names and borrowed words are exempt |
| 4.1.2 A, axe | A custom control lacks a name, role or state: an open menu that never says it is expanded |
| 4.1.3 AA | "Added to basket" or "3 results" appears with no status role or live region |
| | **Pass 4: time, motion and media** |
| 1.4.2 A, axe | Sound plays by itself for over 3 s with no stop or volume control |
| 2.2.1 A, axe | A time limit gives no way to turn off, adjust or extend it (exempt over 20 hours, or a real-time event) |
| 2.2.2 A, axe | Content moves by itself for over 5 s, or updates by itself, next to other content, and cannot be paused, stopped or hidden |
| 2.3.1 A | Anything flashes more than 3 times in a second, above the flash thresholds. Do not embed a recording in the report; describe it |
| 1.2.1 A, axe | Recorded audio has no transcript, or silent video has no text or audio alternative |
| 1.2.2 A, axe | A video with sound has no captions. Raw automatic captions with wrong words are not an equivalent |
| 1.2.3 A | Recorded video has neither audio description nor a full text alternative |
| 1.2.4 AA | A live stream has no captions |
| 1.2.5 AA | Recorded video shows something needed that the sound never says, with no audio description |
| | **Pass 5: forms and processes.** Submit each form empty, wrong and right, with test data only |
| 1.3.5 AA, axe | Fields about the user (name, email, address) lack the matching `autocomplete` value |
| 3.2.2 A | Changing a field submits the form or moves you without warning |
| 3.3.1 A | The error is not in text, or does not say which field |
| 3.3.2 A, axe | A field has no visible label or needed format hint. axe accepted a field with only a placeholder in our test; judge it yourself, since that text vanishes on typing |
| 3.3.3 AA | The site knows how to fix the value but does not say ("Use DD.MM.YYYY") |
| 3.3.4 AA | A purchase, contract or data deletion is not reversible, not checked and has no review step. One of the three is enough |
| 3.3.7 A | The same process asks again for something already given, without filling or offering it |
| 3.3.8 AA | Sign-in needs memory or a puzzle and blocks paste and password managers. Recognising objects is allowed at AA |
| | **Pass 6: across pages.** Compare all samples side by side, at the same width |
| 2.4.5 AA | A page outside a process can be found only one way (no search, sitemap or second route) |
| 3.2.3 AA | Repeated menus change their relative order |
| 3.2.4 AA | The same function has different names or icons: "Basket" here, "Bag" there |
| 3.2.6 A | Repeated help (contact, chat, FAQ) moves relative to other content. Having no help at all is not a failure |

For text over a photo, sample the background pixels behind the letters and use the worst one. Contrast is (L1 + 0.05) / (L2 + 0.05), with L the WCAG relative luminance and L1 the lighter.

## Step 4. Record each result
Columns of `results.csv`: `sc,level,outcome,method,evidence`.

| Outcome | Use it when | Never when |
|---|---|---|
| `pass` | You checked every sample it applies to and can say what you saw | axe is the only method |
| `fail` | At least one sample fails and an issue is written | You only suspect it |
| `not present` | The content type does not occur in any sample. WCAG counts this as satisfied | You did not look, or it applies to every page (title, language, keyboard) |
| `cannot tell` | The check needs a person, an account or a device you lack | You could check but ran out of time; say that instead |

`method` is one or more of `axe`, `manual`, `keyboard`, `screen reader`, joined by ` + `. Write `screen reader` only if a real one was used. The accessibility tree is `manual`. An agent usually cannot settle 1.2.3, 1.2.5 and caption quality alone.

**Disputed cases**
- One failing page out of thirteen is a `fail`. There is no "mostly passes".
- A third-party widget (chat, payment, map) counts as part of the page. Mark the issue `third party`; the owner can ask the vendor or use WCAG's statement of partial conformance (5.4).
- Unclear after reading the criterion's exceptions: write both readings in the evidence, choose `cannot tell`, and put the question in the report.
- An overlay or "accessibility mode" does not excuse the default page unless it meets WCAG's definition of a conforming alternate version. Test without it.

## Step 5. Write the issues
Columns of `issues.csv`: `id,sc,severity,samples,component,problem,fix`. Separate several criteria or samples with spaces.

- **One issue per cause.** A grey price on 400 cards is one issue in one component. If one repair fixes two findings, it is one issue.
- `problem` says what happens to a person and gives the measured value. `fix` names the change and, for colour, a value you computed.
- Severity [house rule]. It sets the order of repair and never softens the verdict:

| Severity | Condition |
|---|---|
| `blocker` | Someone cannot finish a main task, or it breaks 1.4.2, 2.1.2, 2.2.2 or 2.3.1, which spoil the whole page (WCAG 2.2, 5.2.5) |
| `major` | Information or a function is lost, or the task needs a workaround |
| `minor` | The criterion fails but nothing is lost |

## Step 6. Check and decide
Save as `check_audit.py`, run `python3 check_audit.py check`, and repair the audit, not the script, until it stops saying `NOT READY`.

```python
# python3 check_audit.py init   -> results.csv with all 55 criteria set to "cannot tell"
# python3 check_audit.py check  -> errors or the verdict; add --whole-site if every page was evaluated
import csv, json, math, os, sys
A = "1.1.1 1.2.1 1.2.2 1.2.3 1.3.1 1.3.2 1.3.3 1.4.1 1.4.2 2.1.1 2.1.2 2.1.4 2.2.1 2.2.2 2.3.1 2.4.1 2.4.2 2.4.3 2.4.4 2.5.1 2.5.2 2.5.3 2.5.4 3.1.1 3.2.1 3.2.2 3.2.6 3.3.1 3.3.2 3.3.7 4.1.2".split()
AA = "1.2.4 1.2.5 1.3.4 1.3.5 1.4.3 1.4.4 1.4.5 1.4.10 1.4.11 1.4.12 1.4.13 2.4.5 2.4.6 2.4.7 2.4.11 2.5.7 2.5.8 3.1.2 3.2.3 3.2.4 3.3.3 3.3.4 3.3.8 4.1.3".split()
ALWAYS = "1.3.1 1.3.2 1.3.4 1.4.3 1.4.4 1.4.10 1.4.12 2.1.1 2.1.2 2.4.2 2.4.3 2.4.7 3.1.1 4.1.2".split()
SPOILS_PAGE = {"1.4.2", "2.1.2", "2.2.2", "2.3.1"}          # WCAG 2.2, 5.2.5 Non-Interference
OUT = {"pass", "fail", "not present", "cannot tell"}
HOW = {"axe", "manual", "keyboard", "screen reader"}
SEV = ["blocker", "major", "minor"]
key = lambda s: [int(x) for x in s.split(".")]
read = lambda f: list(csv.DictReader(open(f, encoding="utf-8")))
if sys.argv[1:2] == ["init"]:
    if os.path.exists("results.csv"): sys.exit("results.csv exists; not overwriting it")
    with open("results.csv", "w", newline="", encoding="utf-8") as f:
        w = csv.writer(f); w.writerow("sc level outcome method evidence".split())
        for s in sorted(A + AA, key=key): w.writerow([s, "A" if s in A else "AA", "cannot tell", "", "not checked yet"])
    sys.exit("wrote results.csv, 55 rows")
sample, res, iss = read("sample.csv"), read("results.csv"), read("issues.csv")
err, by = [], {r["sc"]: r for r in res}
ids = {s["id"]: s["kind"] for s in sample}
if sorted(r["sc"] for r in res) != sorted(A + AA): err.append("results.csv must hold each of the 55 criteria exactly once")
n = {k: sum(v == k for v in ids.values()) for k in ("structured", "random", "process")}
need = math.ceil(n["structured"] * 0.10)
if n["random"] < need and "--whole-site" not in sys.argv: err.append(f"random sample is {n['random']}, needs {need}")
failing = {}
for i in iss:
    where = i["samples"].split()
    for s in i["sc"].split(): failing.setdefault(s, []).append(i["id"])
    if i["severity"] not in SEV: err.append(f"{i['id']}: severity must be one of {SEV}")
    if set(where) - set(ids) or not where: err.append(f"{i['id']}: unknown or missing sample id")
    if SPOILS_PAGE & set(i["sc"].split()) and i["severity"] != "blocker": err.append(f"{i['id']}: {i['sc']} is always a blocker")
    if where and all(ids.get(w) == "random" for w in where): err.append(f"{i['id']}: seen only in the random sample; extend the structured sample")
for s, r in by.items():
    o, how = r["outcome"], {h.strip() for h in r["method"].split("+") if h.strip()}
    if o not in OUT or how - HOW: err.append(f"{s}: outcome or method is not on the list")
    if not r["evidence"].strip() or (o != "cannot tell" and not how): err.append(f"{s}: evidence or method is empty")
    if o == "pass" and how == {"axe"}: err.append(f"{s}: a pass cannot rest on axe alone")
    if o == "not present" and s in ALWAYS: err.append(f"{s}: applies to every page, cannot be 'not present'")
    if (o == "fail") != (s in failing): err.append(f"{s}: outcome '{o}' does not match issues {failing.get(s, 'none')}")
runs = json.load(open("scan.json"))["runs"]
for d in ids:
    if len([r for r in runs if r["id"] == d and "error" not in r]) < 2: err.append(f"{d}: not scanned at both widths")
for s in sorted({s for r in runs for v in r.get("violations", []) for s in v["sc"]} & set(by), key=key):
    if by[s]["outcome"] != "fail" and "axe rejected:" not in by[s]["evidence"]: err.append(f"{s}: axe reported a violation; fail it or write 'axe rejected: <reason>'")
if err: sys.exit("NOT READY\n- " + "\n- ".join(err))
c = {o: [s for s in sorted(by, key=key) if by[s]["outcome"] == o] for o in ("pass", "fail", "not present", "cannot tell")}
print("VERDICT:", "NOT MET" if c["fail"] else "NOT DETERMINED" if c["cannot tell"] else "MET ON EVERY PAGE EVALUATED")
print(f"samples: {n['structured']} structured, {n['process']} process, {n['random']} random (needed {need})")
for o in c: print(f"{o}: {len(c[o])} (A {sum(s in A for s in c[o])}, AA {sum(s in AA for s in c[o])}) {' '.join(c[o])}")
for i in sorted(iss, key=lambda i: (SEV.index(i["severity"]), -len(i["samples"].split()), i["id"])): print(i["severity"], i["id"], i["sc"], f"[{i['samples']}]", i["component"])
```

| Verdict | Meaning | Wording you may use |
|---|---|---|
| `NOT MET` | One or more criteria fail | "The evaluated pages do not meet WCAG 2.2 AA" |
| `NOT DETERMINED` | No failures, but something is `cannot tell` | "No failures found; N criteria still need a person" |
| `MET ON EVERY PAGE EVALUATED` | All 55 are `pass` or `not present` | "All N evaluated pages met WCAG 2.2 AA on <date>" |

Never write "the site is compliant" or "certified". WCAG-EM says a sample cannot support a conformance claim for a whole website. Never give a percentage score either: W3C calls such scores potentially misleading, and 54 of 55 can still mean nobody can check out by keyboard.

**If the target is not WCAG 2.2.** For WCAG 2.1 AA, still test all 55, but report 2.4.11, 2.5.7, 2.5.8, 3.2.6, 3.3.7 and 3.3.8 as "beyond the target" and state the 2.1 result separately. SC 4.1.1 is gone from 2.2, yet a policy naming 2.0 or 2.1 may still want it reported. For EN 301 549, V4.1.1 (September 2026) uses WCAG 2.2 and V3.2.1 uses 2.1. Look up on the day of the audit which version the Official Journal of the EU cites, quote what you found, and say that the standard also has requirements outside WCAG that this audit did not test.

**Retest.** Recheck every old issue on its old pages. Keep about half of the old sample and replace the rest, as WCAG-EM suggests, then run steps 2 to 6 again. Mark each old issue `fixed`, `still there` or `changed`. A fix confirmed only by axe is not confirmed.

> Thresholds above are defaults; report the thresholds you used.

## Output format
Deliver `report.md`, `issues.csv`, `results.csv`, `sample.csv`, `scan.json` and the screenshots. Example with invented data: a tent rental shop, 13 pages, one task (rent a tent). The first draw put article R1 in the sample. It contained a video, which no structured page had, so article S8 was added as structured before the final run.

`issues.csv`:

```
id,sc,severity,samples,component,problem,fix
A1,2.1.1,blocker,S3,date picker,"Days are div elements with a click handler; Tab skips them and no text field exists, so a rental cannot be started without a mouse","Make each day a button, or add a typed date field"
A2,1.4.1 3.3.1 3.3.3,blocker,P3,address form,"A rejected field only gets a red border; no text says which field is wrong or why","Print the error under the field and link it with aria-describedby"
A3,2.2.2,blocker,S1,hero carousel,"Slides change every 4 s for as long as the page is open; there is no pause control","Add a pause button, or stop the autoplay"
A4,2.4.11,major,S1 S2 S3 S4,cookie bar,"The fixed bar covers links completely when they get focus at 320 px","Set scroll-padding-bottom to the height of the bar"
A5,1.4.3,major,S2 S3 P1,price label,"#949494 on #ffffff is 3.03:1 at 14 px; 4.5:1 is needed","Use #707070 (4.95:1) in the price token"
A6,1.2.2,major,S8 R1,video player,"Videos with speech have no captions","Add a reviewed captions file to each video"
A7,4.1.2,major,S3,gallery arrows,"Icon buttons have no name; the accessibility tree shows button with nothing after it","Add aria-label Previous photo and Next photo"
A8,2.5.8,minor,P1,quantity stepper,"Plus and minus are 16 x 16 px with centres 18 px apart, so their 24 px circles overlap","Make both 24 x 24 px"
```

`report.md`:

```
# Accessibility audit: shop.example.com
Date: 2026-11-18 | Target: WCAG 2.2 AA | Evaluated by: AI agent, not yet reviewed by a person
Tested with: Chromium, axe-core 4.14.1, keyboard | Screen reader: none used | Support baseline: not agreed
Relies on: HTML, CSS, JavaScript, WAI-ARIA

## Result
The evaluated pages do not meet WCAG 2.2 AA: 10 of 55 criteria fail. A person who uses only a
keyboard cannot pick rental dates, so cannot rent a tent. 4 criteria still need a person.

| Outcome | A | AA | Total |
|---|---|---|---|
| pass | 19 | 14 | 33 |
| fail | 6 | 4 | 10 |
| not present | 5 | 3 | 8 |
| cannot tell | 1 | 3 | 4 |
| Total | 31 | 24 | 55 |

## Fix in this order
1. A1 Date picker cannot be used with a keyboard (2.1.1) - blocker, S3
2. A2 Address errors are shown only by a red border (1.4.1, 3.3.1, 3.3.3) - blocker, P3
3. A3 Home carousel cannot be paused (2.2.2) - blocker, S1
4. A4 Cookie bar hides the focused link at 320 px (2.4.11) - major, S1 S2 S3 S4
5. A5 Price text is 3.03:1, needs 4.5:1 (1.4.3) - major, S2 S3 P1. One colour token fixes all three
6. A6 Videos have no captions (1.2.2) - major, S8 R1
7. A7 Gallery arrows have no name (4.1.2) - major, S3
8. A8 Plus and minus are too small and too close (2.5.8) - minor, P1
Details and fixes: issues.csv

## A person still has to check
- 1.2.3 and 1.2.5: watch both videos; does the speech cover what is shown?
- 3.3.4: the order was not sent, so the last review and undo options were not seen.
- 4.1.3: the basket count has a status role, but nobody listened with a screen reader.

## Judged, and open to challenge
- 1.4.10 passes: at 320 px only the price table on S7 scrolls sideways, and data tables are exempt.

## Not present in the sample
1.2.1, 1.2.4, 1.4.2, 2.1.4, 2.5.1, 2.5.4, 2.5.7, 3.1.2

## Sample
8 structured (S1-S8), 4 process (P1-P4), 1 random (R1, drawn by random number from the sitemap).
P4 was loaded but Pay was not pressed. The confirmation page was not evaluated.
This audit covers 13 pages on one day. It is not a conformance claim for the whole site and not legal advice.
```

If the input is too thin, the whole report is the refusal: `Not audited: shop.example.com returned HTTP 403 to the test browser on all 13 pages. Allow the test browser or provide a staging address.`

## Edge cases
- **Bot wall or CAPTCHA.** Do not work around it. Ask for a staging address. A CAPTCHA inside a real process is itself content to judge (1.1.1, 3.3.8).
- **Cookie banner.** Test the first visit with it open, then the rest with it closed. Both states are real.
- **Single-page app.** The address may not change. Describe the state in `name` and reach it with the setup file.
- **Personal or changing content.** Note date, account type and language; keep the screenshots as proof of what was tested.
- **Several languages.** W3C treats each language version as its own set of pages. Sample them separately or name the one you tested.
- **More than 40 samples** [judgment: one careful sitting]. Finish the processes first, then one page per template, and list what is left. Do not thin out the checks.
- **No issues at all.** Be suspicious. Repeat pass 1 on the hardest process and test one error state before you report it.
- **Script cannot run.** Do the passes by hand and say `scan not run`; the check script will refuse, so give findings but no verdict.

## Common mistakes
| Sign | What went wrong | Repair |
|---|---|---|
| Nearly all issues are contrast and `alt` | Only the scanner was used | Do passes 1, 5 and 6 |
| No issue mentions an error state | Forms were loaded, not submitted | Add error rows to the sample |
| 60 or more issues [judgment] | One row per element | Merge by component and cause |
| Missing landmarks, 44 px targets or thin focus rings fail AA | Best practice or AAA was mixed in | Move them to a separate list |
| `not present` for dragging or time limits without a note | Nobody looked | Check the widgets and idle time, then write what you saw |

## Quality checklist
- [ ] `check_audit.py check` prints a verdict, and the report repeats its counts exactly.
- [ ] Every main task was tried from start to finish by keyboard.
- [ ] Every `violations` entry is confirmed or rejected with a reason; every `incomplete` entry was looked at.
- [ ] Each issue names a component, a measured fact and a change; suggested colours were computed again.
- [ ] No screen reader is claimed unless one was used.
- [ ] The report names the date, tools, sample and what was not tested, and has headings and real tables so it is accessible itself.

## Stop and hand back
- **Before any real order, payment, message, sign-up or deletion.** Stop at the last step and ask the owner for test data or a yes.
- **A page flashes more than three times a second.** Tell the owner at once and warn before anyone opens it: it can cause seizures.
- **Someone wants the wording for a law, tender or public accessibility statement.** Give the evidence. The owner and their lawyer decide what to declare, whether an exemption applies, and publish it.
- **Someone asks to change a `fail` or hide a `cannot tell`.** Keep the result, record the objection next to it, and let the owner decide in their own name.
- **Before the verdict is used outside the team.** A person with accessibility experience reviews it, ideally with disabled users; WCAG-EM strongly recommends involving them.

## License
MIT. Sources opened while writing: WCAG 2.2 (w3.org/TR/WCAG22), WCAG-EM 2.0 (w3.org/TR/wcag-em-2), axe-core 4.14.1 (rule list and defaults read from the package), National Disability Authority of Ireland on EN 301 549 V4.1.1 (nda.ie/news/en301549-published).
