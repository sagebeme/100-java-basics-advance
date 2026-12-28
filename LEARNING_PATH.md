# How to Learn With This Course

This is a guide to actually working through the 100 days — the daily rhythm, what's in a day's folder, what tools you'll need and when, how to check your own work, and what to do when a day asks for something you don't have. For the day-by-day topic list, see the main [README](README.md); this file is about *how* to move through it. For how to write the code itself, see [CODING_RULES.md](CODING_RULES.md). For using AI tools without letting them do the learning for you, see [WORKING_WITH_AI.md](WORKING_WITH_AI.md).

## The daily rhythm

Do this for every day, in order:

1. **Read the whole day's `README.md` first**, including the "Notes & reference" section at the bottom, before writing any code. It's short by design — skimming it and jumping straight to code is the single most common way to get stuck on something the README already answered.
2. **Attempt it yourself before checking a solution.** Where a day has `exercise1/`/`exercise2/`, start there — they're small and focused, and a wrong attempt on a 20-line exercise teaches you more than reading 20 correct lines someone else wrote.
3. **Build the day's main project.** For Days 1–31 this starts from `_start/`; from Day 32 on, most days are project-only — you build directly from the brief, there's no scaffold to fill in.
4. **Check your work against the tests where they exist** (see "Verifying your work" below) rather than eyeballing it against `_end/` or a sample output. A test tells you *exactly* what's wrong; comparing files by eye tells you they're different.
5. **Commit at the end of the day**, even if it's incomplete. A daily commit is what makes the "100 days" framing real — you're building a visible trail of 100 days of actual work, not one commit at the end.
6. **Move on.** Don't wait for perfection on a portfolio project before starting the next day; the point of Days 81–100 in particular is breadth across many small, complete systems, not polishing any single one indefinitely.

## The five stages, and what changes at each one

| Stage | Days | What's different |
|---|---|---|
| Beginner | 1–14 | Plain `.java` files, `javac`/`java` only. No extra tools. One story runs through all 14 days: a coffee bean's journey from a farm in Nyeri to a cup in Nairobi. |
| Intermediate | 15–31 | Same tooling, plus JavaFX for GUI days (18–23, 27–31) — see the JavaFX note below before you hit Day 18. |
| Intermediate+ | 32–58 | Real APIs, secrets, a database, HTML/CSS, scraping and browser automation, each against a free API or a practice site — see "When a day needs something you don't have," below. A few jars in `lib/` join the classpath from Day 32; Maven arrives with Selenium on Day 47, and Spring Boot on Day 54. |
| Advanced | 59–80 | Everything is a self-contained Maven project from here on (own `pom.xml` per day) — plain `javac` no longer applies past Day 59. |
| Professional | 81–100 | "Portfolio Projects": each day is a complete, real, working system on its own (a game, a web app, a small ML pipeline), not a guided exercise. Treat these as practice building something from a one-paragraph brief, the way a real assignment or side project actually starts. |

## What's in a day's folder

```
100-java-basics-advance/
├── README.md                 # Main course overview
├── LEARNING_PATH.md          # This file
├── day01/
│   ├── README.md              # Learning objectives, topics, and the day's project
│   ├── exercise1/
│   │   ├── README.md          # What to build, and where to look when stuck
│   │   ├── src/                # Starter code with TODOs, and the exercise's test
│   │   └── solution/           # One answer
│   ├── exercise2/
│   │   ├── README.md
│   │   ├── src/
│   │   └── solution/
│   ├── _start/
│   │   ├── README.md
│   │   └── src/                # The day's main project, as a starting point
│   └── _end/
│       ├── README.md
│       └── src/                # The finished version of the day's main project
...
└── day100/
    └── README.md               # Portfolio project brief
```

- **`exercise1/`, `exercise2/`** (Days 1–59, except 15, 31 and 54): small, focused practice on the day's concept. Starter code has `// TODO` comments; the README says what's expected. The starter and its test sit in `src/` (the test fails until you've done the exercise), and one answer sits in `solution/`. On Days 55–59 each exercise is a small Maven project, and `solution/` holds just the files you change, at the same paths. On Day 13 the "starter" is buggy code to fix.
- **`_start/`, `_end/`** (Days 1–53): the day's main project. `_start` is where you begin; use `_end` only to check your own work, not as a template to copy from. On Days 47–53 both are small Maven projects.
- **From Day 54 on**, every day/exercise is its own Maven project (its own `pom.xml`) instead of loose `.java` files, because that's what those days are teaching (Spring Boot, JPA, etc.).

## Verifying your work

Most early and late days ship with real JUnit tests you can run against your own solution, not just the bundled one — see the root README's **"How to Run Tests"** for the exact commands (plain JUnit for Days 1–46 and every exercise up to Day 53; `mvn test` for the projects on Days 47–53, the exercises on Days 55–59, and every day from 54 onward). If a day has a test, get it green before moving on — that's a stronger signal than "it compiles" or "it looks right."

**What the tests can't check:** windows and drawings. JavaFX days test their logic classes (the maths, the rules, the file formats), not what appears on screen, so run the window and look at it too. Likewise, Days 41–42 test the structure of your HTML and the tools your CSS uses, not whether it looks good: that part is your eye.

## Setup you'll need, and when

- **Days 1–31**: nothing beyond a JDK (17+, because the JUnit runner in `lib/` needs Java 17; this repo is built and tested against 21) and `javac`/`java`.
- **Days 32–46**: the same, with the jars in `lib/` on the classpath: `-cp "lib/*"` (org.json for JSON, H2 for Day 38's database, jsoup for scraping). Days 33, 34 and 45 can call real free APIs, and fall back to saved data when you're offline.
- **Days 47–53**: Maven and Google Chrome. Each project starts its own practice website on your computer, and Selenium downloads the matching ChromeDriver for you the first time. Browser tests skip themselves if Chrome isn't installed.
- **JavaFX (Days 18–23, 27–31 and 34)**: JavaFX hasn't shipped with the JDK since Java 11, so you'll need to install it yourself — grab the [JavaFX SDK](https://gluonhq.com/products/javafx/) and run with `--module-path`/`--add-modules` pointed at it. If you'd rather learn the logic before wrestling with a GUI toolchain, Days 19–23 and 27–31 each have the real decision logic (collision detection, ball physics, timers, file formats) pulled out into a plain `*Logic.java` class next to the GUI file — no JavaFX needed to compile or test that part, and it's fully covered by JUnit tests you can run today. The later JavaFX days (83, 86, 89 and 94) are Maven projects that fetch JavaFX for you: `mvn javafx:run` just works.
- **Maven (Days 47–53, and Day 54 onward)**: install [Apache Maven](https://maven.apache.org/download.cgi) (any recent 3.9.x). From Day 54 every project has its own `pom.xml` — run `mvn test` from the folder that holds it: the day's folder, or for Days 55–59 its `exercise1/` or `exercise2/` folder. Each day's README has the exact commands under **How to Run** and **How to Test**. These projects target **JDK 21**.
- **Chrome (Day 79, Part 2)**: the end-to-end tests in `day79/e2e` start the app and drive a headless Chrome through it, just like Days 47–53.
- **Docker (Day 70)**: optional for that day specifically — you can read and understand the Dockerfile/compose setup, and verify the app itself with `mvn test`, without a working Docker daemon.

## When a day needs something you don't have

A handful of days (sending real email, calling a paid or OAuth-gated API, driving a real browser, taking a real payment) describe integrating with something you may not have credentials or infrastructure for yet. Don't let that block you — it's a real, common situation in professional work too, and the standard move is:

1. **Design the integration behind an interface** (e.g. a `PaymentGateway` or `WhatsAppClient` interface) rather than calling the third-party SDK directly from your business logic.
2. **Write a fake/simulated implementation of that interface** that behaves like the real thing closely enough to test against — this course's own Day 96 does exactly this for payments (a fake gateway that follows the same test-card convention real processors use, so both "approved" and "declined" are genuinely reachable, tested code paths) and Day 90 does it for text-to-speech (falling back to the OS's own built-in speech engine instead of a paid cloud TTS API).
3. **Swap in the real SDK later**, once you have credentials, by writing a second implementation of the same interface — your business logic doesn't change.

This is a genuinely useful pattern to practice, not just a workaround: it's exactly how you'd want to structure real code that depends on a service you can't hit from your test suite (rate limits, cost, flakiness, secrets management). A few specific days where you'll want it:
- **Day 32** (email): emails go through a `Mailer` interface into an `outbox/` folder; the README shows where a real SMTP sender would plug in.
- **Days 33, 34, 45** (weather, trivia and Spotify): the first two use free APIs with no key, and fall back to saved responses offline; Day 45 runs against a practice catalogue unless you set `SPOTIFY_CLIENT_ID`.
- **Days 35, 36, 39, 40, 46** (SMS, market data, fares, shop pages): recorded responses and practice servers stand in for paid services, behind interfaces you could point at the real thing.
- **Day 38** (databases): H2 runs inside your program, so there's nothing to install.
- **Days 43, 44** (web scraping): saved pages and a practice shop, so your tests never depend on a live site staying the same.
- **Days 47–53** (Selenium): every bot works on a practice site that starts on your computer. Automating real social media, job or shopping accounts usually breaks their terms; the patterns (waits, rate limits, backoff, checking your work) are what their official APIs expect from you.
- **Day 96** (payments), **Day 97** (WhatsApp) — see above; both include a working fake you can extend.

## Known gaps worth knowing about upfront

- **Days 60–100 are each a fully separate, real project** (own `pom.xml`, own tests) rather than exercises with a fixed right answer — if your approach to a portfolio-project day looks different from any reference you find, that's expected; judge it against the day's own checklist, not a diff.

## Gotchas you'll actually hit

If you're on a recent Spring Boot (4.x) for Days 54 onward, a few things moved from where older tutorials expect them:
- `@AutoConfigureMockMvc` lives in a separate module, `spring-boot-webmvc-test` (package `org.springframework.boot.webmvc.test.autoconfigure`) — `spring-boot-starter-test` alone doesn't pull it in anymore.
- Jackson's `ObjectMapper` resolves under Maven groupId `tools.jackson.core`, not the classic `com.fasterxml.jackson.core` — run `mvn dependency:tree | grep jackson` if an import doesn't resolve the way an older tutorial expects.
- `@MockBean` is gone; use `@org.springframework.test.context.bean.override.mockito.MockitoBean` instead.

A couple of database gotchas worth knowing before you hit a confusing SQL error with H2 (the embedded database used throughout Days 60+):
- `USER`, `YEAR`, `RANK`, and `ORDER` are all reserved SQL keywords — naming an entity or column any of these produces a syntax error. Rename the column (`@Column(name = "app_user")`) or the table (`@Table(name = "customer_order")`) instead.

And one modeling gotcha worth knowing if you're encoding categorical data (education level, region, etc.) as input to your own regression model, as Day 100 does: one-hot encode with one category *dropped* as the reference (rather than a column per category). Including every category creates perfect collinearity with the model's bias term — known as the "dummy variable trap" — and breaks the normal-equations math.

## Progress Tracking

- [ ] Day 1–14: Beginner
- [ ] Day 15–31: Intermediate
- [ ] Day 32–58: Intermediate+
- [ ] Day 59–80: Advanced
- [ ] Day 81–100: Professional
