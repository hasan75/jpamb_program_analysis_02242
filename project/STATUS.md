# Project status

Checklist of the build steps in `WORKFLOW.md` §3 (order from `DECISIONS.md` D9).
Claude updates this at the end of every session: tick what's done, add a short
note, and keep "Next" current.

Last updated: 2026-11-29 (10 p length pass)

**Next:** submit (deadline 29 Nov 2026). Presentation 6 Dec 2026.

### Length: body <= 10 p excluding references (user, 2026-11-29)
2026-11-29: before this pass the body ended ~2/3 down p. 12 of the 13 p
Overleaf PDF (~11.65 p). Cut ~1,000 words (5,509 words in `sections/` now)
and `tab:analyzers` (now one sentence in §2.3); `rabin2021` no longer cited;
cuts 6-11 below applied, cut 12 (no-Guards block of `tab:rq1`) kept in
reserve. Estimated ~2.0 p saved. **Recompile in Overleaf to confirm**
References start on p. 10 or earlier; if not, apply cut 12 via
`experiments/paper_numbers.py`.
2026-11-29: conclusion future work now names a guide that scores uncertainty
in several domains (incl. the analyzer's own); same length as before.

2026-11-29 (second pass): Overleaf showed ~0.45 p over; cuts applied,
including cut 12 (no-Guards rows of `tab-rq1` removed in `paper_numbers.py`,
result now in the §6.3 text). `paper-reviewer` (§6, §7, §9) and
`results-checker` fixes applied. **Overleaf 2026-11-29: body ends on p. 10,
References start on p. 11 (11 p total); no `??`, no TODO; every edit present.**

### (Superseded) Length: ACCEPTED at 13 p (user, 2026-11-28)
2026-11-28: Overleaf gives **13 p incl. references** after cuts 1-5; the user
accepts this length. No further cuts; cuts 6-12 below are not applied.
Overleaf 2026-11-25: **13 p incl. references**, without a contribution table.
The 14 references are cited and needed; trim the body, not the bibliography.
PPPA'24/'25 papers run 9-14 p (median 11) with 3-22 references (median 7.5),
and none of them has a member-contribution table.
2026-11-25: no hard 11 p cap any more; only no-loss cuts wanted. The paper now
has four group authors; no contribution table (D1).
Cuts 1-5 APPLIED 2026-11-25 (about 330 words and the `lst:loops` float, ~0.6-0.7 p);
cuts 6-12 deliberately kept (content, not repetition). Recompile in Overleaf.
Ranked cuts (saving per content lost; `paper-reviewer`):
1. Merge Gap and Related Work overlap: Gap keeps one clause per work + why it
   does not apply; drop Related's "Earlier DTU work" paragraph and its
   metamorphic-testing sentence. ~250 words, 0.4 p, no loss.
2. Threats: replace repeats of RQ3, line-flag, post-hoc and no-Guards
   sentences by references. ~170 words, 0.3 p, no loss.
3. §6.6: shorten the hypothesis paragraph to two sentences and the
   rule-by-rule paragraph to ~60 words. ~200 words, 0.3 p, low loss.
4. Inline `lst:loops` as one line of code. ~0.15 p, low loss.
5. Intro Evaluation paragraph: drop the mutant clause, one-clause mechanism.
   ~90 words, 0.15 p, low loss.
6. Drop `tab:analyzers` (Background). ~0.2 p, low loss.
7. Compress §5 Implementation (keep PC-to-line mapping and footnote).
   ~130 words, 0.2 p, low loss.
8. Background Domains paragraph: keep the sign-overflow sentence, cut
   per-operator arithmetic. ~60 words, 0.1 p, low loss.
9. §4.5 input tiers: keep tiers 1-2 and the aim. ~90 words, 0.15 p, medium.
10. §3 Selection paragraph: keep only the hint sentence. ~40 words, 0.07 p.
11. Drop `rabin2021`. ~0.08 p, low loss.
12. Reserve: no-Guards block of `tab:rq1` as one sentence. ~0.15 p, medium.
Cuts 1-11: ~2.1 p. Do not cut the equivalence arguments, the widening
termination argument, or §3 (rubric rows).

---

## Build

- [x] **0. Baseline**
  - Assignment code committed (`a3885e4`), the starting point for the project.
  - Baseline `jpamb analyse` report of the current sign analyzer in
    `project/baseline/report.sexp` (console output in `analyse-output.txt`).
    Total score **322.97**. Weakest categories: divide by zero (found 32,
    missed 34) and infinite loop `*` (found 5, missed 50), which narrowing
    and the interval domain should improve.
  - Known: Docker daemon not running yet; `jpamb build` (needed from step 4 on)
    will fail until it is started.
- [x] **1. Sign narrowing + entry points** (D7)
  - `SignSet.refine` (narrowing) in `abstractions.py`; stack values carry the local
    they were loaded from (`State.origins`), so a branch refines that local.
  - Programs `static-sign` (no narrowing) and `static-sign-narrow` replace
    `static-analysis`. `static-interval` is added in step 2, once `Interval` exists.
  - Reports in `project/step1/`: `static-sign` **322.97** (identical to the
    baseline), `static-sign-narrow` **329.01**. Divide-by-zero false positives
    34 → 25, assertion error 23 → 22; no category found fewer real outcomes.
  - Fixed: `java_compare` did not handle `CmpOpr.Is` (null checks), so
    `test_signset_compare` failed; now treated as `Eq` (null is encoded as 0).
    Score unchanged. Tests: 10 pass, 3 interval stubs skipped.
  - Noticed: the harness `CmpOpr` has no `isnot`, though 5 decompiled
    instructions use it (`src/jvm/opcode.py`, not our code). Not fixed.
- [x] **2. Interval domain, worklist, widening** (D8)
  - `Interval` in `abstractions.py`: lattice, overflow-safe arithmetic (a result
    that leaves int32 becomes top), `compare`, boundary `refine` (no holes, D8),
    and `widen`. The interpreter in `static.py` now takes the domain as a
    parameter; it widens at loop heads (targets of backward edges).
  - Program `static-interval` (interval, narrowing, widening). All three analyzers
    of D7 now exist.
  - Reports in `project/step2/`: `static-sign` **322.97** and `static-sign-narrow`
    **329.01** (both unchanged from step 1), `static-interval` **325.27**. Found
    counts are equal in every category (no real outcome lost).
  - Interval vs. sign-narrow differ on 10 methods. Interval removes the false
    assertion error in `MagicConstants.unreachableRange` (`n > 100 && n < 50`).
    Sign-narrow removes false divide-by-zero alarms behind `n != 0` guards (e.g.
    `Dependent.safeDivByN`, `Simple.guardedDivision`, 4 `Extended.safe*`), which
    intervals cannot express (D8). So neither analyzer is uniformly more precise.
  - All 145 methods reach a fixpoint within the step cap, in both domains.
    Tests: 25 pass (interval lattice/Galois tests un-skipped, new soundness tests
    for arithmetic, compare, refine and widen).
- [x] **3. Abstract-state export, uncertain sites** (D14)
  - `solutions/static/src/export.py`, program `static-export`: runs the analyzer
    (default `static-interval`) on every benchmark method and writes, per method,
    the state at every instruction, its source line, the outcomes, and the sites
    (branch, divisor, array, goto) with an `uncertain` flag and the operand
    intervals and their locals (for input synthesis in step 6).
  - Line numbers: the decompiled JSON has a line table (`code.lines`). Its
    `offset` is the **instruction index** (same as `PC.offset`), not the byte
    offset in `Opcode.offset`; checked on `Dependent.safeDivByN` and over all
    sites (every branch and divisor site lands on a source line with a
    comparison or `/`/`%`). A condition split over several lines maps to the
    statement's first line.
  - Export in `project/step3/static-interval-states.json` (summary in
    `export-output.txt`): 145 methods, all at a fixpoint, outcomes identical to
    the step 2 `static-interval` report. 101 methods have an uncertain site.
    Sites: branch 232 (170 uncertain), divisor 65 (52), array 78 (78),
    backward/forward goto 43 (never uncertain). Analysis time 0.04 s in total.
    The `seconds` fields change on every run.
  - Tests: 30 pass (5 new in `tests/test_export.py`).
- [x] **4. Site finder + rewrite rules 1–2** (D6), audited by `rewrite-auditor`
  - New package `solutions/metamorphic/` (tree-sitter, as in `solutions/syntactic`),
    program `metamorphic-sites`. `javaexpr.py` checks the shared precondition
    (pure `int` operands, types from the method's declarations, fields never
    trusted); `rules.py` has R1 `invert` and R2 `swap`, `strict`, `split`, each
    with its equivalence argument; `sites.py` finds the sites in the 145
    benchmark methods, joins them to the step 3 export by line, and `apply`
    makes a variant (one rewrite per variant).
  - Output in `project/step4/sites.json` (summary in `sites-output.txt`):
    344 sites in 85 methods (all 145 methods matched to their source).
    R1-invert 64, R2-swap 153, R2-strict 70, R2-split 57. 317 are uncertain
    (74 methods). Most int comparisons in JPAMB are on unconstrained parameters,
    so few sites are settled; this matters for how much guidance can help (RQ1).
  - 19 sites (all in `BitOperations`) cannot be joined: the analyzer does not
    support `bitopr`, gives up with all outcomes and exports no states there.
    They count as not uncertain.
  - Rejected by the precondition: `char[]` comparisons (`Arrays`), method calls
    (`"fuzz".equals(name)`, `smith.draw()`), boolean conditions (`if (b)`),
    `i++ != 0`.
  - Not compiled yet (Docker is down, no local `javac`); compiling every
    variant is part of step 6. All variants re-parse without errors.
  - Audit (`rewrite-auditor`): no wrong rewrite among the 344 sites. It found
    three precondition gaps on Java outside the benchmark, now closed and each
    covered by a test: (1) pattern variables (`o instanceof Double d`) were not
    recorded as declarations; (2) a name used outside its `int` local's scope
    could be an interface constant or inherited field; (3) tree-sitter fails on
    some valid literals (`0_10`) and the rewrite dropped tokens. Fixes: names
    are resolved by scope (an `int` declaration must enclose and precede the
    use), pattern/lambda binders count as non-`int`, interface/enum/record
    names count as fields, methods with a parse error are skipped, and local
    enum/interface bodies are not searched. The site set did not change.
    Tests: 54 pass.
- [x] **5. Random / syntax-based / guided selection** (D15)
  - `solutions/metamorphic/src/selection.py`, program `metamorphic-select`:
    strategies `random`, `syntax`, `guided`, `guided-strict`; each gives an
    ordering of all 344 eligible sites per seed (0-9); N = 172 / 86 (D11).
  - Output in `project/step5/selections.json` (summary in
    `selections-output.txt`). Two runs give identical orderings.
  - At N = 172 (mean over seeds, uncertain hit / strict hit): random 158.0 /
    94.5, syntax 148.2 / 77.2, guided 172 / 102.7, guided-strict 172 / 172.
    Syntax hits fewer candidates than random: closeness to `/`/`assert` does
    not predict uncertainty here.
  - Tests: 63 pass in `solutions/metamorphic` (9 new in `test_selection.py`).
  - Noticed: the root `.venv/bin/pytest` has a stale shebang (repo moved), so
    `uv run pytest` fails at the root; `uv run python -m pytest` works
    (134 pass, 2 skipped). Three Markdown files in `assignment-guide/` and
    `course-notes/` fail `ruff format --check` (not project code).
- [x] **6. Validation: compile + synthesized inputs** (D16), reviewed by `rewrite-auditor`
  - Program `metamorphic-validate` (`validate.py`, harness `java/Validate.java`).
    Variants, compiled classes and decompiled JSON go to `build/variants/<vid>/`
    (gitignored, rebuilt by the program); step 8 analyzes the decompiled JSON.
  - Output in `project/step6/validation.json` (summary `validation-output.txt`):
    344 of 344 compile, **344 valid**, 0 discarded, 0 bytecode-identical to the
    original (on the extended benchmark after step 7: 408 of 408). 1-128 inputs per method. Original condition takes both values on
    the inputs for 138 sites, one value for 1, unknown for 205 (operands assigned
    in the method, or not plain parameters).
  - Mutants (`mutants.json`, `mutants-output.txt`): 217 wrong rewrites, 190
    killed; 25 equivalent (`equivalent-mutants.json`), so **190 of 192**
    non-equivalent killed. The 2 survivors (`Dependent.java:60`, `:79`) need
    coordinated values in two or three parameters.
  - The auditor's review found 10 missed mutants in the first run (array lengths,
    shifted/complemented constants, `int[]` and `Smith` inputs, missing zero base);
    the source-constant tier fixed 8. It found no way for a wrong rewrite to be
    reported valid by mistake.
  - Tests: 76 pass in `solutions/metamorphic` (13 new in `test_validate.py`).
- [x] **7. New benchmark cases** (D12)
  - `cases/jpamb/cases/Guards.java`: 15 methods, 31 cases, five patterns fixed in
    advance (D12); registered in `Runtime.caseclasses`. All 31 cases give their
    annotated outcome; old class files unchanged by the build.
  - `jpamb build`'s test phase hangs on `Loops.forever` (container not stopped
    on timeout); cases checked in one container instead. Coverage entries for
    Guards added to `target/stats/benchmark.sexp` by
    `experiments/extend_benchmark.py` (411 old entries checked unchanged).
    `checkhealth` passes.
  - Scores (`project/step7/<analyzer>/report.sexp`), 160 methods:
    `static-sign` 357.60, `static-sign-narrow` 367.25, `static-interval` 364.01
    (same order as on 145 methods; no category found fewer outcomes).
  - Steps 3-6 rerun into their folders: 160 methods; 408 sites (368 uncertain,
    `guided-strict` 215); N = 204 / 102; at N = 204 guided 204 vs random 183.4
    uncertain hits. All 408 variants compile and are valid. Mutants: 260, 31
    equivalent (6 new in Guards, added to `equivalent-mutants.json`), 227 of 229
    non-equivalent killed (survivors: the two `Dependent` ones).
  - `solutions/static/tests/test_export.py` no longer hard-codes 145 methods.
- [x] **8. Experiments + statistics** (D10, D11, D17)
  - `static.predict` + `ANALYZERS` shared by the CLI and the experiments;
    `tests/test_predict.py` checks it equals the step 7 reports (160 methods,
    3 analyzers).
  - Post-hoc strategy `settled` (D15) added; step 5 rerun, the four
    pre-registered orders unchanged (test).
  - `experiments/run.py` (outcomes of every original and valid variant per
    analyzer, `results/outcomes.json`), `stats.py` (distinct D10 tuples per
    strategy/seed/budget, all and without Guards, Mann-Whitney U + A12,
    `results/stats.json`), `cost.py` (reruns the pipeline into `build/cost/`,
    times each stage, checks the rerun reproduces steps 4-6 and the outcomes:
    all reproduced; `results/cost.json`), `paper_numbers.py`
    (`paper/generated/numbers.tex`, `tab-rq1`, `tab-inconsistencies`,
    `tab-cost`; deterministic).
  - Result (D17): pool of **5** distinct inconsistencies, all R2-strict, none
    for `static-interval`; 4 of 5 at settled sites. At N = 204 (mean total
    distinct over 10 seeds): random 3.1, syntax 3.6, guided 0.3,
    guided-strict 0.0, settled (post-hoc) 5.0; guided vs random p = 0.002,
    A12 = 0.10. Same direction without Guards and at 25%.
  - Cost: validation 232 s of 234 s total; guidance (export) 0.3 s.

## Paper (`paper/`, compiled in Overleaf)

- [x] **P1. Skeleton** (acmart, one file per section, layout from `PAPER-STRUCTURE.md`)
  - `paper/main.tex`, `sections/*.tex` (placeholders), `figures/pipeline.tex`
    (TikZ, Fig. 1), `generated/numbers.tex` (stub), `README.md`. Not yet
    compiled in Overleaf.
  - Section plan (D13, DECIDED) designed for this project in `PAPER-STRUCTURE.md`. Verified
    BibTeX for the two cited DTU papers (PDFs in `proposal/references/`) is in §3.
- [x] **P2. Gap + Related Work** (`literature-scout` first)
  - 2026-11-25: `literature-scout` checked one-line descriptions of all cited
    papers (interrogation testing is single-analyzer metamorphic testing, not
    differential; Statfier tests PMD, SpotBugs, Infer, SonarQube, CheckStyle at
    warning lines + backward slices). JPAMB cited as software
    (`kalhauge2026jpamb`, from `CITATION.cff`). Gap and §8 written, reviewed
    (major revisions) and revised.
  - `literature-scout` done: 11 verified entries in `paper/bibfile.bib`.
    **Statfier** (Zhang et al., ESEC/FSE 2023) already tests static analyzers
    with semantics-preserving transformations and picks sites from the
    analyzer's own warning locations; Gap/Innovation must state our difference
    (sites from a separate interval analysis's abstract state; abstract
    interpreters predicting outcome sets; comparison with random and
    syntax-based selection under one budget).
- [x] **P3. Background, Overview (worked example + pipeline figure), Analysis-Guided Rewriting, Implementation**
  - 2026-11-25: §3 Overview written (worked example
    `Guards.assertDerivedRange`, generated `tab-overview` with assertions in
    `paper_numbers.py`), reviewed (minor revisions) and checked by
    `results-checker`.
  - Background drafted, reviewed (`paper-reviewer`: major revisions), revised
    against the code; per-analyzer method counts now from macros. Open: JPAMB
    citation.
  - §4 Approach and §5 Implementation drafted (2026-11-25). §4 reviewed
    (`paper-reviewer`: major revisions) and revised: D8 wording of the guide,
    site = (node, rule), table widths, no proposal references, guided-strict
    labeled as a sensitivity variant, input-tier wording, coverage claim now
    measured (`\NumCondBoth` etc.). Still ~2.5 p (budget 2.2): trim in P5.
    For Threats (§7): methods with non-int parameters validated on case inputs
    only (`\NumOneInput` methods have one input); line-level uncertainty join;
    loop rule out of scope; guided-strict and settled defined after seeing
    data. `evaluation.tex` skeleton still mentions a time budget: rewrite RQ2
    as the cost table (D11).
- [x] **P4. Evaluation (RQ1–RQ3), Threats to Validity, Conclusion, Abstract**
  - 2026-11-25: Abstract and Conclusion written; whole-paper consistency
    pass (guide wording, "candidate"/"strict candidate", "pool" and "run"
    defined, "should" not "must", no proposal references, RQ2 answer).
  - 2026-11-25: §6 Evaluation (RQ1 negative as planned, exploratory `settled`,
    RQ2 cost in text, RQ3, §6.6 mechanism with generated evidence:
    `\NumStrictCrossZero`, Bonferroni check) and §7 Threats (internal,
    construct, conclusion, external) drafted, reviewed (major revisions) and
    revised; §1 Introduction complete. `results-checker` run on the whole
    paper. Open: Abstract, Conclusion.
- [x] **P5. Final pass** (`paper-reviewer` + `results-checker`, no `\todo{}`)
  - 2026-11-28: length done: 13 p incl. references in Overleaf, accepted by
    the user (D3); no `\todo` left. Not yet run: final `results-checker` and
    `paper-reviewer` pass on the whole paper (the user does these).
  - 2026-11-28: checked against the course guide "How to Write a Good Paper";
    structure matches it. Applied: §1 Innovation states the hypothesis after
    "In this paper" and refers to Fig. 1 (`fig:pipeline`); §6 opens with a
    one-sentence summary; §5 Implementation cut to two paragraphs (375 to 342
    words, no content lost). Not done: stating the claimed grading rows
    (skipped by the user; D2 still PENDING). Recompile in Overleaf to confirm
    13 p.
  - 2026-11-28: active-voice pass (Orwell's rules, course guide "use we"):
    11 passives rewritten as "we …" or with the rule/precondition as subject,
    in the abstract and §4 (sites, precondition, R1, budget, validation,
    inputs). Same meaning, same length. Passives where the doer does not
    matter ("ties are broken") are kept.
  - 2026-11-29: final Overleaf PDF checked: 13 p, no undefined references,
    citations or TODOs, all edits present; every generated number used in the
    paper appears in the PDF, and rerunning `experiments/paper_numbers.py`
    leaves `paper/generated/` unchanged.
  - 2026-11-29: final `results-checker` (all numbers traced, `paper/generated/`
    current) and `paper-reviewer` (ready after fixes) run on the whole paper.
    Applied all their fixes, same length: E1-E8 (three sites per condition,
    "may reach line 138", conclusion "not only", "occur only at settled
    sites", guided-strict/settled timing, strict-candidate definition matches
    `selection.py`, `\cref{sec:sites}` in Threats, join rule matches
    `sites.py`), C1-C6 (hypothesis "more inconsistencies within the same
    rewrite budget" in intro and conclusion, guide named once, planned tests
    named, two vague "it", Background last sentence), M1-M3 (active voice,
    "distinct"). D17 p-value corrected.
  - 2026-11-29: recompiled in Overleaf: 13 p, no undefined references; a word
    diff against the previous PDF shows exactly these edits and nothing else.
    P5 done; the paper is final.

## Open questions

- D2 grading scope: waiting for the user.
- Confirmed 2026-11-23: R2-split includes `==` (D6), and sites without an
  abstract state are eligible but not guided candidates (D14).
- Confirmed 2026-11-25: `guided` keeps D14; `guided-strict` added as a
  sensitivity check (D15).
- D12 upstream PR for new cases: decide later.

## Known issues

- The sign domain ignores int overflow (`MAX + 1` is reported as `{+}`), so it is
  unsound there; it is the assignment's design and is not changed, so that
  `static-sign` keeps its baseline score. The interval domain handles overflow.

- `.gitignore` ignores `*.sexp` everywhere except under `project/`
  (`!project/**/*.sexp`), so the analyzer reports there are committed.
