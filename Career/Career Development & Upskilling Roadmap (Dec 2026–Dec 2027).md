# Career Development & Upskilling Roadmap (Dec 2026–Dec 2027)

Nov 4, 2026 · prepared for @Raymond Anthony P. Aya-ay

**Revised Dec 21, 2026** (originally titled "Nov 2026–Jul 2027"): the original Nov 2026 start slipped entirely (tutorial hell) — timeline below now starts Dec 2026, and the JLPT target has moved from the original July 2027 sitting to the **December 2027** sitting, freeing up runway to prioritize broad developer growth over rushing Japanese. See the Dec 2026 check-in at the bottom for the reasoning; all dates below reflect the revision.

## Career assessment and recommended specialization

Recommendation: specialize in **backend engineering (Java/Kotlin + Spring Boot + AWS)**, not mobile/KMP, and use Japanese (N3, later N2) as a multiplier on top of that — not a career in itself.

Why:

- Your current ₱26,000/month sits below the general PH "Software Developer" market average (JobStreet PH career-advice pages cite ₱30,000–40,000 for that category, ₱84,000–94,000 for "Developer" broadly), so the first lever is simply moving to a role that pays market rate for backend work — Japanese is the second lever.
- Job-market research (Section: Japanese-speaking IT job market) shows Java/Spring Boot + AWS + Docker is the stack actually advertised for Japanese-bilingual roles — Kotlin and KMP were not named in any posting found. Your Kotlin/Spring Boot experience transfers directly (same JVM, same framework); KMP mobile experience does not transfer to these roles and isn't a differentiator for them.
- JLPT requirements split by role type: engineering-first roles (J-K Network, Gratitude Inc., many IBM/Accenture postings) accept N5–N3 if Spring Boot skills are solid; only interpretation-heavy "bridge engineer" roles gate on N2/N1. Chasing N2 before building backend depth would be optimizing the wrong variable for the next 12 months.
- Multinationals (IBM, Accenture) explicitly accept N3-level Japanese "if the candidate has strong IT skills" — more realistic near-term targets than boutique bridge-engineer agencies wanting N2 for roles that are partly translation work.

Decision: stop investing discretionary learning time in KMP/mobile. Keep doing it competently at your day job (it pays the bills while you build the backend portfolio), but don't deepen it. Don't pursue a "full bridge engineer" track that trades coding time for interpretation duties — it caps your technical growth and the pay isn't meaningfully higher than a strong bilingual backend role.

## Skills gap analysis

| Area | You have | Gap |
| --- | --- | --- |
| Language/framework | Kotlin, Spring Boot (w/ Kotlin), some TypeScript | Advanced Spring Boot (validation, exception handling, config profiles), plain-Java fluency for posting-keyword parity |
| Database | Basic SQL (implied by Spring Boot work) | PostgreSQL specifically: indexing, transactions/isolation levels, query optimization, schema design for real workloads |
| API design | Built APIs for the KMP app | REST best practices (status codes, pagination, versioning, idempotency), documented with OpenAPI |
| Auth | Unknown/likely minimal | OAuth2/JWT, authentication vs authorization, role/permission design |
| Testing | Unclear if beyond manual testing | JUnit 5, Mockito, Testcontainers, integration + API-level tests as a habit |
| Architecture | KMP + Spring Boot experience | Clean/layered architecture, SOLID in practice, basic system design |
| Containers | None mentioned | Docker end-to-end: Dockerfiles, multi-stage builds, Compose, volumes/networking |
| Cloud | None mentioned | AWS fundamentals from zero: IAM, VPC, EC2/ECS, RDS, S3, Secrets Manager, CloudWatch |
| CI/CD | None mentioned | GitHub Actions pipelines, environment-specific config, automated test gates |
| Frontend | None — current job and portfolio plan are both backend/API-only | Basic React: components, state, calling an authenticated REST API, simple routing — required or wanted in 6 of 9 saved listings (HireArt, Accenture, Arca.ph, IBM AWS Cloud FullStack, IBM Java&Web, Arcanys), the most frequently recurring gap found |
| Event-driven messaging | None mentioned | AWS SQS basics: producer/consumer pattern, decoupling a feature from the request path — appears in 3 of 9 listings, including the closest overall technical match (IBM AWS Cloud FullStack, which also wants SNS/Kafka/Kinesis) |
| Portfolio | Current job is mobile-facing | No public evidence of backend/cloud work — recruiters and interviewers can't see what you can actually do |
| Japanese | N5/N4 | N3 grammar/vocab/kanji/listening depth, and separately, workplace Japanese for explaining technical work, which JLPT doesn't test |

Not a gap, don't relearn: Kotlin syntax, Spring Boot basics, general programming fundamentals — the roadmap below builds depth on top of a working foundation, not from zero.

Deliberately skipped despite appearing in listings: **Python** (5 of 9 listings, often required) — staying JVM-focused rather than splitting depth across two backend languages, since Java/Spring Boot is still the single most consistently requested skill (decided Dec 21, 2026; see check-in at the bottom). Also skipped as narrow to one posting each: SOAP, CMS/eCommerce/CRM/CDN integration, Ruby/Perl, DB2/MySQL, .NET, native Android.

## Prioritized technical learning roadmap

Order matters — each stage assumes the previous one is reasonably solid, and the portfolio project is what forces the depth:

| # | Topic | Why this order | Target by Dec 2027 |
| --- | --- | --- | --- |
| 1 | Backend foundations: advanced Spring Boot, REST design, PostgreSQL + indexing/transactions, auth (OAuth2/JWT), testing (JUnit5/Mockito/Testcontainers), clean architecture, basic system design | Everything else deploys or automates *this* — build it solid first | Can design, build, and test a non-trivial API alone, and explain the tradeoffs in an interview |
| 2 | Frontend fundamentals (React) | The most frequently recurring gap across the saved listings (6 of 9) — a thin UI layer proves full-stack capability without becoming a second specialization | A working React UI that lists decks, adds cards, and submits reviews against the authenticated API from stage 1 |
| 3 | Docker | Can't deploy to AWS/CI-CD sensibly without a container first | Multi-stage Dockerfile for the app, Compose for local Postgres + app |
| 4 | Event-driven messaging (AWS SQS) | Appears in 3 of 9 listings incl. the closest overall technical match (IBM AWS Cloud FullStack) — demonstrates decoupled/async design beyond basic CRUD | One feature (overdue-card reminders) processed asynchronously via SQS, not inline in the request path |
| 5 | AWS fundamentals | Deploy the containerized, SQS-integrated app somewhere real | App running on ECS/Fargate + RDS + S3 + Secrets Manager, basic IAM/VPC understanding, CloudWatch logs |
| 6 | CI/CD (GitHub Actions) | Automate what you just learned to do manually | Push to main → test → build image → deploy to AWS, gated on tests passing |
| 7 | Kubernetes — light exposure only | See verdict below | Can explain Pods/Deployments/Services/ConfigMaps and *why* you'd reach for it; not a production deployment |
| 8 | AI engineering (secondary) | Only after 1–6 are solid — don't let this distract from the core goal | One small LLM-integrated feature in the portfolio project (Spring AI + pgvector), nothing more |

**Kubernetes verdict**: current job-posting research shows K8s appears mostly in senior/platform/architect-level roles (roughly 70–80% of postings requiring it), while mid-level Java/backend roles — including the Japanese-bilingual ones you're targeting — more often list plain Docker or ECS. Deep Kubernetes investment (CKA-level) is not a good use of your limited hours right now. Budget it as a 2–3 week light-exposure module, not a parallel track.

## Japanese N5/N4 → N3 study roadmap

Two separate tracks, running in parallel every week.

**Track A — JLPT exam prep** (grammar/vocab/kanji/reading/listening, graded toward the test)

1. Dec 2026–Mar 2027 (N4 consolidation → N3 start): close any N4 gaps, start TRY! N3 or Nihongo So-Matome N3 for a paced overview of N3 grammar.
2. Apr–Sep 2027 (N3 intensive): Shin Kanzen Master N3 — all 5 volumes (grammar, vocab, kanji, reading, listening), the series most matched to actual test format. Run Bunpro and an Anki N3 deck daily in parallel.
3. Oct–Dec 2027 (exam readiness): official JLPT practice workbook (公式問題集 N3) + free official samples at [jlpt.jp/e/samples](https://www.jlpt.jp/e/samples/sampleindex.html), plus timed mock tests (JLPT Sensei, free).
4. Exam: JLPT N3, **December 2027** (deliberately the December sitting, not July — chosen Dec 21, 2026 to prioritize broad developer growth over a rushed N3). JLPT runs twice yearly (July and December, first Sunday); the exact December 2027 date is **not yet published** on [jlpt.jp](https://www.jlpt.jp/e/) as of Dec 2026 — re-check around Aug–Sep 2027. Registration is online-only via [jlpt-apply.jfmo.org.ph](https://jlpt-apply.jfmo.org.ph); the test is offered in Manila, Cebu, and Davao through Japan Foundation Manila.

**Track B — workplace/practical Japanese** (runs the whole period, not gated on exam level)

- Listening habit: daily 10–15 min of Nihongo con Teppei (beginner podcast) now; add NHK News Web Easy once N4 reading is comfortable (\~Apr 2027).
- Speaking: one italki lesson/week from the start (\~$15–30/lesson) — conversation and JLPT study are different skills, and starting speaking early makes the later transition into interviews far less awkward.
- IT/technical vocabulary: once N3 grammar is underway (\~Jun 2027), add しごとの日本語 IT業務編 (ALC Press) to learn how to explain technical problems, not just pass grammar questions.
- Ongoing: HelloTalk/Tandem for free casual exchange, useful for natural speech outside the textbook register.

Keep the two tracks honest about their different goals: Track A gets you the certificate; Track B gets you through an actual Japanese-language technical interview. A N3 certificate with no speaking practice is a weak interview candidate.

## Monthly execution schedule

&#91;embedded content: roadmap · phases, Dec 2026 to Dec 2027\]

Phases carry you from backend fundamentals to a deployed AWS portfolio and JLPT N3, detailed month by month below. Revised Dec 21, 2026 to start now instead of the missed Nov 2026 date, with the JLPT target moved to the December 2027 sitting — the extra runway goes toward developer growth first, Japanese second.

| Month | Technical focus | Japanese focus | Project milestone | Weekly hours (tech/JP) |
| --- | --- | --- | --- | --- |
| Dec 2026 | Spring Boot advanced, REST design review | N4 grammar review, start daily Teppei listening | Milestone 1: core API + SM-2 logic | 6/3 |
| Jan 2027 | PostgreSQL indexing/transactions | N4 consolidation continues, weekly italki starts | Milestone 2: Postgres integration | 6/3 |
| Feb 2027 | Auth (JWT/OAuth2), Testcontainers | N4 → N3 transition | Milestone 3: auth/validation/tests | 6/4 |
| Mar 2027 | React fundamentals, API integration | TRY! N3 or So-Matome N3 begins | Milestone 4: frontend UI | 6/4 |
| Apr 2027 | Docker basics + Compose | N3 grammar continues, NHK Easy added | Milestones 5–6: containerize + Compose | 6/4 |
| May 2027 | AWS fundamentals (IAM/VPC) + SQS | Shin Kanzen Master N3 starts | Milestone 7: event-driven feature (SQS) | 6/4 |
| Jun 2027 | CI/CD (GitHub Actions) | Shin Kanzen Master N3 continues + daily Anki | Milestone 8: CI/CD pipeline | 6/4 |
| Jul 2027 | AWS deploy (ECS/Fargate/S3/Secrets Manager) | Shin Kanzen Master N3 + IT vocabulary (しごとの日本語) | Milestone 9: AWS deployment live | 6/5 |
| Aug 2027 | Monitoring/logging/CloudWatch, secure config | Shin Kanzen Master N3 wraps up | Milestone 10: observability | 5/5 |
| Sep 2027 | K8s light exposure + optional AI feature, AWS cert exam, resume update | Official practice workbook begins | Milestones 11–12 (optional), AWS cert sat, resume updated | 5/5 |
| Oct 2027 | Interview prep, start applying | Official samples + timed mock tests | Active applications begin | 4/6 |
| Nov 2027 | Interview prep continues | Mock exams, Japanese interview practice | Active interviews | 3/6 |
| Dec 2027 | Interview prep, offers | JLPT N3 exam sat | JLPT N3 exam, active interviews | 3/6 |

## Curated learning resources

**Frontend (React) — Milestone 4**

| Resource | Publisher | Link | Cost | Priority |
| --- | --- | --- | --- | --- |
| React Docs | react.dev | [react.dev/learn](https://react.dev/learn) | Free | Essential |
| freeCodeCamp React course | freeCodeCamp, YouTube | search YouTube | Free | Essential — hands-on, matches the "thin UI" scope |
| Vite | Vite | [vitejs.dev](https://vitejs.dev) | Free | Essential — fastest way to scaffold the React app, no CRA needed |

**Backend & SQL**

| Resource | Publisher | Link | Cost | Priority |
| --- | --- | --- | --- | --- |
| Spring Academy | Spring/VMware Tanzu | [spring.academy](https://spring.academy) | Free | Essential |
| Spring Boot Guides | Spring.io | [spring.io/guides](https://spring.io/guides) | Free | Essential |
| Baeldung | Eugen Paraschiv | [baeldung.com](https://www.baeldung.com) | Free (Pro \~$27–33/yr optional) | Essential |
| Use The Index, Luke | Markus Winand | [use-the-index-luke.com](https://use-the-index-luke.com) | Free | Essential — rare free resource covering indexing/query performance well |
| PostgreSQL Exercises | pgexercises.com | [pgexercises.com](https://pgexercises.com) | Free | Essential — hands-on joins through window functions/CTEs |
| PostgreSQL Docs | PostgreSQL Global Dev Group | [postgresql.org/docs](https://www.postgresql.org/docs/) | Free | Essential |
| JUnit5 / Mockito / Testcontainers | respective projects | [junit.org/junit5](https://junit.org/junit5/docs/current/user-guide/), [testcontainers.com](https://testcontainers.com/getting-started/) | Free | Essential |
| Spring Boot 3 RESTful Web Services | Ramesh Fadatare, Udemy | search Udemy | Free | Supplementary — hands-on reps after Spring Academy |

**Docker, AWS, CI/CD**

| Resource | Publisher | Link | Cost | Priority |
| --- | --- | --- | --- | --- |
| Docker Get Started | Docker Inc. | [docs.docker.com](https://docs.docker.com) | Free | Essential |
| Docker Tutorial for Beginners | TechWorld with Nana, YouTube | search YouTube | Free | Essential — best free hands-on Docker course |
| AWS Skill Builder | AWS | [skillbuilder.aws](https://skillbuilder.aws) | Free (paid tier for deep labs) | Essential |
| AWS Well-Architected Framework | AWS | [docs.aws.amazon.com/wellarchitected](https://docs.aws.amazon.com/wellarchitected/) | Free | Essential — architecture-level thinking, not just service clicking |
| AWS Certified Solutions Architect – Associate (SAA-C03) | AWS | [aws.amazon.com/certification](https://aws.amazon.com/certification/) | $150 USD | Essential cert target |
| AWS Certified Developer – Associate | AWS | same | $150 USD | DVA-C02 is retiring \~Nov–Dec 2026 — plan for DVA-C03 once published; confirm exact domains on AWS's site before booking |
| GitHub Actions Docs | GitHub | [docs.github.com/actions](https://docs.github.com/en/actions) | Free | Essential |
| AWS SQS Developer Guide | AWS | [docs.aws.amazon.com/AWSSimpleQueueService](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/) | Free | Essential for Milestone 7 |

Security note: wire GitHub Actions to AWS using OIDC role assumption (`aws-actions/configure-aws-credentials`), not long-lived IAM access keys stored as repo secrets — this is the current recommended pattern.

**Kubernetes (light exposure only)**

| Resource | Publisher | Link | Cost |
| --- | --- | --- | --- |
| Kubernetes Docs/Tutorials | Kubernetes.io | [kubernetes.io/docs](https://kubernetes.io/docs/) | Free |
| Kubernetes course (Saiyam Pathak) | freeCodeCamp, YouTube | search YouTube | Free |
| Killercoda | killercoda.com | [killercoda.com](https://killercoda.com) | Free |

**AI engineering (secondary track)**

| Resource | Publisher | Link | Cost |
| --- | --- | --- | --- |
| Spring AI Reference | Spring.io | [docs.spring.io/spring-ai/reference](https://docs.spring.io/spring-ai/reference/) | Free |
| pgvector | pgvector (GitHub) | [github.com/pgvector/pgvector](https://github.com/pgvector/pgvector) | Free |
| Learn Retrieval Augmented Generation | Boot.dev | [boot.dev](https://boot.dev) | Paid subscription |
| Claude API Docs | Anthropic | [platform.claude.com/docs](https://platform.claude.com/docs) | Free to read |
| Model Context Protocol | Anthropic/community | [modelcontextprotocol.io](https://modelcontextprotocol.io) | Free — spec changed significantly in 2026, use current docs |

**Japanese — JLPT prep**

| Resource | Publisher | Cost | Use |
| --- | --- | --- | --- |
| Shin Kanzen Master N3 (5 vols) | 3A Corporation | \~¥1,500–1,700/vol | Rigorous, test-matched N3 grammar/vocab/kanji/reading/listening |
| Nihongo So-Matome N3 | 3A Corporation | similar | Gentler, paced daily-schedule alternative |
| TRY! N3 | ABK / [ask-books.com](https://ask-books.com/jp/jlpt-try/) | \~¥1,700 | Fast situational grammar overview |
| JLPT Official Practice Workbook N3 | Bonjinsha (凡人社) | \~¥700 | Test-format-matched practice |
| Bunpro | [bunpro.jp](https://bunpro.jp) | Free–$150 lifetime | Grammar SRS |
| Anki + JLPT N3 decks | [ankiweb.net](https://ankiweb.net) | Free | Vocab spaced repetition |
| Official JLPT samples | [jlpt.jp/e/samples](https://www.jlpt.jp/e/samples/sampleindex.html) | Free | Calibration against real format |
| JLPT Sensei mock tests | [jlptsensei.com](https://jlptsensei.com) | Free | Extra timed practice |

**Japanese — workplace & speaking**

| Resource | Link | Cost | Use |
| --- | --- | --- | --- |
| Nihongo con Teppei | search Spotify/Apple Podcasts | Free | Daily beginner listening habit |
| NHK News Web Easy | [www3.nhk.or.jp/news/easy](https://www3.nhk.or.jp/news/easy/) | Free | Graded news reading/listening once N4-comfortable |
| しごとの日本語 IT業務編 | search ALC Press | Paid | IT-specific workplace vocabulary and scenarios |
| italki | [italki.com](https://italki.com) | \~$15–30/lesson | Weekly speaking practice with a tutor |
| HelloTalk / Tandem | — | Free (paid tiers optional) | Casual language exchange |

## Portfolio project: a spaced-repetition study platform API

Why this project, not another CRUD clone: a todo-list or e-commerce clone is oversaturated and proves nothing. A spaced-repetition backend (the engine behind Anki/Bunpro) forces real engineering decisions — concurrency-safe scheduling, idempotent APIs, multi-tenant isolation, background jobs, rate limiting.

**The actual motivation (settled Dec 21, 2026):** build it for Bisaya vocabulary/phrase decks, not Japanese. Raymond already uses an existing SRS tool and had previously just copied interval/repetition settings from a Google search without understanding them — rebuilding the actual scheduling algorithm (not configuring someone else's) is the point. Bisaya also has few SRS-specific resources online compared to Japanese, so this doubles as a genuine passion project with real personal utility, not just portfolio padding. Japanese/JLPT study keeps using existing tools (Anki, Bunpro) per the Japanese study roadmap above — this project isn't trying to serve both.

Core domain: users create decks of cards (front/back text — e.g. a Bisaya word/phrase and its meaning); a review endpoint grades a card (again/hard/good/easy) and the service recalculates its next-review date using a spaced-repetition algorithm (SM-2 is well documented and good enough — don't reinvent FSRS). Multi-user from day one.

### Milestone 1 — Core Spring Boot REST API

- Build: Users, Decks, Cards, Reviews resources; SM-2 scheduling logic as a plain, unit-testable domain class, not buried in a controller.
- Concepts first: REST resource modeling, layered architecture, DTOs vs entities.
- Acceptance criteria: create a deck, add cards, submit a review, get back a correctly recalculated next-review date — covered by unit tests on the scheduling logic specifically.
- Interview talking point: why scheduling logic lives outside the controller/service glue.
- Repo evidence: clean package structure, a README section explaining SM-2 in your own words.

### Milestone 2 — PostgreSQL integration

- Build: replace in-memory storage with PostgreSQL; index `next_review_date`, your hottest query ("cards due today").
- Concepts first: schema design, indexing strategy, N+1 pitfalls.
- Acceptance criteria: the "cards due" query demonstrably uses an index (`EXPLAIN ANALYZE` saved in the repo), not a full table scan.
- Interview talking point: how you found and fixed the hot-path query.
- Repo evidence: before/after `EXPLAIN ANALYZE` output.

### Milestone 3 — Auth, validation, exception handling, tests

- Build: JWT-based auth (users see only their own decks), Bean Validation, a global exception handler returning consistent error shapes, integration tests with Testcontainers.
- Concepts first: OAuth2/JWT, authentication vs authorization, Testcontainers.
- Acceptance criteria: a test proves one user cannot read/modify another user's decks; invalid input returns a structured 400, not a stack trace.
- Interview talking point: the cross-tenant-isolation test as evidence of security thinking, not just happy-path coding — call out input validation and authorization as deliberate security decisions.
- Repo evidence: that isolation test, visibly passing in CI once Milestone 8 exists.

### Milestone 4 — Frontend: a thin React UI

- Build: a React app that logs in against the JWT auth from Milestone 3, lists decks, adds/edits cards, and submits reviews — calling the real API, not mocked data.
- Concepts first: components/state, calling an authenticated REST API (storing/attaching the JWT), basic client-side routing.
- Acceptance criteria: a fresh reviewer can log in, see cards due today, grade one, and see its next-review date update — without touching the backend directly.
- Interview talking point: why the UI was kept deliberately thin (no heavy state-management library, no server-side rendering) — proving full-stack range without turning this into a second specialization, since 6 of the 9 saved listings want *some* frontend exposure but none of them are frontend-first roles.
- Repo evidence: a few screenshots or a short screen recording in the README.

### Milestone 5 — Containerize with Docker

- Build: multi-stage Dockerfile (build stage, slim JRE runtime image).
- Concepts first: image layers, build caching, why multi-stage shrinks the final image.
- Acceptance criteria: final image is JRE-only, not JDK+build-tool; image size documented before/after.
- Interview talking point: layer caching and Dockerfile instruction ordering.
- Repo evidence: Dockerfile + size comparison in the README.

### Milestone 6 — Docker Compose for local dev

- Build: Compose file running app + PostgreSQL together, env-based config.
- Concepts first: service networking, volumes, `.env` handling.
- Acceptance criteria: `docker compose up` takes a fresh contributor from zero to a working local API with no manual steps.
- Interview talking point: how secrets/config differ between local and deployed environments — never hardcoded.
- Repo evidence: a "Getting started" section that's just `docker compose up`.

### Milestone 7 — Event-driven feature with AWS SQS

- Build: move one feature off the request path and onto a queue — e.g. when a deck's cards go overdue, publish a message to SQS and have a separate consumer process it (log it, or send a reminder email via SES) instead of doing it inline during a request.
- Concepts first: why decouple at all (producer/consumer, at-least-once delivery, idempotent consumers), basic SQS setup via the AWS SDK — doesn't require the full AWS deployment from Milestone 9 yet, just an SQS queue and IAM credentials.
- Acceptance criteria: the reminder/overdue-check logic runs from a separate consumer process, not inline in the review-grading request; a message that fails processing doesn't get silently dropped.
- Interview talking point: why this one feature is async and the rest of the API isn't — added because it's the single most-requested gap across the saved listings (3 of 9, including the closest overall technical match), not because every feature needs a queue.
- Repo evidence: the consumer code + a short README note on the decoupling decision.

### Milestone 8 — CI/CD with GitHub Actions

- Build: on push — run tests (incl. Testcontainers) → build image → push to ECR, gated on tests passing.
- Concepts first: Actions workflow syntax, OIDC role assumption to AWS, not static keys.
- Acceptance criteria: a failing test blocks the build/push; the pipeline uses OIDC, no long-lived AWS keys in repo secrets.
- Interview talking point: the OIDC-over-static-credentials decision, called out explicitly as a security choice.
- Repo evidence: workflow YAML + a passing-run badge or screenshot.

### Milestone 9 — Deploy to AWS

- Build: RDS for Postgres, ECS/Fargate running the container (and the SQS consumer from Milestone 7), Secrets Manager for DB credentials, an ALB in front.
- Concepts first: IAM roles/policies, VPC/subnets/security groups, ECS task definitions.
- Acceptance criteria: the API is reachable over HTTPS; DB credentials are never in the task definition in plaintext; security groups restrict DB access to the app tier only.
- Interview talking point: your security-group/network design — what can talk to what, and why.
- Repo evidence: a simple architecture diagram in the README.

### Milestone 10 — Monitoring, logging, secure config

- Build: structured JSON logging, CloudWatch log groups/alarms (e.g. 5xx rate), externalized per-environment config, a secrets scan confirming nothing's in source control.
- Acceptance criteria: you can find and explain a specific error from CloudWatch logs alone; an alarm fires on a simulated error spike.
- Interview talking point: what you'd want paged on at 3am, and why.
- Repo evidence: an observability section with a sample log line and the alarm config.

### Milestone 11 — Optional: Kubernetes

- Build: minimal Deployment/Service/ConfigMap/Secret for the same app, with liveness/readiness probes. Attempt only after Milestone 10 is solid and if time allows — treat as a "can speak to it" exercise, not a second production deployment.

### Milestone 12 — Optional: AI-powered feature

- Build: an example-sentence generator for cards using an LLM (Spring AI + Claude/OpenAI), with pgvector storing embeddings for "find similar cards" — a real RAG use case, not a chatbot bolted on for novelty.
- Acceptance criteria: the feature sits behind its own endpoint, doesn't block core review-flow performance, and loads its API key from Secrets Manager/env, never hardcoded.
- Interview talking point: why the AI feature is isolated from the core path — an LLM outage shouldn't break reviewing cards.

## Japanese-speaking IT job market — Philippines & remote

Who's hiring (direct research, Nov 2026): recruitment agencies J-K Network Services (most active, many Java/Spring Boot + Japanese listings), Reeracoen Philippines, John Clements Consultants/PERSOL ("Japan Desk"), GECO Asia; direct employers include IBM Philippines, Accenture (Japanese Tech Bilingual track), Kyocera Document Solutions Development Philippines (Cebu), and several Japan-HQ'd offshore/lab-type development vendors. JobStreet PH currently indexes roughly 70–140 postings each for "Japanese Software Engineer," "Japanese Java Developer," and "Japanese Bilingual Developer" — an active, ongoing category, not a rare opening.

**JLPT requirement by role type**

| Role type | Typical JLPT requirement | Example |
| --- | --- | --- |
| Engineering-first (Java/Spring Boot dev) | N5–N3 accepted if tech skills are strong; often explicitly "not required" | J-K Network, Gratitude Inc. |
| Bilingual dev at multinational | N3–N2 preferred, not always required | IBM, Accenture |
| Bridge Software Engineer | N2 required | John Clements/PERSOL (₱70–90K) |
| Pure bridge/translation-SE | N1–N2 required, coding secondary | Reeracoen PH |

**Tech stack most frequently requested**: Java (8/17, J2EE), Spring/Spring Boot, REST APIs, SQL/relational DBs (MySQL, DB2), microservices, AWS, Docker, Agile/DevOps. Kotlin was not named specifically in postings found — it transfers via the JVM/Spring Boot skillset, but don't expect it as a keyword filter.

**Disclosed salary ranges** (snapshots from named postings, not an audited survey — directional only):

| Source | Role | Range (₱/month) |
| --- | --- | --- |
| J-K Network listings | Various Java/Japanese roles | 70,000–150,000 |
| John Clements/PERSOL | Bridge Software Engineer (N2 req.) | 70,000–90,000 |
| GECO Asia | Java Developer → Senior | 70,000–180,000 (scales with seniority) |
| Gratitude Inc. | Java Spring Boot, N5–Native accepted | 50,000–80,000 |
| JobStreet PH career data | "Developer" (general, not Japan-specific) | 84,000–94,000 average |

No reliable Glassdoor/Levels.fyi/RGF salary-survey data specific to PH Japanese-bilingual Java roles was found — the figures above are posting snapshots, not an audited survey.

**Realistic compensation jump**: no source gives a figure specific to "₱26K junior → bilingual Java/Spring Boot," so this is a derived estimate, not a quoted one: roughly **₱45,000–₱70,000/month** as a realistic near-term target once you have usable N3 Japanese alongside a credible backend portfolio — the ₱100K+ tier above is consistently tied to 3–5 years of experience or N2-level bridge-communication duties, not entry/early-bilingual profiles.

**Remote feasibility**: mixed evidence, leaning hybrid-as-default. Most postings found specify Manila/Cebu on-site or hybrid; a few fully-remote exceptions exist (e.g. a GECO Asia BGC-based "remote" Java role at ₱70–80K). Don't plan your job search around fully-remote being guaranteed — it's possible, not the norm, for this combination today.

## Interview preparation strategy

**Technical interviews**

- Be ready to walk through the portfolio project end-to-end: why SM-2, why that index, why OIDC over static keys, why the AI feature is isolated. Interviewers probe decisions, not feature lists.
- Expect Spring Boot fundamentals (bean lifecycle, dependency injection, transaction management) and basic system design ("how would you scale the cards-due query to a million users") — not LeetCode-style algorithm grinding, which isn't the emphasis in these job postings.
- Be able to explain, in plain terms, one real indexing/query-optimization decision from your own project — a reliable differentiator at your experience level, since few junior candidates can speak concretely about it.

**Japanese-language interview prep** (a separate skill from JLPT)

- Prepare a clean, rehearsed self-introduction (自己紹介) specific to your engineering background — practice with your italki tutor until it sounds natural, not memorized.
- Practice explaining your portfolio project in simple N3-level Japanese: what it does, one technical decision, one challenge you solved. Short sentences, clarity over vocabulary flexing.
- Rehearse common interview question patterns in Japanese: 転職理由 (reason for job change), 強み・弱み (strengths/weaknesses), 日本語学習の動機 (motivation for learning Japanese).
- If targeting bridge-engineer-adjacent roles, practice listening comprehension under pressure (an interviewer speaking at natural speed) — this trips up N3-on-paper candidates more than vocabulary does.

**Behavioral**

- Have one concrete story ready for "tell me about a time you disagreed with a technical decision" and "tell me about a bug you had to debug" — pull these from your actual current job, not the portfolio project, since interviewers want to see how you function on a team.

## Measurable achievements and readiness checklist

**Technical**

- [ ] Portfolio Milestones 1–3 complete (API + Postgres + auth/tests) — target end of Feb 2027
- [ ] Milestone 4 complete (frontend React UI) — target end of Mar 2027
- [ ] Milestones 5–6 complete (Docker + Compose) — target end of Apr 2027
- [ ] Milestone 7 complete (event-driven SQS feature) — target end of May 2027
- [ ] Milestone 8 complete (CI/CD) — target end of Jun 2027
- [ ] Milestone 9 complete (deployed on AWS) — target end of Jul 2027
- [ ] Milestone 10 complete (monitored) — target end of Aug 2027
- [ ] AWS Solutions Architect – Associate exam passed or scheduled — target Sep 2027
- [ ] Public GitHub repo with README covering architecture, decisions, screenshots/diagrams

**Japanese**

- [ ] N4 grammar fully reviewed, no major gaps — target Jan 2027
- [ ] Shin Kanzen Master N3 series completed — target Aug 2027
- [ ] 2+ full timed JLPT N3 mock tests scoring at/above passing threshold — target Nov 2027
- [ ] JLPT N3 exam sat — Dec 2027
- [ ] Comfortable giving a 2-minute self-introduction and project explanation in Japanese, unscripted — target Nov 2027

**Job search**

- [ ] Resume/LinkedIn updated to lead with backend+AWS work, not mobile/KMP — target Sep 2027
- [ ] First applications to Japanese-bilingual backend roles sent — as soon as Milestones 1–9 are live, no later than Oct 2027
- [ ] At least 3 mock interviews completed (technical + Japanese) before real interviews

Don't wait for every box checked before applying — once the AWS deployment (Milestone 9) is live and N3 study is underway, you're a credible candidate for N4/N3-accepting roles; keep applying while finishing the rest.

## Long-term roadmap: toward N2 and higher-paying roles (beyond Dec 2027)

- Jan–Jun 2028: begin N2 study (Shin Kanzen Master N2 series) while applying/interviewing; N2 is what several multinational and bridge-engineer postings prefer or require, and it's the level most consistently tied to the ₱100K+ tier in the job-market data above.
- Parallel technical deepening: once in a backend role, pursue AWS Solutions Architect – Professional or a security-focused cert only if the role actually uses those skills — don't collect certificates speculatively; research shows mid-level roles reward demonstrated Docker/AWS/CI-CD work more than certification count.
- Kubernetes revisit: if you move toward senior/platform-engineering roles (where K8s is actually required \~70–80% of the time), invest in a real CKA-track then — not before.
- Compensation trajectory: a credible path is roughly ₱26K (now) → ₱45–70K (N3 + solid backend portfolio, 2028) → ₱90–150K+ (N2 + 3–5 years backend/cloud experience, 2030–2031). Treat the later figures as directional, not promised — they depend on actual experience accumulated, not just certificates and JLPT levels.
- Don't let Japanese become the whole career: the data consistently shows engineering skill, not language level alone, drives the top of these salary bands — keep backend/cloud depth as the primary investment, with Japanese as the multiplier it already is by then.

## Dec 2026 check-in: job listings alignment and current direction

Dec 21, 2026 — cross-checked this roadmap against the live PH job listings saved in [[Job Listings]], to confirm the priority stack still matches what's actually being hired for, and to answer where Claude/spec-driven development/Skills fit relative to it.

**Signal check: does the roadmap match what's actually posted?**

| Listing | Stack vs. roadmap | Verdict |
| --- | --- | --- |
| IBM — Application Developer-AWS Cloud FullStack (flagged high priority) | Java/Node/Python microservices, ReactJS/Angular, ECS/Fargate/Lambda/API Gateway/CloudWatch, Kafka/SQS/SNS, cloud-native CI/CD | Closest match found — covered by Milestones 1, 2, 4 (frontend), 5 (Docker), 7 (SQS), 9 (AWS deploy), 10 (observability) after the requirements-alignment pass below; treat this posting's requirements as de facto acceptance criteria for the portfolio project |
| IBM — Application Developer-Java & Web Technologies (flagged high priority) | jQuery, HMVC, BlueMix/Watson, Joomla, DB2 — no Spring Boot, no AWS | Legacy enterprise stack, doesn't match this roadmap's modern track — worth asking why this one got flagged high priority (team, recruiter push, pay?) before chasing it over the AWS Cloud FullStack posting |
| Arca.ph — Senior Full-Stack | TypeScript/React/Node/Python, Postgres, AWS/GCP, Docker, CI/CD; Java/Spring Boot listed as "nice-to-have" | Confirms market demand for the JVM background even outside the Japan-specific track, but the 6+ yrs requirement puts it a few years out |
| Accenture — Fullstack AI Engineer (GenAI) | Python/Node/Java backend, LangChain/LangGraph, React/Next.js | Matches Milestone 12 (optional AI feature) almost exactly — useful as a reference for what that milestone should look like, not a near-term target |
| HireArt — Full Stack (EV charging) | Python/FastAPI, Kafka, AWS/GCP | Reinforces the general backend+cloud+observability skill list, but Python-first, not the Java/Spring Boot track |
| Software Engineer (GCS-CSO, Cebu) | C#/.NET desktop, Azure/Power Platform | Different ecosystem entirely — skip |
| Fullscale — Android Mobile Developer (native Java) | Native Android, Kotlin only "preferred" | Lateral move back toward mobile — runs counter to this roadmap's "stop investing in mobile" decision |
| Arcanys — Mid Level Full Stack (.NET + React) | C#/.NET/Entity Framework | A fork away from the JVM bet — only worth pursuing if deliberately abandoning the Java/Spring Boot track, which this roadmap argues against |
| IBM — Application Developer, Fullstack (the actual named bilingual target, added after initial review) | Java/Ruby/Perl, HTTP/SOAP/REST, DB integration, Python/Bash/Git, CMS/eCommerce/CRM/CDN platforms; cloud infra only "preferred"; **Japanese N3+ required** | Lighter and differently-flavored than the roadmap's cloud-native track — Japanese N3 is the real gate here, not backend depth. See decision below: not making this the sole target. |

**The actual IBM bilingual posting** (added after the initial check-in, since the two IBM listings above turned out not to be it):

> Application Developer, Fullstack — Java/Ruby/Perl, HTTP/SOAP/REST, DB integration, Python/Bash/Git, CMS/eCommerce/CRM/CDN platform experience. **Japanese N3+ required.** Cloud infrastructure only listed as "preferred."

This is a different, lighter, and differently-flavored role than the AWS Cloud FullStack posting: no Spring Boot, no Docker, no AWS requirement, no Kubernetes, no CI/CD, no auth/testing depth — instead it wants legacy enterprise-integration protocols (SOAP) and platform exposure (CMS/eCommerce/CRM/CDN) that this roadmap doesn't build at all. **Japanese N3 is the one hard, explicit gate**, not backend depth — on raw technical requirements, current Kotlin/Spring Boot experience likely already clears most of the "Required" bar here.

**Decision after discussion:** prioritize broad developer growth over optimizing narrowly for this one posting. Reasoning (Raymond's, Dec 21 2026): a bilingual-only focus is a single point of failure — if that application doesn't land, there's no fallback. Backend/cloud depth is the wider net, even though it's a more competitive lane.

What this means concretely:
- **Don't add SOAP, CMS, eCommerce, or CRM/CDN integration as dedicated learning targets.** They're narrow to this one posting, don't transfer to the AWS Cloud FullStack, Arca.ph, Accenture, or HireArt listings above, and would add a fifth curriculum on top of an already-stalled one.
- **Python/Bash are worth light, ambient familiarity** (not a dedicated milestone) — unlike SOAP/CMS/CRM, these *do* show up across HireArt, Accenture, and GCS-CSO too, so they're a small multi-role hedge, not a narrow bet.
- **Japanese stays on its existing schedule, not accelerated.** It remains the multiplier on top of the backend/cloud bet, not the primary lever — consistent with the roadmap's original "don't let Japanese become the whole career" framing. If this specific posting is still open when N3 is reached, apply then; it's one of several possible outcomes, not the sole target.
- **The core technical track (Spring Boot → Postgres → Docker → AWS → CI/CD) stays as the primary investment**, since it's what matches the broadest set of listings found, not just one.

**Where Claude tooling, spec-driven development, and Skills fit:** they're a different lane, not a replacement for this roadmap.

- Spec-driven development is a Vauldex work practice, not a hiring-market skill — none of the 9 listings above mention it. Learn enough to do the day job well; it doesn't need its own parallel self-study track.
- Claude Skills / agentic tooling sits closest to Milestone 12 (AI engineering) — deliberately placed last and marked secondary in the roadmap above. Useful literacy, not the lever that moves the ₱26K baseline.

**Where things actually stood (Dec 21, 2026):** the original plan assumed a Nov 2026 start. That didn't happen — zero portfolio progress, time spent instead circling SDD/Skills/tooling research without building anything (tutorial hell).

**Timeline revision, confirmed Dec 21, 2026:** rather than re-plan again (re-planning is what ate the last seven weeks), the schedule above has been reset to start now — Dec 2026 is the new Month 1 — and the JLPT target moved from July 2027 to the **December 2027** sitting. This wasn't a forced fallback; it's the deliberate choice, given the decision above to prioritize broad developer growth over rushing N3 for one narrow bilingual posting. All month/milestone/checklist dates earlier in this document already reflect this.

**The unstick action, today, not this weekend:** stop reading and scaffold the project. Go to [start.spring.io](https://start.spring.io), generate a project with Web + Data JPA + Validation + PostgreSQL Driver, and create the `User`, `Deck`, `Card`, and `Review` entity classes from Milestone 1 above (now the Dec 2026 row). No new tutorials needed for this step — this is already-known Spring Boot. Thirty minutes, not a weekend project. Everything else in Milestone 1 builds on having this scaffold to actually run and test against.

## Dec 2026 requirements-alignment pass: does the roadmap actually match the listings?

Dec 21, 2026 (continued) — went line-by-line through each of the 9 saved listings' Responsibilities/Requirements and checked them against the Skills Gap table, the Prioritized Learning Roadmap, and the Portfolio Milestones, rather than just comparing stacks at a glance.

**Confirmed well-aligned, no change:** Java/Spring Boot, PostgreSQL, Docker, AWS fundamentals, CI/CD, testing, auth — these match the core requirements of the listings that are actually on-track (IBM AWS Cloud FullStack, Arca.ph, IBM bilingual, Accenture's backend portion).

**Real, recurring gaps found (not narrow, single-posting asks like SOAP/CMS/CRM — these repeat across multiple listings):**

| Gap | Frequency | Decision |
| --- | --- | --- |
| Frontend (React/Angular) | 6 of 9 listings, often required | **Added** — Milestone 4, a thin React UI, plus a Frontend row in the Skills Gap table and the Prioritized Learning Roadmap |
| Python | 5 of 9 listings, often required | **Skipped** — staying JVM-focused rather than splitting depth across two backend languages; Java/Spring Boot remains the single most-requested skill |
| Event-driven messaging (Kafka/SQS/SNS) | 3 of 9 listings, incl. the closest overall technical match | **Added, scoped down** — Milestone 7, one feature decoupled via AWS SQS specifically (not Kafka — SQS is AWS-native, serverless, and far simpler to stand up and tear down than running a Kafka cluster for a single demo feature) |
| NoSQL, GraphQL, serverless (Lambda/API Gateway) | 1–2 of 9 listings each | Not added — too thin a signal to justify new milestones; fine as interview talking points if asked |

**What changed as a result:** Skills Gap table gained Frontend and Event-driven rows (and an explicit note on what's deliberately skipped); Prioritized Learning Roadmap renumbered 1–8 to insert Frontend (#2) and Event-driven messaging (#4); Portfolio Milestones renumbered 1–12, with the new Milestone 4 (Frontend) and Milestone 7 (Event-driven/SQS) inserted at the points where they're actually buildable (frontend once auth exists to log into; the SQS feature once the backend exists but before the full AWS deployment); the Monthly execution schedule, checklist, and milestone cross-references throughout the document were updated to match the new numbering — all still fitting inside the already-revised Dec 2026–Dec 2027 window, without pushing the JLPT date out further.
