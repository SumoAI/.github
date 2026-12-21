# Sumo

**What your best tech knows, on every job.** Sumo is for trades shops with a crew in the field.
It keeps what the shop already knows (manuals, procedures, and the fixes its senior techs give
over the phone) and gives it back to every technician on site, as answers that cite their source.
A copilot then helps through the visit: the morning plan, the diagnosis, the part and the report.

[sumocrew.com](https://sumocrew.com) · pilot stage · source repositories are private

<p align="center">
  <img src="assets/phone-answer.png" alt="iPhone app: a technician asks why a fuse keeps blowing and gets an answer citing a past company case and the manual page" height="420">
  &nbsp;
  <img src="assets/dash-schedule.png" alt="Office dashboard: the day's schedule by technician, with a request to move a visit waiting for approval" height="420">
</p>
<p align="center"><sub>Real screens from a fictional demo shop.</sub></p>

## What it does

- **Answers from the shop's own records.** A tech asks by text, voice or photo. The answer uses
  only approved knowledge, cites the page or the past case, and says so when there is no record.
- **Calls become company knowledge.** When the records run out, the tech video-calls the shop's
  own expert. With both people's consent the call is recorded, Sumo drafts a written case from it,
  and an expert reviews it before any answer can cite it.
- **A copilot for the whole visit.** One chat plans the day, works through a fault step by step,
  finds the right part and where to get it, and drafts the job report for the customer to sign.
- **Cards, not walls of text.** A check to make, a part with its stock, the day's plan or the
  report so far arrives as a native card in the chat, with its sources and the next tap.
- **An office that stays in control.** The dashboard is where knowledge and cases are approved,
  visits are scheduled, and technicians' requests to move a visit are accepted or refused.
- **Works in the basement.** The day's jobs and saved chats stay readable with no signal.

The copilot is switched on for a demo shop with made-up data. The chat and its cards are in the
current TestFlight build.

## How the copilot works

The technician sees one chat. Behind it, a small router model reads each message and picks one
skill; each skill is a bounded workflow that can be tested on its own.

```mermaid
flowchart LR
    M["Technician's message"] --> R["Router<br/>one small model call"]
    R --> S1["lookup<br/>cited answer"]
    R --> S2["diagnose<br/>step-by-step fault finding"]
    R --> S3["parts<br/>right part, nearest source"]
    R --> S4["plan_day<br/>the day and its problems"]
    R --> S5["closeout<br/>report and signature"]
    R --> S6["talk<br/>small talk, call an expert"]
    S1 & S2 & S3 & S4 & S5 & S6 --> C["Checks in code<br/>citations, values, safety, permissions"]
    C -- pass --> A["Answer and cards"]
    C -- fail --> E["Plain fallback, or a person"]
```

The rule throughout is **the model decides, code vetoes**. The model chooses the skill, the next
step and the wording. Code owns facts, permissions and safety:

- A test involving line voltage, gas or refrigerant is shown only if cited company text backs it.
  Otherwise the technician is pointed to an expert.
- Numbers, fault codes and part numbers must appear in the cited source or in the technician's own
  words.
- Which part fits comes only from a reviewed catalog, and a purchase over a set amount needs an
  admin.
- The copilot never moves a visit. It can offer to; the technician says yes, and the office
  approves.
- If the router errors, times out or names a skill that is off, the turn falls back to a plain
  cited answer, so routing can't break a reply.

**Cards are built by code.** Next to the text, a reply can carry a description of a card (an A2UI
surface) that the iPhone app draws from its own set of components. Code builds the card from the
facts the skill already checked, then checks it again: known components only, allowed taps only,
and every part number, price and source equal to the record. A card that fails is dropped and the
plain answer stays. On the phone, a card with anything the app does not know is replaced by the app's standard card.

**Why this shape:** a single free-roaming agent is more flexible, but its cost and behaviour are
hard to predict and test. Bounded skills give up some open-ended exploration and, for now, run one
per message.

## Architecture

```mermaid
flowchart LR
    IOS["SumoField-ios<br/>technician iPhone app"] --> API["SumoApi<br/>FastAPI on Fly.io"]
    DASH["SumoDashboard<br/>office web app"] --> API
    API --> DB[("Postgres + pgvector")]
    API --> GEM["Gemini"]
    W["Worker<br/>ingest, transcripts, case drafts"] --> DB
    W --> GEM
    IOS <-->|"voice, token from SumoApi"| LIVE["Gemini Live"]
    IOS <-->|"video call"| LK["LiveKit"]
    DASH <-->|"video call"| LK
```

The clients hold no model or LiveKit secrets. SumoApi owns retrieval, generation and every
authorization decision, and scopes every query to one company.

| Repo | What it is | Stack |
|---|---|---|
| **SumoApi** | Knowledge, retrieval, the copilot, expert calls, scheduling, parts, reports | Python 3.12, FastAPI, SQLAlchemy 2 async, Postgres + pgvector, Gemini, LiveKit, Fly.io |
| **SumoField-ios** | The technician's app: chat, voice, camera, expert calls, the day's jobs, offline reading | Swift 6 (strict concurrency), SwiftUI, LiveKit, Supabase Auth |
| **SumoDashboard** | The office's app: approvals, schedule, parts, call room, people | Next.js 16, React 19, TypeScript, Tailwind 4, shadcn/ui, LiveKit |
| **SumoWebsite** | [sumocrew.com](https://sumocrew.com) | Next.js 16, Tailwind 4, Vercel |

## Engineering highlights

- **Retrieval built for trade manuals.** Vector search fused with Postgres full-text search, plus
  a second, unstemmed index that keeps model numbers and fault codes exact, then a model reranks
  the results.
- **Measured, with the gaps stated.** On 247 questions over 12 real manuals (1 December 2026),
  reranking put the right page first for 85.1% of questions, up from 52.0%, and in the top five
  for 96.5%, up from 90.6%. Answers passing every check went from 200 to 211 of 247, a gain that
  was not statistically significant on the held-out questions. It costs about a second: 2.7 s
  for a typical typed answer, up from 1.7 s. Search has changed since and has not been re-scored.
- **The copilot has its own test.** A simulated technician plays multi-turn faults against the
  real code, scored on the final diagnosis, missed escalations, unsupported values and unsafe
  steps.
- **The chat is tested the way people type.** 135 scripted conversations with typos, vague
  questions, wrong model numbers and mid-job changes of subject are graded on correctness and
  tone, and a subset is replayed in the iPhone simulator for screenshots. On 20 December
  2026, 88 of 135 passed with no failed request. Troubleshooting is the slow part, at about 25
  seconds a reply; the other skills take about 10.
- **Approvals bind to exact content.** An approval carries a hash of the text on screen, so nobody
  approves wording that changed underneath them.
- **Multi-tenant from the first migration.** Every query is scoped to one company, and tests check
  the isolation between them.
