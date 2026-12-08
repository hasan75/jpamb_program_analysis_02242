# The project from 0 to 100%: a hands-on guide for Group 20

This guide walks through the whole project in the order it was built. For every step it says:
- **why** the step was needed;
- **which files** were added (A) or changed (M);
- **what is inside** each file;
- **the state** of the project after the step;
- **the commands** to run it and test it yourself;
- **what you should see**.

All commands were run on 2026-12-06 and gave the outputs shown, except validation, which needs Docker (marked below).

Other documents:
- Theory per person: `presentation/02242_Contribution_Table_2026/study-*.md`.
- Every design decision with its reason: `project/DECISIONS.md` (D1–D17).
- Day-by-day log: `project/STATUS.md`.
- The paper: `paper/`.

---

## 1. The project in one page

**Question.** Can an abstract interpretation tell us *where* to test a static analyzer?

**Idea (metamorphic testing).** Take a method and rewrite it so that it still behaves the same: a *semantics-preserving rewrite*.
Run an analyzer on the original and on the *variant*, and compare the two **outcome sets**, such as {ok} vs. {ok, assertion error}.
If they differ, we found an **inconsistency**, and we didn't need to know the correct answer (no ground truth).

**What we test.** Three abstract interpreters for JPAMB, all in `solutions/static/`:
- `static-sign`: sign domain {−, 0, +}, no refinement at branches;
- `static-sign-narrow`: sign domain with refinement at branches;
- `static-interval`: interval domain [l, h] with refinement and widening.

**The guide.** `static-interval`, run once on the original method. At each branch:
- if the condition can be both true and false, the site is **uncertain**;
- if only one direction is possible, the site is **settled**.

**Rewrite rules** (only on `int` conditions):
| Rule | Example |
|---|---|
| R1-invert | `if (c) A else B` → `if (!c) {B} else {A}` |
| R2-swap | `a < b` → `b > a` |
| R2-strict | `x > 5` → `x >= 6` |
| R2-split | `a != b` → `a < b \|\| a > b` |

**Strategies** that pick which sites to rewrite under the same budget N:
- `random`: a uniform shuffle;
- `syntax`: closest to `/`, `%` or `assert` first;
- `guided`: uncertain sites first.

**Result.**
- 160 methods give 408 sites, all of them valid variants. Rewriting all of them gives only **5** distinct inconsistencies, all from R2-strict.
- With N = 204 (half of the sites): random finds **3.1** per run, syntax **3.6**, guided **0.3** (p = 0.002).
- **4 of 5** inconsistencies arise only at *settled* sites. The interval guide knows `i = 1` exactly, but the sign domain only knows `i` is "+".
  So the guide calls the site settled, while the sign analyzers are unsure.
- **Lesson:** a guide should model the analyzer under test.

**Pipeline** (Fig. 1 in the paper):
```
Java source ──► guide (static-export) ──► site finder (metamorphic-sites) ──► selection (metamorphic-select)
                                                                                     │ order of sites
 compare outcome sets ◄── analyzers under test (experiments/run.py) ◄── validation (metamorphic-validate) ◄── rewrite one site
```

---

## 2. How it started

1. **The course assignments.** We already had a sign-domain abstract interpreter, `solutions/static/`, from the course's static-analysis
   assignment. It was saved as commit `a3885e4`. Its score on the 145 JPAMB methods was **322.97** (`project/baseline/`).
2. **The proposal.** `proposal/main.tex` was accepted, with the professor's feedback discussed in `proposal/FEEDBACK-DISCUSSION.md`.
   It fixed the plan: rules R1/R2, three analyzers, three strategies, statistics.
3. **The project documents** (commit `32f2ccb`):
   - `project/DECISIONS.md`: one entry per design question, marked DECIDED, PROVISIONAL or PENDING.
   - `project/STATUS.md`: what was done in each step, with numbers.
   - `project/WORKFLOW.md`: the order of the build steps (0–8, then P1–P5 for the paper).

   `assignment-guide/` and `course-notes/` are study notes on the course, not project code.
4. Every step after that followed the same loop: **plan → build → run tests → run the program → save the output in `project/stepN/` →
   update DECISIONS/STATUS → commit.**

---

## 3. Repo map (what lives where)

| Folder | What it is | Ours? |
|---|---|---|
| `cases/jpamb/cases/*.java` | The JPAMB benchmark methods with `@Case` annotations | We added `Guards.java` |
| `src/` | The `jpamb` harness: CLI, bytecode model, scoring | Course code, unchanged |
| `target/` | Compiled and decompiled benchmark (`jvm2json` JSON) | Generated |
| `solutions/static/` | The 3 analyzers under test + the guide export | **Ours** |
| `solutions/metamorphic/` | Site finder, rewrite rules, selection, validation (+ Java harness) | **Ours** |
| `experiments/` | Runner, statistics, cost, paper numbers; `results/` | **Ours** |
| `project/stepN/` | The committed output of each step | **Ours** |
| `paper/` | The LaTeX paper; `paper/generated/` is written by `experiments/paper_numbers.py` | **Ours** |
| `presentation/` | The video deck, script and contribution table | **Ours** |
| `build/` | Scratch output (gitignored): variants, reruns | Generated |

---

## 4. Setup (once)

You need: `git`, [`uv`](https://docs.astral.sh/uv/) (the Python package manager), and **Docker** (only for compiling and running Java,
i.e. `jpamb build` and validation).

```bash
git checkout project/metamorphic-isolated
uv run jpamb checkhealth                      # checks the repo; works without Docker
(cd solutions/static && uv sync)              # creates solutions/static/.venv with the analyzers
(cd solutions/metamorphic && uv sync)         # creates solutions/metamorphic/.venv with the rewriting tools
docker pull ghcr.io/kalhauge/jvm2json:jdk-latest   # the Java image (only for build and validation)
mkdir -p build/guide                          # all outputs of this guide go here, so the committed results stay untouched
```

The programs then live in:
- `solutions/static/.venv/bin/`: `static-sign`, `static-sign-narrow`, `static-interval`, `static-export`;
- `solutions/metamorphic/.venv/bin/`: `metamorphic-sites`, `metamorphic-select`, `metamorphic-validate`.

To save typing, set:

```bash
S=solutions/static/.venv/bin
M=solutions/metamorphic/.venv/bin
```

---

## 5. Walkthrough, step by step

### Step 0: Save the starting point (commit `a3885e4`, 23 Nov)
**Why.** We needed a fixed starting point, so every later improvement can be measured against it.

**Files changed (M).**
- `solutions/static/src/abstractions.py`: the `SignSet` sign domain from the assignment.
- `solutions/static/src/static.py`: the abstract interpreter (worklist over the bytecode).
- `solutions/static/tests/test_abstractions.py`.

**Commit `32f2ccb` then added** `project/DECISIONS.md`, `STATUS.md`, `WORKFLOW.md`, and the baseline report `project/baseline/`.

**State after.** One sign analyzer. Score **322.97** on 145 methods. It is weakest on divide by zero and on `*` (non-termination).

---

### Steps 1 + 2: The three analyzers under test (commits `5c7ce89`, `de7fa44`, 23 Nov; decisions D7, D8)
**Why.** We needed several analyzers that differ only in the domain and in refinement, so that rewrites can expose their
precision differences.

**Files.**
- (M) `solutions/static/src/abstractions.py`:
  - `SignSet.refine` (refinement at branches);
  - the new `Interval` class: lattice (`|` join, `&` meet), overflow-safe arithmetic (a result outside 32 bits becomes top),
    `compare`, `refine` (no holes), `widen`.
- (M) `solutions/static/src/static.py`:
  - stack values remember which local they came from (`State.origins`), so a branch can refine that local;
  - the domain is a parameter;
  - widening at loop heads;
  - three entry points: `analyse_sign`, `analyse_sign_narrow`, `analyse_interval`.
- (M) `solutions/static/pyproject.toml`: the programs `static-sign`, `static-sign-narrow`, `static-interval`.
- (A) `solutions/static/tests/test_static.py`; (M) `test_abstractions.py`: lattice laws, Galois connection, soundness of
  arithmetic, compare, refine and widen.
- (A) `project/step1/*`, `project/step2/*`: score reports (`.sexp`) and console output.

**State after.** Three analyzers. Scores on 145 methods: sign **322.97**, sign-narrow **329.01**, interval **325.27**.
Neither domain is always better: sign-narrow proves `n != 0` guards, while interval proves `n > 100 && n < 50` infeasible.

**Run it.**
```bash
$S/static-sign info                                        # the 5-line info block every analyzer must print
$S/static-sign-narrow 'jpamb.cases.Loops.neverAsserts:()V' # one method: prints one "outcome;answer" line per outcome
uv run jpamb analyse --report build/guide/sign/report.sexp $S/static-sign   # score on the whole benchmark (~15 s)
```

**Test it.**
```bash
cd solutions/static && uv run pytest tests/test_abstractions.py tests/test_static.py
```

**What you should see.**
- The analyzer prints `*;…yes` and `assertion error;no`: it proves the loop never ends.
- `jpamb analyse` ends with `Total 357.60`. That is today's benchmark of 160 methods; the 322.97 above was on the original 145.
- All tests pass.

---

### Step 3: The guide: export abstract states (commit `ed56652`, 23 Nov; decision D14)
**Why.** The guided strategy needs to know, for every source line, whether the interval analysis is *uncertain* there.

**Files.**
- (A) `solutions/static/src/export.py`, program `static-export`. It runs `static-interval` on every method and writes JSON with:
  - per instruction: the abstract state and the source line;
  - **sites**: branch, divisor, array, goto, each with an `uncertain` flag;
  - the operand intervals, which step 6 uses to synthesize inputs.

  Line numbers come from the decompiled line table. Its `offset` is an **instruction index**, not a byte offset (`line_of`).
- (A) `solutions/static/tests/test_export.py`.
- (A) `project/step3/static-interval-states.json`, `export-output.txt`.

**State after.** For each method we know which lines are uncertain. On 160 methods: branch sites 260 (190 uncertain), divisor sites 71 (55),
array sites 100 (100 uncertain, because array lengths are not tracked).

**Run it.**
```bash
$S/static-export -o build/guide/export.json    # 0.05 s of analysis
```

**Test it.** `cd solutions/static && uv run pytest tests/test_export.py`

**What you should see.** `methods: 160`, `without fixpoint: 0`, `branch sites: 260 (uncertain 190)`. Apart from timing fields,
the file equals `project/step3/static-interval-states.json`.

---

### Step 4: Site finder and rewrite rules (commit `6b0604c`, 23 Nov; decision D6)
**Why.** We need every place where a semantics-preserving rewrite is allowed, and the rewrite itself.

**Files (a new package, `solutions/metamorphic/`).**
- (A) `pyproject.toml`: program `metamorphic-sites`. It parses Java with **tree-sitter**.
- (A) `src/javaexpr.py`: the **shared precondition**.
  - Every operand must be a *pure* `int` expression: no calls, `++`, assignments, casts or fields.
  - Names are resolved by scope: an `int` declaration must enclose and come before the use.
- (A) `src/rules.py`: `invert` (R1), `swap`, `strict`, `split` (R2). Each returns a `Rewrite` and has its equivalence argument in the docstring.
  - R2-strict writes the computed literal and refuses c±1 outside 32 bits.
  - No rule adds arithmetic (`x+1 > y` ≠ `x >= y` at MAX_VALUE).
- (A) `src/sites.py`:
  - `find_sites`: finds all sites and joins them to the step 3 export *by source line*, which gives the uncertain/settled flag;
  - `apply(source, site)`: makes one variant by replacing the byte range of one syntax node.
- (A) `tests/test_rules.py`, `tests/test_sites.py`.
- (A) `project/step4/sites.json`, `sites-output.txt`.

After writing the rules we ran an adversarial review (the `rewrite-auditor` check in `project/WORKFLOW.md`). It found three precondition gaps,
which were closed, each with a test.

**State after.** 408 sites in 100 methods (on 160 methods, after step 7): R1 82, R2-swap 178, R2-strict 87, R2-split 61.
368 are uncertain, 21 settled, and 19 have no state (`BitOperations`, which the analyzers don't support).

**Run it.**
```bash
$M/metamorphic-sites -e build/guide/export.json -o build/guide/sites.json
```

**Test it.** `cd solutions/metamorphic && uv run pytest tests/test_rules.py tests/test_sites.py`

**What you should see.** A list of rejected (rule, reason) counts, for example `strict: no decimal int literal: 30` and `split: method call: 4`.
The file equals `project/step4/sites.json`.

---

### Step 5: Selection strategies (commit `b8859b8`, 25 Nov; decision D15)
**Why.** Under one budget N, each strategy must say *which* sites to rewrite first.

**Files.**
- (A) `solutions/metamorphic/src/selection.py`, program `metamorphic-select`. Every strategy returns an **order of all 408 sites**,
  and the budget takes the first N.
  - `rng(strategy, seed)`: the order depends only on the strategy name and the seed, so it is reproducible.
  - `syntax_distance`: lines to the nearest `/`, `%` or `assert` (`anchor_lines`).
  - `candidates_first`: used by guided (uncertain first) and by settled.
  - `strict_candidates`: used by guided-strict.
  - `budgets`: 50% gives N = 204, and 25% gives N = 102.
- (A) `tests/test_selection.py`.
- (A) `project/step5/selections.json`, `selections-output.txt`.

`settled` was added in step 8, after the results were known, so it is **exploratory only**.

**Run it.**
```bash
$M/metamorphic-select -s build/guide/sites.json -e build/guide/export.json -o build/guide/selections.json
```

**Test it.** `cd solutions/metamorphic && uv run pytest tests/test_selection.py`

**What you should see.** A table per budget with how many uncertain sites each strategy hits. At N = 102: random hits about 91.8, guided 102.
The file equals `project/step5/selections.json`, and running it twice gives the same order.

---

### Step 6: Validation: compile and test every variant (commit `ea5b27e`, 25 Nov; decision D16)
**Why.** A bug in a rule or in the rewriter would create a *fake* inconsistency. So every variant is compiled and run against
the original before we analyze it.

**Files.**
- (A) `solutions/metamorphic/src/validate.py`, program `metamorphic-validate`:
  - `synthesize`: makes the test inputs, in priority order and capped at 128 per method:
    1. the `@Case` inputs;
    2. per `int` parameter: the guide's interval bounds at each site ±1, the compared constants ±1, 0, ±1, MIN and MAX;
    3. source constants;
    4. random values.
  - `run_method`: runs all versions of a method in Docker.
  - A variant is **valid** if it has the same outcome *and* the same return value on every input.
  - `--mutants` makes deliberately **wrong** rewrites (`mutant`): off-by-one or the opposite operator for R2, and inversion without the swap for R1.
    This checks that the inputs can catch a bad rewrite.
- (A) `solutions/metamorphic/java/Validate.java`: the Java harness. Each version is loaded in **its own class loader** inside one JVM,
  and it prints the result per (version, input).
- (A) `tests/test_validate.py`.
- (A) `project/step6/validation.json`, `mutants.json`, `equivalent-mutants.json` (31 mutants that can't be caught, each with a written argument).

**State after.**
- **408/408 variants compile and are valid**, and 0 are discarded.
- Mutants: 260 in total, 31 equivalent, and **227 of the other 229 rejected**.
- The 2 survivors are in `Dependent` and need coordinated values in several parameters.

**Run it (needs Docker, takes about 4 minutes for everything).**
```bash
# a small run, one method:
$M/metamorphic-validate -s build/guide/sites.json -e build/guide/export.json \
    -o build/guide/validation-small.json --build build/guide/variants --only neverAsserts
# without Docker: re-print the summary of the committed results (on a copy, because the option rewrites the file)
cp project/step6/validation.json build/guide/validation.json
$M/metamorphic-validate -s project/step4/sites.json -e project/step3/static-interval-states.json \
    -o build/guide/validation.json --summary-only
cp project/step6/mutants.json build/guide/mutants.json
$M/metamorphic-validate -s project/step4/sites.json -e project/step3/static-interval-states.json \
    -o build/guide/mutants.json --summary-only --equivalent project/step6/equivalent-mutants.json
```

**Test it.** `cd solutions/metamorphic && uv run pytest tests/test_validate.py`

**What you should see.**
- The summary prints `variants: 408`, `compile: 408`, `valid (same result on every input): 408`, `discarded by testing: 0`.
- The mutant summary lists the 227 rejected mutants with the input that caught each one, for example
  `Arrays.java:68:21:mutant-off-by-one: input (), original ok:null, variant out of bounds`.

The two `--summary-only` commands were run for this guide. The small Docker run was **not**, because Docker was down that day.

---

### Step 7: New benchmark methods: `Guards` (commit `0db5aa3`, 25 Nov; decision D12)
**Why.** JPAMB has few `int` guards before divisions and asserts, which are the places where rewrites matter. We added 15 methods in
five patterns fixed in advance: guarded division, range checks before array accesses, decidable branches, assertions after branches,
and else-if chains.

**Files.**
- (A) `cases/jpamb/cases/Guards.java`: 15 methods, 31 `@Case`s. `assertDerivedRange` (line 137) is the paper's worked example.
- (M) `cases/jpamb/Runtime.java`: registers `Guards` in `caseclasses`.
- (A) `experiments/extend_benchmark.py`: adds coverage entries for Guards to `target/stats/benchmark.sexp`, and checks that the 411 old entries are unchanged.
- (M) all `project/step3–6/*`: steps 3–6 were rerun on 160 methods.
- (A) `project/step7/<analyzer>/report.sexp`: scores on 160 methods.

**State after.** 160 methods and 408 sites. Scores: sign **357.60**, sign-narrow **367.25**, interval **364.01**.

**Run it.**
```bash
uv run jpamb checkhealth
uv run jpamb analyse --report build/guide/sign/report.sexp $S/static-sign      # Total 357.60
```
Rebuilding the benchmark (`uv run jpamb build`) needs Docker, and its test phase hangs on `Loops.forever`. You don't need it: `target/` is committed.

---

### Step 8: Experiments and statistics (commits `5167ea8`, `759c8a2`, `ab630de`, 25 Nov; decisions D10, D11, D17)
**Why.** This step answers RQ1 (effectiveness), RQ2 (cost) and RQ3 (validity) with numbers, and writes every number the paper uses.

**Files (all in `experiments/`).**
- (A) `run.py`: analyzes every original and every valid variant once, with all 3 analyzers, and prints the inconsistent variants.
  It writes `results/outcomes.json`.
- (A) `stats.py`: for each strategy, seed (10) and budget, takes the first N sites and counts the **distinct** inconsistencies.
  A distinct inconsistency is a tuple (analyzer, method, rule, outcome set before, outcome set after).
  It then runs the Mann–Whitney U test and Â12, and writes `results/stats.json`.
- (A) `cost.py`: reruns the *whole* pipeline into `build/cost`, times each stage, and checks that the rerun equals the committed files (RQ2).
- (A) `paper_numbers.py`: writes `paper/generated/numbers.tex` (140 macros) and the tables `tab-rq1`, `tab-inconsistencies`, `tab-overview`.
  **No number in the paper is typed by hand.**
- (A) `solutions/static/tests/test_predict.py`: checks that the analyzer function the experiments use gives the same answers as the scored reports.

**State after (the result).**
- Pool: **5** distinct inconsistencies.
- Means per run at N = 204: random 3.1, syntax 3.6, guided 0.3, guided-strict 0.0, settled 5.0. Guided vs. random: p = 0.002, Â12 = 0.10.
- Cost: 234.6 s in total, of which validation takes 232.5 s and the guide 0.3 s.

**Run it.**
```bash
solutions/static/.venv/bin/python experiments/run.py -o build/guide/outcomes.json        # ~2 s
uv run experiments/stats.py --outcomes build/guide/outcomes.json -o build/guide/stats.json
uv run python experiments/paper_numbers.py     # rewrites paper/generated/ from the committed results
git status paper/generated                     # should show no change: the numbers are reproducible
uv run python experiments/cost.py              # FULL rerun, needs Docker, about 4 minutes
```

**What you should see.**
- `run.py` prints the 6 inconsistent (analyzer, variant) pairs: `Guards.java:138/139` for sign-narrow, and `Loops.java:19/27` for both sign analyzers.
- `stats.py` prints the table `random 3.1 … syntax 3.6 … guided 0.3`, and then `guided vs random: p = 0.002, A12 = 0.10`.
- `paper_numbers.py` prints `140 macros; tables: …`, and git shows no change.

---

### P1–P5: The paper (26–29 Nov)
- `paper/main.tex` is the ACM template with one file per section in `paper/sections/`. The figure is `paper/figures/pipeline.tex`.
- `paper/bibfile.bib` holds only verified references.
- It is compiled in Overleaf: upload `paper/`, with `main.tex` as the main file. There is no local LaTeX.
- The order of work was:
  - related work first, with every citation checked;
  - then Background, Overview, Approach and Implementation;
  - then Evaluation, Threats, Conclusion and Abstract;
  - finally, cuts to fit 10 pages.

  Each section was reviewed, and every number was checked against `experiments/results/`.

---

## 6. Try it yourself (10 minutes): see an inconsistency with your own eyes

```bash
# 1. The original method (Loops.java, lines 17–21):
sed -n 17,21p cases/jpamb/cases/Loops.java          # int i = 1; while (i > 0) {} assert false;

# 2. Its R2-strict variant (made in step 6, kept in build/variants/):
diff cases/jpamb/cases/Loops.java \
     build/variants/cases_jpamb_cases_Loops_java_19_12_R2_strict/src/jpamb/cases/Loops.java
#   19c19:  while (i > 0) {}   --->   while (i >= 1) {}

# 3. Analyze the original and all its variants with the 3 analyzers:
solutions/static/.venv/bin/python experiments/run.py --only neverAsserts -o build/guide/try.json
#   static-sign        Loops.java:19:12:R2-strict  settled   ['*'] -> ['*', 'assertion error']
#   static-sign-narrow Loops.java:19:12:R2-strict  settled   ['*'] -> ['*', 'assertion error']

# 4. The worked example from the paper:
solutions/static/.venv/bin/python experiments/run.py --only assertDerivedRange -o build/guide/try2.json
#   static-sign-narrow Guards.java:138:9:R2-strict  uncertain ['ok'] -> ['assertion error', 'ok']
#   static-sign-narrow Guards.java:139:14:R2-strict settled   ['ok'] -> ['assertion error', 'ok']
```

**Why this happens.**
- The sign domain knows `i ∈ {+}`. `{+} > 0` is always true, so the assert is unreachable. But `{+} >= {+}` is unknown, because 1 and 2 are both "+".
- The interval guide knows `i ∈ [1,1]` and decides both forms, so it calls the site **settled**. That is why `guided` never picks it.

`build/variants/` exists only after a validation run. If it is missing, run step 6 with Docker first, or read the `diff` in the paper (§6.6).

---

## 7. Tests and lint, all at once

```bash
(cd solutions/static && uv run pytest -q)       # 33 passed
(cd solutions/metamorphic && uv run pytest -q)  # 79 passed
uv run ruff check .
```

At the repo root, `uv run pytest` can fail with a stale `.venv` shebang. Use `uv run python -m pytest` there.

---

## 8. Troubleshooting

| Problem | Fix |
|---|---|
| `metamorphic-validate`, `cost.py` or `jpamb build` fail with a Docker error | Start Docker (`sudo systemctl start docker`) and pull `ghcr.io/kalhauge/jvm2json:jdk-latest` |
| `jpamb build` hangs | Known: its test phase hangs on `Loops.forever`. `target/` is committed, so you don't need to rebuild |
| `…/.venv/bin/static-sign: not found` | Run `uv sync` inside `solutions/static` (and `solutions/metamorphic`) |
| `experiments/run.py` finds no variants | `build/variants/` is made by validation (step 6); run it first |
| A number in the paper looks wrong | Never edit `paper/generated/`; rerun `experiments/paper_numbers.py` |

---

## 9. Where every paper number comes from

```
cases/ + target/ ──► static-export ──► project/step3 ──► metamorphic-sites ──► project/step4
                                                                         │
     metamorphic-select ──► project/step5          metamorphic-validate ──► project/step6 (+ build/variants)
                  │                                                    │
                  └──────────► experiments/run.py ──► results/outcomes.json
                                experiments/stats.py ──► results/stats.json
                                experiments/cost.py  ──► results/cost.json
                                experiments/paper_numbers.py ──► paper/generated/*.tex ──► the paper
```
