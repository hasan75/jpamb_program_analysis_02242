# Study guide: Afonso (s263162)

## Your rows (17 points, cap 10)
| Row | Pts | What you claim |
|---|---|---|
| NTS | 7 | **Test synthesis and validation**: inputs from the guide's intervals; checking that all 408 variants behave like the original |
| PWP | 2 | Paper writing |
| PEX | 2 | Illustrating examples (shared with Hasan) |
| PRW | 6 | Related work: Kaindlstorfer 2024, Zhang 2023 (Statfier), Le 2014 (EMI), Donaldson 2017 (GLFuzz), Chand 2024, Domingues 2025 |

Read first: paper §4.5 (validating variants), §6.5 (RQ3), §6.4 (RQ2 cost), §7 (threats), §8 (related work).
Code: `solutions/metamorphic/src/validate.py` (`synthesize`, `int_values`, `run_method`), `solutions/metamorphic/java/` (the Java harness).

## Concepts you must be able to explain

**Why validate at all?** The equivalence argument, the precondition check and the rewriter can each be wrong. A wrong
rewrite would create a fake inconsistency. So every variant is compiled and tested *before* it is analyzed.

**Valid variant.** It compiles, and on **every** test input it gives the same outcome as the original. When the outcome is
ok, it must also give the same return value. Variants whose bytecode equals the original are flagged, because they can't expose anything (there were 0).

**Input synthesis (per method, deterministic, capped, in priority order).**
1. The inputs of the method's annotated `@Case`s.
2. For each `int` parameter, varied one at a time from each case input and from all zeros:
   - the **bounds of its interval from the guide** at each branch and division site, and their neighbors;
   - the **compared constants ±1**;
   - **0, ±1, and the 32-bit extremes** (MIN_VALUE, MAX_VALUE).
3. Further literals of the method, then random values.

Methods with non-integer parameters get their case inputs plus simple arrays and random-object inputs.
**Goal:** make each rewritten condition both true and false, and hit the boundary where an off-by-one rewrite would differ.
This is "analysis-informed" because the interval bounds come from the abstract state.

**How it runs (§5).** All Java runs in the benchmark's Docker image. A small Java harness loads the original and each variant
in **its own class loader** inside one long-running container, and runs every input on both.
- Assertions are enabled.
- There is a time limit per input. If both versions time out, that counts as equal.

**Results (RQ3).**
- All **408** variants compile and agree, so 0 are discarded.
- For conditions that read only unassigned parameters, the inputs make the condition both true and false in 182 variants, and only one value in 1.
  For the other 225, this is not measured.
- Answer: every variant passed; the evidence is weaker for methods with non-integer parameters.

**Cost (RQ2).** Validation dominates: **232.5 s of 234.6 s**. The guide takes only 0.3 s.

**Wrong-rewrite check (Aunoy's 3 points, but know the headline).** 260 deliberately wrong rewrites were made:
31 are equivalent, and the inputs reject **227 of the other 229**.

## Your PRW papers (§8, and the intro gap)
- **Kaindlstorfer et al. 2024** (interrogation testing): adds, strengthens or weakens *assertions* for 8 C/C++ analyzers
  (including the abstract interpreters Clam and MOPSA). It changes the specification; our rewrites preserve behavior.
- **Zhang et al. 2023, Statfier**: semantics-preserving transformations at *warning lines* of PMD, SpotBugs, Infer, SonarQube
  and CheckStyle. It uses the analyzer's own warnings. Our analyzers predict outcome sets, not warning lines, so we pick sites from a fixed analysis's abstract state.
- **Le et al. 2014, EMI**: prunes code that is not executed on given inputs and compares compiled outputs. It uses coverage to choose where to mutate, like our guide.
  Its authors suggest adapting the idea to analysis systems.
- **Donaldson et al. 2017, GLFuzz**: semantics-preserving transformations of graphics shaders; compares rendered images.
- **Chand et al. 2024** (earlier DTU work): renamings as a robustness check. They aren't placed by any analysis and leave the bytecode unchanged.
- **Domingues et al. 2025** (earlier DTU work): use abstract states to choose *fuzzer inputs*, not code changes. Runtime inputs can't change a static analyzer's answer.

## Likely questions
1. *Is testing a proof of equivalence?* No. It is evidence. The guarantee comes from the precondition plus the per-rule argument; testing catches implementation bugs.
2. *Why the interval bounds?* An off-by-one rewrite such as `x > 5` → `x >= 5` differs only at x = 5. The bounds and constants ±1 hit exactly those points.
3. *Why compare return values, not just outcomes?* It is stricter: a wrong rewrite might still terminate normally but return something else.
4. *Why one class loader per version?* The original and the variant have the same class name. Separate class loaders let both run side by side in one JVM per method, instead of starting a new JVM for every variant.
5. *What can the inputs miss?* Coordinated values in several parameters, because the synthesis varies one parameter at a time. That is how 2 wrong rewrites in `Dependent` survive.
