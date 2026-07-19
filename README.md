# Final-Year Computer Science — Queen Mary University of London

**BSc Computer Science, First-Class Honours (82.4%) · EECS Final Year Project Prize for
Outstanding Achievement · three courseworks graded 100%**

Seven assessed projects from my final year at QMUL (2023/24) in one repository — six
imported with their complete Git history, and the group project linked as a submodule so
its history stays with its team.

## At a glance

| Project | Module | Grade | In one line |
|---|---|---|---|
| [Final Year Project](final-year-project/) | ECS635U Project | **92.7%** | EECS-Prize-winning platform automating the consultant-recruitment process I administered at the Royal College of Radiologists · [live demo](https://rcr.chrisj.uk/) |
| [Neural Networks](neural-networks/) | ECS659U Neural Networks & Deep Learning | **100%** | Gated multi-branch CNN implemented and tuned to 95.03% on CIFAR-10 |
| [Big Data Processing](big-data-processing/) | ECS640U Big Data Processing | **100%** | PySpark analysis of 22.7M NYC taxi trips on a Spark cluster |
| [Web Programming](https://github.com/chrisJuresh/uni-web) | ECS639U Web Programming | **92%** | Django + Vue 3 news app, team of four · [live demo](https://web-cw.chrisj.uk/) |
| [Semi-structured Data](semi-structured-data/) | ECS671U Semi-structured Data Engineering | **100%** | Four-stage XQuery corpus-analysis pipeline |
| [UX Design — CW1](ux-design/coursework-1/) | ECS661U User Experience Design | **88%** | Ethnography of eight library environments + a theory-grounded system design |
| [UX Design — CW2](ux-design/coursework-2/) | ECS661U User Experience Design | **85%** | Distributed Cognition analysis of the CW1 design |

*UK marking: 70%+ is first-class. The UX module's own brief (committed in
[`resources/`](ux-design/coursework-1/resources/)) describes 70+ as "outstanding" and
90–100 as effectively not awarded.*

---

## Final Year Project — automating consultant recruitment
**ECS635U · 92.7% · EECS Final Year Project Prize for Outstanding Achievement ·
Jan–May 2024 · solo**

I held the administrative role at the Royal College of Radiologists responsible for
reviewing consultant job descriptions and arranging Advisory Appointment Committees —
a statutory process spanning 100+ NHS Trusts, run on a 44-column spreadsheet, Word
documents, and Outlook, against two-week legal deadlines. For my dissertation I built a
fully functional prototype that automates it: a Django + SvelteKit platform covering the
entire JD-review and AAC lifecycle.

- **Workflow as a state machine** — the JD lifecycle is a 7-state, 9-transition FSM
  (pytransitions) that renders a state-highlighted Graphviz diagram to users at every
  step, with a full audit trail via django-simple-history.
- **End-to-end type safety** — django-ninja's OpenAPI schema feeds `openapi-typescript`,
  generating a 1,400-line TypeScript contract consumed by a typed API client, so backend
  schema changes surface as TypeScript compile errors in the frontend.
- **27 REST endpoints (24 custom) across 6 layered Django apps** (models → services →
  API), 15 database models, and 4-role RBAC with a request/approve flow and
  conflict-of-interest-aware reviewer matching.
- **Dynamic compliance forms** — checklist questions are database records editable per
  consultant type, validated on both sides with sveltekit-superforms + Zod.
- **Cookie-based SPA auth** — JWT in `HttpOnly` `SameSite=Strict` cookies, SvelteKit
  server-hook route guarding (the dissertation documents why layout-based guards are
  unsafe), and email verification via Postmark.
- Self-hosted in 2024 on my own Linux server (nginx reverse proxy, Certbot TLS, gunicorn,
  Node SSR); the nginx config is tracked in the repo.

**Stack:** Django 5 · django-ninja · Pydantic 2 · SvelteKit 2 / Svelte 4 · TypeScript ·
TailwindCSS + shadcn-svelte · Zod · SQLite

📄 [Dissertation (50 pages, PDF)](final-year-project/report/report.pdf) ·
🔗 [Live demo](https://rcr.chrisj.uk/) — *a 2026 rebuild for demonstration: synthetic
data, mock API, no Django backend; the dissertation-era system was self-hosted*

## Neural Networks & Deep Learning — 95.03% on CIFAR-10
**ECS659U · 100% · Apr 2024 · solo**

The coursework prescribed a *gated multi-branch convolution block*: global-average-pool →
linear → softmax gating that blends K parallel conv branches per input. I implemented it
from scratch in PyTorch, then tuned the network from 91.07% to **95.03%** test accuracy
on the 10,000-image CIFAR-10 test set, against a 94% target.

- Final network: 4 stages of [64, 128, 256, 512] channels, 2 gated blocks per stage,
  GAP + MLP classifier — ~9.9M parameters.
- The accuracy jump came from disciplined experimentation, recorded commit by commit:
  Adam + StepLR at 50 epochs → SGD (lr 0.2, momentum 0.9, weight decay 5e-4) with
  cosine-annealing over 150 epochs, a fourth stage, and batch size 128.
- Regularisation stack: RandomCrop + horizontal flip, Cutout (16×16), BatchNorm,
  Dropout 0.5 — final train/test gap ~2.6 pp.
- The unmerged [`neural-networks/kfold`](https://github.com/chrisJuresh/qmul-coursework/tree/neural-networks/kfold)
  branch holds a 5-fold cross-validation harness (scikit-learn `KFold`, per-fold
  re-initialisation, best-weights retention).

**Stack:** PyTorch · torchvision · Jupyter · CUDA · LaTeX report

📄 [Report (PDF)](neural-networks/report/report.pdf) ·
[Training curves](neural-networks/report/metrics.png)

## Big Data Processing — 22.7M taxi trips on Spark
**ECS640U · 100% · Dec 2023 · solo**

Eight analysis tasks over the full-year 2023 NYC TLC dataset — 22,197,190 yellow +
465,295 green taxi trips — implemented as a single PySpark job run on a Spark cluster
against S3-compatible object storage (Hadoop `s3a`, credentials from environment
variables only).

- Tasks span zone-lookup enrichment joins, borough aggregation, Boolean-UDF filtering,
  top-K ranking, fare-per-mile statistics, passenger-count distribution, and
  peak-month time windows.
- The anomaly-detection task demonstrates empirically that the suggested mean-based
  threshold misclassifies low-variance data, then substitutes an IQR method
  (`approxQuantile`, 1.5×IQR fences) with a percentile sensitivity analysis.
- Clean batch shape: cluster compute → JSON results to timestamped S3 folders (boto3) →
  a small local matplotlib layer for the 6 charts in the report.
- Sample findings: mean per-trip fare-per-mile of $6.64 across ~2.6M March trips; 73% of
  yellow and 79% of green rides are solo passengers; Manhattan yellow pickups outnumber
  green by over 70×.

**Stack:** PySpark (DataFrame API) · Hadoop s3a · boto3 · matplotlib · pandas

📄 [Report (15 pages, PDF)](big-data-processing/NYC%20Taxi%20Data%20Report.pdf)

## Web Programming — full-stack news app, team of four
**ECS639U · 92% (group mark) · Dec 2023 · [linked as a submodule →](https://github.com/chrisJuresh/uni-web)**

A news web application built by a team of four in an eight-day sprint: Django 4.2 serving
a hand-rolled 14-endpoint JSON API (no DRF) under a Vue 3 + TypeScript SPA with Pinia —
personalised category feeds, profile-image uploads, and threaded comments with recursive
reply serialisation. As a group project it is linked here as a submodule rather than
imported, so its history (and each teammate's attribution) stays in the
[original repository](https://github.com/chrisJuresh/uni-web).

My verifiable share — 32 of the repo's 63 commits (~51%, across my two author
identities), including all 3 pull-request merges:

- Built the **authentication system end-to-end**: custom `AbstractUser` model,
  signup/login/logout pages, and the session-based auth-status endpoint the SPA reads.
- Built the **favourite-categories feed** end-to-end: ManyToMany model, filtered API,
  and the profile checkbox UI.
- Led the **debugging and hardening sprint on threaded comments** (authored 2 of the
  team's 3 pull requests) and acted as integrator, merging all three PRs.
- In 2026 I returned solo to put it live on Vercel + Cloudflare (branch
  [`codex/deploy-vercel-cloudflare`](https://github.com/chrisJuresh/uni-web/tree/codex/deploy-vercel-cloudflare)):
  signed-cookie sessions to suit the read-only serverless filesystem and an env-gated
  demo login, with unit tests around the changes.

**Stack:** Django 4.2 · Vue 3 · TypeScript · Pinia · Vite · Bootstrap 5 · Whitenoise

🔗 [Live demo](https://web-cw.chrisj.uk/) — *runs the 2026 deployment branch*

## Semi-structured Data Engineering — XQuery corpus pipeline
**ECS671U · 100% · 2024 · solo**

A four-stage corpus-analysis pipeline in 135 lines of pure XQuery 3.1 — no libraries —
over a sentence/word-tokenised XML corpus: bigram
[**extraction**](semi-structured-data/extract.xquery) →
[**frequency counting**](semi-structured-data/freqs.xquery) →
[**collocation-strength probabilities**](semi-structured-data/probs.xquery) →
[**top-20 ranking**](semi-structured-data/top20.xquery).

- Successor-word lookup via positional FLWOR binding (`for … at $position`) with an
  index predicate on the following word.
- Group-and-count built manually from `distinct-values()` + predicate `count()`;
  tuple emulation via string packing to work around XQuery's sequence flattening.
- Whole-directory querying through `collection()` with a URI filename filter; defensive
  `normalize-space` and sentence-final guards throughout.

## User Experience Design — field research to theory-backed design
**ECS661U · CW1 88%, CW2 85% · Mar 2024**

Two connected courseworks forming a research → design → evaluation arc, both submitted
as book-typeset LaTeX reports.

**[Coursework 1](ux-design/coursework-1/) — "Technology in England's Libraries" (88%).**
Key finding: *collaborative technology use — not technology itself — drives library
noise.* The evidence comes from an ethnographic study of eight library environments,
from the British Library to a Luton branch library: a 9-attribute structured observation
instrument, field notes, and three semi-structured interviews. The report then specifies
a desk-embedded, multimodal noise-awareness system with an adaptive per-room noise
baseline, grounding every design decision in HCI literature (18 sources — Norman, calm
technology, privacy-by-design) and closing with a phenomenological breakdown analysis.

**[Coursework 2](ux-design/coursework-2/) — Distributed Cognition analysis (85%).**
Stress-tests the CW1 design through a Distributed Cognition lens: a memory-representation
taxonomy across human, system, collective, and external stores; two-level
information-flow diagrams modelling the social noise-escalation loop (people speak
louder to be heard) and where real-time feedback interrupts it; and technical
requirements derived from the cognitive model. It closes by weighing DC against Activity
Theory (Hutchins vs Engeström) with an activity-system diagram, and an honest
self-critique — vigilance fatigue, alert anxiety, and always-on-microphone privacy costs.

📄 [CW1 report (PDF)](ux-design/coursework-1/main.pdf) ·
[CW2 report (PDF)](ux-design/coursework-2/report.pdf)

---

## About this repository

Six projects were imported by re-rooting each original repository's files into a
subdirectory with [git-filter-repo](https://github.com/newren/git-filter-repo) and
merging the result, so `git log -- <project>/` shows each project's complete history —
original commit messages, authors, and dates (paths were re-rooted, so hashes differ
from the source repos; nothing was squashed). The group project is linked as a
submodule instead.

| Directory | Source | Notes |
|---|---|---|
| `final-year-project/` | [uni-rcr](https://github.com/chrisJuresh/uni-rcr) | imported |
| `neural-networks/` | [uni-nn](https://github.com/chrisJuresh/uni-nn) | imported · side branch `neural-networks/kfold` |
| `big-data-processing/` | [uni-bdp](https://github.com/chrisJuresh/uni-bdp) | imported |
| `ux-design/coursework-1/` | [uni-ux](https://github.com/chrisJuresh/uni-ux) | imported |
| `ux-design/coursework-2/` | [uni-ux-2](https://github.com/chrisJuresh/uni-ux-2) | imported |
| `web-programming` | [uni-web](https://github.com/chrisJuresh/uni-web) | **submodule** — group project, history kept with its team |
| `semi-structured-data/` | [uni-ssde](https://github.com/chrisJuresh/uni-ssde) | imported |

A few honest notes:

- **Dates.** The assessed work spans the 2023/24 academic year (Dec 2023 – Jun 2024
  commit dates). Later commits are publication or presentation only: the FYP's
  synthetic-data demo, the web app's serverless deployment, and the completed UX CW2
  report that was never pushed back in 2024.
- **Coursework, not production.** These projects were built to briefs and deadlines. The
  Final Year Project is a fully functional prototype built to a real organisational
  brief; configuration committed in 2024 is development-grade.
- **Group work.** The web application is a four-person project and 92% is the group
  mark; its section above only claims what the commit history attributes to me.
- **Grades** are as awarded by QMUL; the per-project READMEs inside each directory are
  the originals, preserved as submitted.

**Copyright** © the respective authors. No open-source licence is granted; this code is
published for review and portfolio purposes.
