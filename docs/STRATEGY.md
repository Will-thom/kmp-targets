# kmp-targets — North Star & Maintainer Strategy

> A strategy for turning a single Gradle plugin into a durable open-source career engine.
> Grounded in the *Feature & Roadmap Opportunity Map* research, sharpened by hard product judgment.

---

## 0. The reframe (read this first)

**You are not building a Gradle plugin. You are becoming the person the Kotlin
Multiplatform world trusts on _build performance_.**

The plugin is the most visible artifact, but it's one node in a flywheel. A
plugin can be cloned, absorbed by JetBrains, or made obsolete by Amper. A
*reputation as the KMP-build-cost authority* cannot. Every decision below is
filtered through one question:

> Does this compound my authority in "KMP build performance," or is it just code?

If a task only ships code, it's low priority. If it ships code **and** an
artifact people cite, screenshot, or link from kotlinlang.org — it's the
priority.

This is the outside-the-box move: **stop optimizing the plugin, start
optimizing the category you own.** `kmp-targets` is your beachhead. "KMP build
performance" is the territory.

---

## 1. The thesis & the window

**Thesis.** KMP's default behavior over-builds: redundant intermediate source
sets, all-architecture iOS frameworks, full-matrix CI. The pain is real,
quantified, and growing as KMP adoption scales into large multi-module
codebases. There is no _blessed_ tool that lets a team **build only what it
needs** with the **smallest correct source-set graph**, driven by a single
property. That gap is the territory.

**The window is 2–3 years, and it is closing from two sides:**

- **JetBrains is chipping at adjacent pains** (klib cross-compilation went
  default-on in 2.2.20). They could absorb per-module target gating into KGP.
- **Amper** is a separate, standalone ecosystem now — not a near-term threat to
  Gradle-based KMP, but it reframes the long game.

**The strategic inversion:** treat the biggest risk (JetBrains absorbs the
feature) as the biggest _prize_. The three good outcomes are:

1. **JetBrains links to you** → instant authority.
2. **JetBrains collaborates / hires** → career.
3. **JetBrains absorbs the idea _with attribution_** → you become "the person
   who solved KMP hierarchy bloat," and you move up the stack.

All three require the same thing: be _so good and so visible_ that ignoring you
is the expensive option. You don't defend the moat by hiding; you win by being
cited.

---

## 2. The flywheel

```
        ┌──────────────────────────────────────────────────┐
        │                                                    │
        ▼                                                    │
  [ BENCHMARK ]  vendor-neutral, reproducible build-cost data │
        │  "the numbers everyone quotes"                      │
        ▼                                                     │
  [ CONTENT ]    blog + playground + talks built ON the data  │
        │  "the explanations everyone links"                  │
        ▼                                                     │
  [ AUTHORITY ]  you are the KMP-build-cost reference          │
        │                                                     │
        ▼                                                     │
  [ ADOPTION ]   plugin installs because the author is trusted │
        │                                                     │
        ▼                                                     │
  [ CONTRIBUTORS / REACH ]  ecosystem allies, PRs, mentions ───┘
```

Each loop makes the next cheaper. The benchmark is the **keystone** — it's the
only input that's both _evidence_ (de-risks the product claim) and _marketing_
(builds authority) at once.

---

## 3. The keystone artifact: a vendor-neutral KMP build-cost benchmark

The research's sharpest critique of the current story: **the central pain (P1,
hierarchy bloat) rests on the maintainer's own blog post.** That's circular. You
can't headline "faster KMP CI" on a single private project's numbers.

**Fix it by building the artifact the whole ecosystem lacks:**

### 3a. `kmp-build-cost` — a public benchmark repo

- Synthetic KMP projects at 3 scales: **small (5 modules), medium (30), large (70)**.
- Each measured **with vs. without** `kmp-targets`, and across target subsets.
- Metrics: configuration time, sync time, **task-graph size** (the real villain —
  every intermediate source set spawns `compileKotlinMetadata` / `metadataClasses`
  / `processResources` families), and clean-build wall time.
- Runs in CI on a fixed runner spec so numbers are comparable. One command to
  reproduce on any machine.
- **Open it to community PRs**: "add your project's before/after." Now it's not
  _your_ anecdote, it's _the_ dataset.

This single repo: de-risks the product, becomes the thing people cite, and is
the content engine's fuel. **Build this before the README repositioning.**

### 3b. The playground (the wild card)

> **A zero-backend web page where you type a target set and instantly see the
> resolved source-set hierarchy + task-count delta.**

```
KMP_TARGETS = appleMobile,jvm,wasmJs
                       │
                       ▼
  commonMain
   ├─ iosMain            (iosArm64, iosSimulatorArm64, iosX64)
   ├─ jvmMain
   └─ wasmJsMain
                       │
   Default template:  3 dead intermediates · ~31 extra tasks
   kmp-targets:       0 dead intermediates · 0 extra tasks   ▼ −31
```

The hierarchy logic is _pure functions over a sealed model_ — it already exists
in `:gradle-plugin` (`HierarchyComposer`, `KmpTarget`). Compile it to JS/Wasm
(dogfooding!) and ship a static page. No server, near-zero maintenance.

Why it's the highest-reach-per-effort idea on this list:

- **It's screenshot-bait.** Terminal/diagram screenshots are how dev tools go
  viral on Bluesky/X.
- **It becomes the canonical "what does my hierarchy look like" tool** — the
  thing `terrakok/kmp-hierarchy` validated demand for, but interactive and
  online.
- **It's the perfect kotlinlang.org / talk demo** — a URL beats a slide.
- **It dogfoods the plugin's own core compiled to Wasm** — a story in itself.

---

## 4. Product strategy

### 4a. Positioning — lead with benefit, keep the mechanism visible

- **Hero line (benefit):** _"Build only what you need. Faster KMP CI, the
  smallest correct source-set graph — one property."_
- **Sub-line (mechanism, one line below):** _"Dynamic per-module target selection
  via `KMP_TARGETS`."_ — keep it; it's the verb people **search for** and the
  surface a competitor already owns.

Don't bury the mechanism in the name of marketing. Benefit sells; mechanism is
discovered.

### 4b. The competitor: address `io.matthewnelson.kmp.configuration` head-on

It uses the **literal same `KMP_TARGETS` property name**. At ~10 stars it's not a
market threat, but the namespace collision is a real SEO/confusion problem.

- Add a **"How this compares"** section to the README. Honest, specific:
  strict grammar + did-you-mean diagnostics, 5 composable convention plugins,
  **computed-minimal** (not predefined) hierarchy.
- **Email the maintainer (@05nelsonm) first.** Collaboration > silent
  duplication. Worst case you write a fair comparison; best case you find an
  ally. Either way you look like a good ecosystem citizen — which _is_ the
  career play.

### 4c. The "target hygiene" alliance (ecosystem judo)

You're surrounded by adjacent single-purpose tools by respected authors:

| Tool | Author | Does | Relationship |
|---|---|---|---|
| `kmp-hierarchy` | terrakok (JetBrains) | visualizes source-set graph | your playground complements; cross-link |
| `kmp-missing-targets` | JakeWharton | warns when deps support targets you don't | the _dual_ of your job; cross-recommend |
| `kmp-targets` | **you** | selects targets + minimal hierarchy | the selector |

**Don't compete — convene.** A short "KMP target hygiene" explainer that
cross-links all three positions _you_ as the person who sees the whole picture.
Tagging terrakok and JakeWharton in a thoughtful post is worth more reach than
any feature. Adjacency to respected names is reputation by association — and
it's earned, not borrowed.

### 4d. The defensible niche (say it plainly)

`kmp-targets` is the only tool combining **(a)** strict property grammar with
diagnostics, **(b)** convention plugins that compose, and **(c)** a
**computed-minimal** hierarchy. Config-cache safety is **table stakes** — state
it, don't headline it.

---

## 5. Roadmap, re-cut (flywheel-ordered, not feature-ordered)

The research's "Now → 1.0" had 8 parallel workstreams. For a small/solo
maintainer that ships nothing well. **Ruthlessly sequenced:**

### NOW (next ~6 weeks) — earn the right to claim "faster"
1. **Benchmark repo (§3a).** The keystone. Everything else cites it.
2. **Publish to Gradle Plugin Portal + Maven Central** (via `nmcp`). _Publishing
   unlocks every other piece of feedback._ Smallest first step: one PR, one
   SNAPSHOT, one tag.
3. **`kmpTargetsDoctor` (F2).** Cheap, differentiating, screenshot-worthy.
   Scope hard: only diagnoses _target selection_ and _active hierarchy_ — never
   generic KMP advice.

> Cut from "Now": README repositioning waits for benchmark numbers; profiles,
> check-aggregator, compat policy → Next. Three things, done well.

### NEXT (months 2–6) — deepen, widen reach
4. **README repositioning (F1)** — _now_ backed by reproducible numbers.
5. **The playground (§3b).** The reach multiplier.
6. **`kmpTargetsExplain` (F3)** — ASCII first; it's the playground's CLI twin.
7. **Named profiles in `gradle.properties` (F7)** + **`kmpTargetsCheck` (F10)**.
8. **Compatibility policy + matrix** in the README (Kotlin floor, Gradle floor).

### LATER (6 months+) — optional add-ons, never core-widening
9. **CI matrix generator (F4)** — the reserved `:cli`'s first real job. A 30-line
   GitHub Actions stub generator is screenshot gold.
10. **Swift Export wiring (F6)** — early-mover advantage as it matures.
11. **User-defined hierarchy groups (F8)** — README already promises it; ship
    post-1.0, labeled experimental.
12. **Active-set-aware XCFramework (F5)** — _assembly only_, no publishing. The
    moment you ship Pod/SPM glue you've become KMMBridge. Don't.

### Versioning — decouple from popularity
**1.0 means API stability** (the DSL + `KMP_TARGETS` grammar won't break under
you), **not** a star count. Use stars to decide _where to market_, never _what
to call a release_. Cut 1.0 when the surface is stable and the benchmark backs
the claims.

---

## 6. Wild / outside-the-box features, ranked by reach-per-effort

| Idea | What | Reach | Effort | Verdict |
|---|---|---|---|---|
| **Hierarchy playground** | static web page, paste targets → tree + task delta | 🔥🔥🔥 | M | **Build it.** Canonical-tool potential. |
| **`doctor` as marketing** | make the output _beautiful_ — clean ASCII, crisp advice; people share terminals | 🔥🔥 | S | **Build it.** Free distribution. |
| **Build-cost budget** | fail/warn when a module's target set exceeds a configured task-count budget (à la web bundle budgets) | 🔥🔥 | M | Strong fit — novel framing nobody else has. |
| **CI matrix generator** | emit GHA/GitLab shards from your declared target union | 🔥🔥 | M | Next/Later; `:cli`'s reason to exist. |
| **"What changed" delta** | on target-set change, print added/removed source sets + task delta | 🔥 | S | Cheap polish; pairs with doctor. |
| **Pre-build cost estimate** | before building, estimate task count / framework variants for the active set | 🔥 | M | Differentiator; ties to the budget idea. |

The **build-cost budget** deserves a callout: web has bundle-size budgets,
mobile has APK-size limits — **KMP has no concept of a "build-cost budget."**
Inventing it ("`kmptargets.taskBudget=400`, fail the build if a careless target
addition blows it") is the kind of _category-defining idea_ that becomes a
conference talk title.

---

## 7. The career engine (the part nobody writes down)

The point isn't the plugin. It's a **sustainable life in open source**. The
plugin is the portfolio piece; here's the machine around it.

### 7a. Build in public, on a cadence
Every shipped feature = **(1)** a short blog post, **(2)** one screenshot/clip,
**(3)** one Bluesky/X thread. The dev.to hierarchy post already worked — that's
proof of format-fit. Systematize it. The plugin becomes the _excuse_ to produce
authority content; the content drives adoption back to the plugin.

> Rule of thumb: **no feature ships without its artifact.** Code without a story
> is invisible work.

### 7b. The talk
"The Hidden Cost of KMP Build Configuration" → benchmark data + live playground
demo → submit to droidcon / KotlinConf / Kotlin meetups. A talk is a forcing
function: it makes you produce the benchmark, the playground, and the narrative
all at once, and it puts your face on the category.

### 7c. Sustainability paths (pick what fits, no shame in any)
- **GitHub Sponsors** — table stakes; turn it on now, even at zero. Asking is signal.
- **Consulting leads** — Touchlab built a business this way: public expertise →
  inbound. "KMP build performance audit" is a real service teams would buy.
- **Conference travel/honoraria** — talks pay, and compound reputation.
- **The endgame job** — JetBrains, Touchlab, Gradle, or any KMP-heavy product.
  This project _is_ the interview. Maintaining the category's reference tool is
  a hiring signal money can't fake.

### 7d. The JetBrains relationship — cultivate, don't fear
- Open a YouTrack issue linking `kmp-targets` to the hierarchy-bloat problem and
  the benchmark. Contribute findings upstream.
- Engage the #multiplatform Slack with _data_, not promotion.
- If they absorb the idea, that's a win **if you're credited** — and credit
  follows visibility. Be the obvious source.

---

## 8. Anti-goals — how not to burn out (scope discipline as survival)

The research's F12 "do not build" list is also a **mental-health policy**. A
solo maintainer dies by scope creep, not by lack of features.

**Permanently out of scope** — each has an excellent incumbent; ceding them is
strategy, not weakness:
- Maven Central / Pod / SPM **publishing** (Vanniktech, nmcp, KMMBridge).
- **SKIE-style** Swift API enhancement (SKIE / Swift Export).
- **Compose Multiplatform** configuration helpers.
- **Lint/format** for consumers (Spotless, Detekt, ktlint).
- A **custom IntelliJ plugin** — bottomless maintenance; surface via Gradle task
  + the web playground instead.

**Maintainer guardrails:**
- **One headline feature in flight at a time.** Finish, ship the artifact, then
  start the next.
- **A public "Non-Goals" section in the README** — it deflects feature requests
  before they cost you a weekend, and signals taste.
- **Triage, don't serve.** Issues are inputs, not obligations. "Good idea, out of
  scope, here's the adjacent tool" is a complete and healthy answer.
- **The benchmark/playground are assets that work while you sleep.** Prefer
  building leverage (artifacts that compound) over features (tasks that don't).

---

## 9. First 30 days — concrete

| Week | Ship | Artifact it produces |
|---|---|---|
| 1 | `nmcp` publishing PR + SNAPSHOT to Central; turn on GitHub Sponsors | "you can actually install it" |
| 2 | `kmp-build-cost` repo skeleton: 5/30/70-module generators | the dataset's foundation |
| 3 | First benchmark run + numbers committed; draft blog post | **the citable numbers** |
| 4 | `kmpTargetsDoctor` v1 (4 checks) + a beautiful screenshot | shareable, differentiating |

**The single most important thing:** publish the benchmark repo. It de-risks the
core claim, becomes the social-proof artifact the whole strategy needs, and it's
the cheapest high-leverage move available. Everything else compounds off it.

---

## 10. Metrics that actually matter (ignore vanity)

Track **authority**, not stars:

- **Citations** — links to your benchmark/playground from blogs, docs, talks. _The_ north-star metric.
- **Unsolicited mentions** — Slack/Bluesky/issues referencing the project without you prompting.
- **Inbound** — consulting/job/collab DMs. The career signal.
- **Ecosystem reciprocity** — terrakok / JakeWharton / matthewnelson cross-linking back.
- **Reproductions** — community PRs adding their projects to the benchmark. (Means the dataset is _theirs_ now, not yours — the moment the flywheel self-sustains.)

Stars and downloads are lagging indicators of the above. Don't steer by them.

---

### One sentence

> **Build the benchmark, build the playground, narrate everything, convene the
> ecosystem, and let `kmp-targets` be the proof-of-work that makes you the name
> attached to "KMP build performance" — that's the asset that outlives any
> single plugin.**
