# The New York Open — The Morning Read (email newsletter)

**Founder:** Shannon Taylor · **Built:** 2026-12-15/16 ET (late night) · **By:** 00 Executive Command Center / Chief of Staff
**Status:** Newsletter system built — Issue 001 (email HTML + plain text), signup/archive page, welcome sequence, editorial calendar, growth playbook. **Not sent to any outside recipient.** $0 spent.
**One line:** A short, calm morning email on price, levels and the 10–11 window — one note, one chart, one drill. Free. No indicators, no signals.

---

## 1. What this is

**The New York Open — The Morning Read** is the editorial email companion to the free course. It is built for people who want to learn to read price — and to be the top of the funnel that attracts students and clients into the free workbook and member library over email (consent-first, no spam, no signals).

- **Masthead:** THE NEW YORK OPEN · **department name:** The Morning Read
- **Tagline:** *A morning read on price, levels & the 10–11 window.*
- **Cadence (recommended):** weekday mornings at **7:30 a.m. ET** (before the 10–11 window). Launch light: **3 mornings a week (Mon/Tue/Wed)** for the first two weeks, then daily once the first 10 issues are written. 3-minute read, ~550–750 words.
- **Design:** classic financial-daily feel — serif masthead, thin double rules, cream paper, one restrained gold accent, numbered departments, one chart, one drill. No gimmicks, no hype, no red/green "picks".
- **Audience:** beginners and self-taught traders who are tired of 12 indicators; 18+ only.

## 2. Files & live URLs (deployed under the same free GitHub Pages repo)

| File | What it is | Live URL |
|---|---|---|
| `newsletter/index.html` | Newsletter signup + archive page (hub) | https://dialogueos.github.io/new-york-open/newsletter/ |
| `newsletter/issue-001.html` | Issue 001 — email-ready HTML (table layout, inline CSS, mobile media queries) + web version | https://dialogueos.github.io/new-york-open/newsletter/issue-001.html |
| `newsletter/issue-001.txt` | Plain-text version of Issue 001 (for manual sending / accessibility) | — |
| `newsletter/chart-01.png` / `.svg` | The Chart Room illustration for Issue 001 (1280×680 PNG for email; SVG source) | https://dialogueos.github.io/new-york-open/newsletter/chart-01.png |
| `newsletter/content-calendar.md` | First 10 issues — subject, idea, chart, drill, concept, source lesson | — |
| `newsletter/welcome-sequence.md` | 4-email welcome sequence after a subscriber confirms (drafts; not sent) | — |
| `newsletter/README.md` | This file (concept, growth engine, sending, compliance) | — |
| `qa_newsletter.py` + `validation/qa_newsletter_390.json` | QA: 390×844 zero overflow, 0 JS exceptions, signup validation, mailto flow, desktop 1440 | — |

**Issue 001 — Vol. I · No. 1 · Monday, December 21, 2026** (the morning after Film Day):
The Opening Note ("The first thing I do before the market opens") · The Chart Room ("The 10–11 window, on one chart") · The 10–11 Drill ("Mark three levels before you read the news") · One Concept ("Location before pattern") · From the Course (Lesson 06, free workbook) · The Close · full footer/disclaimer/unsubscribe.

## 3. The email client-attraction engine (how this brings people in)

Every piece below is free and consent-first. No purchased lists, no scraped emails, no cold blasts, no sign-up without an email from the person themselves.

1. **Lead magnet = the free workbook + Issue 001.** Every issue links to the workbook and member library. The landing page gets a "The Morning Read" section pointing to the hub. The signup hub offers "Subscribe free" and "Read Issue 001".
2. **Manual double opt-in (zero cost, zero backend):** visitor enters email + ticks 18+ and consent → the page prepares a `mailto:admin@taylordsolutions.org` email from their own inbox → we reply to confirm → only then added to the private list. Nothing is stored on the page.
3. **Welcome sequence (4 emails, `welcome-sequence.md`):** after confirmation — (1) Welcome + Issue 001 + what to expect; (2) "Location before pattern" + drill; (3) "Indicators are a shadow of price" + workbook/member library; (4) first-10-sessions plan + a soft ask to reply with a question / forward to a friend. Every email education-only with an unsubscribe line.
4. **Referral loop in the letter itself:** every issue ends with "Know one trader who still has twelve indicators on their chart? Forward this letter" + subscription link. (No paid referral program yet.)
5. **The conversion path:** Newsletter → free workbook → member library (practice tools) → Loom walkthroughs as released → (later) any new free/paid offer if Shannon ever adds one. Right now everything is free — the newsletter builds the audience and trust.
6. **Low-effort visibility (no spend):** the newsletter link on the landing page and member library; post one short excerpt per issue from Shannon's own social accounts (manual, optional); mention the signup link in the workbook footer (next pass). Never use scraped lists, DM blasts, or cold email.
7. **Measure simply:** subscribers, confirmation rate, replies, clicks reported by your email provider (if any). No tracking pixels in our own HTML; if using a free ESP, it reports opens/clicks to Shannon only.

### How to send for free
- **Now (manual, $0):** send the plain-text `issue-001.txt` or paste the HTML into a free tool; or use the admin mailbox `admin@taylordsolutions.org` to email the list from Bcc (max privacy; always include the unsubscribe line & postal address). Manual list stays in a private file, not in the repo.
- **Recommended next (free ESP, needs Shannon SSO/approval — not set up):** a free newsletter platform (e.g. Substack or beehiiv free tier) gives automatic signup, double opt-in, unsubscribe and delivery. The HTML design here can be adapted to a template; the signup hub can point to the platform URL once it exists. **No account was created by this build.**
- **CAN-SPAM basics built in:** true subject, identification, physical postal address (TaylorD Solutions LLC, 471 NE 83rd St, Unit 237, Miami, FL 33138), clear unsubscribe (reply + mailto), honoured promptly.

## 4. Editorial & compliance rules (non-negotiable)

- **Education only.** Not financial, investment, trading, tax or legal advice; not a recommendation, solicitation or signal.
- **No signals, no picks, no live alerts, no buy/sell calls, no performance/win-rate claims, no "you will make $X", no "proven", no "mastered", no "rawest".**
- **All charts hypothetical illustrations** — labelled in the caption: "Hypothetical illustration only — not a real chart, not a prediction, not a recommendation." No real account balances/P&L ever.
- **No invented facts, no fake reader questions, no fake testimonials, no fake numbers.** Reader mail is quoted only with permission.
- **18+ only; unsubscribe + physical address in every issue; © 2026 Shannon Taylor Daniels.**
- **Voice:** calm, exact, generous; first person from Shannon; short sentences; no hype; no emojis in the letter. Wall Street Journal / classic financial-daily restraint is the reference — not imitation, no NYT/WSJ names or logos anywhere.
- **Tone check:** "Would this sound at home in a quality morning paper — and would a compliance lawyer smile?" If not, cut it.

## 5. QA (all PASS on build)

- `validation/qa_newsletter_390.json`: hub + Issue 001 at 390×844 — landing/hub scrollWidth 390, zero overflow elements, 0 JS exceptions; Issue table max-width 640 → 370 fits; signup flow: empty → valid email required; bad email → "valid email"; no 18+ → message; no consent → message; valid → mailto link with subject/body and correct address; desktop 1440 clean. (Issue 001 has one external image — the chart PNG; QA allows that one request.)
- Existing QA re-run: `qa_trading_course.py`, `qa_platform.py`, `qa_practice.py`, `qa_loom_kit.py` — PASS after the landing-page newsletter section was added.

## 6. Next steps

1. **Shannon:** review Issue 001 (`newsletter/issue-001.html`) + the hub; say "send it" to send Issue 001 to himself/test, or approve setup of a free ESP (Substack/beehiiv) so signup is automatic.
2. Add `newsletter/` link to member library + workbook footer on next pass (optional).
3. Write Issues 002–010 from `content-calendar.md` (templates in Issue 001).
4. When Loom videos are live, swap "From the Course" CTA to the relevant walkthrough.
5. Keep list manual until a free ESP is set up; never export the list to a third party without consent.
