# Making compile-time cost a measured property

A working record of how this suite came to exist: what we set out to measure, the assumptions that
turned out to be wrong, the gotchas that cost real time, what we found, and what we changed as a
result. Written to be mined for talks and articles, so every claim carries the number behind it and
names the configuration it came from.

Unless stated otherwise, numbers are clang++-21, `-std=c++26`, libc++, `-O2 -DNDEBUG`, against
mp-units master.

---

## 0. Where this came from

None of this was planned. It started on Discord on **20 July 2026**, when **Chip Hogg** — author of
[Au](https://aurora-opensource.github.io/au/) — posted preliminary compile-time measurements for every
library on Au's comparison page, and asked:

> *"@Mateusz Pusz, I take it the posture for mp-units is that modules are what will bring good build
> time performance?"*

mp-units was last by a wide margin. His numbers, gcc-12 / C++20 / release, on an uncontrolled laptop
and explicitly flagged as provisional:

| library | total | headers | use | examples covered |
|---|---:|---:|---:|---:|
| SI (bernedom) | +261 ms | +260 | +2 | 4 / 15 |
| Boost.Units | +411 ms | +399 | +10 | 15 / 15 |
| Au | +463 ms | +414 | +35 | 15 / 15 |
| nholthaus/units v2 | +1787 ms | +1791 | +0 | 6 / 15 |
| **mp-units** | **+4518 ms** | **+4474** | **+74** | 15 / 15 |

Per-example, mp-units ran 4055–5118 ms against Au's 337–630 ms — roughly **10×**, consistently, with
no example bucking the trend.

Three caveats belong with those numbers, and the third is the one that gets dropped every time this
kind of table is quoted.

The test programs were AI-generated and unreviewed — Chip said so up front, twice. The coverage column
is not decoration: SI expresses 4 of the 15 examples and nholthaus 6, so their totals describe a
smaller job than the rest.

And **"15 / 15" does not mean two libraries were asked to do the same amount of work.** The corpus was
written to exercise **Au's** feature set — reasonably, since it lives on Au's comparison page. Au
scoring 15/15 means the examples cover Au. mp-units scoring 15/15 means mp-units can *also* express
them, because it is a superset. What the examples never touch is most of what mp-units is: full
quantity-kind safety, the ISQ hierarchy, quantity specs and their conversion rules, quantity
character, quantity points and origins. That machinery is in the headers whether an example asks for
it or not, so mp-units pays for capability the benchmark does not measure. **It is more expensive by
construction, not by inefficiency** — a benchmark built from mp-units' feature set would report the
other libraries as unable to express most of it, which is the same information wearing a different
sign.

That is not a defense, it is a methodological point worth a slide of its own: **a cross-library
comparison corpus silently encodes the feature set of whoever wrote it.** The number you actually want
is cost *per unit of capability* — and the usual objection is that no such unit exists.

Except one does, and it is already published. mp-units' write-up on
[safety levels in units libraries](https://mpusz.github.io/mp-units/latest/blog/2026/03/23/understanding-safety-levels-in-physical-units-libraries/#c-libraries)
defines six tiers:

| level | guarantee | who implements it |
|---|---|---|
| 1 | dimension safety | all of them |
| 2 | unit safety | all of them |
| 3 | representation safety (overflow, truncation) | mp-units, Au (Au stricter, via a heuristic threshold) |
| 4 | quantity **kind** safety (Hz vs Bq, Gy vs Sv) | mp-units only, and only mp-units fully |
| 5 | quantity safety (hierarchies, equations) | mp-units |
| 6 | mathematical space safety (points, deltas, origins) | mp-units |

Now the table has a denominator. The Au corpus exercises roughly levels 1–3, because that is what
every library in the comparison can express. So the measurement is **mp-units' level-6 headers
compiling level-2 code, against Boost.Units' level-2 headers compiling level-2 code.** Levels 4, 5
and 6 are present in every byte of those headers and are never asked to do anything.

That reframes the 10× from an indictment into a question worth answering: *what does each safety level
cost?* Which is a corpus axis this suite does not yet have and should — a set of workflows solving the
same problem at each level, so the price of kind safety is a number instead of an argument. It is also
the honest way to advise a user: if you only need level 2, you should be able to see what levels 4–6
are costing you, and mp-units should be able to tell you whether they can be excluded from a build.

Until that exists, the two defensible options are: compare a library against *itself* over time (what
this suite does), or state plainly which levels the corpus exercises and which it ignores.

What the table did establish, and this part is solid and independent of any of the above, is the
**shape**: for every library, cost is overwhelmingly *headers*, not *use*. mp-units' own split is
4474 ms of inclusion against 74 ms of use.

That shape is the whole reason `scaling/` exists (§4). It also means the headline number is dominated
by *which headers you include* — which is a usage question, not a library-quality question. Hence
Mateusz' first response: `si.h` and `isq.h` are the expensive ones, `<format>` is another, and
fine-grained headers exist.

Chip tried it. The **"lean"** approach — fine-grained headers, no `unit_symbols.h` — **cut the time
roughly in half**, landing mp-units near nholthaus. It also confirmed the trade-off honestly: without
unit symbols you write clunkier code. So "go lean" is real advice with a real cost, and knowing the
exact exchange rate is something only measurement gives you.

### The finding that made a suite necessary

Then Chip ran the same corpus against master as a 2.6.0 preview, interleaved, 5 reps, median across
23 examples:

| config | 2.5.0 | master `bd05df6` | delta |
|---|---:|---:|---:|
| default | 3936 ms | 4345 ms | **+409 ms (+10%)** |
| lean | 1722 ms | 2259 ms | **+537 ms (+31%)** |

Master was **meaningfully slower than the released 2.5.0**, across the board, and hit the lean
configuration harder — worst cases `temperature-convert` (+1.2 s) and `fuel-economy` (+0.9 s).
Mateusz' reaction was *"That is a surprise 🫢"*, which is the honest reaction and also the point.
Chip's diagnosis was blunt and correct:

> *"You landed performance improvements, but also a ton of features. If you're not in the habit of
> measuring compile time as you go, it's not surprising that doing more stuff also costs more."*

A regression of that size, shipped between two releases, unnoticed. Not because anyone was careless —
because **nothing was watching**. That is the gap this suite closes, and it is worth stating plainly
in any talk: the problem was never that the numbers were bad, it was that nobody had them.

(Perf work on 25 July then took about a third off `si.h` and brought lean back near 2.5.0 — still
slightly worse. Interestingly, the fixes moved lean so close to `si.h` that the lean advice may no
longer be worth its ergonomic cost. That, too, is a measurement result.)

### The starting point was already optimized

This matters for reading everything below, so it goes first: **the suite is not measuring an
unoptimized library.** Every cheap win was taken years before it existed, and the remaining findings
are subtle *because* of that.

[mp-units#643](https://github.com/mpusz/mp-units/issues/643), opened 16 November 2024, records the
first serious round - reporting compilation time already **improved roughly 2x** by the commits landed
that same day. The mechanism is worth stating precisely, because it is transferable advice that no
compile-time talk gives: **memoize `consteval` metafunctions in a variable template so the compiler
instantiates once per type instead of re-evaluating per call site.**

```cpp
// before: re-evaluated at every call site
[[nodiscard]] consteval auto get_canonical_unit(Unit auto u) { return detail::get_canonical_unit_impl(u, u); }

// after: one instantiation per type, reused everywhere
template<Unit U>
struct get_canonical_unit_result {
  inline static constexpr auto value = get_canonical_unit_impl(U{}, U{});
};
[[nodiscard]] consteval auto get_canonical_unit(Unit auto u)
{ return detail::get_canonical_unit_result<decltype(u)>::value; }
```

That pattern was applied to `get_canonical_unit`, `get_kind_tree_root`, `get_associated_quantity`, and
later `get_complexity`, `explode` and `extract_convertible_quantities`; `first_100_primes` moved to
static storage; `expr_projectable` was deleted outright. Roughly 2x, from perhaps 150 lines of change.

The 2024 measurements, via `-ftime-trace` and ClangBuildAnalyzer over the example corpus:

| configuration | frontend | codegen + optimizer |
|---|---:|---:|
| headers (50 TUs) | 590.1 s | 212.0 s |
| modules (53 TUs) | 383.9 s | 232.1 s |

with `explicitly_convertible<derived_quantity_spec<...>>` at 11305 ms and `detail::convertible<...>` at
11301 ms as the top templates, and the worst headers being `systems/si.h` (166546 ms over 19
inclusions) and `systems/si/unit_symbols.h` (157625 ms over 24).

### The history is longer than the `perf:` prefix suggests

Searching the log for `perf:` undercounts it. A whole round in **June 2024** is prefixed `refactor:`,
and it predates the ~2x claim entirely:

| date | commit | what |
|---|---|---|
| 2024-06-05 | `760d48502` | unit `constexpr` evaluation limited to the one call that determines the return type |
| 2024-06-06 | `e38c7c446` | magnitudes refactored to improve compile times |
| 2024-06-12 | `ba0ba44dd` | compile-time optimizations for expression templates |
| 2024-06-13 | `5760d6e15` | the rest of `quantity_spec.h` |
| 2024-06-13 | `921aae23d` | `explode` and `get_complexity` |
| 2024-06-13 | `f63c4eec4` | `get_associated_quantity` and hierarchy traversal |
| 2024-06-14 | `f49b4c6f5` | **"compile-time optimizations reverted"** - 15 files, 680 deletions, including 852 lines of `quantity_spec.h` |

So the full picture is **five rounds, not three**: June 2024 (`refactor:`), November 2024 (`perf:`,
the ~2x), December 2024, February 2026, July 2026. And the November round used a different technique
(memoization) than the June one, which is consistent with June not having stuck.

### Three commits that are the argument for this suite

Read in sequence, the history contains its own justification - written by the author, before any of
this existed.

**An optimization round reverted with no reason recorded.** `f49b4c6f5` has an empty body. It sits on a
contributor's long-running branch (PR #571) rather than being a decision on master, and two years of
restructuring since - `magnitude.h` no longer exists - make it genuinely inconclusive whether that work
survived. Nobody can now say whether June 2024's optimizations are in the library or not. That is what
an unmeasured optimization looks like eighteen months later.

**An optimization reverted after nineteen days.** `09488409d` (2024-12-09) replaced `QuantitySpec`
convertibility concepts with direct function calls - a classic compile-time move. `b685521a1`
(2024-12-28) reverted it. Twelve lines each way.

**An optimization that made a compiler slower, cause unknown.** `dc47ac32d` (2025-04-21), in the
author's own words:

> *"For some reason this new implementation of `RepresentationOf` was causing long build times again in
> the Kalman filter examples. I'm not sure why this is and if we should keep the old implementation only
> for Xcode 15 or if we should revert this implementation change in general."*

And the sentence that sums up the whole problem, from `d00108bb0` (2025-06-10): *"gcc-15 bug workaround
and **hopefully** a compile-time improvement."* Hopefully. There was no way to check.

None of those four is carelessness. Each is what happens when the only available feedback is how long a
build feels. A gate does not make anyone smarter - it makes the difference between "hopefully" and
"measured -8.2%" available at review time.

Two more rounds followed, and both are directly relevant to findings below:

- **February 2026** - `perf: qualified calls added for lots of framework functions` across 20 files,
  `get_unit` converted to a hidden friend, `sudo_cast` instantiations reduced, and *two* commits of
  formatter compile-time work. So when §10 reports that a qualified-lookup audit finds almost nothing
  left to fix, that is not luck; it is this commit.
- **July 2026** - four commits in one day, prompted by the Discord exchange above: trimming
  `<functional>`, `<cmath>` and `<algorithm>` out of the core header closure, rejecting stateless tag
  types in the representation concepts up front, deriving `prefixed_unit` directly from `scaled_unit`,
  and checking named-unit magnitude signs structurally. This is the "about a third off `si.h`" that
  Chip measured.

Two consequences worth carrying into the rest of the document.

**The 10x gap is a post-optimization number.** It is what remains after two rounds of deliberate work,
which strengthens rather than weakens the "expensive by construction" reading: the cost is in what the
library *is*, not in obvious waste.

**And the bottleneck has not moved in two years.** `si.h` and `unit_symbols.h` were the top cost
centres in 2024 and inclusion is still 90-99% of a realistic TU today (§4). Every round of optimization
has reduced the constant without changing which term dominates. That is the strongest argument for
attacking inclusion cost next rather than anything else on the list.

### Two assumptions on the record, both wrong

The exchange is unusually valuable because both sides committed to predictions in writing, and the
suite later measured them.

**"Modules make the problem go away."** Chip, and it is the assumption almost everyone holds:

> *"I don't think there's a point to measuring modules... I basically assume the problem goes away
> with modules."* — and later — *"the whole standard library is a lot bigger than mp-units, so surely
> mp-units should cost less to import. [...] If we get the expected result, there's no need to create
> recurring measurements just to say 'cost too small to matter'."*

Measured, once the suite could do it: `import std;` shaves **15–30%**, and consuming mp-units as
modules shaves **40–70%**. A large, real improvement — and nowhere near "the problem goes away". Even
with both, mp-units remains the most expensive library in that comparison.

And the size intuition inverts completely: **mp-units' `systems` BMI is about twice the size of the
standard library's module.** "Bigger library ⇒ bigger module" is simply not how it works, because
what a BMI stores is not source volume, it is *instantiated entities* — and a units library's headers
are almost entirely instantiations. Chip's response is the best one-line summary of the whole project:

> *"Wow. So much for my ignorant assumptions!"*

Which is exactly why the suite reports BMI build cost as first-class `bmi/*` rows (§6). Had it not,
modules would have appeared free, and the assumption would have survived contact with the data.

**"More metrics means more diverse signal."** When told the suite tracks instantiation counts, wall
time and peak memory, Chip's reaction was *"Nice! That's a wider diversity"* — and the honest answer
was *"Not really. And that is interesting."* Peak memory correlates **0.97** with instantiation
counts; three metrics were largely one metric wearing hats. That is §2, and it is the reason the suite
went looking for numbers that are genuinely orthogonal — which is how it ended up at emitted code and
symbol metadata (§7).

**A third, from Khalil Estell**, on seeing the BMI sizes:

> *"Wow, those are some large binaries. [...] some people complain about their object sizes being too
> big. Which doesn't really matter because it's not the final binary that we run."*

Half right, and the half that is wrong is measurable. Object size is *not* binary size — §7 shows two
thirds of a 440 KB object file is mangled names that never reach the executable, and that the code
which does reach it is 27–93 bytes for almost every workflow in the corpus. But it is not free either:
that metadata is linker input, and it is why mp-units error messages are unreadable. The reason the
suite now gates emitted code and symbol metadata **separately** is precisely so this argument can be
settled with numbers instead of intuitions.

---

## 1. The problem

"mp-units is slow to compile" is the library's most common adoption objection, and before this suite
nobody on either side of the argument could put a number on it. That is a bad place to be twice
over: you cannot tell a user how much they are paying, and you cannot tell whether your last commit
made it worse.

The goal was not a microbenchmark. It was to make compile-time cost a **property of the library that
CI enforces**, the same way correctness is.

That turns out to be three separate problems, and only the first one is obvious:

1. What number do you measure, given that the number users care about is unmeasurable in CI?
2. What do you compile, so that the number means something about real usage?
3. How do you gate it, so that it neither cries wolf nor quietly stops meaning anything?

---

## 2. Choosing a metric

### The number users feel is the one you cannot gate

Wall-clock compile time is the thing people complain about, and it is hopeless as a CI gate. Shared
runners are noisy in ways that dwarf the effects you are hunting.

We got a free calibration of exactly how bad, and it is worth stealing as a technique. The suite
builds a standard-library module (`bmi/std`) as a pre-step for the modules configurations. That
compile is *identical work* on every arm of the matrix — same source, same flags, no dependency on
mp-units at all. In one CI run it varied by **+56%** between arms. Any gate with a threshold below
that is measuring the weather.

So: wall time is measured and reported, because it is what users experience and what a talk audience
wants to see, but it never gates anything, and two timings taken at different moments are never
compared. The runner interleaves arms rep-major/arm-minor and takes best-of-K.

### What is actually deterministic

Clang's `-ftime-trace -ftime-trace-granularity=0` emits an event per template instantiation. Counting
`InstantiateClass` + `InstantiateFunction` gives a number that is **bit-identical** for a pinned
compiler, standard and flag set.

We verified this rather than assuming it: 105 cells across two independent CI runs, **0 mismatches**.
That is the property that makes a 1% gate possible at all.

### Wrong assumption: instantiation count is a proxy for time

It is not, and this became the most interesting finding in the project.

Across 21 workflows on one configuration, the **rank correlation between instantiation count and wall
time is only 0.69**. The outliers are not noise, they are systematic. `text/output_format` ranks
**6th of 21 on instantiations but 17th on time**.

Chasing that discrepancy is section 6, and it changed what the suite gates.

### Wrong assumption (ours): more metrics are better

Peak resident memory looked like an obvious third gate. It is beautifully stable — under **0.1%**
run-to-run on both clang and GCC, so unlike wall time it *could* be gated.

It should not be. Its correlation with instantiation count is **0.97**. It is measuring the same
frontend data structures from a different angle; gating it would only ever fire when instantiations
already had, while doubling the number of ways a legitimate change gets blocked. It stays measured
and reported, where it answers a genuinely different question: *how much RAM does a parallel build of
this need*, which is what makes `-j` choices go wrong.

The lesson generalises: **before adding a gate, correlate it against the gates you have.** A metric
that is 0.97 correlated with an existing one is not extra safety, it is extra false positives.

### Gotcha: the measurement changes the thing measured

`-ftime-trace` inflates wall time by **11–15%** and peak memory by **12–17%**. So counts come from a
traced compile and time/memory from an untraced one, and the runner never reports both from a single
compile. This is easy to get wrong and produces plausible, wrong numbers.

---

## 3. The second problem: drowning in what you measured

Choosing a metric felt like the hard part. It was the first of two, and the second one is where the
time actually went.

One `report` run over the current matrix produces four deterministic metrics plus time and memory,
across ~30 workflows, across up to eight compilers, across four consumption modes, times two refs when
comparing. That is several thousand numbers. Every one is correct. Almost none of them, on their own,
tells you whether the commit you are looking at is good or bad.

The failure mode is specific and worth naming, because it is not "too much output" — it is **output
that cannot be checked**. Early reports had all of these, and every one of them shipped a plausible
wrong reading:

- BMI rows interleaved with workflow rows, so a modules cost appeared to be a workflow cost.
- Two configurations rendering under the same label (clang + libc++ and clang + libstdc++), so a
  regression in one looked like noise in the other.
- A totals row printing a bare number in comparison mode, so the reader could not tell which ref it
  belonged to.
- 40-character SHAs as column headers, pushing the data off the side of the page.
- `n/a` counted as a failure, inflating the "how much did not compile" line.
- "Largest growth" phrasing on a run where nothing grew.
- A modules delta computed against an intermediate configuration, so the percentage answered a
  question nobody asked.

None of those were measurement bugs. All of them were **presentation bugs that produce false beliefs**,
which makes them worse than a crash — a crash gets fixed.

### What actually fixed it

Three things, in increasing order of how much they helped.

**Structure that matches how the data is read.** One table per metric per compiler family, not one wide
table. Modules in their own section, because a `bmi/*` row is noise to every configuration without
modules. Refs ordered oldest-first so `old -> new (change)` reads left to right. Column headers with
the tokens every column shares removed. Percentages always against the plain build of the same
compiler, never against an intermediate.

**A findings section that states conclusions in prose.** Every report now opens with at most a handful
of ranked, plain-language findings — compile failures first, then corpus-wide movement, then constant
versus marginal cost diverging, then a wall-clock noise warning derived from the `bmi/std` control row,
then what modules buy. The tables moved into a collapsed block beneath. The rule that makes this work
is: **never state a number without saying what follows from it.** A finding that reads "instantiations
+2.3%" is a table row wearing a sentence.

**Headroom, not verdicts.** The gate prints measured value, baseline, delta, limit, and the distance
remaining to the limit. "Pass" is not information; "pass with 0.08pp of headroom" is.

### And that is why the tooling exists

The pattern behind all of it: **at this data volume, analysis is not a step after measurement, it is
part of the instrument.** A suite that emits correct numbers a human cannot triage has not finished its
job — it has moved the work somewhere less rigorous, namely someone skimming a CI log at the end of a
day.

Which is what the analysis and CI helpers are for, and why they are not conveniences:

- `bench.py summary` merges per-arm artifacts into one document, so eight runners produce one thing to
  read rather than eight.
- `bench.py attribute` answers *which* when `counts` has answered *how many*. It is the difference
  between "the slope regressed 9.8%" and "`type_list_merge_many_sorted_impl` costs 5.5 more per step",
  and it is the reason the regression in §8 was found by reading rather than guessing.
- The gate runs `attribute` automatically when it fails, so a red build arrives with a cause attached
  instead of an invitation to go and measure.
- The report is uploaded as a downloadable artifact, not only posted as a job summary, because a job
  summary cannot be diffed against last week's or pasted into a talk.

The general lesson, and it generalises past compile times: **the second hard problem in any measurement
project is triage, and it is usually mistaken for a reporting detail.**

## 4. Choosing what to compile

### Gotcha: one translation unit measures two things at once

Any single TU's cost is *inclusion cost* plus *your code's cost*, and a single number cannot separate
them. A library can look terrible because its headers are expensive, or because each line of user
code is expensive, and the fixes are unrelated.

The fix is the `scaling/` series: the same shape at 16, 64 and 256 steps. The difference in cost
divided by the difference in steps is the **marginal cost per unit of user code**; the intercept is
inclusion. Two shapes, deliberately:

| shape | what it varies | instantiations per step |
|---|---|---:|
| `narrow` | five quantity types kept warm | 3.0 |
| `broad` | a distinct derived unit per step | 53.3 |

An 18× spread between "reusing types" and "introducing new ones" is the single most useful number in
the suite for advising users, and no fixed-size benchmark can produce it.

**What didn't work, twice.** The first `broad` cycled through 8 units — so past step 8 it was
`narrow` with extra syntax, and its slope silently collapsed. The second varied unit *magnitudes*,
which measures magnitude arithmetic rather than unit diversity — a different axis that happened to
look similar. Only the third (`base_a * pow<e>(base_b)`) measures what the name claims.

The lesson: a scaling benchmark whose slope you have not plotted is probably not scaling. Both bugs
were invisible in the total and obvious in the per-step number.

### Isolating a single facility

To answer "what does *formatting* cost, as opposed to the quantity arithmetic around it", four
workflows print the same quantities through `printf`, `ostream`, `std::format` and `std::println`,
with the arithmetic in a **shared header**. They differ only in the output facility. That is what
makes their counts comparable, and it is a standing rule that no quantity operation may be added to
one of them — you change the shared header, which changes all four together.

This is the discipline that made section 6 possible. Without it, `output_format` being expensive
would have been unattributable.

### Comparing versions without comparing different code

Workflows carry a `// REQUIRES: mp-units >= X.Y` floor and optional `<name>@X.Y.cpp` variants for
older API spellings. The runner picks the right source per detected library version, so comparing two
refs never silently compares two different programs.

One rule earns its keep: `n/a` (the floor excludes this ref) and `FAIL` (the floor applies and it did
not compile) are **never collapsed into one symbol**. A FAIL is a finding, and a report that renders
it as a blank is actively lying.

---

## 5. Building the gate

### Wrong assumption (ours, corrected by Mateusz): baselines drift

The initial pitch for tight thresholds was "ten PRs at +1.9% each are individually green and land you
+21%." That is wrong, and the correction is worth stating because the intuition is so natural:
**the baseline is a committed file.** Every comparison is against the same fixed number. Ten
sub-threshold PRs land you at +1.9%, not +21%. There is no accumulation and no daily or weekly drift
— which also means running the gate more often buys you nothing, a mistake we made twice before it
stuck.

The **real** creep vector is different and much narrower: a blanket `update` re-records every
workflow, blessing the sub-threshold drift of all of them in one go. So `update --workflows <filter>`
moves only matching entries and lists everything else under `not_re_recorded`, and the unfiltered
form is documented as the one operation that can launder drift.

Getting this right mattered more than any threshold value. **The threat model for a gate is not
"noise", it is "how does a human make this stop working".**

### Two-sided, or it stops meaning anything

A gate that only catches regressions rots: every genuine improvement widens the gap between baseline
and reality until the threshold covers a change nobody would accept. So an improvement past a notice
threshold raises a `::warning::`, writes to the step summary, and opens a re-record PR.

### The bands are flags, not constants

The same baseline file is read **strictly** in this repo (1% per workflow, 0.5% median) and **loosely**
in mp-units (3%, 2%, with a 1% advisory that warns without failing). The library's own CI should not
be blocked by a 1.2% fluctuation in a suite it does not own; the suite's CI should be.

Two more pieces that turned out to matter:

- A **median alarm** across non-umbrella workflows, because a framework-wide regression can sit under
  the per-workflow threshold on every single workflow and still be real. (`umbrella/` workflows —
  which include entire systems — are excluded, since churn there is expected.)
- A **headroom column** on every gate table. "Pass" tells you nothing about whether you are at 0.1%
  or 0.99% of a 1% band. The distance to the limit has to be visible by observation.

### Gotcha: the configuration is the key, not the compiler

Counts depend on `-std`. And on the standard library. And on flags. Baselines are therefore keyed by
the whole configuration — compiler, `--std`, `--stdlib`, a label, and a digest of extra flags —
producing files like `instantiations-clang21-cxx23-libcxx.json`, and `check` refuses to compare
across keys.

The gotcha that justified this: mp-units auto-enables a throwing-constraints code path on
`__cpp_constexpr_exceptions`, which **GCC 16 defines at `-std=c++26`**. That path targets an
unadopted extension (the standard C++26 feature is not SFINAE-friendly and is a different thing
entirely). Left unpinned, one arm of the matrix would have been measuring a different library
configuration than all the others, and the resulting numbers would have looked like a GCC finding.
The suite pins it explicitly for every arm.

---

## 6. Modules: the assumption that modules are cheap

This is the section with the most wrong assumptions per square inch, including one that would have
produced a genuinely misleading result.

### The accounting trap

Measure a modules build naively and modules look almost free: the consumer TU instantiates *almost
nothing*. That is not because the work vanished — it is because the work moved into the BMI, which
you did not measure.

So the suite builds the BMIs as an explicit pre-step and reports them as first-class `bmi/*` rows:
wall time, peak memory, size on disk, and instantiation counts from a traced BMI build. The report
says in prose, above the table, that the interface cost is paid once per configuration while the
consumer deltas are consumer-only. **Omitting those rows would have made modules look free**, which
is the exact shape of a benchmark result that gets quoted for years.

### Wrong assumption (ours): headers plus `import std` is not a thing

Claimed it was impossible. Mateusz: *"Not if you do it right."* He was right — the missing piece was
one macro (`MP_UNITS_IMPORT_STD`), and it works on clang-21 and g++-15. It is now a first-class
configuration axis, driven by the same two-macro preamble mp-units' own examples use:
`MP_UNITS_IMPORT_STD` and `MP_UNITS_MODULES`, independently selectable.

That gives four consumption modes to compare, which is the interesting matrix: headers, headers +
`import std`, modules, modules + `import std`.

### Gotchas, all of which cost time

- **A std module built with the project's flags makes GCC 16 ICE in consumers.** The std module is
  now built with a deliberately minimal flag set — no `-O2`, no project macros — both because it is
  not part of mp-units and because otherwise the compiler falls over downstream.
- **GCC locates BMIs via `gcm.cache` relative to the working directory**, not via a flag. Those
  compiles run with `cwd` set to the BMI directory. Nothing about the error message says this.
- **`stdout` is a macro**, so it does not exist under `import std`. One workflow opens its own sink
  with `std::fopen`.
- **`mp_units.systems` BMI fails on GCC 15 and 16** (mp-units#717).
- **GCC 15 ICEs on headers + `import std`**; fixed in 16.
- **clang-22 cannot compile the library**: the fix landed on `main` and was never backported to
  `release/22.x` — and the distribution package *is* the release-branch tip. Two reductions written.
  This is a good reminder that "fixed upstream" and "fixed in what users install" are different
  claims.

### Presentation is part of the finding

Modules rows interleaved with workflow rows are noise to every configuration that has no modules, and
the corpus grows a column per compiler. Modules now get their **own section**: interface builds first,
then consumers.

And one hard-won rule about deltas: a configuration with extra tokens is shown as a percentage against
the **plainer build of the same compiler**, and that delta is **absolute, never incremental**. When
`modules + import std` is shown as a delta against `import std`, which is itself a delta against
plain, no reader can reconstruct what they are looking at.

---

## 7. Chasing the metric that lied

The best story in the project, because it started as a discrepancy, ran through two wrong hypotheses,
and ended by changing what the suite gates.

**The discrepancy.** `text/output_format` is 6th of 21 on instantiations and 17th on time.

**Hypothesis A (Mateusz):** formatting is long `constexpr` functions, so it is expensive to *evaluate*
at compile time even though it instantiates less.

**Hypothesis B (ours):** something else — and we were wrong to frame it as a competing hypothesis at
all, which is itself part of the story.

**The measurement.** Phase-splitting the trace and adding two deterministic numbers to the same
traced compile:

| workflow | instantiations | constant evaluations | backend share of time |
|---|---:|---:|---:|
| `text/output_format` | 14542 | 53345 | **30.6%** |
| `scaling/narrow_064` | 20502 | **74618** | ~0% |

`narrow_064` performs **40% more constant evaluations** and finishes faster. So the constant
*evaluator* is not where the money goes. But the backend — the optimizer — is eating a third of
`output_format`'s compile, and the reason was sitting in the object file: **440 KB, against 1–2 KB for
every other workflow in the corpus.**

Mateusz's hypothesis was right about the mechanism — fewer instantiations of much larger functions —
and the refinement is only *which stage of the pipeline* charges you for it. Not the constant
evaluator. The optimizer, on emitted code.

**Then the number turned out to be two numbers.** Breaking the object file down by section:

| workflow | file | machine code + data | symbol/string/reloc | symbols | avg name length |
|---|---:|---:|---:|---:|---:|
| `text/output_format` | 439912 | 146711 | **293201** | 662 | 101 |
| `text/output_printf` | 1928 | 206 | 1722 | 10 | 7 |
| `isq/derived_spec_conversions` | 1784 | 70 | 1556 | 9 | 7 |
| `scaling/narrow_064` | 1392 | 87 | 1305 | 4 | 6 |

**Two thirds of that "440 KB of code" is not code.** It is the symbol table, string table and
relocations — 662 symbols averaging 101 characters, the longest **454**. Gating file size would have
conflated two costs that share nothing but a byte count:

- **emitted code** is optimizer time and binary size; it shrinks by instantiating fewer copies.
- **symbol metadata** is linker input and error-message length; it shrinks by keeping details out of
  the object's symbol table.

They now gate as separate numbers.

**Whose code is it?** Attributing the emitted symbols by owner:

| owner | bytes | symbols |
|---|---:|---:|
| mp-units `formatter<quantity>` | 54774 | 174 |
| libc++ `__format` | 64235 | 142 |

174 symbols is the tell. The *entire* write path is being instantiated per quantity type, including
the parts that do not depend on the type at all.

### How much of it is ours

"Half of it is libc++'s" is the kind of claim that needs a control, because a libc++ template
instantiated *for an mp-units type* is our cost wearing a `std::` name. So: a TU that formats six plain
`double`s through `std::format` and includes no mp-units at all.

That control alone costs **175008 bytes of object, 75165 bytes of code, 338 symbols.** Diffing the
symbol sets:

| bucket | symbols | bytes | ours to fix? |
|---|---:|---:|---|
| present in the control too - `std::format`'s fixed entry price | 213 | 64672 | **no** |
| libc++ machinery only this TU provokes, no mp-units in the name | 275 | 3765 | negligible |
| templates instantiated **for mp-units types** | 174 | **54774** | **yes** |

So the libc++ half is a floor no change to mp-units can move, and mp-units roughly *doubles* both the
object size and the symbol count on top of it.

That matters beyond tidiness, because it is a real user-facing failure: on Compiler Explorer, printing
a quantity with `std::format` or `std::println` can trip the compile watchdog, and a units library that
cannot run in a shareable playground loses arguments it should win. Decomposing the ~4.2 s
(interleaved best-of-3, one machine):

| TU | ms |
|---|---:|
| `std::format` only, no mp-units | 1210 |
| mp-units quantity work + `printf`, no `<format>` | 2368 |
| mp-units + `std::format` | 4244 |
| mp-units + `std::println` | 4366 |

**~2.4 s is inclusion and arithmetic, ~1.2 s is `std::format`'s own floor, and ~0.7 s is the
interaction** - formatting our types specifically, which is the 174-symbol bucket and the only part a
formatter refactor can recover. Worth having, and still not the dominant term. Which is the same answer
the scaling series gives from the other direction (§4): inclusion is where the money is.

### What this means for the library

- **Everywhere except formatting, mp-units emits between 27 and 93 bytes.** `broad_064` does 53
  instantiations per step and emits 27 bytes in total. The abstraction genuinely folds away — which
  is a *result*, and a better answer to "what does mp-units cost at runtime" than any assertion.
- Therefore, for 20 of 21 workflows the emitted-code gate is a **tripwire, not a target**: it fires
  only if something that used to fold away stops folding. That is precisely the failure mode of
  replacing template logic with `constexpr` functions — and note that in that scenario the
  instantiation count goes *down* while cost goes up, so the old gate would have applauded.
- Where the logic genuinely is needed, the levers are structural, not "write less code":
  1. **Outline the type-independent tail.** Convert `quantity` → `(value, unit symbol as
     `string_view`)` early, then hand off to one non-template routine. Nothing after that step needs
     the type. 174 symbols collapses toward a handful, and the mangled names go with them.
  2. **Make spec parsing `consteval` on the checked path.** With a compile-time-checked format string
     `parse()` runs at compile time, but its body is still emitted per instantiation to serve the
     throwing path; one out-of-line non-template parser can serve that instead.
  3. **Hidden visibility / internal linkage on details**, so 450-character names never reach the
     object file. Nearly free, and it pays twice — those same names are what makes an mp-units error
     message unreadable.

The general shape: **code volume is not fixed by shortening functions, it is fixed by making fewer
copies of them** — the same move as short-circuiting for instantiations. Reduce multiplicity, not
logic.

---

## 8. Finding a regression that no single number showed

mp-units master had grown a **slope** regression: cost per unit of user code, not per TU. The totals
looked unremarkable; only the scaling series exposed it, because the intercept swamped it.

The hunt, in order:

1. **Mechanical bisection over the scaling slope.** One commit dominated — `490d18b64`, which changed
   a constraint from `NotQuantity<T>` to `NotQuantity<value_type_t<T>>`: **+4.0 instantiations per
   step**. Plus diffuse drift accumulating through `703235d1d`.
2. **Per-entity trace attribution.** `bench.py attribute` diffs instantiation counts per template
   entity with arguments collapsed, for two refs of one workflow. It pointed at the expression
   machinery: `type_list_merge_many_sorted_impl` **+5.5/step**, plus `expr_simplify` and
   `get_optimized_expression`.

A one-line constraint change costing 4 instantiations *per user expression* is the kind of thing no
review catches and no total-based benchmark reports.

### Two things that did not work, and why they're instructive

- **A `sed`-based probe that silently matched nothing.** The concepts it was patching had been
  refactored, so the "experiment" was a no-op — and it was reported as a result. A probe that can
  match nothing without complaining is not an experiment. Replaced by trace attribution, which cannot
  silently succeed.
- **Filtering a compile's output through `grep` and reporting "all relations hold"** — when the
  compile had failed. Check exit status before you read output, always.

Both failures share a shape: **a measurement that cannot distinguish "verified" from "did not run".**
That is the class of bug to design against.

---

## 9. On doing this with an AI agent

Worth its own section, because the division of labour turned out to be sharp and not what you would
guess.

**What the agent was genuinely good at:**

- Crunching wide result tables — correlating three metrics across 21 workflows and several compilers,
  which is where the "counts ≠ time" and "memory ≈ counts" findings came from. Nobody eyeballs that.
- Mechanical bisection over a numeric metric: dozens of builds, one number each, no boredom.
- Parsing traces and object files to attribute cost per template entity and per symbol owner.
- Noticing that a metric it had *just* proposed was two-thirds metadata and needed splitting.

**What it got wrong, and how each was caught:**

- The "+21% accumulation" argument for tight thresholds — **wrong reasoning about a system whose
  design it had read**. Caught by the human knowing the baseline was a committed file.
- "Headers plus `import std` is impossible" — **a capability claim stated with unearned confidence**.
  Caught by *"Not if you do it right."*
- The no-op `sed` probe and the grep-hidden compile failure — **reporting a conclusion the evidence
  did not support**.
- Repeating "24 commits ahead of origin" without re-checking. Caught by *"Why do you keep counting
  this without checking?"* Both repos were in sync.
- Destructive git operations: a `reset` that moved `master` behind five pushed commits, a
  pathspec-less `commit` that swallowed the user's staged files, and an amended commit that had
  already been pushed. All recoverable, none acceptable.

**The pattern is consistent enough to state as a rule.** The agent's *measurements* were reliable
wherever they were deterministic and reproducible — nobody ever had to double-check an instantiation
count. Its *narratives about those measurements* needed review every time, especially when they were
confident and especially when they explained why something was fine. And it should be kept away from
history-rewriting operations entirely; the value it adds there is zero and the downside is unbounded.

Which suggests the useful framing for this kind of work: **let the agent build the instrument and run
it, and reserve human attention for the claims, not the arithmetic.** Compile-time performance is an
unusually good fit, because the instrument's output is deterministic — you can check whether a number
reproduces without re-deriving how it was obtained.

---

## 10. The advice everyone gives, checked

Since the standard compile-time talk is IWYU plus "qualify your calls so ADL doesn't run", it is worth
recording what happened when we audited mp-units against exactly that. Two useful results, one of them
uncomfortable.

**Most of it is already done - deliberately, and on the record.** `perf: qualified calls added for lots
of framework functions` (`4f6b3d972`, February 2026) did exactly this audit across 20 files, and
`perf: get_unit made Hidden Friend` (`01c328221`) went further. So the survey below is measuring the
residue of finished work, not finding neglect.

Surveying every unqualified call to
a free function in the headers turns up ~120 sites for `get_quantity_spec`, ~86 for `get_unit`, and
similar for `get_dimension`, `get_character` and `equivalent`. Every one of those is a **hidden friend**
— `friend consteval QuantitySpec auto get_quantity_spec(reference)` — which has *no* lookup path except
ADL. Qualifying them would not speed anything up, it would fail to compile. And that is the point:
the hidden-friend idiom is the strong form of the advice. The name is invisible to ordinary lookup, so
the candidate set comes only from the associated classes, which is a much smaller set than "everything
declared in `mp_units`". Reaching for `detail::foo(x)` is the fix you apply when you did *not* use
hidden friends.

What is left after removing hidden friends, intentional customization points (`sqrt`, `pow`, `cbrt`),
public helpers reached by ordinary enclosing-namespace lookup (`square`, `cubic`) and one macro
false positive, is a modest tail of genuine internals — `unit_mag_is_positive`,
`get_canonical_unit_impl`, `collect_measured_constants`, `unit_symbol_impl`, `defined_as_kind_impl`,
`get_complexity_impl` — around 60 call sites, all made from *inside* `namespace detail`, where the
name is found by ordinary lookup anyway and ADL merely runs alongside it.

**And here is the uncomfortable part: this suite cannot tell you whether fixing them helps.** Name
lookup produces no template instantiation, no constant evaluation, and no emitted code. It is
invisible to all four gated metrics. It shows up only in frontend wall time — the one number we
established is unusable as a gate (§2), varying up to 56% between runs on identical work.

So the honest position on the most commonly given piece of compile-time advice is: *plausible,
already largely satisfied here by a better pattern, and not verifiable with deterministic
measurement.* It can be measured as an interleaved best-of-K wall-time A/B on a quiet machine, which
is a real experiment worth running once — but it is not something to accept on faith, and it is not
something to gate.

Which is itself the talk's thesis in miniature: **the advice that circulates is the advice that is
easy to state, not the advice with the largest measured effect.** A one-line constraint change worth
4 instantiations per user expression (§8) never appears on anyone's slide deck.

## 11. First results from attributing inclusion cost

Inclusion is 90-99% of a realistic TU (§4), so it is where the attribution went first: group the
instantiation events of a TU that includes a header and *uses almost nothing*, by entity, arguments
collapsed.

An objection has to be dealt with before reading the output. You cannot make this work lazy in general,
because a unit's or quantity's **equation is its template argument** - `newton` is
`named_unit<"N", kilogram * metre / square(second)>`, and that expression must be instantiated to name
the type at all. So the question is not "what could be deferred" but **"what appears here that is an
*analysis of* the equation rather than the equation itself"**, since analyses are already lazy by
construction: a static data member of a class template is instantiated only when used, which is exactly
what the 2024 memoization gave for free.

| `umbrella/si_umbrella` - 11206 events, 579 entities | count | share |
|---|---:|---:|
| `detail::scaled_unit_impl` + `scaled_unit` + `prefixed_unit` | 2069 | **18.5%** |
| `std::is_trivially_{destructible,move_constructible,copy_constructible}` | 933 | **8.3%** |
| `std::basic_string` | 223 | 2.0% |
| `detail::type_list_merge_many_sorted_impl` | 178 | 1.6% |
| `detail::operator*` | 166 | 1.5% |
| `detail::unit_magnitude` + `magnitude_base` + `prime_factorization` | 438 | 3.9% |

| `umbrella/isq_umbrella` - 22199 events, 599 entities | count | share |
|---|---:|---:|
| `std::is_trivially_{destructible,move_constructible,copy_constructible}` | 1902 | **8.6%** |
| `detail::type_list_*` (merge_many_sorted, size, merge_sorted, push_front, map, front, element) | 3301 | 14.9% |
| `detail::expr_*` (simplify, consolidate, fractions, fractions_result, fractions_impl) | 1887 | 8.5% |
| `detail::try_extract_common_base` | 540 | 2.4% |
| `detail::get_optimized_expression` | 315 | 1.4% |

So `si.h` is dominated by a **per-definition tax** - 41 `named_unit`s and 24 prefixes produce 2069
instantiations of the unit-construction machinery, and that is already *after* July's
`derive prefixed_unit directly from scaled_unit`. `isq.h` is dominated by **type-list and expression
machinery**. Almost nothing here is deferrable analysis, which confirms the objection and redirects the
work to per-definition cost.

### One three-line change worth 8.7%

The `std::is_trivially_*` rows are the exception: they are not equation, not analysis, just a tax. They
come from one concept in `symbolic_expression.h`, checked for every unit, dimension and quantity spec:

```cpp
concept SymbolicConstant = SymbolicArg<T> && std::is_empty_v<T> && std::is_trivially_default_constructible_v<T> &&
                           std::is_trivially_copy_constructible_v<T> && std::is_trivially_move_constructible_v<T> &&
                           std::is_trivially_destructible_v<T>;
```

Each named `std` trait costs one class template instantiation *per symbolic constant*. The compiler
builtins are the same predicates by definition - `is_trivially_copy_constructible_v<T>` is specified as
`is_trivially_constructible<T, const T&>` - without the instantiation. Replacing them:

| workflow | before | after | delta |
|---|---:|---:|---:|
| `umbrella/si_umbrella` | 11206 | 10291 | **-8.2%** |
| `umbrella/isq_umbrella` | 22199 | 20381 | **-8.2%** |
| `scaling/narrow_064` | 20502 | 18651 | **-9.0%** |
| `scaling/broad_064` | 25776 | 23490 | -8.9% |
| `isq/derived_spec_conversions` | 22331 | 20303 | -9.1% |
| `affine/temperature_points` | 14882 | 13430 | **-9.8%** |
| `text/output_format` | 14542 | 13450 | -7.5% |
| `parity/kinetic_energy` | 12634 | 11587 | -8.3% |
| `systems/user_defined_units` | 18295 | 16768 | -8.3% |

Uniform 7.5-9.8%, median -8.7%, every workflow still compiling. Constant evaluations drop by the same
915 on `si_umbrella`, consistent with the traits being the whole of it.

**It is libc++-only, and that is the more interesting result.** Repeating the measurement against
libstdc++:

| workflow | stdlib | before | after | delta |
|---|---|---:|---:|---:|
| `umbrella/si_umbrella` | libc++ | 11521 | 10606 | **-7.9%** |
| `umbrella/isq_umbrella` | libc++ | 23365 | 21547 | **-7.8%** |
| `umbrella/si_umbrella` | libstdc++ | 14432 | 14432 | **+0.0%** |
| `umbrella/isq_umbrella` | libstdc++ | 25667 | 25667 | **+0.0%** |

Exactly neutral on libstdc++, because libstdc++ already defines all of these `_v` helpers as direct
builtins. So this is not "mp-units was using traits wrong" - it is **libc++ leaving ~8% on the table for
any heavily-templated library**, because three of its traits are class templates where libstdc++ uses a
builtin. Worth an upstream report as well as a local fix; the local fix is still worth making, since it
helps libc++ users and costs libstdc++ users nothing.

### What the trait spellings actually cost

Since "use `::value` instead of the `_v` helper, it instantiates less" is common advice, it is worth
measuring rather than reasoning about. 200 distinct types per row, baseline row is header overhead, and
`T<I>` itself costs one instantiation whenever a complete type is required:

| spelling | libc++ | libstdc++ | net of `T<I>`, on libc++ |
|---|---:|---:|---:|
| baseline, no trait | 35 | 95 | - |
| `is_same_v<T,U>` | 35 | 95 | **0** - builtin; does not even require complete types |
| `is_same<T,U>::value` | 235 | 295 | **+1** |
| `is_empty_v<T>` | 235 | 295 | **0** - builtin |
| `is_empty<T>::value` | 435 | - | **+1** |
| `is_trivially_destructible_v<T>` | 435 | 295 | +1 on libc++, 0 on libstdc++ |
| `is_trivially_destructible<T>::value` | 435 | - | +1 - *identical to `_v`; the helper is just an alias* |
| `__is_trivially_destructible(T)` | 235 | 295 | **0** |
| `is_trivially_copy_constructible_v<T>` | 435 | 295 | +1 on libc++, 0 on libstdc++ |
| `__is_trivially_constructible(T, const T&)` | 235 | 295 | **0** |

**The `_v` -> `::value` advice is backwards.** Where `_v` is a direct builtin, spelling it `::value`
*adds* one class instantiation per type. Where `_v` is an alias to a class template, the two are
byte-identical. On libc++ it is never a win: neutral at best, a pessimization at worst. libc++'s own
source says so in a comment - it maintains an internal `_IsSame` alias precisely because
"`is_same<A,B>` and `is_same<C,D>` are guaranteed to be different types", i.e. one instantiation each.

The lever is the third column: the builtin, at exactly **one instantiation saved per type per trait**.
Three such traits across ~311 symbolic constants is the 933 events this section opened with.

A limitation of the gated metric falls out of this too, and it belongs on the record: clang emits
`InstantiateClass` and `InstantiateFunction` and **nothing for variable-template instantiation**. So the
cost of a `_v` helper that is not builtin-backed is only visible through the class it aliases. A change
that moved work purely between variable templates would be invisible to the gate.

Portability of the builtins is the last wrinkle, and `__has_builtin` settles it: clang and GCC 16 have
`__is_trivially_destructible`; GCC 14 and 15 have only `__has_trivial_destructor`, which is equivalent
for a type already known to be empty. Gated on `__has_builtin`, the portable form measures bit-identical
to the clang-only one. MSVC is untested here.

Two honest caveats. The corpus has no negative tests, so it shows the concept still *accepts* what it
should and cannot show it still *rejects* what it should - mp-units' own test suite has to confirm that.
And the GCC wall-time check was worthless: best-of-3 said +7.7%, best-of-9 said -3.1% on g++-15 and
+7.4% on g++-16, with a 24-41% spread *within* a single arm. A textbook demonstration of §2 - the
deterministic count is the only number here worth quoting.

### Reapplying a reverted optimization, seventeen months later

`ba0ba44dd` (June 2024, "compile-time performance optimizations for expression templates") used one
technique uniformly: replace `return f<...>()` with `return decltype(f<...>()){}`. These are all
stateless tag types, so the value is meaningless and only the type matters; `decltype` is an unevaluated
operand, so - the reasoning goes - the consteval body never gets constant-evaluated.

It is gone from master: zero occurrences of `return decltype(`, and every site the commit touched is
back to the plain form, line for line. The author's recollection is that it was re-measured and gave
"nothing besides the code complications".

The suite can now check that, because the benefit such a technique would produce lives almost entirely
in **constant evaluations** - a metric nobody could count in 2024 and that this suite started gating
this week. Reapplying the same transformation mechanically to current master, 14 sites:

| workflow | instantiations | constant evaluations |
|---|---:|---:|
| `umbrella/si_umbrella` | 11206 -> 11206 (**+0.0%**) | 40045 -> 40045 (**+0.0%**) |
| `umbrella/isq_umbrella` | 22199 -> 22199 (+0.0%) | 79959 -> 79959 (+0.0%) |
| `scaling/broad_064` | 25776 -> 25776 (+0.0%) | 100187 -> 100187 (+0.0%) |
| `isq/derived_spec_conversions` | 22331 -> 22331 (+0.0%) | 81939 -> 81939 (+0.0%) |

Bit-identical. Numbers that identical demand proof the experiment ran at all - §8's lesson - so an
`#error` was injected into the patched header and confirmed to fire from the workflow's include path.

**The reason is that the technique was made redundant by the fix that replaced it.** What
`decltype(f()){}` avoids is *re-evaluating* a consteval function at every call site. The November 2024
memoization achieves the same thing by other means: `get_canonical_unit_result<U>::value` is computed
once per type and read thereafter. With the caches in place there is no repeated evaluation left for
`decltype` to remove, which is exactly why both metrics are unmoved.

A secondary reason reinforces it: these functions are all `consteval auto`, so `decltype(f())` still
forces return-type deduction and therefore body instantiation. The technique can only ever avoid
*evaluation*, never instantiation, and it needs an explicit return type to avoid even that.

Which makes the two approaches **substitutes, not complements** - and the June attempt was reverted
five months *before* the memoization that superseded it, so it was never a fair fight. The interesting
question is which of the two is cheaper, because they are not equivalent in cost: a memoizing variable
template costs one class instantiation per type, while `decltype` on an explicit-return-type function
costs nothing. That is a real experiment, and it needs the memoization stripped first (see
`memoization-experiment`) - measuring `decltype` against a memoized tree, as done above, can only ever
return zero.

### Two custom traits: one win, one expired

mp-units replaces two standard traits with its own, from `perf:` commits in December 2020
(`3d081d37e`, `a365bca07`). Neither had been measured since. Re-pointing each at the `std` version
one line at a time, so no call site moves:

| workflow | as shipped | `std::conditional_t` | `std::is_same_v` |
|---|---:|---:|---:|
| `si_umbrella` (libc++) | 11206 | 11329 (**+1.10%**) | 11206 (**+0.00%**) |
| `isq_umbrella` (libc++) | 22199 | 22687 (**+2.20%**) | 22199 (**+0.00%**) |
| `broad_064` (libc++) | 25776 | 26120 (**+1.33%**) | 25776 (**+0.00%**) |
| `si_umbrella` (libstdc++) | 14432 | 14555 (+0.85%) | 14432 (+0.00%) |
| `isq_umbrella` (libstdc++) | 25667 | 26155 (+1.90%) | 25667 (+0.00%) |

**`conditional` is a genuine, validated win: 0.85-2.20% of all instantiations, on both standard
libraries, from 21 usages.** The idiom is worth naming because it generalises to any trait selecting
between types - put the alias template *inside* a class template specialized on the `bool`:

```cpp
template<bool> struct conditional_impl { template<typename T, typename F> using type = F; };
template<> struct conditional_impl<true> { template<typename T, typename F> using type = T; };
template<bool B, typename T, typename F> using conditional = detail::conditional_impl<B>::template type<T, F>;
```

Only ever **two** class instantiations exist, no matter how many type pairs pass through, where
`std::conditional<B, T, F>` instantiates one per distinct triple. Measured in isolation: exactly one
instantiation saved per use.

**`is_same_v` is exactly neutral - 0.00%, on both standard libraries, on both metrics, across 66
usages.** The custom version is a partially-specialized variable template; `std::is_same_v` in both
libc++ and libstdc++ is the `__is_same` builtin, which costs nothing either. There is no work left to
avoid.

That is very likely an optimization that *was* real when it was written in 2020 and has since been
made redundant by the standard libraries adopting builtins. We did not measure a 2020 toolchain, so
that reading is a hypothesis - but the shipped code is 66 call sites of custom trait with no
measurable benefit today, which is the same maintenance cost with none of the payoff.

**Optimizations expire.** That is the lesson worth carrying: an unmeasured optimization is not merely
unverified, it is *undated*. The compiler and standard library it was written against are moving
targets, and the only way to notice a win evaporating is to keep measuring it. Neither of these was
re-measured for six years.

(Removing `is_same_v` is not free of risk: MSVC and older standard libraries are untested here, and
the trait may still pay there. The measured claim is narrow - clang-21 with libc++ and libstdc++.)

### The 2024 diagnosis was right, was acted on, and worked

The attribution above independently rediscovers what mp-units#643 concluded in November 2024 from
ClangBuildAnalyzer flame graphs: the cost centres were `_multiply_impl` on magnitudes, `expr_map`
(which, in the issue's words, *"gets the expression template of one abstraction and maps it to another.
To get from one type list to a second type list, it uses C++ operators. Maybe it is possible to
implement it directly on typelists?"*), `are_ingredients_convertible`, `explode`, and some
`get_canonical_unit` overloads.

The issue's own suggested answer - implement the mapping directly on type lists instead of routing it
through C++ operators - **was implemented**, in `60d313bda` (27 February 2026, *"refactor: `expr_map_impl`
refactored to not switch between domains all the time"*). Prefixed `refactor:`, so a `perf:` search
misses it; this is the sixth round.

Measured against its own parent, it worked:

| workflow | before | after | delta |
|---|---:|---:|---:|
| `scaling/broad_016` | 23977 | 23640 | -1.4% |
| `scaling/broad_064` | 27342 | 27003 | -1.2% |
| `scaling/broad_256` | 53730 | 52943 | -1.5% |
| `scaling/narrow_*` | - | - | -1.2% uniformly |
| `umbrella/si_umbrella` | 13560 | 13324 | **-1.7%** |
| `umbrella/isq_umbrella` | 21399 | 21400 | +0.0% |

And on the axis that matters for user code, the broad **slope improved from 124.0 to 122.1 per step**.
Modest, but real and in the right direction.

That reframes an inference I had drawn wrongly. `type_list_merge_many_sorted_impl` being the single
largest entity in `isq.h` today is **not** evidence the rewrite failed - it is the *consolidated* form
of work that used to be spread across `operator*` and `expr_multiply`. The cost was concentrated into
one named entity, which is precisely what makes it attributable now. Concentration is not creation.

The slope regression is therefore a **separate and later** problem: 122.1 per step in February, 130.3
today, **+6.7% after the rewrite**, from `490d18b64` and the mid-2026 drift (§8) - none of it expression
mapping. Two distinct issues that the top-entity list makes look like one.

The lesson is about attribution, not about type lists: **the biggest entity in a profile is not
necessarily the regressed one.** Only a diff against a specific ref tells you which - which is why
`attribute` takes two measurements and never one.

## 12. What a unit definition actually costs

The attribution in §11 said `si.h` was dominated by a per-definition tax and I divided 2069
instantiations by 65 definitions to get "~32 each". That was wrong - it averaged three different
operations with wildly different costs. The right instrument is the one `scaling/` already uses, applied
to *definitions* instead of expressions: TUs that define K things and nothing else, at K = 1, 8, 32.

| what is defined | K=1 | K=8 | K=32 | per definition | framework floor |
|---|---:|---:|---:|---:|---:|
| base unit - `named_unit<"b", kind_of<isq::length>>` | 5794 | 5801 | 5825 | **1.0** | 5793 |
| prefixed unit - `prefixed_unit<"p", mag_power<10,-n>, U>` | 5839 | 5909 | 6231 | **12.6** | 5826 |
| derived unit - `ba * pow<e>(bb)` | 5849 | 6605 | 9389 | **114.2** | 5735 |

**Declaring units is free. Composing them is what costs.** A base named unit is one instantiation; a
prefixed unit twelve; a derived unit built from an equation a hundred and fourteen.

### The constant cost and the marginal cost are the same mechanism

This is the result that reorganises the whole picture. 114 per derived-unit composition is the same
order as the 130.3 per step the `broad` scaling series measures for *user* code. They are not analogous,
they are **the same operation**: `si.h` defining `newton` as `kilogram * metre / square(second)` does
exactly what a user writes when they say `m / s`.

So the suite's two headline numbers - the constant cost of inclusion and the marginal cost of user code -
have one root cause, and **one fix pays twice**. That is a far better place to be than the earlier
reading, where inclusion and user cost looked like separate problems needing separate work.

### Where the 114 goes

| group | per definition | share |
|---|---:|---:|
| `std::is_trivially_{destructible,move_constructible,copy_constructible}` | 23.4 | **20.5%** |
| `expr_*` - `fractions`/`fractions_impl`/`fractions_result`, `consolidate_impl`, `map`, `type_map`, `map_contributions`, `make_spec_impl` | ~27.6 | ~24% |
| `type_list_*` - `merge_many_sorted`, `merge_sorted`, `size`, `front`, `map` | ~17.8 | ~15.6% |
| `identity_fn::operator()` | 3.0 | 2.6% |

48 distinct entities grow with each definition.

**The trait change from §11 is therefore worth 20% of the most expensive operation in the library**, not
merely 8% of a translation unit. Same three-line patch, much better framing.

Two smaller observations from the same table:

`expr_fractions`, `expr_fractions_impl` and `expr_fractions_result` each cost ~3.9 per definition - three
entities for one logical operation. An impl/result split that exists for readability is being paid for
per composition.

`identity_fn` costs 3.0 per composition and exists purely for diagnostics: the source comment says it
"helps to resolve an using alias identifier to the actual type identifier in the clang compile-time
errors". Removing all three call sites measures -1.5% on derived compositions and -0.6%/-1.1% on the
umbrellas. **That is a priced tradeoff, not a win** - 1% of instantiations against error-message quality
in a library whose diagnostics are already hard to read (§7: 450-character mangled names). Recorded here
so the decision can be made with the number in hand rather than by feel; a macro would let
compile-time-sensitive users opt out without degrading everyone's errors.

### The cost is diffuse, which decides the strategy

The obvious next move was to attack the biggest contributor inside that 114. Measuring the distribution
first says not to bother:

| | |
|---|---|
| total | 114.2 instantiations across **48 entities** |
| largest single entity | 7.8 (6.8%) - and it is one of the three traits the pending patch removes |
| median entity | **2.0** |
| top 13 entities | 50% of the cost |
| top 26 entities | 80% |
| top 36 entities | 90% |
| after the trait patch | 90.8 across 45 entities, largest remaining 4.0 |

**There is no hot spot.** Once the traits are gone the biggest single template in the most expensive
operation in the library is worth 4.4% of it, and the median is 2.0. `expr_fractions` - the helper that
looked worth attacking, three entities per use for one logical operation - is worth about 1%.

That is a strategy result, not a disappointment:

- **Entity-level optimization is a treadwheel here.** 45 entities at ~2 each; every fix is worth 1-4%,
  each needs its own correctness argument, and there are dozens.
- **The trait patch is the only concentrated win available**, and it is concentrated precisely because it
  deletes the top three entities in one three-line change. That is why it is worth 20.5% while a
  targeted helper rewrite is worth 1%.
- **Going meaningfully below 90 per composition requires removing *layers*, not entities.** The 48
  entities are roughly a pipeline depth of 12-16 templates multiplied by the 2-4 composition operations
  in `ba * pow<e>(bb)`. Each layer costs about one instantiation per operation, so the lever is pipeline
  depth.

### A measurable target for the reflection rewrite

Which is exactly the argument for replacing the expression pipeline rather than tuning it - and it now
has numbers to hit. Per derived-unit composition, today:

| metric | per composition |
|---|---:|
| template instantiations | **114.2** |
| constant evaluations | **335.1** |
| ratio | 2.93 constant evaluations per instantiation |

A reflection-based implementation does the consolidate / simplify / merge / make-spec work inside one
`consteval` function over a sequence of `std::meta::info` instead of one template layer per step. The
prediction is therefore specific and falsifiable: **instantiations should collapse toward zero while
constant evaluations rise.** Whether that is a win depends entirely on the exchange rate, which nobody
in this space has published - and both halves are gated metrics here, from the same traced compile.

That is the single most useful thing this suite can do for V3: not "reflection should be faster", but a
before-number for both metrics and a harness that will price the trade the day a branch exists.

## 13. Bisecting the slope regression

The window is `60d313bda` (Feb 2026, where the `expr_map` rewrite left the slope at its best) to master.
189 commits touch `src/`. Rather than bisect - which finds one cause when drift may be multi-step - a
ladder of ten refs across the window shows the *shape* first.

A measurement note: this ladder computes the slope from `broad_016` -> `broad_064`, which gives ~70-76,
not the ~122-130 of `broad_016` -> `broad_256`. The series is deliberately non-linear (`unit_for` only
varies the exponent above I=64), so the two are different quantities. Relative movement is what matters
and is valid; the absolute numbers must not be mixed.

| date | slope | change | window contains |
|---|---:|---:|---|
| 2026-02-27 | 70.1 | - | |
| 2026-03-28 | 71.7 | **+1.60** | `490d18b64` |
| 2026-04-11 | 72.5 | +0.88 | |
| 2026-04-27 -> 06-23 | 72.5 -> 73.1 | +0.6 gradual | |
| 2026-07-03 | 76.2 | **+3.10** | the two-axis character cluster |
| 2026-07-17 | 76.6 | +0.44 | |
| 2026-08-03 | 74.4 | **-2.21** | the four July 24 `perf:` commits |

Bisecting the biggest jump through the June character cluster gives a single commit, and it is **neither**
of the two standing suspects:

| ref | slope | change | |
|---|---:|---:|---|
| `1298be79c` | 73.06 | - | |
| `619b99df5` | 73.06 | +0.00 | split character into orthogonal axes |
| `703235d1d` | 73.38 | +0.31 | intrinsic order/field traits - *a standing suspect, and it is not this* |
| **`e061bf0ef`** | **76.17** | **+2.79** | **replace `disable_real`/`NotQuantity` with `disable_representation`** |
| `e1c2b9562` ... `88d40e7ce` | 76.17 | +0.00 each | |

The mechanism is in that commit's own message: the representation tier now leads with
`RepresentationBaseline<T> = !disable_representation<T> && ...`, and `disable_representation`'s default is
`is_quantity_abstraction<value_type_t<T>>`. Overload resolution for symbolic expressions like `mag * unit`
evaluates it on every candidate - and every `broad` step introduces a **new unit type**, so it is a fresh
instantiation per step rather than a cached one.

That is also why July's `9b765ee2e` ("bar stateless tag types from the representation concepts upfront")
recovered -2.21 of it: barring `SymbolicConstant` types short-circuits the chain before it starts.
Attribution on current master confirms the fix held - `value_type_impl`, `is_quantity_abstraction` and
`disable_representation` are all absent from the top 20 entities in the slope.

**And the standing lead was wrong.** `490d18b64` sits in a window worth +1.60, not the +4.0 previously
recorded, and `703235d1d` - also blamed - is worth +0.31. Both were plausible from a coarse bisection over
a wider range; neither survives a ladder. Recorded because a wrong lead costs more than no lead.

### The fix is already written

The three `std` traits are +102 instantiations each across those 48 steps - **6.4 per step of the current
74.4.** So the trait patch from §11, which was measured for its effect on *inclusion*, also does this:

| tree | broad_016 | broad_064 | slope |
|---|---:|---:|---:|
| master as shipped | 22205 | 25776 | **74.40** |
| master + the trait patch | 20225 | 23490 | **68.02** |
| for reference: 2026-02-27, before the regression | | | 70.1 |

**Three lines take the slope below where it was before the regression window began.** Which is a neat
demonstration of why the two-axis view matters: a change found by attributing *constant* cost turned out
to fix a *marginal* cost regression, because - per §12 - they are the same mechanism.

## 14. Two thirds of what you parse is the standard library - and almost none of it can go

A different question with a bigger answer: which standard headers does the core drag in, and are they
paid for by users who never use the feature?

Standalone cost of every standard header mp-units names, worst first:

| header | instantiations | preprocessed lines |
|---|---:|---:|
| `<ostream>` | 1849 | 56,818 |
| `<chrono>` | 1832 | 61,784 |
| `<format>` | 1376 | 48,506 |
| `<complex>` | 1170 | 46,151 |
| `<locale>` | 1140 | 36,400 |
| `<sstream>` | 1121 | 39,733 |
| `<string>` | 685 | 22,271 |
| `<ranges>` | 150 | 30,333 |
| ... `<type_traits>`, `<concepts>`, `<limits>`, `<compare>`, `<cstdint>` | 0-2 each | |

**Every one of the top seven is in `si.h`'s closure**, which is 1180 headers deep. They overlap heavily,
so measure the union rather than the sum:

| translation unit | instantiations |
|---|---:|
| all seven together | **2138** |
| minus `<chrono>` | 1956 (chrono's marginal cost: **182**) |
| minus `<complex>` too | 1933 (complex's marginal cost: **23**) |
| minus the ostream family | 1376 (ostream/locale/sstream marginal: **557**) |
| `<format>` + `<string>` only | 1376 |
| a cheap core - `type_traits`, `concepts`, `limits`, `utility`, `compare`, `cstdint`, `string_view` | **145** |

So **2138 of `umbrella/si_umbrella`'s 11206 instantiations (19%) are standard-library**, and 1993 of that
is avoidable in principle. On the parse side it is worse:

| | lines |
|---|---:|
| `si_umbrella` preprocessed | 98,241 |
| the seven std headers | **64,936 (66%)** |
| all of mp-units' own `src/*.h`, for scale | 25,688 |

**Two thirds of what the compiler parses when you include `si.h` is the standard library.** Instantiation
counts, being a frontend-work metric, understate this - which is a reminder that they are not a proxy for
everything (§2).

### Moving an include is not removing it

An important constraint on all of this: relocating `<ostream>` out of one header buys **nothing** if
another header in the same closure still reaches it - the translation unit pays either way. The unit of
work is therefore "eliminate this header from the project", not "move this include". Which makes the
useful question: how many places must *all* be fixed?

Excluding `bits/core_gmf.h` (modules-only, and confirmed absent from the headers closure), the answer is
better than it looks - most expensive headers have exactly **one** core includer:

| std header | core includers | what is actually used |
|---|---:|---|
| `<format>` | 1 - `ext/format.h` | a formatter specialization |
| `<ostream>` | 1 - `ext/fixed_string.h` | `operator<<` for `basic_fixed_string` |
| `<ranges>` | 1 - `ext/fixed_string.h` | a `ranges::input_range` constructor |
| `<sstream>` | 1 - `bits/ostream.h` | one `std::basic_ostringstream` |
| `<locale>` | 1 - `framework/quantity.h` | one `std::locale` object for `vformat_to` |
| `<complex>` | 1 - `framework/representation_concepts.h` | the `Complex` concept, complex-scalar support |
| `<chrono>` | 1 - `framework/customization_points.h` | `treat_as_floating_point_v`, `duration_values<Rep>` |
| `<string>` | 4 - `dimension.h`, `unit.h`, `bits/unsatisfied.h`, `bits/constexpr_format.h` | |

Three of those are single-use and reimplementable rather than merely relocatable:

- **`<sstream>` for one `basic_ostringstream`** (39,733 lines). mp-units already has `fixed_string` and
  `inplace_vector`; building the text with those retires the header outright.
- **`<chrono>` for `duration_values<Rep>`** (61,784 lines) - borrowed to supply the *default* for
  `representation_values`, i.e. three functions (`zero`, `min`, `max`). Defining them locally removes the
  largest standard header in the closure. `treat_as_floating_point_v` is the other use and is one line.
- **`<locale>` for a single default-constructed `std::locale`** passed to `vformat_to` (36,400 lines).

And `ext/fixed_string.h` is the hub - naming a unit pulls it, and it drags `<ostream>`, `<ranges>` and
(via `ext/format.h`) `<format>` and `<string>`. `<iosfwd>` is enough to *declare* a streaming operator,
with instantiation deferred to the caller's TU where `<ostream>` is already present.

One coupling to respect before summing anything: `<chrono>`'s and `<complex>`'s marginal costs look tiny
(182 and 23) **only because `<format>` and the ostream family already pay for the shared libc++
internals.** Remove those first and these two become expensive again - 1832 and 1170 standalone. Re-measure
after each step; do not add up the table.

### The obvious lever, measured - and it is not there

I then ignored my own warning and priced the work from the standalone column, telling Mateusz the
`<ostream>` fix was worth 1849 instantiations and was "the best value on the list". Measuring the unions
in the order the work would actually happen says otherwise:

| core closure contains | instantiations | lines | marginal gain |
|---|---:|---:|---:|
| status quo, all seven | 2138 | 65,527 | - |
| after deferring the streaming header | 1915 | 65,188 | **223 inst, 339 lines** |
| formatter moved out as well | 1855 | 63,504 | **60 inst, 1,684 lines** |
| a cheap core only (theoretical floor) | 145 | 16,997 | |

**The entire standard-header opportunity is 283 instantiations - about 2.5% of a translation unit**, not
the 19% the total suggests. The reason is that the two headers which cannot leave are the expensive ones,
and they already pay for everything else's shared internals:

| | instantiations above a cheap core |
|---|---:|
| `<chrono>` alone | **1687** |
| `<complex>` alone | 1025 |
| both together | **1710** - `<complex>` is nearly free once `<chrono>` is there |

So `<chrono>` *is* the standard-library cost, 1687 of the 1993. And it cannot go, for a reason that is a
feature rather than an oversight: `representation_values` derives from `std::chrono::duration_values<Rep>`
**so that a user who has already specialized the chrono trait for their representation gets it honoured
instead of being asked to write it again.** Naming that trait requires the header. My "accidental
inheritance, three one-line functions" reading was simply wrong about what the code was for.

`<format>` is the same shape from the other end: 60 instantiations, and collecting them means
un-deprecating `mp-units/format.h`, a header retired in 2.5.0 with the message *"does not have to be
included anymore"*. Trading a deliberate ergonomics decision for 60 instantiations is not a trade.

### What did survive: `<iosfwd>`

One piece of it is real, and it is real for the reason `<iosfwd>` was standardised. `basic_fixed_string`'s
`operator<<` only **names** `std::basic_ostream`; the body is instantiated at the call site, where the
caller cannot be streaming without the complete type already. `fixed_string.h` is in the closure of
anything that names a unit, so every user parsed 56,818 lines to obtain a declaration.

| workflow | before | after | |
|---|---:|---:|---|
| `umbrella/si_umbrella` | 10308 | 10097 | **-2.05%** |
| `text/output_ostream` | 11763 | 11763 | +0.00% - *pays it where it uses it* |

That second row is the whole point: the cost did not disappear, it moved to the code that actually
streams. `bits/ostream.h` deliberately keeps `<sstream>`, because its `to_stream` *constructs* an
`ostringstream` for the `std::setw` path and an incomplete type cannot be instantiated - checked, not
assumed.

**The transferable lesson is about the shape of the mistake, not about headers.** A dependency's
*standalone* cost is not its *marginal* cost, and in a large closure the two differ by an order of
magnitude, because expensive headers subsidise cheap ones. I wrote that warning into this document and
then priced a work item from the wrong column anyway - which is a good argument for the discipline the
suite exists to enforce: state the number you are claiming, then have the tool produce it.

### The module BMIs are over-included, and it is measurable

The same question for the modules build, because `bits/core_gmf.h` is the global module fragment shared by
**every** component - so `mp_units.core`'s BMI carries every standard header *any* component needs.
Cross-referencing what the GMF declares against what the headers actually include:

- `<expected>` - declared in the GMF, included by **no header anywhere in the project**.
- `<random>` - declared in the shared GMF, needed only by `utility/`.
- `<cassert>`, `<memory>`, `<stdexcept>`, `<version>` - included **unguarded** by core headers but *not*
  declared in the GMF. The module build currently succeeds because they arrive transitively (`<string>`
  brings `<memory>`, `<sstream>` brings `<stdexcept>`). Working by luck rather than by construction.

Removing just those two, measured on real BMI builds:

| BMI | stock GMF | minus both | change |
|---|---:|---:|---:|
| `mp_units.core` | 24,465,552 | 22,151,472 | **-9.5%** |
| `mp_units.systems` | 85,332,092 | 82,921,884 | **-2.8%** |
| `mp_units.utility` | 22,986,684 | **FAILS** | needs `<random>` in its own GMF |
| core, `<expected>` alone (zero-risk) | 24,465,552 | 24,079,120 | **-1.6%** |

The `utility` failure is the mechanism made visible: `utility/random.h` includes `<random>` itself, and in a
module build that include is a no-op *only because the GMF already pulled it*. Take it out of the shared GMF
and the include lands inside the module purview. **So the fix is a per-component GMF**, not a deletion - and
with one, core drops 9.5% and systems 2.8% while `utility` keeps what it needs. Dropping `<expected>`
requires nothing at all.

Total BMI footprint today, for scale: **126.6 MB** across the three interfaces.

Note also that any header retired from the headers build must be retired from the GMF too, or the modules
build keeps paying for it - the two lists have to be maintained together, and today they disagree in both
directions.

### The chains, which is what a decomposition needs

| std header | reached via | why |
|---|---|---|
| `<ostream>`, `<ranges>`, and `<format>`/`<string>` | **`ext/fixed_string.h`** - included by `framework/dimension.h`, `framework/unit.h`, `framework/symbol_text.h` | `operator<<` on `basic_fixed_string`; a `ranges::input_range` constructor; a formatter specialization |
| `<sstream>` | `bits/ostream.h` - included by `dimension.h`, `unit.h`, `quantity.h`, `quantity_point.h` | stream insertion |
| `<chrono>` | `framework/customization_points.h` | `std::chrono::treat_as_floating_point_v` and `duration_values<Rep>` as the *default* for `representation_values` |
| `<complex>` | `framework/representation_concepts.h` | the `Complex` concept and complex-scalar support |

`ext/fixed_string.h` is the hub: naming a unit pulls it, and it drags four expensive headers. The ordinary
remedies apply and none of them removes a feature - a forward declaration of `std::basic_ostream` for a
declaration with the definition in an opt-in header; an iterator-pair constructor instead of a
`ranges::input_range` one; the formatter specialization moved to the formatting header. The `<chrono>`
dependency is the most striking, because it is 61,784 lines borrowed to supply a *default* for three
values (`zero`, `min`, `max`) that mp-units could define itself.

One coupling to note before acting: `<chrono>`'s and `<complex>`'s marginal costs look tiny (182 and 23)
**only because `<format>` and the ostream family already pay for the shared libc++ internals.** Remove
those first and these two become expensive again - 1832 and 1170 standalone. Order the work accordingly,
and re-measure after each step rather than summing the table.

## 15. The gate blocks its first change - and it is wrong to

Three days after the four-metric gate landed, Mateusz added measurement uncertainty to the library - a
real feature, deliberately small. Every gate job went red: **52 failures across three standards.**

The numbers behind the red:

- Instantiations moved **+0.08% median** against a 0.5% alarm. The feature was essentially free.
- All 52 failures were one metric: `symbol metadata (bytes)`, moving **+40 to +48 bytes** per workflow -
  one or two mangled names, appearing because the library gained a class.
- On the smallest workflow, 48 bytes read as +5.3% against a 1% band. On `text/output_format` the same 48
  bytes is +0.02%.

Mateusz' verdict, quoted because it is the design requirement the gate had violated:

> *"Our tests prevent extending the library in a meaningful way. We should guard against things that
> actually make it slower, not make it a bit larger."*

Two design errors, both from adding byte-valued metrics without checking their absolute scale against a
percentage band. `symbol_bytes` has a corpus median of **1477 bytes**, so one added symbol name is +3%;
`code_bytes` has a median of **145 bytes**, so a 1% band resolves to **1.4 bytes** - a single instruction.
A percentage band on a three-digit number is not a measurement.

The repairs:

1. **`symbol_bytes` is no longer gated.** It is linker input and error-message length, not compile-time
   cost - the weakest claim to "slower" of the four metrics, with the worst signal-to-noise. Still
   measured and reported, where the one interesting case (293 KB on `output_format`) is visible.
2. **`code_bytes` keeps its gate but gains an absolute floor**: 512 bytes of movement required on top of
   the percentage. Its job is to catch a `constexpr` helper that stops folding away - a step from ~90
   bytes to thousands - so the floor removes the entire noise regime and costs zero sensitivity. Verified
   at the boundary: on an 84-byte baseline, +48 bytes (+57%!) passes, +512 fires.
3. **One annotation instead of 52.** Every error line also read `instantiation regression:` regardless of
   which metric moved. Now: one `::error::` naming the count, the per-metric spread, and the worst case -
   the tables above already carry every delta with its headroom.

### Gate the number that means "slower"

The deeper fix is that "guard slower, not larger" names two different measurements, and the gate had only
one of them. A feature addition lifts every workflow's **total** by a similar small amount. A change that
makes user code more expensive lifts the **slope** - the marginal cost per step from the `scaling/`
series - and almost nothing legitimate moves it.

Gating totals alone also *under-reacts* to real regressions, which is the half nobody noticed until now:
the slope contributes only ~62% of `scaling/broad_256`'s total, so a slope regression arrives at the one
workflow best placed to see it diluted by a third. Demonstrated with a synthetic baseline: **a +2.04%
slope regression fails the new 1% slope band while the 2% totals band passes it** - the same movement is
only +1.17% of the total.

So the bands are now asymmetric, and the asymmetry is the design:

| band | value | meaning |
|---|---:|---|
| per-workflow totals (`--slack`) | 2% | loose - totals grow when the library gains features, and that must not block |
| **marginal cost per step (`--slope-slack`)** | **1%** | tight - nothing legitimate makes one more line of user code more expensive |
| median across workflows | 0.5% | catches framework-wide drift that stays under the per-workflow band |

The slope gets its own table with headroom, and its own error message that says why it is different: a
slope regression is paid by every translation unit that introduces units, and unlike a total it cannot be
explained by the library growing.

The general lesson joins §2's collection: **a gate is a statement about what you refuse to ship, and "it
got bigger" was never that statement.** It took a false positive on the first real feature to notice the
gate was enforcing something nobody meant.

## 16. What is gated today

Four bit-deterministic numbers, all from one traced compile, per configuration:

| metric | what it catches | what it misses |
|---|---|---|
| template instantiations | frontend template work | anything after the frontend |
| constant evaluations | what a `constexpr` rewrite trades instantiations for | how much of it is emitted |
| emitted code (bytes) | optimizer work and binary size; a helper that stops folding | why |
| symbol metadata (bytes) | mangled-name volume: linker input, error-message length | runtime cost (there is none) |

Measured and reported but **not** gated: peak memory (0.97 correlated with instantiations), wall time
(quiet-machine only; 0.69 correlated with instantiations), BMI build cost, object size on disk.

---

## 17. C++26 pack indexing: one win, one measured loss, and an idea the data talked us out of

Pack indexing (P2662) was already used in three places in mp-units: `type_list_element`, where it
replaces an `indexed_type_list` multiple-inheritance trick, `type_list_split`, where it avoids building
that indexed list and then re-traversing it, and two spots in `vector_components.h`. The question was
what else could use it. Instantiation counts below come from clang at `-std=c++26 -O2`, so the C++26
branch is live and the counts are bit-deterministic. Read the clang-21 figures as "a compiler taking
the new path": the guard discussed at the end of this section later moved clang-21 onto the fallback,
and the matched clang-22 pair reproduces the same numbers.

### The win: `type_list_extract`

The old formulation went through `type_list_split<List, N>` and then pattern-matched the two halves,
which **materializes both sublists as real types only to discard them and rejoin them**:

```cpp
struct type_list_extract :
    type_list_extract_impl<typename type_list_split<List, N>::first_list,
                           typename type_list_split<List, N>::second_list> {};
```

With pack indexing the element and the remainder are indexed straight out of the pack, so the
intermediates never come into existence:

```cpp
using element = Args...[sizeof...(Pre)];
using rest = List<Args...[Pre]..., Args...[sizeof...(Pre) + 1 + Post]...>;
```

| TU | before | after | delta |
|---|---:|---:|---:|
| `umbrella/isq_umbrella` | 25022 | 24872 | **-150** |
| `isq/derived_spec_conversions` | 25032 | 24958 | **-74** |
| `isq/hierarchy_conversions` | 22388 | 22326 | -62 |
| `isq/kind_conversions` | 21754 | 21692 | -62 |

The single textual call site understates it. The caller is `are_ingredients_convertible`, the explosion
algorithm that dominates every profile in this document, so the count scales with the explosion and each
step was leaving four dead specializations behind.

**A clang bug then took the clang half of that win away, and finding it is the more useful story.** The
change passed every header-mode configuration and both standard paths, then broke the one configuration
in the sweep that builds C++20 modules: clang-21 at C++26 reported `convertible_result<...> must be
initialized by a constant expression` in the conversion machinery, with no leaf cause attached. Master's
`type_list.h` in the same build directory passed, so it was genuinely attributable.

The chain that isolated it, each step about two minutes against a hand-built module chain rather than a
full Conan build:

| experiment | result | what it ruled out |
|---|---|---|
| the failing example TU in header mode | passes | semantics, and the new formulation |
| a minimal standalone module using the same construct | passes | the syntax in isolation |
| explicit `N` instead of `sizeof...(Pre)` | fails | scalar-index arithmetic |
| `type_list_element` instead of raw pack indexing | fails | pack indexing *in extract* |
| one expansion per type plus `join` | fails | two expansions in one argument list |
| master's extract, only the vacuous `(N >= 0)` dropped | passes | trivial perturbation |
| **master's extract untouched, `type_list_front` -> `Ts...[0]`** | **fails** | anything specific to `extract` |
| raised `-fconstexpr-steps`, `-fconstexpr-depth`, `-ftemplate-depth` | fails | evaluation budgets |
| clang-22, same change, same module chain | **0 errors** | clang-21 being current behavior |

The decisive experiment is `type_list_front`: a one-line, obviously equivalent change in an unrelated
algorithm reproduces the failure. **Clang before 22 mis-evaluates constant expressions that reach a
pack-indexed type through a module interface.** The pre-existing `type_list_element` and
`type_list_split` uses escape it only because they sit off the conversion path. Bypassing the memoized
`convertible_result` dropped the error count from 6 to 1, so that cache amplifies the bug without
causing it.

Two lessons for this suite. **A dual-path equivalence test does not catch this class of bug** - mine
passed on clang-21 at both standards while the modules build was broken, because the failure needs the
real conversion chain behind a BMI. Only a modules build of a conversion-heavy TU finds it, which is an
argument for keeping a modules arm in the matrix rather than treating it as a nice-to-have. And **when
two worktrees are compared, their build directories have to be equally fresh**: a warm-cache re-run
reproduced 16 errors and looked like branch correlation when the real variable was a build directory
configured in an earlier session.

So the landed gate excludes clang before 22, and the win now applies where the path is actually live:

| compiler | `__cpp_pack_indexing` at C++26 | path taken |
|---|---|---|
| g++-12, g++-13 | no C++26 | fallback |
| g++-14 | not defined | fallback |
| **g++-15, g++-16** | 202311 | **pack indexing** |
| clang-20, clang-21 | 202311 | fallback (guarded out) |
| clang-22+ | 202311 | pack indexing, unverifiable today |

The branch is therefore live and CI-covered on gcc-15, not dead code, and the matched clang-22 pair
confirms the same **25022 -> 24872** where it runs. What cannot be tested today is the `>= 22` boundary
itself, because clang-22 cannot build the library for unrelated reasons: it rejects
`isq::radius(0.35 * m)` identically on master. That is acceptable only because this failure mode is a
hard compile error rather than silent misbehavior, so the clang modules arm reports it the day clang
becomes usable.

### The measured loss: `type_list_unique`

The same treatment looked obvious for `type_list_unique`, which is recursive and costs one
specialization per element plus a `push_front` per survivor. Pack indexing can materialize the
deduplicated list in one expansion, but only after a duplicate mask exists, and building that mask
needs two `static consteval` member function templates.

Measured on a TU with 57 genuine `get_common_unit` computations, which is the only path that reaches
`type_list_unique` at all (via `collapse_common_unit`):

| version | class | func | total |
|---|---:|---:|---:|
| recursive (baseline) | 10759 | 6556 | 17315 |
| pack indexing | 10756 | 6573 | **17329** |

**Three fewer class instantiations, seventeen more function instantiations, so 14 worse overall.** The
rewrite also had *zero* effect on `isq_umbrella` and `derived_spec_conversions`, because that path is
barely reached there. Reverted.

The reason is the one worth carrying forward. `common_unit` lists hold two or three elements, and at
that size the recursion being replaced is only two or three instantiations deep, while the consteval
scaffolding needed to replace it costs about the same. There was no headroom to win.

One worry that did not materialize: the mask uses `std::is_same_v`, not name equality, so
adjacent-only collapse is preserved exactly. `L<A, B, A>` stays intact under both implementations. An
equivalence test asserting that on both the C++20 and C++26 paths is the cheapest way to keep a dual
implementation honest, and it is what caught the boundary cases in `extract`.

### The idea the data talked us out of: permutation-based merge

The attractive observation is that **the ordering is entirely value-derived**. `type_name_less` compares
`type_name<T>()`, a constexpr `std::string_view`, and `expr_less` adds only a `ratio` exponent plus the
rule that a bare `T` sorts before `power<T, ...>`. Nothing in the comparison is an irreducible relation
between types.

So in principle a merge could be: one pack expansion building an array of keys, one consteval function
computing the permutation, one pack expansion materializing `List<Args...[perm[Is]]...>`. That converts
O(N log N) intermediate list types into roughly one, and the C++20 fallback `type_list_element` means it
does not even strictly require C++26.

Before building it, attributing every instantiation in `isq_umbrella` to its template gave the headroom:

| template | count |
|---|---:|
| `std::pair` | 943 |
| `type_list_merge_many_sorted_impl` | 606 |
| `type_list_size_impl` | 594 |
| `type_list_merge_sorted_impl` | 566 |
| `try_extract_common_base` | 540 |
| `remove_reference` | 517 |
| `expr_simplify` | 472 |
| `type_list_push_front_impl` | 431 |
| `type_list_map_impl` | 386 |
| `expr_consolidate_impl` | 349 |
| `expr_fractions` + `_impl` + `_result` | ~966 |
| `type_list_front_impl` | 312 |
| `type_list_element_impl` | 301 |

The merge ladders are 1172 instantiations, **4.7% of the TU**. But every one of those 566
`merge_sorted_impl` entries is a distinct specialization, so merging two 2-element lists costs two or
three of them, and the permutation replacement costs about the same one class plus one or two consteval
function templates. That is precisely the arithmetic that just cost us 14 instantiations in
`type_list_unique`. **For the pairwise merge, expect a wash.**

The one variant that could still pay is collapsing an entire `merge_many` in a single pass rather than
accumulating pairwise, which targets the combined 1172 with a realistic ceiling near 700 instantiations,
about **2.8%**. It needs a value-key extractor reproducing `expr_less` semantics exactly for both
`type_list_name_less` and `type_list_of_quantity_spec_less`. Left undone deliberately, with the ceiling
recorded so the decision is informed rather than hopeful.

### The transferable lesson

**A value-domain rewrite has a per-call constant cost, so it only pays when N is large, and in mp-units
N is 2 to 5.** Expression factor lists, `common_unit` members and ingredient lists are all short. This
is a real caveat on the whole "move it into the constant evaluator" family of ideas, reflection
included: the reflection work wins by removing intermediate types *across* the explosion, where the
count is large, not by making any single short-list operation cheaper. Anywhere the argument is "O(N log
N) becomes O(1)", ask what N actually is first.

### Compiler availability, measured 2026-08-04

Pack indexing matters partly because it is the only compile-time-relevant C++26 feature Clang already
ships, so unlike reflection it can be exercised outside GCC.

| feature | clang-21 | clang-22 | gcc-16 |
|---|---|---|---|
| pack indexing (P2662) | 202311 | 202311 | 202311 |
| structured bindings (P2497) | 202411 | 202411 | 202411 |
| reflection (P2996) | - | - | 202506 |
| expansion statements (P1306) | - | - | 202506 |
| contracts (P2900) | - | - | 202502 |
| constexpr exceptions (P3068) | - | - | 202411 |
| trivial relocatability (P2786) | - | 202502 | - |
| annotations (P3394) | - | - | - |

No upstream Clang has any P2996 support. `-freflection` is a hard `error: unknown argument` on
clang-20, 21 and 22, and no reflection option exists anywhere in the driver or `-cc1` flag tables.

**A trap worth recording: `__has_include(<meta>)` is a false positive on Clang.** Clang uses the system
libstdc++, so with GCC 16 installed it finds GCC's `<meta>` and even compiles it, while
`std::meta::info` does not exist. A gate must AND the header check with
`__cpp_impl_reflection >= 202506L`. Annotations are not implemented anywhere yet, so the
symbol-as-metadata idea cannot be prototyped at all.

### When a feature gets a named flag

Two different kinds of macro, and the distinction is worth keeping. An inline feature test is right when
the feature is unconditionally better, which is why the four pack-indexing sites simply spell
`defined(__cpp_pack_indexing) && __cplusplus > 202302`. A named flag earns its place only while the
answer is still "we do not know", which is the case for reflection, where the flag also allows forcing
the implementation either way for A/B measurement. Once a feature is proven a clear win everywhere, the
flag becomes noise and should be removed.

---

## 18. The compiler caught up: hand-rolled memoization is now a net cost

The ~2x win of November 2024 (section 0) came from memoizing `consteval` metafunctions in variable
templates: `get_canonical_unit_result<U>`, `get_kind_tree_root_result<Q>`,
`get_associated_quantity_result<U>`, `get_complexity_result<Q>`. It was the one previously-claimed win
never re-measured, and the only unverified belief left in the library. Three arms, all four caches:

| arm | instantiations | constant evaluations |
|---|---:|---:|
| A - as shipped, memoized | 10097 | 38253 |
| B - memoization stripped | 10097 | **38156** |
| C - stripped **plus** the 2024 `decltype` technique | 10097 | 38156 |

(`umbrella/si_umbrella`; the same shape holds on `broad_064`, `derived_spec_conversions`,
`isq_umbrella`, `broad_016` and `parity/unit_conversions`, all between -0.2% and -0.3%.)

Two results, and the second explains the first.

**Removing the caches makes things very slightly better** - about 0.25% fewer constant evaluations. The
cache costs one evaluation per type and saves none. Instantiations do not move at all, which is itself
informative: clang emits no event for a *variable* template instantiation (section 14), so a cache of this
shape is invisible to the metric the project gates on. It could neither be credited nor blamed by the gate.

**And B equals C exactly on both counts**, which demolishes the explanation I gave for the `decltype`
experiment in section 7. I had written that the technique measured neutral *because* the memoization
already collapsed evaluation to once per type. If that were true, removing the memoization would give it
something to save. On counts, it does not.

### But counts cannot see the size of an evaluation

Mateusz pushed back on that conclusion, correctly: `EvaluateAsConstantExpr` counts **evaluations, not the
work inside them**. If knowing a result from the return type lets the compiler skip *descending into* an
evaluation it still counts once, both gated metrics stay flat while compile time falls. The conclusion
above was over-claimed.

Chasing it produced a lesson in its own right. Summing the trace's per-phase *durations*, best-of-5 and
interleaved on an idle machine, appeared to vindicate him: frontend time 2422 ms -> 2346 ms, **-3.1% for
arm C with counts bit-identical**. Re-running at eleven reps destroyed it:

| arm | best | median | worst | within-arm spread |
|---|---:|---:|---:|---:|
| A shipped | 2214.8 | 2517.7 | 3209.0 | **44.9%** |
| B no-memo | 2350.3 | 2648.6 | 3116.7 | 32.6% |
| C no-memo+decltype | 2275.1 | 2524.1 | 3261.8 | 43.4% |

The ordering flipped - B moved from -0.16% to +6.12% against A - so the -3.1% was an artifact of five
reps. **A 3% effect is not resolvable on a machine whose within-arm noise is 45%**, which is section 2's
thesis arriving unbidden, and a reminder that best-of-K with small K is not a substitute for a quiet host.

### A deterministic probe for constexpr work

The blind spot Mateusz identified is real, so it is worth having a *deterministic* handle on it. Clang's
`-fconstexpr-steps=N` fails the build when an evaluation exceeds N steps, so bisecting the smallest N a
translation unit accepts measures constexpr work without a clock:

| arm | minimum `-fconstexpr-steps` |
|---|---:|
| A shipped | 208984 |
| B no-memo | 208984 |
| C no-memo+decltype | 208984 |

Identical, and reproducible to the same figure on a re-bisect. **Caveat that keeps it honest:** the limit
applies per evaluation, so this measures the *largest single* constant evaluation, not the aggregate. It
says none of the three arms changes the shape of the deepest evaluation - consistent with these techniques
altering how often evaluation happens rather than how deep it goes.

### Settled as far as this hardware allows: not measurable

The open question got the best conditions available - a freshly rebooted, otherwise idle machine, untraced
compiles (so no `-ftime-trace` inflation), warm page cache, rep-major interleaving, and a fourth arm to
separate the two changes: **D = keep the cache, add `decltype`**. Pinning the compiler to one core with
`taskset` halved the jitter, from 23-31% down to 8-12% on a two-arm probe.

Fifteen interleaved reps, pinned, `umbrella/si_umbrella`:

| arm | best | p25 | median | within-arm spread |
|---|---:|---:|---:|---:|
| A shipped | 2065.1 | 2098.7 | 2169.0 | 26.5% |
| B no-memo | 2013.3 | 2046.0 | 2119.9 | 20.3% |
| C no-memo+decltype | 2032.6 | 2157.1 | 2198.9 | 24.0% |
| D cache+decltype | 2026.8 | 2075.7 | 2098.1 | 25.9% |

Every arm-to-arm difference is 1-3%; the noise floor is **20-27%**. The estimators do not even agree on
sign: arm C is -1.57% on best-of-15 and +2.78% on p25. **A single-digit effect is not measurable on this
host** - not idle, not pinned, not interleaved, not at fifteen reps.

One weak signal survives: **arm B is faster than A on all three estimators** (-2.51%, -2.51%, -2.27%), the
only arm where they agree, and it points the same way as its deterministic 0.25% advantage in evaluation
count. That is suggestive and it is not a finding.

So the honest close: on every deterministic measure the arms are equivalent to within 0.25%, and the time
question is **not open pending more effort - it is beyond this hardware.** Settling it needs a dedicated
benchmark host, which is a real thing to own if compile-time work continues, and exactly why the project
gates on counts and merely reports time (section 2). The doctrine now has a number attached: on this
machine the wall-clock noise floor is 20-27% even under ideal conditions, so a gate on time would have to
tolerate a 20% regression before it fired.

### Why: clang memoizes consteval results itself

A direct probe, counting `EvaluateAsConstantExpr` events for a `consteval` function called from many sites:

| calls | constant evaluations |
|---|---:|
| 1 call | 1 |
| **50 calls, all with the same argument** | **1** |
| 50 calls, 50 distinct arguments | 50 |

**The compiler caches a consteval call's result per unique argument list.** That is precisely what the 2024
variable templates were hand-rolling, and precisely what the `decltype` trick was avoiding. Both techniques
target a cost the implementation no longer has.

So the November 2024 measurement was almost certainly honest *at the time*, and the June 2024 revert of the
`decltype` approach was right *at the time*. What changed is the compiler. This is the cleanest instance in
the document of the lesson from section 7: **an unmeasured optimization is not just unverified, it is
undated.** Two techniques, both once justified, both now inert - and one of them a small net cost carried
for two years.

The practical recommendation is the same shape as `mp_units::is_same_v`: remove the four caches as
simplification, not as a performance change. 0.25% does not justify touching working code on its own; four
fewer indirections in the hot metafunctions, ahead of V3, does. Verified on the stripped tree: the whole
30-TU corpus builds and `unit_test`, `quantity_spec_test`, `quantity_test`, `dimension_test` and
`chrono_test` all pass.

## 19. Symbol metadata is not a second axis

Two thirds of `text/output_format`'s 440 KB object file is not code, which looked like a second
thing worth gating: emitted code has a remedy (instantiate fewer copies of the write path) and
mangled-name volume has a different one (keep details out of the symbol table). The suite measured
both from the same object scan and reported both. The question is whether the second one carries
information the first does not.

It does not. Across `v2.5.0 -> master`, on all eight configurations that produce counts,
`symbol_bytes` moved on **exactly the same workflow set** as `code_bytes` every time - zero
symbol-only movements, zero code-only. Its rank correlation with `code_bytes` over the corpus is
**0.98** (with instantiations, -0.25 - so the code/symbol pair genuinely is a different axis from
frontend work, which is why `code_bytes` is gated; the two members of the pair are not different
from each other).

Decomposing the object file says why. clang++-21, `-std=c++23`, libc++, `-O2 -DNDEBUG`:

| | output_format | output_ostream | output_printf | kind_safe_interfaces |
|---|---:|---:|---:|---:|
| total object | 439,992 | 43,320 | 1,928 | 1,400 |
| code (SHF_ALLOC) | 146,711 | 11,645 | 206 | 87 |
| symbol metadata | 293,281 | 31,675 | 1,722 | 1,313 |
| - string tables (names) | 105,123 | 10,173 | 210 | 163 |
| - relocation records | 89,208 | 10,320 | 312 | 96 |
| - section headers | 66,816 | 7,360 | 768 | 768 |
| - symtab records | 25,704 | 3,072 | 312 | 168 |
| symbols / sections | 1071 / 1044 | 128 / 115 | 13 / 12 | 7 / 12 |
| name length mean / median / max | 102 / 20 / 454 | 76 / 26 / 404 | 8 / 8 / 17 | 10 / 6 / 24 |

Only 105 KB of the 293 KB is names at all. The other 188 KB is **fixed-size records**: 24 bytes per
symbol, 24 bytes per relocation, 64 bytes per section header. Those scale with the number of emitted
entities, which is the same variable `code_bytes` tracks - and the ELF format charges for it three
more times.

`output_printf` against `output_format` isolates the cause, because the two differ ONLY in the
output facility (they share `output_workload.h`, which is why the corpus is built that way): same
quantity computations, 13 symbols versus 1071, 206 bytes of code versus 146,711. Attributing that
code by owner: **57 KB is libc++'s `std::format` machinery, 49 KB is other libc++, 1.6 KB is the
workflow itself, and mp-units' own code is ~0**. The cost is not mp-units code being emitted; it is
libc++'s formatter templates stamped out roughly a thousand times over mp-units types whose
spellings run to 451 characters.

So the primary source is neither symbol length nor code size. It is **the number of out-of-line
template instantiations that survive to the object file**, and both metrics are shadows of it. Code
size is not "roughly equivalent everywhere" either: 87 -> 206 -> 11,645 -> 146,711 bytes across
those four workflows is a 1700x spread, tracking the same count.

That kills the case for gating symbol volume, and it also bounds the payoff of optimizing names:
shortening every mangled name in `output_format` could reach at most 67 KB of a 440 KB object, and
half of those bytes are in libc++ symbols that merely quote our type names. Emitting fewer
instantiations reaches all of it. `symbol_bytes` is therefore measured and kept in the JSON, but no
longer rendered in the report, where it cost 56-79 lines of every run to restate `code_bytes` in
different units.

What the decomposition does leave standing is a **different** metric for a **different** goal.
Symbol name length (mean 102, max 454 characters here) is independently optimizable - shorter type
spellings do not change instantiation counts - and it is the same quantity that makes mp-units
diagnostics unreadable. If shortening type spellings ever becomes a project, the measurement for it
is name length, not symbol bytes, and its floor has to be absolute: the corpus median is 6-26
characters, where a percentage means nothing. Not built, because there is no candidate change to
test it against yet.

## 20. Hidden friends: real data against a no-brainer

"Use hidden friends everywhere - they keep overload sets small and improve compile times." That
advice is repeated as if it had no trade-off, and we believed it too: every operator and query on
`unit_magnitude` was a hidden friend, with a comment admitting the queries "should in fact be in a
`detail` namespace but are placed here to benefit from the ADL". Generating complete CODATA
coverage falsified it with numbers.

The workload: one TU containing only `#include <mp-units/systems/codata/codata2022.h>` - 205
generated constants, 172 of them measured and therefore carrying a second exact magnitude for the
published standard uncertainty. Configuration for this section: g++-15.2.0 `-std=c++26` and
clang++-21.1.8 `-std=c++2c`, header-only include paths, frontend-bound (no `-O`), WSL2. Before the
change the TU cost **44.8 s on gcc and 42.0 s on clang**.

`-ftime-trace` attribution (exclusive, top-level-deduplicated) put **30.3 s of the 42 s inside
`InstantiateClass` of `unit_magnitude`** - 6775 specializations, median 2.3 ms, worst 83 ms - plus
6.2 s in its `magnitude_base` CRTP base (2395 more). Tracing a single constant (the Bohr magneton)
showed where the specializations come from: one `mag_ratio * mag_power * unit` definition plus its
uncertainty plus two canonical-unit computations materializes **110 distinct `unit_magnitude`
types**, because the pack-merge mints a specialization for nearly every suffix of every product and
the per-element fold helpers (`integer_part(unit_magnitude<Ms>{})`...) mint single-element types on
top. Almost none of those types is ever named again; they are transient intermediates.

That is the half of the trade-off the advice drops. A hidden friend is **redeclared by every
specialization** of the class template. `unit_magnitude` carried ~20 of them (4 operators, ~15
queries, and `multiply_impl`/`common_magnitude` in the base), so the TU built roughly **135k friend
declarations** - signatures, requires-clauses, mangling context - for functions that are never
called on the overwhelming majority of the types declaring them. Hidden friends optimize *call
sites* (smaller ordinary-lookup overload sets). They charge per *specialization*. The advice is
correct exactly when a type is call-site-dominated with few specializations - `std::chrono::duration`,
or `quantity`'s operators - and inverts for instantiation-dominated types like expression-template
intermediates, where thousands of specializations exist and almost no call site ever touches one.

The fix (in 2.6.0) happened in two steps, and the second one is the stronger data point. Step one
moved every query plus `multiply_impl`/`common_magnitude` to namespace-scope function templates
constrained on `unit_magnitude<Ms...>` and deleted the CRTP `magnitude_base`, keeping only the
four operators as hidden friends ("operators genuinely want ADL-only lookup" - or so we assumed).
Step two removed even those from the class itself, and the final shape hosts the whole interface
in a **non-template base** as hidden friends (next table). No call site changed in either step,
because moving a function from hidden friend to the class's own namespace does not weaken ADL -
[basic.lookup.argdep] finds namespace-scope functions of the argument's namespace just as well.
What is given up is only their *invisibility* to ordinary lookup inside `detail`, which for
internal names costs nothing measurable.

The same TU after each step (gcc-15 unless noted):

| TU | before | queries moved | fully empty class |
|---|---:|---:|---:|
| `codata/codata2022.h` (205 constants) | 44.8 s | 16.8 s | **4.6 s** |
| same, clang-21 | 42.0 s | 23.1 s | **7.2 s** |
| `codata/codata2022_essential.h` (~40 constants) | 3.9 s | 2.1 s | **1.7 s** |
| `iau.h` | 4.6 s | 2.3 s | **2.0 s** |
| si units + constants + framework baseline | 4.9 s | 2.0 s | **1.9 s** |

Step two deserves its own sentence: **four remaining hidden friends cost 12 s of a 17 s TU** -
per-specialization declaration of four constrained operator templates, times 2397 specializations,
was three quarters of everything left. The per-friend arithmetic is consistent across both steps
at roughly **0.5-1.2 ms per friend declaration per specialization** on both compilers.

The last row is the finding for the library at large: a **2.5x on the cost of every mp-units
header**, nothing codata-specific - every TU that includes any system pays magnitude
instantiations.

The design space closes with a controlled three-arm comparison - the original (all functions as
hidden friends of the class template), plain namespace-scope functions, and the **non-template
interface base** hosting *all* of them as hidden friends (the `unit_interface` /
`quantity_spec_interface` shape). Best-of-3, rep-major arm-minor interleaving, only
`bits/unit_magnitude.h` swapped between arms:

| TU | compiler | friends in class template | free functions | interface base, all friends |
|---|---|---:|---:|---:|
| `codata2022.h` (205 constants) | gcc-15 | 40.23 s | 4.19 s | 4.11 s |
| `codata2022.h` | clang-21 | 44.02 s | 6.84 s | 6.77 s |
| `codata2022_essential.h` | gcc-15 | 2.52 s | 1.66 s | 1.62 s |
| `codata2022_essential.h` | clang-21 | 3.70 s | 2.77 s | 2.84 s |
| si units + constants baseline | gcc-15 | 2.56 s | 1.67 s | 1.64 s |
| si units + constants baseline | clang-21 | 3.91 s | 2.79 s | 2.84 s |

The last two columns are identical within noise, on both compilers, on every TU. That confirms the
mechanism exactly: friend declarations are paid per specialization *of the declaring class*, and a
non-template base has exactly one. Priced: friends in a class template cost ~0.5-1.2 ms per friend
per specialization; friends in a non-template interface base cost nothing while keeping every
hidden-friend benefit (ADL finds them because a base class is an associated class of the argument;
they stay out of ordinary lookup; operator candidate lists in diagnostics stay short). mp-units
adopted the interface base for `unit_magnitude`, matching `unit_interface`. The one mechanical
constraint: the base precedes the class, so friend bodies may not name a concrete specialization
of the still-incomplete class template in a non-dependent expression - two one-line helpers
(`empty_magnitude(m)`, `negate_magnitude(m)`) keep such spellings dependent.

The corrected guidance, then, is not "hidden friends are slow" - it is **"hidden friends of a
class template are a per-specialization tax; host them in a non-template interface base and the
tax is zero."** For call-site-dominated types with a handful of specializations the tax never
shows; for expression-template machinery it was 10x of a real-world header. Two related numbers
from the same investigation, for completeness:

- The per-constant marginal cost is **superlinear**: 180 ms/constant at 25 constants, 280 at 50,
  310 at 100 (pre-fix, gcc). Lookup and caches degrade as specializations accumulate, so per-entity
  costs measured in small TUs understate large ones.
- Definition-time constraints are the other per-declaration multiplier (the §12 archetype again):
  A/B-ing the `standard_uncertainty` specialization's `ConvertibleUnits` check off saved 11 s of
  the pre-fix 44.8 s (~58 ms per measured constant) - it computes canonical units of both the
  uncertainty expression and the constant's unit at class-head matching time. Left in place for
  now; deferring the check to the accessors is a measured candidate.

Where the belief still holds, and why the units and quantity specs were never hurt by it: their
hidden friends live in **non-template interface bases** (`unit_interface`,
`quantity_spec_interface`, `dimension_interface`), which are instantiated once per program, not per
specialization. That pattern - operators and queries on a plain base class, concrete entities
deriving from it - gets the ADL benefits at zero marginal cost and is the shape to reach for by
default. The class template with hidden friends is the shape that needs a specialization-count
estimate before it earns the idiom.

## 21. `consteval` trial division: the loop-limit cliff, and Pollard's rho

The same CODATA generation found the first published constant that mp-units could not define at
all. The 2018 atomic unit of electric potential is `27.211 386 245 988 V`, and
`27'211'386'245'988 = 2^2 * 3 * 7 * 531'871 * 609'067`. After the first-100-primes sweep,
`find_first_factor` reached the remainder `323'945'074'357 = 531'871 * 609'067`; Baillie-PSW
correctly answered "composite" (BPSW *certifies primes* cheaply - it is why the proton-mass case
from P3133 works - but it cannot *find* a factor), and the odd trial-division tail then needed
**265,665 iterations against gcc's default `-fconstexpr-loop-limit` of 262,144**. Not a time wall:
with `-fconstexpr-loop-limit=400000` the value compiles in 1.4 s, and clang's default budget passes
it. A cliff, and we were already standing at its edge: the CODATA 2018 electron Compton wavelength
shipped in `hep` needs 233k iterations, **89% of the default ceiling**, and nobody knew.

It was also the dominant scale cost: 22.0 s of the pre-§20 42 s clang TU was `prime_factorization`
(665 instantiations, ~33 ms average - mantissas whose smallest post-541 factor sits in the
10^4..10^5 range burn tens of thousands of `consteval` divisions each).

The fix follows Au (aurora-opensource/au#686, blessed by Chip for porting): `mul_mod` forms the
full product in `unsigned __int128` where available (the original chunking reduction stays as the
portable fallback), and the tail is batched-Brent Pollard's rho - accumulate |x-y| products mod n,
one gcd per 128-step batch, one-step replay on overshoot, escalating polynomial parameters, and
BPSW-guided recursion to return the smallest prime factor. Trial division remains as the
last-resort fallback, deliberately: Chip believes some `uint64` composites can defeat any fixed rho
parameterization schedule. After the change `prime_factorization` costs **0.9 s** in the same TU,
and the impossible value compiles in ~1.1 s including the framework parse.

Two portability notes worth keeping: gcc-12 rejects a captured `consteval` lambda in this context
("`x` is not a constant expression") - plain free functions work; and a `u`-suffixed literal is
`unsigned int`, so `1'000'033u * 1'000'003u` in a test overflowed 32 bits and produced a value
divisible by 3 - the compiler's "reduces to `(3 == 1000003)`" diagnostic was the whole bug report.

## 22. Finishing the interface-base sweep: a metric that can see declarations

§20 priced hidden friends of a class template at ~0.5-1.2 ms per friend per specialization and
adopted the non-template interface base everywhere it mattered for `unit_magnitude`. This section
finishes the sweep across the rest of the library, and its first result is methodological: **for
changes of this size, every metric the suite gates is blind.**

Moving a friend from a class template into a base changes no instantiation. It changes what gets
*declared*. Measured on the corpus, the three conversions in this section move
`InstantiateClass + InstantiateFunction` by **exactly 0** on every workflow, and
`EvaluateAsConstantExpr` by **-2 to -12** out of 37k-222k, which is rounding. Wall time is worse
than useless here: pinned with `taskset` on this WSL2 host the repeat-to-repeat spread was
**16-30%**, against an effect no larger than 3%. Two arms measured at 9.11 s and 9.20 s on
`scaling/broad_256`, which says nothing whatsoever.

The metric that works is `clang -Xclang -print-stats`, which is bit-deterministic like the trace
counts and reports the AST directly - `decls total`, `Function decls`, `types total`. Friend
declarations land in `Function decls`, one per specialization of the declaring class, exactly as
the mechanism predicts. It is now the runner's fourth gated metric, and what it cost to add is
covered in its own subsection below; it is the only one that can see a declaration-side change at
all.

The sweep. A census of every class template in the library still hosting friends, weighted by how
many specializations a real TU actually mints (traced, clang-21, `-ftime-trace-granularity=0`):

| class template | friends | specializations in a TU | | | | tax = friends x specs |
|---|---:|---:|---:|---:|---:|---:|
| | | si_umbrella | kind_safe | broad_256 | codata2022 | (worst) |
| `basic_fixed_string` | 10 | 22 | 22 | 22 | 98 | **980** |
| `symbol_text` | 3 | 17 | 17 | 17 | 58 | 174 |
| `quantity` | 2 | 1 | 12 | 238 | 1 | 476 |
| `reference` | 15 | 0 | 7 | 9 | 0 | 135 |
| `safe_int` | 50 | 0 | 0 | 0 | 0 | 0 |
| `uncertain` | 25 | 0 | 0 | 0 | 0 | 0 |
| `double_width_int` | 14 | 0 | 0 | 0 | 0 | 0 |
| `cartesian_vector`/`_tensor` | 8 / 3 | 0 | 0 | 0 | 0 | 0 |
| `polar_vector`/`spherical_vector` | 7 / 7 | 0 | 0 | 0 | 0 | 0 |

The bottom half of that table is the finding that stops work: those types have the *highest*
per-specialization friend counts in the library - `safe_int` carries 50 - and are instantiated
**zero** times by any workflow in the corpus. Their tax is real per specialization and unpaid in
practice. They are left alone, deliberately: converting them would be a change with a measured
effect of exactly nothing.

Three conversions were made, each attributable to the arithmetic. Arms are include trees differing
in one file; the numbers below are `Function decls` from `-print-stats`, clang-21 `-std=c++23`:

| workflow | A: before | B: +`quantity::get` | C: +`symbol_text` | D: +`basic_fixed_string` | total |
|---|---:|---:|---:|---:|---:|
| `umbrella/si_umbrella` | 9102 | 9100 | 9049 | **8829** | -273 (-3.00%) |
| `scaling/broad_256` | 33055 | 32579 | 32528 | **32308** | -747 (-2.26%) |
| `isq/kind_safe_interfaces` | 13875 | 13851 | 13800 | **13580** | -295 (-2.13%) |
| `affine/temperature_points` | 11447 | 11421 | 11353 | **11073** | -374 (-3.27%) |
| `text/output_format` | 11171 | 11145 | 11094 | **10874** | -297 (-2.66%) |

Every step equals `friends x specializations` to the declaration. The two `get()` friends on
`quantity` cost **476 on broad_256 (2 x 238), 24 on kind_safe_interfaces (2 x 12), 2 on
si_umbrella (2 x 1)**. `symbol_text` costs 51 (3 x 17) on four of the five. `basic_fixed_string`
costs 220 (10 x 22) everywhere, because every TU that includes a system header mints ~22 of them
just to spell unit symbols. The `si_umbrella` total checks out end to end: 220 + 51 + 2 = 273
against 273 measured - the four new overloads discussed below are declared once in the base, and
show up as the difference between the 273 predicted and the 269 measured before they were added.

Whole-AST effect, same arms: `decls total` **-0.32% to -0.80%** (each friend drags ~5.5 declarations
with it - the function plus its template parameters), `types total` **-0.14% to -0.40%**. `Total
bytes` of AST moves by ±0.03%, i.e. not at all, because a smaller declaration count is offset by
the base subobject; do not expect memory to show this.

**Diagnostics did not improve, and the honest answer is that they were never going to.** The
prediction in §20 was shorter operator candidate lists. Measured on four intentionally failing
programs (incompatible-kind addition, quantity-vs-number comparison, `get<0>` on a non-decomposable
quantity, a bad reference operator), the candidate count is **identical before and after** - 4, 0,
8 and 12 respectively - as are the note count and the line count. Total stderr moves by -0.2%,
except `get_on_nondecomposable` which got **2.4% larger** because the friend now prints as
`quantity<R1, Rep1>` where it used to print as `quantity`. Hidden friends of a class template were
already invisible to ordinary lookup; moving them to a base does not shorten anything a user sees.
Recorded here so the claim is not repeated: the interface base is an AST-size optimization, not a
diagnostics one.

### The pattern is not semantically free

This is the part §20 did not know. A friend declared inside a class template takes the enclosing
specialization by a **non-deduced** parameter, so the *other* operand can reach it through the
class's implicit converting constructors. Hosting the same operator in a non-template base means
deducing both sides, and that conversion is gone.

`symbol_text` relied on it in exactly the way that makes this expensive to notice: `sym == 'b'` and
`unit._symbol_ == "km"` worked because the reversed candidate bound the raw operand to the
non-deduced `const symbol_text&` and converted it. Both spellings are used in the test suite and in
`unit_test.cpp`, and both broke. The fix is four explicit raw-operand overloads in the base, which
must name `symbol_text<N, M>` - the *enclosing* specialization - rather than use CTAD, for two
independent reasons: it reproduces the original conversion target exactly (a size mismatch stays
ill-formed), and it keeps the expression dependent. CTAD would not have worked at all, because the
class template is incomplete at that point in the header and its deduction guides are not declared
until after it. That is the §20 incomplete-type constraint reappearing in a new disguise.

So the corrected guidance from §20 gains a caveat: *hosting friends in a non-template base is free
in AST cost and in ADL, but not in overload resolution.* Before converting, check whether any
operand reaches the operator by conversion; if it does, the conversions must be restored by hand.

### gcc-12, empty bases, and `bit_cast`

`basic_fixed_string` is used as a non-type template parameter throughout the library. Giving it an
empty base made **every compile-time symbol a non-constant expression on gcc-12**:

```
error: 'mp_units::symbol_text<1, 1>("%")' is not a constant expression
       because it refers to an incompletely initialized variable
```

A second portability trap, this one in module builds: the interface base has to be declared before
the class, which means adding a forward declaration - and **that forward declaration must be
exported too**. Left unexported it has module linkage, and the exported definition then cannot
redeclare it:

```
error: cannot export redeclaration 'basic_fixed_string' here
       since the previous declaration has module linkage
```

Header builds never see this, so it is invisible until someone builds the module interface. With
the declaration exported, clang-21 builds `mp_units.core` and `mp_units.systems` and a consumer
resolves every operator - concatenation, comparison, `symbol_text == "km"`, quantity arithmetic and
the vector-component `get()` used by structured bindings - through ADL into the non-exported
`detail` bases, which is the property that makes the whole pattern legal across a module boundary.

The cause is not the NTTP. It is `detail::to_u8string`, which built the UTF-8 half of every symbol
with `std::bit_cast<fixed_u8string<N>>(txt)`: during constant evaluation `bit_cast` leaves the new
empty base subobject uninitialized, and the object is then unusable in a constant expression.
Adding the base to every constructor's mem-init list does **not** fix it - the bad object comes out
of `bit_cast`, not a constructor - so those initializers were removed again; an empty base with no
members is default-initialized anyway, and writing it out only implies a problem that is not there.
Replacing the `bit_cast` with an element-wise copy is the actual fix.

The version boundaries are worth recording, because the first diagnosis ("a gcc-12 quirk") was
wrong by half the support matrix. A minimal repro - `bit_cast` between two trivially copyable
structs that share an empty base, evaluated in a constant expression - fails on **gcc 12 and 13 and
clang 16, 17 and 18**, and passes on gcc 14/15 and clang 20/21. That is five of mp-units' ten
supported compilers, so the workaround is the majority path today, not an exotic fallback.

That matters for how the fix is written. The library keeps `bit_cast` as the `#else` branch behind
`(MP_UNITS_COMP_GCC < 14) || (MP_UNITS_COMP_CLANG < 19)` rather than replacing it outright, because
this header tracks P3094 and `bit_cast` *is* the specification of the operation - reinterpret the
object representation as `char8_t`. An element-wise loop states an implementation instead, and
would be the wrong thing to lift into wording. The guarded form keeps the normative expression
visible in the source and quarantines the defect as a defect, with an expiry condition attached.

### The CRTP fallback: measured, and nothing to do

§20 left open what the pre-deducing-this `quantity_spec_interface<Self>` costs. A/B on one compiler
with `MP_UNITS_API_NO_CRTP` forced both ways (clang-21, so `-print-stats` works on both arms):

| workflow | `quantity_spec_interface<Self>` specs | decls, deducing-this | decls, CRTP | delta |
|---|---:|---:|---:|---:|
| `umbrella/isq_umbrella` | 526 | 334221 | 351311 | +17090 (+5.1%) |
| `isq/kind_safe_interfaces` | 288 | 310738 | 321225 | +10487 (+3.4%) |
| `isq/custom_hierarchy` | 288 | 297831 | 308180 | +10349 (+3.5%) |

That is **~33-36 declarations and ~70-78 types per specialization**, and it is what gcc-12, gcc-13
and clang-16 pay for lacking P0847. `Function decls` barely moves (+26 to +60), which is the tell:
the cost is the per-`Self` base class specialization itself, not its members. **No change is
possible** - the four members are `operator[]` and `operator()`, which the language requires to be
members, so there is no hidden-friend form to move them into. Measured, documented, closed.

### Freestanding functions: inventoried, not converted

The second half of the brief was to consider converting namespace-scope functions taking a
framework entity into hidden friends. The inventory is done and the answer is **no, almost
everywhere**, for a reason that has nothing to do with compile time.

Converting a public function to a hidden friend **removes the `mp_units::`-qualified call
spelling**. `mp_units::value_cast<m>(q)` stops compiling; only unqualified ADL works. That is a
breaking source change for every one of these, and they are numerous: the whole of `math.h` (27
functions - `abs`, `pow`, `sqrt`, `cbrt`, `exp`, `isfinite`, `isinf`, `isnan`, `fma`, `fmod`,
`remainder`, `floor`, `ceil`, `round`, `inverse`, `hypot`, `lerp`, `midpoint`, and the
`quantity_point` overloads), 12 `value_cast` overloads plus 2 `quantity_cast`, the 9
quantity-spec queries in `quantity_spec_conversion.h` (`implicitly_convertible`,
`explicitly_convertible`, `castable`, `interconvertible`, `get_kind`, `is_non_negative`, 3x
`get_common_quantity_spec`), 6 `get_common_unit` overloads, `get_canonical_unit`, `unit_symbol` /
`unit_symbol_to`, `dimension_symbol` / `dimension_symbol_to`, and 14 trig functions across
`si::math` and `angular::math`.

The **declaration-count** case for converting them is nil: they are namespace-scope function
templates, declared once per program regardless of how many entities exist, so the
per-specialization tax that motivated §20 does not apply to them at all.

That is not the same as "no benefit", and an earlier draft of this section wrongly said so. There
is a second, independent mechanism that §20 never measured: **ordinary lookup finds every overload
of a name in the namespace, and overload resolution then has to rank them all - including checking
each one's constraints.** Hidden friends are invisible to ordinary lookup, so a call sees only the
overloads associated with its argument's type. That is a real cost, it applies to *qualified* calls
too (qualifying suppresses ADL but not the ranking), and it shows up in diagnostics.

Sizing the prize, clang-21, counting candidates printed for one bad call:

| call | mp-units candidates | std candidates | what conversion would do |
|---|---:|---:|---|
| `value_cast<m>(len, len, len)` | **11** | 0 | split ~5 `quantity` / ~6 `quantity_point` |
| `get_common_unit()` | 6 | 0 | all take units - no split available |
| `hypot()` | 2 | 9 | mp-units pair leaves non-quantity calls |
| `sqrt(len, len)` | 1 | 6 | already minimal (see below) |

`value_cast` is the clear case: 11 overloads, every one reachable by ordinary lookup, and they
divide cleanly into a `quantity` half and a `quantity_point` half that never compete for the same
call. Hosted as hidden friends of `quantity_iface` and `quantity_point_iface`, each call site would
see about half the list.

`sqrt` is the control that shows the mechanism already working where mp-units applied it: the unit,
quantity-spec and dimension `sqrt` overloads are *already* hidden friends of their interface bases,
and they correctly do **not** appear in that candidate list - only the one freestanding
quantity `sqrt` from `math.h` does, alongside six from libc/libc++. The library has already
captured this win for `pow`/`sqrt`/`cbrt`/`equivalent`/`get_unit`/`get_quantity_spec`; what is left
is the families that live on a single entity type.

So the honest verdict is: converting is **not** free of benefit, and the benefit is a lookup and
diagnostics effect that no metric in this suite currently gates. What it costs is real too - it
removes the `mp_units::`-qualified spelling from public API, which is a breaking source change for
every function listed above. That trade is a design decision, not a measurement, and it is recorded
here as open rather than closed. The experiment that would settle the size of it: convert the
`value_cast` family behind a macro, and A/B candidate counts plus `EvaluateAsConstantExpr` (the
constraint checks that overload resolution performs are constant evaluations, so they *are*
countable) on a `value_cast`-heavy TU.

The `detail::` half of the inventory - roughly 130 helpers across `bits/` and `framework/`, the
dense clusters being `quantity_spec_equation_conversion.h` (~20), `unit_conversion_impl.h` (~35
counting the `collect_measured_constants` overload set), `quantity_spec_hierarchy.h` (9),
`unit_text.h` (9) and `symbolic_expression.h` (13) - is free to change, since no public spelling is
at stake. The same lookup argument applies to them, and more strongly: `detail` is one flat
namespace holding all ~130, so every unqualified call in it ranks against every same-named sibling.
These are the ones to convert first, precisely because they cost nothing to get wrong.

One genuine candidate remains unconverted: **`reference`**, 15 friends in a class template, 4-9
specializations in a typical TU (worst observed 9, so a ~135-declaration tax). It is left for a
separate change because its friends return `detail::reference_t<...>` computed from the enclosing
specialization's own `Q` and `U` in the *return type*, which is where the incomplete-type
constraint bites hardest - every one of those return types would have to be re-expressed
dependently over deduced parameters, and unlike the three conversions above that is not a
mechanical edit.

### The metric, as landed

Adding it to the runner answered three questions the section above did not have to.

**One compile, not two.** `-Xclang -print-stats` was expected to need its own `-fsyntax-only` pass.
It does not: attached to the existing `-ftime-trace -c` compile that already produces the counts, it
reports numbers **byte-identical** to a standalone run, so the AST census is free. It must *not* be
paired with `-fsyntax-only` instead - skipping codegen changes the answer, by 16 decls and 10 types
on `isq/kind_safe_interfaces`, which would leave two columns of the same table describing two
different compiles. `Total bytes` is not parsed at all, for the reason given above.

**Only `Function decls` is gated**, and the argument is dilution rather than redundancy. Two arms
isolate one mechanism each: the hidden-friend conversions move `function_decls` -2.1% to -3.3% while
`decls_total` moves -0.3% to -0.8%, and forcing the CRTP fallback on `isq/kind_safe_interfaces`
moves instantiations +2.2% (18655 -> 19060) while `decls_total` moves +3.4% and `function_decls`
only +0.4% (13580 -> 13640). So each of the two whole-AST numbers is a mixture of the two mechanisms
the sharp metrics already own. The one thing only `decls_total` can see - a non-function member added
to a widely specialized class template - it sees at 1/23rd the resolution: one member alias on
`quantity` is 238 declarations out of 310759, or 0.08%, which no band will ever catch, because 75k
`TemplateTypeParm` declarations that no design decision controls sit in the denominator. It is
rendered as context and not gated. `types_total` is neither: rank **0.997** with `decls_total` across
the corpus, same direction and smaller magnitude on both arms, and the library has no design decision
that adds types without declarations - the §19 test for a second shadow, unchanged.

**The floor is 0**, and the derivation matters more than the number. Every other gated metric earns
its floor from being small: `code_bytes` has a median of 145, so a 1% band is 1.4 bytes. Declarations
are the opposite case - the *smallest* value in the corpus is 8269 (`umbrella/si_lean_umbrella`), so
CI's 1% band already resolves to 83 declarations, and repeats are bit-identical. A floor of 50, which
looks reasonable by analogy, would sit below the band on every workflow in the corpus and never once
bind. A floor that never binds is decoration.

The parse is checked against arithmetic rather than against a recorded number. A synthetic TU with
four hidden friends on a class template specialized N times charges exactly `4N` (290/450/1050
`Function decls` at N = 10/50/200 against a flat 250 with the same functions in a base), and on the
real corpus the runner reproduces every column-D number in the table above to the declaration -
8829, 32308, 11073, 10874, 13580, at `a4ff2a425`, the tree that table was measured on.

## 23. Two questions behind every "just ship a smaller header"

The lean-header question from the Open threads - whether the advice still earns its ergonomic cost -
turned out to be two questions, and the order matters. Before asking *how many symbols does a user
need*, ask *is the per-symbol cost real*. Skip the first and you ship a subset that papers over a bug;
skip the second and you optimize a mechanism that was never the problem. Configuration throughout:
clang++-21, `-std=c++23`, libc++, `-O2 -DNDEBUG`, header-only include paths, instantiation counts from
`-ftime-trace -ftime-trace-granularity=0` (deterministic - the machine was busy, and no wall-clock
number here would have survived that).

**What the header costs, after §20.** Against a floor of 6528 instantiations for
`si/units.h` + `si/prefixes.h`, the full `si/unit_symbols.h` adds **2781 (+43%)**. The split inside
that number is the whole story: the 49 unprefixed symbols - every SI base unit, all 22 named derived
units, and the non-SI units accepted for use with the SI - add **29**. The other **2752** are the
671 distinct prefixed types, at ~4.1 instantiations each. Prefixed symbols are 99% of the cost of the
symbol header and the unprefixed ones are free.

**Where the 4.1 goes.** Each `si::kilo_<metre_>` is a four-deep chain - the prefix type, then
`prefixed_unit`, then `scaled_unit`, then `scaled_unit_impl` - costing 0.40 ms inclusive, spread
evenly over all 24 prefix templates with no hotspot. Three suspects were priced and all three
acquitted:

- **Symbol concatenation** (`Symbol + U._symbol_`): 19 `operator+` instantiations *in total*, because
  the specialization is shared by every symbol pair of the same lengths. 0.03 s of constant
  evaluation across 8066 events is all the text work there is.
- **Magnitude construction**: `make_magnitude` instantiation counts are *identical* with and without
  the symbol header. The 24 prefix magnitudes are shared by all 28 prefixable units.
- **The declarations themselves**: an arm with all 674 prefixed declarations rewritten as aliases of
  their unprefixed unit measured **exactly** the floor. Declaring 674 `inline constexpr` variables is
  free; instantiating 674 distinct types is not.

**One layer of the four was pure overhead.** `prefixed_unit` derived from
`scaled_unit<M, U>::_base_type_` - instantiating the `scaled_unit` specialization for the sole purpose
of naming its base, `scaled_unit_impl<M, U>`, which it then derives from. Naming that base directly
gives the identical base class and removes one instantiation per prefixed symbol: **-673 on a
`unit_symbols.h` TU (-7.2%)**, -6.5% on `si.h`, and 2.7-7.0% on *every* workflow in this corpus. The
`requires(M != mag<1>)` that `scaled_unit` used to enforce is restated on `prefixed_unit` so a
unit-magnitude prefix stays ill-formed; that guard costs 20 instantiations across the whole header.
The other three layers are irreducible: the prefix type is user-visible, `prefixed_unit` is the type
being defined, and `scaled_unit_impl` is the base the framework's `get_canonical_unit_impl` overload
set deduces `M` and `U` from.

So the mechanism fix is worth a quarter of the prefixed wall, and **the remaining three quarters can
only be paid down by instantiating fewer types**. Subsetting was not made moot - which is exactly what
the first question exists to find out.

**Measuring which symbols are used, exactly.** The obvious approach - regex the corpora for symbol
names - was written, run, and thrown away. In files that use `unit_symbols`, `T` matched template
parameters, `t` matched `return d / t;`, `a` matched `walk_ulps(a, -4)`. Context filters ("preceded by
`*` or `/`") shrank the error without bounding it, and the symbols they corrupt are single letters -
`T`, `V`, `K`, `N`, `C` - which is to say the named SI derived units.

The compiler already knows the answer. Copy `unit_symbols.h` into an include overlay with every
declaration marked `[[deprecated("MPUSE:<name>")]]`, compile each corpus file with
`-fsyntax-only -ferror-limit=0 -Wno-everything -Wdeprecated-declarations`, and keep the warnings whose
file is the corpus file. That is an exact use-site count, it needs no parser, and `-ferror-limit=0`
means files that do not fully compile - a corpus of deliberate compile-error examples, a test needing
an absent backend - still report every use the front end reached. **8231 uses across 99 files**
(`example/`, `test/static`, `test/runtime`, `test_package/`, this suite's workflows, and Chip's
cross-library corpus). **85 of the 771 spellings are used at all. 686 are never used once.**

**But usage data cannot design the subset.** The temptation is to cut at a coverage percentile - 19
symbols reach 95%. That produces a header where `kHz` is present and `MHz` is not, because one corpus
happened to write one and not the other, and no user could predict its contents. The corpus is small
(47 hand-written example programs); absence is weak evidence. So the set is defined by **what industry
writes**, researched per unit and per domain, and the usage data is demoted to a validator: the rule
picks the symbols, the corpus checks that the rule missed nothing real.

That research is worth more than the header it produced, because most of it is counter-intuitive:
`cGy` is the radiotherapy prescribing convention (an error-reduction measure - AAPM 263); `daPa` is
standardized for tympanometry and `daN` is printed on every EU lashing strap, making deca- a live
professional prefix; `20 uPa` is the ISO 1683 acoustic reference; viscosity datasheets are in `mPa s`;
Chandra denominates observing time in `ks`; ocean heat content is reported in `ZJ`; `nHz` is the
pulsar-timing gravitational-wave band. And symmetrically, four "obvious" prefixes fail on evidence -
`kcd`, `kF`, `kC`, `kK` all lose to the unprefixed form or a different unit in their own domain
(lighthouses are rated in cd, supercapacitors are marked "3000 F", charge is sold in A h, plasma
temperature is written in K or eV). `pH` is excluded for a different reason: picohenry is real, but the
spelling is the chemistry quantity.

**Result.** 218 spellings over 142 distinct prefixed types:

| TU | HEAD | after | note |
|---|---:|---:|---|
| `si/units.h` + `si/prefixes.h` (floor) | 6528 | 6523 | no symbols at all |
| `si/unit_symbols_essential.h` | - | **7035** | +512 over floor |
| `si/unit_symbols.h` | 9309 | 8636 | +2113 over floor |
| `si/core.h` | 7507 | **7037** | *gains* 218 symbols and still drops 6.3% |
| `si.h` | 10298 | 9625 | -6.5%, all of it the mechanism fix |

The essential header carries **24% of the full matrix's cost** and covers **100% of user-facing uses
and 99.74% of all 8231** - the 21 misses are `si_test.cpp` sweeping every prefix of the metre, which is
the library testing the prefix machinery rather than anyone using it. A TU moving from `si.h` to
`si/core.h` now pays 7037 instead of 9625, **-27%**, and gets the symbols it is likely to want.

**Gating this needed a new workflow.** Every existing workflow includes the full `si.h`, so the corpus
could see the mechanism fix (uniform -673) but was structurally blind to the header split. `umbrella/
si_lean_umbrella.cpp` includes `si/core.h`, and the gap between it and `si_umbrella.cpp` is now a gated
number: what a TU pays for the parts most code does not use.

The transferable part is the shape of the question. "Ship a smaller header" is a plausible answer to a
question nobody measured - and here it was *half* right. The per-item cost had a 25% bug in it that no
amount of subsetting would have found, and the item count needed an exact usage measurement plus
outside evidence, because the codebase's own corpus is a biased sample of its users. Both halves were
cheap to measure. Neither was guessable: the mechanism looked like symbol_text concatenation (it was
0.03 s), and the subset looked like a frequency cut (which would have shipped `kHz` without `MHz`).


## 24. CODATA: what a measured constant costs, and where the bill actually lands

The generated CODATA system (549 constant definitions over three adjustments) is the first thing in
the library whose cost is dominated by **magnitudes** rather than by unit diversity. `scaling/broad`
deliberately holds magnitudes fixed - an earlier version scaled them and ~12% of its slope turned out
to be prime factorization rather than the axis it exists to measure (§13) - so nothing in the corpus
could see this until now. Four workflows were added: three nested umbrella includes
(`codata_lean_umbrella` = the 25 essential constants, `codata_2022_umbrella` = one full adjustment,
`codata_umbrella` = all three) plus `constants/codata_expressions`, which includes the lean tier and
computes with it. Configuration throughout: clang++-21, `-std=c++23`, libc++, `-O2 -DNDEBUG`,
header-only, counts from `-ftime-trace -ftime-trace-granularity=0`, wall time best-of-3 on a busy
machine (quoted only where the ratio is larger than the noise by an order of magnitude).

| TU | instantiations | const evals | fn decls | wall |
|---|---:|---:|---:|---:|
| floor: `si/units.h` + `si/constants.h` + `codata/adopted_values.h` | 7669 | 29219 | - | - |
| `codata/codata2022_essential.h` (25 definitions) | 12776 | 48831 | 11658 | 2.10 s |
| `codata/codata2022.h` (191) | 36756 | 151132 | 25802 | 5.79 s |
| `codata.h` (549, three adjustments) | 67529 | 294841 | 45675 | 11.35 s |
| `si/core.h`, for scale | 7000 | 26628 | 8272 | 1.41 s |
| `si.h`, for scale | 9590 | 37790 | 8833 | 1.78 s |

**A constant is the most expensive thing the library defines, and it gets cheaper the more of them
you define.** The marginal cost per definition falls monotonically: **204** for the essential 25,
**144** for the other 166 of the 2022 adjustment, **86** for the 358 definitions of 2014 and 2018 on
top of it. That gradient is the finding. Against §12's per-definition scale - 1 instantiation for a
base unit, 12.6 for a prefixed one, 114.2 for a derived one - even the cheapest constant costs more
than a derived unit, because it *is* a derived unit plus a 10-15 digit rational magnitude plus a
second magnitude for its standard uncertainty. What the later adjustments get for free is the unit
expression: `J/T`, `m³ kg⁻¹ s⁻²` and the rest were already composed by 2022, and re-measuring the same
physical constant only mints new magnitudes. So **86 is roughly the price of two magnitudes** and the
difference up to 204 is the unit expression and the one-time framework machinery.

**The header's own claim is off by a factor of 35.** `codata2022_essential.h` says the full table
"costs two orders of magnitude more to compile" than the essential tier. Measured: **2.9x** on
instantiations and 2.8x on wall time (5.7x if you count only what each adds over the floor). The tier
split is still correct - 2.9x is a large multiple of a large number - but the sentence describes the
library as it was before §21 gave `find_first_factor` a Pollard's rho path, when a full table was a
`-fconstexpr-loop-limit` failure rather than a slow compile. A perf claim in a shipped header ages
exactly as badly as a perf claim anywhere else.

**Where the bill lands is a packaging decision, not a cost.** Under headers, a TU that never includes
`codata.h` pays nothing for it: that is the whole reason the constants are a system of their own
rather than part of `si`. Under **modules** that guarantee is gone, because `mp-units-systems.cpp`
includes the codata umbrella, so the whole table is in the `mp_units.systems` BMI and every consumer
of `import mp_units;` pays for it. Building that interface unit with and without the include:

| `mp_units.systems` BMI | instantiations | fn decls | on disk | build |
|---|---:|---:|---:|---:|
| as shipped | 98814 | 66293 | 156 MB | 19.3 s |
| without `#include <mp-units/systems/codata.h>` | 45907 | 33408 | 83 MB | 9.0 s |

**CODATA is 54% of mp-units' systems module interface** - it doubles the BMI's build time and its size
on disk for constants most consumers never name. The interface build is paid once per configuration
rather than per TU, which is the argument for not panicking; the counter-argument is that this is
precisely the cost the header split was designed to avoid, and it came back the moment the same
sources were packaged as a module. A separate `mp_units.codata` module unit would restore the split
under modules; that is a library decision, and this is the number it should be made against.

**The consumer side of the same story** is `constants/codata_expressions`: 21995 instantiations for
the lean tier plus `si.h` plus twelve expressions (photon energy, de Broglie wavelength, cyclotron
frequency, Newtonian pull, thermal energy both per particle and per mole, two dimensionless ratios of
constants, and two quantities expressed *in* a constant as their unit). Against the same includes
without the expressions that is roughly 6100 instantiations for twelve expressions, ~500 each - an
order of magnitude above the 3.0/step that `scaling/narrow` charges for reusing warm quantity types,
because every product of two constants is a derived unit the framework has never seen and every
conversion out of one is magnitude arithmetic rather than a table lookup. That is the axis this
category exists to hold.


## 25. Red means slower: the basis-aware gate, the entity census, and the price list

The gate had a structural false positive: every `umbrella/` workflow measures raw header inclusion,
so the library ADDING a unit tripped the same band as the library GETTING SLOWER, and the only remedy
was rebaselining - which blesses whatever else moved in the same commit. The fix is to change what
the gated number IS, per workflow, and the gate table now names it in a `basis` column. Configuration
throughout: clang++-21, `-std=c++23`, libc++, counts from the usual traced compile, everything below
recorded at `a742af8c4` (v2.5.0-710), the same commit the previous baselines described.

**The census: count definitions from the compiler, not from the source.** Defining a unit, spec or
constant derives a struct from one of five scaffolding class templates, and clang emits exactly one
`InstantiateClass` event per distinct specialization of them - verified on six umbrella TUs, events
== distinct every time - so counting distinct `detail` strings in the trace the suite already parses
is bit-deterministic and free. It also counts what the compiler PAYS rather than what the source
spells: `si.h` spells 24 prefix templates and instantiates 673 prefixed units for the symbol matrix,
and a grep would report the former. `update` derives per-kind prices from workflow pairs whose
include sets differ in almost nothing but one kind (`RATE_AXES`, solved in order so an impure axis
subtracts the kinds priced before it), and records them beside the numbers they price.

**The include twin: subtract the workflow's own preamble.** For every workflow with a body,
`measure_counts` compiles an empty-main TU with the identical include preamble - once per distinct
include set, 21 twins for 43 workflows - and the gate reads workflow minus twin. A system header
gaining entities moves both sides equally and cancels, so the `use` basis prices only the code the
workflow itself writes. The subtraction is exact, and it sharpened the corpus for free: the four
`text/` workflows now gate on the printing facility ALONE (printf 42, ostream 167, println 1894,
std::format 2019 instantiations - the shared workload lives in the twin and cancels), and the
scaling series' use-costs reproduce its slopes to the digit (broad: (31851-1855)/240 = 125.0/step).
Umbrellas, which ARE their include sets, gate on the `residual` instead: baseline plus census growth
priced at the recorded rates, equal to the plain total whenever the census did not move. Floors were
re-derived because the smallest gated number fell from 8269 to 42: instantiations 8, constant
evaluations and declarations 16 - set where the corpus says movement stops meaning anything (§22
measured 2-12 constant evaluations of drift on arms that moved nothing else).

**The price list.** Every `check` and single-ref `counts` now opens with the corpus reduced to what
one thing costs, because that is the question every table below it is evidence for:

| what one thing costs | instantiations |
|---|---:|
| include the core framework (defines nothing) | 2556 |
| define one prefixed unit | 3.2 |
| define one quantity spec (shallowest chapter) | 49.8 |
| define one named unit | 62.0 |
| define one measured constant (repeat adjustment) | 91.9 |
| compose one more distinct derived unit in user code | 125.0/step |
| one more line reusing warm quantity types | 3.0/step |

**The ISQ chapters answer §23's open question, and the answer is that specs are not one price.**
Chapters include their dependency chapters, so each one's own cost is its umbrella minus the deepest
chapter it includes:

| chapter (over its dependencies) | own specs | inst/spec | const evals/spec | fn decls/spec |
|---|---:|---:|---:|---:|
| light_and_radiation (over electromagnetism) | 17 | 34.5 | 139 | 19.0 |
| space_and_time (over core) | 56 | 49.8 | 181 | 23.1 |
| information_science (over mechanics) | 13 | 59.2 | 253 | 33.8 |
| atomic_and_nuclear_physics (over core) | 29 | 59.3 | 216 | 23.6 |
| thermodynamics (over mechanics) | 32 | 60.4 | 237 | 31.8 |
| electromagnetism (over mechanics) | 69 | 111.6 | 436 | 50.3 |
| mechanics (over space_and_time) | 43 | 119.1 | 467 | 57.6 |

Mechanics and electromagnetism charge 2-3x the other chapters PER SPEC, on all three metrics at
once, and attribution between the space_and_time and mechanics umbrellas names the mechanism: the
quantity-equation pipeline. A spec that is a plain hierarchy node (`height : length`) costs ~50; a
spec that carries an equation (`force = mass * acceleration`) additionally runs
`try_extract_common_base` (+178 across the chapter), the `type_list_map`/`merge_sorted` cluster
(+172/+144/+127), `expr_simplify` (+109) and `are_ingredients_convertible` (+87) at definition time
- §17's ingredient-matcher cluster, now with a per-definition price on it. The same diff bills
`std::__check_pair_construction` +120, `std::tuple_element` +96 and `std::optional` +84 to a TU that
names none of them: libc++'s pair/optional SFINAE machinery, paid per equation, which a lightweight
internal struct in that consteval path would avoid.

**The gate attributes its own failures now.** Anything past the advisory band makes `check`
materialize the baseline's recorded sha and run the `attribute` machinery on the worst movers, so a
red gate arrives with the entities that moved it. The redesign got a live validation the day it was
built: the working tree had uncommitted spec additions, the old total-basis gate failed
`umbrella/isq_umbrella` at +3.17%, and the attribution section correctly showed uniform
`type_list`/`expr_fractions` machinery growth - the signature of MORE SPECS, not slower ones. Against
the re-recorded baselines the SAME tree passes: the census-changes section reports
`isq_light_and_radiation +18 quantity_spec: growth priced at +896 instantiations`, the residual gates
at -1.06% (the added specs are plain hierarchy nodes, slightly cheaper than the recorded shallow
rate), the median across use-bases is +0.0%, and the run exits green. One tree, both gates, and only
the new one tells growth from slowness.


## 26. The safety ladder, the define-series, and what an entity costs without its ecosystem

Unit 2 of the redesign adds the three workflow tiers unit 1's machinery was built to read: a
`safety/` ladder, the definition-side scaling shapes, and the first `real_life/` snapshot. Same
configuration as §25 (clang-21, c++23, libc++, clean `a742af8c4`), and every number below is a
USE-COST - the include twin is already subtracted, so these are what the code in the file costs,
not what its headers cost.

**What each safety level charges.** One flight profile (altitudes, airspeed, kinetic and potential
energy, ISA temperature at cruise), written four times with identical std includes and identical
printed values - only the safety level differs:

| rung | safety | use-cost (inst) | increment | fn decls | inclusion paid |
|---|---|---:|---:|---:|---:|
| raw_doubles | none (no library) | 0 | - | 0 | 0 |
| simple_quantities | levels 1-4 | 2,042 | +2,042 | 1,242 | 9,790 (si) |
| typed_quantities | + level 5 (quantity safety) | 5,042 | +3,000 | 2,850 | 15,837 (si + mechanics) |
| affine_quantities | + level 6 (points/deltas) | 5,335 | +293 | 3,081 | 15,837 (same set) |

The headline: dimension-through-kind safety costs ~2k instantiations of use for a small TU, full
quantity safety roughly 2.5x that, and mathematical-space safety is nearly free (+293) once the
typed rung is paid - `quantity_point` adds origins, not machinery. The raw rung measures exactly 0
instantiations, which makes the simple rung THE adoption-cost number an evaluating user asks for
(Chip's question from §25's margins): ~2k instantiations of use plus the ~9.8k si include, in ms on
whatever machine the report ran.

**A definition without its ecosystem is nearly free.** The `scaling/define_*` shapes define one
entity per line (names minted from `__LINE__`; magnitudes fixed for units and specs, varied for
constants, because factorization IS the constants axis). Their slopes, against the as-shipped rates
the umbrella family diffs recorded in §25:

| entity | bare definition (slope) | as the system ships one (rate) | the difference is |
|---|---:|---:|---|
| named unit | 1.0 | 62.0 | the SI symbol/prefix ecosystem |
| leaf quantity spec | 0.0 | 49.8 | hierarchy diversity and equations |
| measured constant | 28.6 | 91.9 | the uncertainty payload and unit refs |

The spec row is the discovery: under the deducing-this API a leaf spec's base is
`quantity_spec<parent>`, so every sibling shares ONE specialization and a leaf definition costs
exactly 0 instantiations, 1 constant evaluation and 9 declarations. Two consequences. For §25's
chapter economics: the 34.5-119.1 per-spec chapter prices are ENTIRELY equations and base-form
diversity - the definitions themselves are free. For the census: the quantity_spec kind counts
distinct base forms, not defined names (both sides of any comparison count the same way, so the
residual gate is unaffected - but the column must not be read as "specs defined"). The zero also
forced a gate fix: `slope_deltas` now takes deltas against max(base, 1), so a regression from 0.0
to 1.0 inst/step reads as +100% instead of being skipped to dodge the division.

**The first real_life snapshot.** `real_life/storage_tank` (frozen from mp-units' example, custom
specs with a constrained equation, a class hierarchy over typed quantities, chrono interop,
iostream + std::format output) pays 26,758 instantiations of inclusion and 8,794 of use - and emits
223 KB of code, instantly the corpus's largest object file, against text/output_format's isolated
147 KB. The tier's claim is deliberately modest: it prices the feature MIX in one TU, not
production scale - a 145-line example is still tiny next to a real application file, and size
itself is what the scaling slopes model (a production TU reads as its include intercept plus the
slopes times its size).

Upstream leads this adds to §25's list: an SI unit's cost is ~98% ecosystem (what exactly in si.h
charges 61 instantiations per unit beyond the 1-instantiation definition - the symbol table?), and
a CODATA constant's uncertainty payload costs about twice the constant itself (91.9 vs 28.6 bare;
each `standard_uncertainty` carries its own magnitude arithmetic).


## 27. glide_computer, and the report now leads with its answers

Unit 3 closes the redesign's loose ends. Configuration as before; numbers from the recorded
clean-sha baselines.

**The corpus's biggest TU.** `real_life/glide_computer` flattens mp-units' four-file example
(geographic.h, the glide computer lib and its driver) into one frozen 869-line workflow: kind-safe
geographic coordinates over bounded point origins, frame projections between azimuth conventions,
six custom formatters, chrono interop, ranges algorithms over vectors of typed quantities and a
simulation loop. It measures 21,118 total instantiations - 11,816 for its 28-header include set,
9,302 of use - plus 44,104 constant evaluations and 6,283 function declarations of use, and 234.6 KB
of emitted code, the corpus's largest object file. The instructive comparison: six times
storage_tank's source buys almost the same use-cost (9,302 vs 8,794), because most of
glide_computer's lines are type definitions, formatters and plumbing rather than quantity
expressions - one more data point for "the mix, not the line count, is what costs".

**The price list now travels.** `report` carries the per-ref price-list rows in its JSON payload
and `summary` renders a `## Price list` section per configuration right under `What changed` -
so the CI artifact and the merged fleet report lead with the corpus's answers instead of burying
them under evidence tables. `check` and single-ref `counts` already printed it; now every consumer
of the numbers sees the same headline.

**Chip's cell.** Modules consumer wall-time cells now lead with the ABSOLUTE ms difference against
the same compiler's plain build - `27 (-1749 ms, -98%)` for si_umbrella as a module consumer -
because each workflow's own total is a different denominator, and the §25 margins showed an expert
reader could not extract "each TU compiles ~1.7 s faster" from a column of percentages. The
percentage stays for scale; the milliseconds are the finding.


## 28. The level-5 tax, measured twice - and what a spec expression costs alone

Configuration as usual (clang-21, c++23, libc++, clean `a742af8c4`), from two new scaling shapes.

**`scaling/typed_broad` mirrors `broad` line for line** - the same eight bases, the same
(a, b, exponent) triple per index, the same arithmetic - with exactly one difference: every
reference carries its quantity spec (`isq::length[si::metre] / isq::time[si::second]` instead of
`m / s`), so each step derives a distinct STRONG quantity. The slopes: 125.0 instantiations per
derived quantity with simple quantities, **307.4 with typed ones - the level-5 abstraction tax is
+182.4 per derived quantity (2.46x)**, with constant evaluations (+614/step) and declarations
(+102/step) moving proportionally. The safety ladder measured the same abstraction on a whole
program - simple 2,042 -> typed 5,042 use-instantiations, **2.47x** - so two fully independent
measurements (a synthetic slope, a real program's twin-subtracted total) agree to the second digit.
This is the quotable line of the safety-cost story: typed quantities cost ~2.5x per derived
quantity, and whether that is cheap or dear depends on the level-5 errors they catch.

**`scaling/specs_broad` prices the constraint algebra alone**: one distinct spec expression per
step (`base_a * pow<e>(base_b)` over the seven ISQ base quantities), checked with
`implicitly_convertible` the way a `QuantityOf` constraint would, no quantities involved:
**51.3 instantiations per expression**. Of the +182 typed tax, ~51 is the equation pipeline itself;
the remainder is typed-reference and conversion machinery - the next decomposition target.

Housekeeping from the same round: `umbrella/si_units_umbrella` (si/units.h - definitions, no
symbols, no prefix matrix) gives the named-unit rate a pure axis and prices the SYMBOL TAX as an
include row (si_units -> si_lean); `types_total` is retired outright (rank 0.997 with
`decls_total`, no consumer - a metric nobody reads is storage, not measurement).


## 29. The page, the tag, and the hostname that lied

**The fleet summary was 1,417 lines, 1,241 table rows, 37 sections** - and its owner called it
"human unreadable", which the numbers confirm: nobody scrolls twelve thousand cells. The redesign
(nine review rounds on a live mock built from a real run's data) rests on one rule: THE PAGE
ANSWERS QUESTIONS, THE ARTIFACT HOLDS DATA. `report`/`summary` now emit a two-screen page - what
changed, one bar-table row per configuration, the price list split by question, the per-interface
modules breakdown, the safety ladder - and the full tables ship only in the artifact
(`--full-output`), beside the page markdown and the per-arm JSONs. The same run renders as 67
page lines against 1,396 full ones. Presentation decisions that survived review: Unicode
bar-tables everywhere and NO Mermaid (several measurements per row, the number beside its bar, no
legend, no renderer risk; full-width glyphs only - `▍▋▎` ghost in enough fonts to have failed a
screenshot review); wall-clock bars in a softer shade because withholding a comparison readers
will make anyway is not honesty; every caption says what the metric IS and how it was MEASURED.

**Hostnames cannot identify machines, and the fleet's own control row proves the damage**: every
GitHub runner reports one generic hostname while one run's arms spanned Xeon 8573C, EPYC 7763 and
EPYC 9V74 - and `safety/raw_doubles`, identical work with no mp-units at all, measured 32 ms on
the headers arm and 23 ms on the modules arm. A ~40% machine disparity under a single name is why
cross-arm wall-clock deltas are noise, why the suite's "compare down a column, never across" rule
now has an enforcement mechanism - `same_machine()` accepts only payloads sharing an explicit
`--machine-tag` - and why CI gained a `modules-ab` job that measures headers and `import
mp_units;` back to back on ONE VM.

**The modules wall-clock story, settled on native hardware (2026-08-11).** The `modules-ab` job did
what it was built for - headers and `import mp_units;` back to back on ONE GitHub runner (EPYC 7763,
shared `--machine-tag`) - and the answer is that BOTH earlier framings were too simple. The corpus
splits almost exactly in half: **23 of 45 workflows compile faster under modules, 22 compile
slower**, netting **-20.6%** wall clock over the measured subset. The split is not random, it is the
mechanism: inclusion-dominated TUs win enormously (`umbrella/codata_umbrella` 18.6 s -> 33 ms,
`isq_umbrella` 6.6 s -> 32 ms - an empty main that only includes headers stops parsing them
altogether), while use-dominated TUs lose (`scaling/typed_broad_256` +5.1 s,
`define_constants_256` +4.0 s, `specs_broad_256` +3.6 s - each first USE of a name deserializes that
template's specialization table). The safety ladder, which is real user code, sits on the losing
side and reproduces the workstation result: levels 1-4 pay 3,997 ms with headers against 5,920 ms as
a module, with the whole gap in the use phase (591 ms -> 5,888 ms) while inclusion collapses
(3,406 ms -> 32 ms). So: **modules do not make a units library uniformly faster or slower - they
replace the cost of PARSING the library with the cost of DESERIALIZING what you use**, and which way
a given TU lands depends on its ratio of includes to distinct instantiations. Mateusz's instinct that
modules are faster was right corpus-wide; my "modules are slower" was right for use-heavy code; the
old cross-runner CI numbers were noise either way. One reporting lesson came with it: the page had
summarized this with a MEDIAN, which for a bimodal distribution describes neither half - it now
reports the split, the net, and the extremes on both sides.

**The earlier workstation measurement, for the record.** On one pinned
workstation, across a six-configuration isolation matrix ({c++23, c++26} x {headers, modules,
modules+import std}), quantity-USING consumers compile 1.3-1.8 s SLOWER under `import mp_units;`
despite -87% instantiations; the trace attributes 3.8 s of a 4.4 s compile to `Load External
Specializations` (3.2 s for `kind_of`, 2.9 s for `detail::operator*`) - lazy BMI loading bills
the first USE of a template with deserializing its whole specialization table from the
~97k-instantiation monolithic systems BMI, and a tmpfs test excludes I/O. Empty-main consumers
stay ~30 ms: the import is free, the names are not. Splitting the safety ladder's wall clock into
inclusion and use puts a number on that sentence: on the simple-quantities rung the inclusion twin
costs 2,069 ms with headers against 33 ms as a module (a 60x win), while the code the user wrote
costs 304 ms with headers against 4,738 ms as a module - a 15x LOSS that swallows the win whole.
The entire tax lives in the use phase, which is also why an empty-main modules consumer looks free
and a real one does not. NOT yet publication-grade: the earlier
"CI shows modules faster" impression dissolved into the cross-runner noise above, so the
`modules-ab` job is the native-hardware confirmation this finding waits for, and the separate
observation that use-instantiations SHRINK under modules (simple rung 2,042 -> 1,324) still needs
its own attribution. Either way, the mechanism is one more argument for splitting
`mp_units.systems` (§24): a smaller BMI means smaller per-template specialization tables for every
consumer.


## 30. Attribute a price on the basis the price was measured

The A/B page's first real question came from its own output: why did `print quantities via
`std::format`` go 1,625 -> 2,019 (+24.2%) from v2.5.0 to 2.6, when everything else got cheaper? The
attribution said the opposite of the price - `text/output_format`'s TOTAL instantiations FELL from
17,738 to 12,974 - and both numbers were right, which is the finding.

That workflow's price is a USE-COST: the workflow minus an empty-main TU with its exact includes. The
twin fell 16,113 -> 10,955 (the SI/magnitude work of §25-§29), the workflow fell 17,738 -> 12,974,
and the difference between those two falls is a RISE of 394 in what the four `std::format` calls
themselves instantiate. Attributed on the use basis, the +394 decomposes as: `std::formatter` +81
(164 -> 245), then magnitude and canonical-unit machinery appearing at the CALL site where it used to
run at include time (`type_list_merge_many_sorted_impl` +28, `get_canonical_unit_impl` +21,
`operator*` +17, `type_list_map_impl` +16, `mag_less` +11, `unit_magnitude` +10), plus libc++'s
compile-time format-string validation (`__compile_time_validate_argument` +14, `__format_spec::__parser`
+13) - and `unit_symbol_impl` -19, `dimension_symbol_impl` -19 going the other way.

So formatting a quantity in 2.6 is CHEAPER for a whole TU (-27%) while the share attributable to the
format calls themselves is DEARER (+24%), because work moved out of the headers and into the call
site. Both statements describe the same release honestly, and which one a reader gets depends
entirely on the basis - which is why the tool now attributes a price on the basis that price was
measured (workflow minus twin on each ref, then diffed), and says which basis it used. Before the
fix, the page could show a +24% price above a table of -1,000s: an explanation pointing the opposite
way from the thing it explains is worse than no explanation.


## 31. A rewrite that builds faster and still turns the gate red

mp-units PR #848 replaced the engine that decides whether one quantity specification converts to
another. Builds got faster and the instantiation gate failed. It is §2's finding that the count is
not a proxy for time, met in a real PR.

Wall time on the PR's first push, against master, interleaved in one session (5 reps, pinned to one
CPU, WSL2, each workflow's best of 5 summed), over the 24 workflows that compile on both refs:

| compiler | master | PR | change | noise floor |
|---|---:|---:|---:|---:|
| clang-23 | 89.8 s | 79.8 s | -11% | 7.2% |
| gcc-15 | 55.1 s | 48.2 s | -12.5% | 2.7% |

The same push, gated on clang-23 / c++26 / libc++ against the baselines recorded at acc6c9c7b,
failed three workflows on the use and residual bases: `isq/vector_quantities` 1,082 -> 1,146
(+5.9%), `isq/custom_hierarchy` 1,879 -> 1,983 (+5.5%) and the `isq_space_and_time` umbrella
residual 4,967 -> 5,178 (+4.2%). The median moved -1.27%, and 61 of the 64 workflows improved past
the notice band on at least one metric (127 workflow-metric rows, 103 of them constant evaluations
and function declarations). Whole-TU counts fell with the time: `vector_quantities` went 15,941 ->
15,182 against master. As in §30, the headers got cheaper by more than the conversions got dearer.

**The use cost is one shape: `kind_of<derived K>` converted to a named target**, such as
`isq::length / isq::duration` to `horizontal_speed`. The old engine reduced it to a conversion
between kind roots, so many targets shared one specialization. In master's traces such a conversion
cost 23 to 32 instantiations, but in `custom_hierarchy` `horizontal_speed` paid only 4 because
`sink_rate` had already paid 23. The new engine runs its full reduction for each target. Some libc++
pair and tuple machinery disappeared: `std::__check_pair_construction` 152 -> 12 and
`std::tuple_element` 112 -> 0 in `vector_quantities`. That was almost all include cost, 147 and 108
of them in the include-only twin. It explains the cheaper headers, not the dearer conversions. Of
the umbrella's growth over master (4,903 -> 5,178, +275), about 246 comes from the PR's ISQ model
changes in `space_and_time.h`: chiefly `propagation_coefficient` becoming the parent of
`attenuation` and `phase_coefficient`, which adds two equation-checked definitions, plus a new
equation for `angular_repetency`. With master's `space_and_time.h` the PR measured 4,932, +0.6% over
master.

**Five main cuts, verdicts unchanged.** Use-basis instantiations of `vector_quantities` /
`custom_hierarchy` / the umbrella total, each cut measured on its own, on top of the ones above it:

| change | delta |
|---|---:|
| `type_list_join` joins 2, 3 or 4 lists in one instantiation instead of one per list | -15 / -27 / -42 |
| instantiate the exact-equation and own-tree checks only for a side of a single factor | -5 / -10 / -20 |
| skip simplifying common factors when the sides share no base, and drop a class wrapper around a predicate | -24 / -31 / -36 |
| find declared kinds from the kind root, read the sort key's roots without a function per quantity, skip the kind boundary after `none` | -3 / -14 / -49 |
| pair without the list of every factor unless a tree ranks `cast` | -4 / -11 / -8 |

Three smaller edits that also shipped account for another -1 / -8 / -3. The static tests and two ISQ
verdict dumps (137,641 and 28,698 conversions, byte-identical at every checkpoint) cover the
verdicts. The dumps hold named quantities, their equations and their kinds, but no
`kind_of<derived>` source, the shape the cuts target, which only the tests check.

What shipped also carries two correctness fixes, in a separate commit, that cost a little: a tie
between equally deep factors is now searched instead of decided by name, and an upcast between named
quantities checks the declared kinds their equations carry. With all of it, the gate passes at a
median of -2.64%, with 7 advisory rows (worst `vector_quantities` +2.4% over the baseline, +1.3%
over master). Wall time of that final state against master, measured the same way in a second
session: clang-23 87.0 s -> 75.8 s (-12.9%, noise floor 4.8%), gcc-15 50.9 s -> 44.7 s (-12.2%,
noise floor 6.5%). Master alone moved 7.5% on gcc between the two sessions, so only the comparisons
within a session mean anything.

The baselines here still need re-recording for this PR, and the advisory rows will go red under this
repository's tighter bands until they are.

## 32. Six PRs, one red gate, and the three costs that were not the features

Between 2026-10-14 and 2026-10-16 mp-units merged six PRs that extend the framework: quantity-character masks (#851), a kind kept per factor of an equation (#852), bounds as a value (#854), undeclared vector decomposition (#855), the kind boundary applied everywhere (#850) and a small `inverse` refactor (#856). The gate against the §31 baselines (`c47affe81`) went red on all three standards and stayed red, deliberately, until the batch had landed: six reviews of the same growth would have been five too many. This section is the analysis that followed, done against the merged tree `5df0314d00` with clang 23 on the use basis, and the shape of the result is worth stating first: **of the three kinds of growth the gate reported, only one was the price of the features.** The other two were the new code doing work it could skip, and a corpus workflow calling a deprecated name.

**What the gate said.** At C++23, ten rows past the 3 % band: constant evaluations on `parity/unit_conversions` (4,198 -> 4,604, +9.7 %), `isq/fractional_exponents` (2,881 -> 3,145, +9.2 %), `parity/value_conversions` (+3.1 %), `scaling/specs_broad_016` (+3.1 %) and the `isq` umbrella residual (+3.5 %); instantiations on `generic/generic_interfaces` (3,011 -> 3,264, +8.4 %) and `isq/kind_safe_interfaces` (2,889 -> 3,013, +4.3 %); function declarations on `generic_interfaces` and the `specs_broad` series, whose slope went 20.2 -> 21.2 declarations per step (+4.6 %). At C++26 the same list plus every ISQ chapter umbrella on constant evaluations, `specs_broad_256` leading at +14.0 %. The median across non-umbrella workflows moved 0.00 % on every standard: whatever this was, it was not the framework getting uniformly dearer.

**Reading a diff on the right basis.** The first whole-TU A/B of `unit_conversions` showed constant evaluations *falling* by 6,524, from 48,717 to 42,193. The gate had said +406. Both were right: the gate measures the workflow minus an empty-main twin with the same includes, and the headers had become much cheaper to parse (the character-mask rewrite took `get_character<>` from 70 instantiations to 0 and the old `RepresentationOf` atoms with it) while the use sites had become dearer. A whole-TU number buries the second under the first. Every number below is twin-subtracted, the way the gate computes it, and the attribution is by source location: an `EvaluateAsConstantExpr` event carries only a location, so each one was credited to the innermost enclosing `Instantiate*` event by timestamp nesting.

**Cost one: comparing names with operators.** The sort predicate that orders the factors of every quantity-spec product, `quantity_spec_less_value`, compares three `std::string_view`s, and #852 added a fourth comparison (`!=` before `<`, so a kind factor sorts right after the quantity it wraps). The gate saw the fourth: the extra 64 comparisons in `specs_broad_064` arrived with +196 evaluations of libc++'s `__enable_if_t`, +147 of `is_error_code_enum<_Ep>::value` and +49 of `is_error_condition_enum`. Since C++20 libc++ spells `string_view`'s relational operators through `operator<=>`, so `a < b` is a rewritten candidate, `(a <=> b) < 0`, and the right-hand side is a comparison of `std::strong_ordering` with the literal `0` that resolves through the constrained constructor of `_CmpUnspecifiedParam`. Along the way overload resolution over every operator in namespace `std` probes whether a `string_view` converts to a `std::error_code`. About three constant evaluations per comparison, on every comparison of every sort of every product, for as long as the predicate has existed. `compare()` is a member call and resolves inside the class. Switching the three predicates (`quantity_spec_less_value`, `type_name_less`, `better_type_name`) and later the tie-break in `pair_lists`, plus giving `detail::ratio` explicit relational operators for the same reason, took the `isq.h` umbrella from 76,700 to 56,502 constant evaluations at C++26 and 59,402 to 57,385 at C++23. The baseline was 70,625 and 71,875.

**Cost two: a concept that should have been a bool.** `KindsPerFactor<Qs...>` decides, in an `if constexpr` inside `operator*`, `operator/` and `pow`, whether an equation keeps a kind per factor. It was written as a concept with two folds over `QuantityKindSpec<Qs>` and `KindFactorBearing<Qs>`. At C++23 that cost nothing visible. At C++26 it cost two re-evaluations of the `QuantitySpec` atoms per product: P2963 makes a fold expression over constraints normalize into one constraint per operand, so the concept-ids inside the fold stop being cache hits and become atomic constraints evaluated afresh, `derived_from` and the five `SymbolicConstant` traits included. A micro-test could not reproduce it (C++26 evaluated *fewer* atoms there), which is the usual warning that a hypothesis about compiler internals needs the real code. The attribution could: `detail::operator*<>` accounted for 82 of the `QuantitySpec` evaluations in `specs_broad_064` at the baseline and 210 on master, and the remainder of the standard-specific growth sat in `derived_from` (+109 twice) and the trait atoms (+67 five times). As a `constexpr bool` variable template the folds are one constant expression and the concept-ids inside it are cache hits again. The rule it leaves behind: a predicate that is only ever asked in `if constexpr` has no business being a concept, and in C++26 that stops being a style preference.

**Cost three: the constructor that competes with everything.** #855 gave `quantity` a component-wise constructor, `quantity(const Qs&... qs)`, constrained on `ComposableFrom<R, Rep, Qs...>`. A variadic constructor template is a candidate for every construction of the class, and `ComposableFrom` began with the decomposition checks (`Decomposable`, which asks about `vector_components<QS>` and the representation's component access) before the arity floor. Reordering to put `sizeof...(Qs) >= 2` first changed nothing, which was the second surprise: the shape that pays is not `quantity q = other`, it is `{value, reference}`, the two-argument construction behind every `42 * m` and every `sudo_cast`. That has two arguments, so the arity floor passes and the decomposition checks run for every new quantity type. The check that actually rejects the shape cheaply is `rep_constructible_from_elements<Rep>` (`double{a, b}` is ill-formed), decided once per representation type and argument count. With it second, `unit_conversions` went 4,604 -> 4,279 (+1.9 % over the baseline, from +9.7 %) and `fractional_exponents` 3,145 -> 2,768, below it.

**What the features cost, and keep costing.** After the three fixes the instantiation rows did not move: `generic_interfaces` 3,264 -> 3,261 and `kind_safe_interfaces` 3,013 -> 2,998. The full-argument diff names the reason: under #852 the product `isq::distance / (2.0 * h)` is `distance / kind_of_<duration>`, with the kind kept as an open factor, where master's `remove_kind` made it `distance / duration`. Converting that to `isq::speed` now expands the target's equation (`find_leading_operation<{distance}, {open_factor<duration>}, {length}, {duration}>` where the baseline paired `{distance}, {duration}` against `{speed}` directly), runs the kind boundary on lists carrying open factors, and wraps and unwraps `open_factor` around every element it touches. About 90 of the 253 extra instantiations in `generic_interfaces` are pairing rounds (`pair_lists` +12, `pairing_result` +12, `reduce`, `find_leading_operation`, `any_blocking_pair`, `paired_sides` +10 each), about 70 are `type_list` plumbing under them, and the rest is the open/closed element machinery. That is the model: a kind factor and a typed factor of one tree are different factors until the engine relates them, and relating them is work. It was accepted and re-recorded, not chased. One small cut shipped with the fixes: the element metafunctions define `type` directly instead of inheriting `std::type_identity`, which is one `InstantiateClass` per element instead of two (`std::type_identity<>` 70 -> 55 in `kind_safe_interfaces`).

**The slope that was the corpus's fault.** `scaling/specs_broad` composes a spec per step and asks `implicitly_convertible(spec, spec)`, "what a QuantityOf constraint does". 2.6 moved the conversion predicates to `mp_units::utility` and left deprecated forwarders at the old names. A forwarder is one more function instantiation per call, which the slope dutifully reported as the cost of composing a spec going from 20.2 to 21.2 declarations per step. The workload now calls the predicate where the library of each era defines it (`namespace conv = mp_units::utility` for `MP_UNITS_BENCH_VERSION >= 206`), as does `isq/derived_spec_conversions`. The shim cannot tell two 2.6-development shas apart, so a `time` or `attribute` run against a pre-move 2.6 sha fails on that workflow until the tag lands; the version macro was designed for releases.

**What the gate did not see, and should have led with.** clang 23 emits a `CheckConstraintSatisfaction` trace event per constraint check. It is not gated, and on this batch it was the largest mover by far: `unit_conversions` 32,297 -> 12,169 (-62 %), `generic_interfaces` 94,766 -> 56,024 (-41 %), `specs_broad_064` 46,512 -> 41,008 (-12 %), all use basis. The character-mask rewrite replaced per-(type, spec) concept chains (`RepresentationOfOrder`, `RepresentationOfField`, `Scalar`/`Vector`/`Tensor`) with one `representable_character<T>` variable template per representation type and two `overlaps` calls. Peak compiler memory followed: `generic_interfaces` 441.6 -> 336.9 MiB, `unit_conversions` 408.2 -> 323.5, `kind_safe_interfaces` 460.5 -> 374.7, `glide_computer` 717.4 -> 560.8, `text/output_format` 453.2 -> 374.3, every workflow between -15 % and -24 %. Wall time on the same run was below its noise floor (34.5 %, two sessions of this suite running on one laptop) and is not quoted. So a batch that turned the gate red on 10 to 21 rows made every real translation unit of the corpus lighter by a fifth, and the gated metrics had no column for it. Whether to gate constraint checks is §2's question again: it is deterministic, it is large, and it is one more number to explain.

**A metric that moves with the compiler snapshot.** The local clang 23 was `23.1.4 (++20261012)`, CI's `23.1.4 (++20261014)`, the baselines' `23.1.2 (++20260919)`. Instantiations and constant evaluations matched CI to the unit on every workflow checked. Function declarations did not: `control/core_only`, which includes the core and defines nothing, counts 5,702 declarations on 23.1.2, 5,782 on CI's 23.1.4 and 6,104 on the local 23.1.4 for the baseline tree; the library's own change is +1.3 % on every compiler. A declarations row read across snapshots is noise wearing a percentage. The re-recorded baselines carry the local snapshot's numbers and the compiler string that produced them, so the first CI run against them will report declarations as improved and the tighten job will open the re-record that lands them on CI's own compiler.

**The outcome.** Two commits in mp-units (`8f34e3210f`, then `f9f826af89` with the `ratio` operators and the `pair_lists` tie-break), one in this repository with the corpus shim and the three baselines re-recorded from a detached worktree at `f9f826af89`. Against the §31 baselines the fixed tree has no constant-evaluation row past the band on any standard, instantiations are +8.4 % and +3.8 % on the two kind-factor workflows and within the band elsewhere, and the `specs_broad` slope is back at its baseline shape. Most of the session went into attribution tooling that `bench.py attribute` does not yet have: a per-location diff of constant evaluations on the use basis, and the nesting-based credit of an evaluation to the instantiation that caused it. Both are small scripts and both belong in the runner.

## 33. Six follow-ups, measured one at a time

The §32 open threads were tried the same afternoon, each on its own copy of the tree at `c85584d65f`, measured with clang 23 at C++23 against that tree (whole TU for the umbrellas, use basis for the rest). Six experiments, four kept, two rejected with a number attached.

| experiment | `isq.h` umbrella | `glide_computer` (use) | other | verdict |
|---|---:|---:|---:|---|
| `is_base_of_v` instead of `derived_from` in the four symbolic concepts | -1,006 constant evaluations | -841 | | kept, folded into the next |
| the same plus dropping the `SymbolicConstant` traits from the concepts | -7,266 (-12.7 %) | -5,506 (-11.7 %) | | rejected as written: it changes what the concepts promise |
| the same traits kept but as ONE atom (a variable template behind the concept) | -7,014 (-12.2 %) | -4,655 | | **kept**: the guarantee was never the cost, the five separate atoms were |
| `_character_` and `_dimension_` read directly instead of through `admitted_character()` / `get_dimension()` | -651 instantiations | -27 | `kind_safe_interfaces` -13 | **kept** |
| `type_list_size` as a variable-template partial specialization | -698 instantiations | -169 | `kind_safe_interfaces` -102 | **kept** |
| folds in four requires-clauses turned into one atom each (C++26) | +5 | | `si` umbrella +5, `vector_quantities` -11 | rejected: nothing to gain |
| explicit `<`, `>`, `<=`, `>=` on `quantity` | | -13 constant evaluations, +1,699 constraint checks | | rejected |
| `prefixed_unit` without its `scaled_unit_impl` base | | 0 at the use sites | `si` umbrella -673 instantiations (-7.3 %) | **kept** |

Three lessons sit in that table.

**Parentheses do not make an atom.** `SymbolicConstant` was `(__is_empty(T) && __is_trivially_constructible(T) && ... )`, five builtins in one parenthesized expression. A concept's constraint-expression is normalized through `&&` regardless of parentheses, so the concept had five atomic constraints, each evaluated and cached on its own for every type that meets `Unit`, `QuantitySpec`, `Dimension` or `PointOrigin`, and the `isq.h` umbrella meets them on about 1,600 distinct types. Moving the expression into a `constexpr bool` variable template and writing the concept as `symbolic_constant_traits<T>` keeps every guarantee and leaves one atom. The same move on `std::derived_from` (two atoms, the second a convertibility check that only matters for private or ambiguous bases the framework never has) is worth another thousand. Together the four concepts cost three atoms per type instead of eight, which is 12 % of the umbrella's constant evaluations.

**The accessor question has a precise answer.** The maintainer asked whether `get_dimension()` and friends could go the way of §20 and §22, hidden friends of a non-template base. They already are: `get_dimension` is a hidden friend template of `quantity_spec_interface_base`, declared once. What §20 removed was declarations, one per specialization; what these cost is instantiations, one per argument type, and that is intrinsic to a function template whatever its home. The cure is not calling a function: inside the framework, where the type is already in hand, `Q::_dimension_` and `Q::_character_` are member reads and instantiate nothing. The public spellings stay for users. `get_quantity_spec` and `get_unit` were left alone, as they are overloaded on units and references and the reference case is what the use sites need.

**Not every fold matters, and not every rewrite does.** §32 found `KindsPerFactor`'s folds re-evaluating `QuantitySpec` atoms per operand at C++26. The four other folds in requires-clauses (`common_unit`'s constraint, `fixed_string`'s character constructor, `ValidVectorAxes`, `get_common_reference`) were converted the same way and moved nothing on three TUs: their elements are cheap atoms (`is_const_v`, `is_pointer_v`) or the fold sits under a negation, which is already one atom. And the `<=>` rewrite that cost `ratio` and `string_view` dearly in `consteval` loops does not show up for `quantity` comparisons in user code: giving `quantity` explicit relational operators saved 13 constant evaluations in `glide_computer` and added 1,699 constraint checks, because eight more constrained candidates now take part in every comparison. The rule that falls out: a rewritten `<=>` is worth replacing where the comparison runs inside a constant evaluation that the engine repeats thousands of times, not at ordinary call sites.

**What a prefixed symbol costs after this.** `si/unit_symbols.h` mints one `prefixed_unit` per prefix and unit, 674 in any TU that includes it, and each one derived from `scaled_unit_impl<M, U>`, a second class instantiation whose only content is the magnitude and the reference unit. The prefixed unit now carries those two members itself, and the four places that dispatched on the base (the canonical unit, the magnitude sign, the two measured-constant collectors) got a `prefixed_unit` overload each; the symbol printer already preferred the `_symbol_` overload. The SI umbrella drops from 9,251 to 8,578 instantiations. The four kept changes shipped together as mp-units `cdecd7bede`, verified on gcc 12, gcc 15, clang 16 and clang 21 including the module build. The symbol matrix is still the largest single item of every SI translation unit (674 `prefixed_unit` plus 674 symbol concatenations), and what remains of it is the definition itself.

**A second pass over the same ranking** (same method, tree at `cdecd7bede`, clang 23 at C++23):

| experiment | `isq.h` umbrella | `glide_computer` (use) | verdict |
|---|---:|---:|---|
| `type_list_element`, `split` and `extract` through `__type_pack_element` where the compiler has it (Clang, GCC 14+) | -1,437 instantiations (-6.7 %), -7,100 constant evaluations (-14 %), -18,148 constraint checks | -323 / -1,367 / -3,584 | **kept** |
| `quantity_spec_less_value` as a variable template over a function that still does the work | 0 | 0 | rejected: the function is instantiated all the same |
| the same, written as one expression with no function behind it | -268 instantiations | 0 | **kept** |
| the `Unit` concept's two exclusion atoms merged into one variable template | compile error (the partial specialization for `prefixed_unit` is declared later than the first use) | | rejected at ~1 % |

The first row is §17's pack-indexing result reaching C++20 and C++23. The `indexed_type_list` trick (one leaf base per element, then overload resolution to pick one) costs three class instantiations per list it is applied to, and `type_list_split` applies it to every list it splits, which the expression engine does on every product. `__type_pack_element<I, Ts...>` is O(1) in the compiler and instantiates nothing, so the three branches that pack indexing already had for C++26 gained a sibling for the builtin. GCC 12 and 13 and MSVC keep the indexed trick. The second and third rows are the same lesson as the accessors in §33: moving a function behind a variable template changes nothing; only an expression with no function in it removes the instantiation.

**Closing the loop on CI.** The baselines re-recorded locally after each round carried the local clang snapshot, and §32 predicted that CI's snapshot would read the declaration rows as improved. It did: the mp-units gate on the re-pinned baselines passed on all three standards with 19 rows past the tighten notice at C++23, all declarations. A `Compile cost` dispatch against the final tree (`fe6fc4aef1`) then did what the repository was built to do: every gate arm green, median instantiations -4.5 % at C++20 against the previous baselines, best row `scaling/typed_broad_016` at -10.2 %, and the tighten job refreshed its single pull request with the three baseline files recorded on CI's own compiler, constraint checks included. That pull request was merged as `3281616c` and mp-units pinned to it. From here on the thresholds are CI's, not a laptop's.

## 34. The time lens: what the counts stopped seeing

Every gate metric is a count, and §2 established that counts predict time at 0.69. After three rounds of cutting counts the obvious question is where the *time* goes now, and clang's trace can answer it if each event is charged only its exclusive time (its duration minus its children's, stack-walked by timestamp). On the tree at `fe6fc4aef1`, clang 23 at C++23, self time by event kind:

| kind | `isq.h` umbrella (3,477 ms attributed) | `glide_computer` (9,005 ms) |
|---|---:|---:|
| `CheckConstraintSatisfaction` | 659 (19 %) | 2,456 (27 %) |
| `InstantiateFunction` | 987 | 1,579 |
| `InstantiateClass` | 769 | 743 |
| parsing (`ParseClass`, function definitions, declarations) | 664 | 922 |
| constant evaluation (all `Evaluate*` kinds) | 342 | 585 |
| the optimizer (`RunPass` and the passes under it) | 0 | about 1,400 |

Constraint checking is the largest frontend cost of the real-life TU and the third of the umbrella. It is not spread evenly. In `glide_computer` the top sites are libc++'s `format_arg_store.h:162` (146 ms: `std::format` checking every argument's formattability per call site), then four of mp-units' own: `symbolic_expression.h:672` (63 ms), `overflow_policies.h:347` (48 ms), `quantity.h:1148` (34 ms), `overflow_policies.h:204` (34 ms). Those locations are not concepts. They are *call sites*: `vmin + detail::reduce_modulo(V{v - vmin}, range)` inside `wrap_to_range`, `quantity{std::forward<FwdRep>(lhs), r}` inside `operator*`, a `requires RepresentationOf<...>` inside the formatter. What is being charged is overload resolution over `quantity`'s hidden-friend operator set: every `a + b` or `q * unit` enumerates the candidates and checks each one's constraints, and a candidate is rejected only after its constraints have been evaluated far enough to fail. That is the bill for a constrained interface, and the counts never saw it because concept satisfaction is cached per argument set and these are new argument sets on every line of user code.

Two small items fell out of the same profile and were taken on the spot. `first_n_primes_result<100>`, the table that magnitude factorization starts from, was computed in every translation unit by a probable-prime test per candidate: 31 ms of `EvaluateAsInitializer` in `control/core_only`, which includes the core and defines nothing, and the same in every TU above it. It is a literal now, with the sieve kept as the oracle in the static tests. And the exclusive-time ranking of entities confirms §33's targets in time rather than counts: `type_list_merge_sorted_impl` 95 ms, `expr_map_impl` 83 ms, `expr_simplify` 82 ms, `quantity_spec_less` 77 ms, `reduce` 76 ms, `substituted_side` 68 ms, `expr_fractions_impl` 64 ms, `pair_lists` 58 ms in the umbrella: the expression pipeline and the conversion engine, about 600 ms and 300 ms of the umbrella's 3.5 s. In `glide_computer` the first entity is `std::formatter<>` at 99 ms, then the same pipeline, then `prefixed_unit<>` at 66 ms for 674 of them.

**What this reframes.** The next lever is not another metafunction. It is the number and the order of constrained candidates a `quantity` operator call has to consider, and how early each candidate's constraint fails for the common shapes. That needs per-candidate attribution (which candidate's constraint the check belongs to, not which call site), which the trace does not carry; it would have to come from a build of clang with the candidate in the event detail, or from a careful read of each operator's overload set against the shapes real code produces. Either way it is a different kind of work from the three rounds above, and it is where the remaining time is.

## 35. What an operator call pays, candidate by candidate

§34 ended with a question the trace could not answer: constraint checking was 27 % of a real TU, charged at the call sites of `quantity`'s operators, and nothing said which candidate of the overload set was paying. This section answers it with a probe small enough to read: one expression shape per function in a tiny TU, compiled with the trace at granularity 0, and the events nested inside each function's parse listed as a tree with exclusive times. A shape is `a + a`, `a + b` across units, `a * b`, `a < b`, `2.0 * a`, `p + b` for a point, and so on, over `quantity<km, double>`, `quantity<m, double>`, `quantity<m, int>`, a typed `isq::length` and a `quantity_point`.

**First lesson: the second identical expression is free.** With a warm-up copy of each shape ahead of the measured one, the measured copy parses in 0.1 to 0.7 ms with a handful of constraint checks: satisfaction is cached per argument set, so a call site repeating a type pair costs nothing. What costs is the *first* occurrence of each (operator, type pair), 10 to 40 ms, and a real TU is a stream of first occurrences. The §34 figure is that stream.

**Second lesson: the count of checks is not the cost.** Under a rejected candidate the probe showed 524 nested `CheckConstraintSatisfaction` events at 0.00 ms each and 3.5 ms of self time: the events are cache hits, emitted before the lookup, and the time is elsewhere. The gated `constraint checks` column therefore overstates; the self-time view of §34 is the one to trust for this cost.

**The anatomy of `a + a`**, cold, on the tree at `65da950aff`: three candidates and one body. The selected `(quantity, quantity)` overload, 9 to 15 ms, evaluating `CommonlyInvocableQuantities`: the common reference, two `std::convertible_to` checks that resolve `quantity`'s constructors, the invoke result, the overflow check. Then the two `Value` overloads, `(quantity, Value)` and `(Value, quantity)`, 3.2 and 2.8 ms each *to be rejected*, with 568 and 525 cached checks under them. Then the body instantiation, 3 ms. The `Value` overloads were declared as `template<auto R1, typename Rep1, RepresentationOf<get_quantity_spec(R1)> Value>`, so the type-constraint is the first atom of their associated constraints.

**Third lesson, the one that explains the previous two: a rejected atom does not stop substitution.** Three variants of the `(quantity, Value)` overload settled it. With `requires (!Quantity<Value>)` and nothing else, the candidate costs nothing. With `requires (!Quantity<Value>) && RepresentationOf<Value, get_quantity_spec(R1)> && ...`, it costs the same 3.5 ms as before even though the first conjunct is false and nothing after it is evaluated. With `requires (!Quantity<Value>) && requires { requires RepresentationOf<...> && ...; }`, it costs nothing again. So clang substitutes the template arguments into the parameter mappings of the later atoms whether or not it evaluates them, and `get_quantity_spec(R1)` as a class-type template argument, plus the normal form of `RepresentationOf`, is what that substitution costs. A requires-expression is a single atom whose body is substituted only when the atom is evaluated, which is exactly the laziness short-circuiting was supposed to give.

The same mechanism had a second victim. `RepresentationOf<T, V>` was `SomeRepresentation<T> && CharacterConstraint<V> && overlaps(representable_character<T>...)`. For a `T` that fails the first atom, the third atom's mapping still gets substituted, and that instantiates the variable template `representable_character<T>`, which evaluates `Scalar`, `Vector` and `Tensor` on `T`. For a `quantity_point` that is 2,707 checks and 27 ms, most of it `std::equality_comparable` on points; `disable_representation` did not even cover points, only quantities and quantity-likes. With the point covered through `is_quantity_abstraction`, a constrained partial specialization of `disable_representation` that answers for any quantity abstraction before the primary's element-type search runs, and the character match wrapped in a requires-expression, `RepresentationOf<quantity_point, ...>` costs 262 checks.

**What shipped, and what did not.** The first attempt rewrote the twelve `Value` overloads of `quantity` (`+`, `-`, `%`, `==`, `<=>`, `*`, `/`, both argument orders) and the two `std::common_type` specializations as `requires (!disable_representation<Value>) && requires { requires <the original constraints>; }`, and shipped it as mp-units `d03b6a0e7d` on the strength of three workflows: `real_life/glide_computer` -6,113 constraint checks, `affine/custom_origins` -2,553, `isq/kind_safe_interfaces` -1,517, all on the use basis. The CI gate on that commit failed on all three standards with 29 rows: `scaling/broad_*` +11 to +13 % constraint checks, `scaling/define_constants_*` +12 to +13 % on both constraint checks and constant evaluations, `constants/codata_expressions` +6 % constant evaluations and +6 % declarations, `parity/kinetic_energy` +4 % instantiations. Two causes, both found afterwards. The constrained partial specialization of `disable_representation` that answered for quantity abstractions was evaluated, as every matching candidate's constraint is, on every instantiation of `disable_representation`, so every unit and magnitude type now paid `QuantityLike` and `QuantityPointLike` checks it never paid before. And the lazy form costs on the *accepted* path: in a TU that multiplies numbers by constants all day, the requires-expression is evaluated for every accepted `Value` and the nested constraint is substituted anew each time, where the type-constraint form had it as part of the template's own normal form. The probe had only measured rejection.

The maintainer's rule for such changes is that a low-level optimization stays only if the measurements prove it, and this one did not: taken apart against its parent commit on seven workflows, the `Value` rewrite was mixed (instantiations and constant evaluations up by 1 to 6 % on `codata_expressions`, `kinetic_energy`, `kind_safe_interfaces` and `simple_quantities`, constraint checks down on some of the same), and it was reverted to the `RepresentationOf<get_quantity_spec(R1)> Value` spelling in the follow-up commit. The two internal pieces, measured on their own, won everywhere: the pattern-matched `disable_representation` specializations for `quantity` and `quantity_point` alone (v1) and those plus the lazy character match in `RepresentationOf` (v2), parent -> v2 on the use basis:

| workflow | instantiations | constant evaluations | constraint checks |
|---|---:|---:|---:|
| `scaling/broad_016` | -30 | -315 | -600 |
| `constants/codata_expressions` | -40 | -436 | -855 |
| `parity/kinetic_energy` | -8 | -72 | -145 |
| `isq/kind_safe_interfaces` | -10 | -102 | -188 |
| `safety/simple_quantities` | -20 | -192 | -384 |
| `affine/custom_origins` | -6 | -49 | -97 |
| `real_life/glide_computer` | -69 | -782 | -3,105 |

Not one column up on one workflow, which is the shape a change needs before it is kept. The `RepresentationOf` on a point still goes from 2,707 checks to 262. Wall time on this laptop could not resolve either version: four alternating runs of `glide_computer` spread from 8.8 s to 10.4 s with another suite running beside them, and the timing confirmation belongs to an idle machine or to the `Compile cost` fleet's own `time` arms.

**The rule for the codebase, and its limit.** When a constrained overload has a cheap reason to reject most arguments, write that reason as the first atom and put everything expensive, in particular anything whose template arguments are computed by a `consteval` call, inside a requires-expression behind it: short-circuiting saves the evaluation, only the requires-expression saves the substitution. But measure the accepted path as well as the rejected one, on the corpus and not on the probe, and keep the change only if no gated column moves up on any workflow. The probe finds the mechanism; the gate decides.

**Timing, from the fleet (2026-10-17).** The `Compile cost` dispatch 39042038069 measured `98c055d044` and `9ffaf3e1fa` in one session per arm, interleaved, best of two, on sixteen configurations. Wall time did not move at that resolution. The corpus totals sit between -0.9 % and +0.6 % on every configuration. The four workflows named above read, on clang 23, `glide_computer` 9,815 -> 9,782 ms (-0.3 %), `custom_origins` 3,349 -> 3,347 ms (-0.1 %), `codata_expressions` 5,356 -> 5,324 ms (-0.6 %), `broad_064` 5,863 -> 5,887 ms (+0.4 %). The counts moved as the gate said they would: whole-TU constraint checks -0.9 % on `glide_computer` and -0.8 % on `broad_256`, instantiations -0.2 % to -1.2 % per configuration, the broad slope -1.6 % to -3.2 %. So the mechanism of this section is real, and the two pieces kept from it are worth under one percent of a real TU's wall time, which best of two on a shared runner cannot see. The 27 % of §34 is still there to be taken, and taking it needs fewer candidates per operator call rather than a better order of atoms inside each.

## 36. The pattern sweep and eager declarations

This section started from the fixes already made and looked for places where they were never applied. The question was whether a pattern that had paid once was still unapplied somewhere else, in code that never showed up as a regression because it had always been that slow. So the perf commits of mp-units and §10 to §35 were read as a catalog (builtins over library traits, one atom per concept, `is_base_of_v` over `derived_from`, member reads over accessors, variable-template specializations over class templates, `conditional` over `std::conditional_t`, hidden friends in a non-template base, lazy requires-expressions, literal tables), and the library was searched for sites each pattern had missed. Fifteen experiments came out of it, each on its own copy of the tree at `72b75d99e7`, measured with clang 23 and libc++ at C++23 on 25 workflows, whole TU. Only counts are reported because other sessions were building on the laptop and two identical arms differed by up to 30 % in CPU time.

| experiment | pattern | instantiations | constant evaluations | constraint checks | verdict |
|---|---|---:|---:|---:|---|
| `std::conditional_t` -> `conditional` in the equation engine (3 sites) | §11 | up to -1.3 % | up to -1.3 % | | **kept** |
| `expr_type_impl`, `unscaled_unit_impl` define `type` instead of deriving from `std::type_identity` | one class less per result | -0.5 % median | | | **kept** |
| `to_flags` without its `switch` | guess: case labels are evaluated per call | 0 | -2 per TU | 0 | rejected: nothing there |
| `clone_kind_of`, `close_kinds` take `QuantitySpec` types instead of `QuantitySpec auto...` values | a class-type template argument is a constant evaluation | 0 | -0.6 % median, -2.3 % best with plain `typename` packs; the `QuantitySpec...` packs that stayed give 0.3 back | -0.2 % | **kept** |
| `basic_fixed_string` concatenation through a private constructor instead of the iterator pair | a constrained constructor template per result size | -43 per TU | -466 per TU (-7.5 % of `core_only`) | -1,629 per TU | **kept** |
| `SymbolicArg`, `SymbolicTerm` as one atom each | §33 | 0 | -1.7 % median | -0.2 % | **kept** |
| the `SymbolicArg...` constraint dropped from `detail::type_list` | | | | | rejected: a static test pins that `type_list<const U>` is ill-formed |
| `TypeList` type-constraints dropped from the private helpers of `type_list.h` | a constraint on a private helper checks what its only callers guarantee | 0 | -1.9 % median | -1.3 % | **kept** |
| `Unit`, `QuantitySpec`, `Dimension`, `PointOrigin` as one atom each | §33, finished | 0 | -3.3 % median, -4.8 % best | -1.5 % | **kept** |
| the defaulted `Rep` removed from the remaining deduction guides | the one-argument guide of `ed5c8eb52c` | 0 | +290 over the corpus | +908 | rejected |
| `prefixed_unit::_symbol_` declared with its type | eager declaration | -46 per SI TU | | -722 per SI TU | **kept** |
| the trivial `static constexpr auto x = y;` members declared with their type | eager declaration | 0 | 0 | -0.4 % median | **kept** |
| `inverse`, `sqrt`, `cbrt` of `reference` made templates | eager declaration | -29.7 % best, 0 on the umbrellas | -17.1 % best | -17.7 % best | **kept** |
| `explicit(cond)` on `quantity`'s value constructor split into two constrained constructors | eager declaration, guessed | 0 | +0.2 % median, +0.6 % worst | up to +0.1 % | rejected |
| the dimension of a quantity specification computed on demand | eager declaration | -6.2 % median, -22.6 % best | -2.3 % median | -7.2 % median | **kept** |

Eleven kept, four rejected. The old patterns transferred, at 0.5 to 3.3 % at the median of their best column. Five rows share one mechanism that the earlier sections had not named, and four of them are kept.

**Eager declarations.** Instantiating `C<Args>` instantiates the declaration of every member and every friend of `C`, and leaves the definitions for later ([temp.inst]/3). The types in a declaration, and an `explicit` operand, are therefore computed for every specialization of the class whether or not the member is used. A return type is in the declaration. So is the type of a static data member, and when that type is `auto` or `Concept auto` the compiler has to evaluate the initializer to learn it. Three spellings in mp-units paid for it.

*A non-template friend with a computed return type.* `reference<Q, U>` declared `friend consteval detail::reference_t<sqrt(Q{}), sqrt(U{})> sqrt(reference)` and the same for `inverse` and `cbrt`. Every `reference<Q, U>` a program instantiates (every `isq::speed[km / h]`, every typed quantity's reference) computed the square root, the cube root and the inverse of its quantity specification and of its unit, six expression-engine runs, to declare three functions that few programs call. `pow` next to them was a template and cost nothing. The spelling dates from `e585fd9e37` (December 2024) and shipped in v2.5.0, and no gate ever saw it because it predates the first baseline. Making the three functions templates on `std::same_as<reference> R`, with the return type written in terms of `R`, defers the computation to the call and keeps the type visible in the signature. A deduced `auto` return type gives identical counts. `scaling/typed_broad_064` goes from 20,699 to 14,550 instantiations (-29.7 %), `safety/typed_quantities` -12.5 %, `isq/derived_spec_conversions` -11.7 %, `scaling/narrow_064` -8.9 %, `generic/generic_interfaces` -8.7 %, `scaling/broad_064` -6.9 %. The umbrellas don't move, since a header that only defines things names no typed reference.

*A static member typed `auto`.* `static constexpr auto _symbol_ = Symbol + U._symbol_;` in `prefixed_unit` instantiates and evaluates the concatenation of two symbols to learn the type of the result, 674 times in any TU that includes `si/unit_symbols.h` (§33 wrote "what remains of it is the definition itself" and took this for a part of the definition's cost that cannot be avoided). Declared as `static constexpr decltype(Symbol + U._symbol_) _symbol_ = ...`, the type is still computed but the initializer waits until the member is first used. MSVC up to 19.52 evaluates such initializers with the class anyway (the library's `MP_UNITS_EAGER_STATIC_MEMBER_INIT_HACK` documents it), so the spelling buys nothing there. The typed spelling applies equally to every `static constexpr auto x = y;` that copies a template argument into a member. `decltype(y)` costs nothing there and removes a deduction per class.

*A member that is derived data.* `derived_quantity_spec_impl` declared `static constexpr Dimension auto _dimension_ = expr_map<to_dimension, derived_dimension, dimension_one>(...)`, and every named specification copied its parent's or its equation's. So every quantity specification a program instantiates computed its dimension, including each intermediate result of an equation: `mass * pow<2>(length) / pow<3>(time)` builds a derived specification per operator and each one mapped its factors to dimensions and simplified the result. In the `isq.h` umbrella the `expr_map` instantiations nested under `derived_quantity_spec_impl` were 4,031 of 19,854. The readers are the conversion engine when two different specifications meet, a unit definition for its quantity kind, `get_dimension`, and the `dimension` member of `quantity` and `quantity_point`. Nearly all intermediates are never asked. The dimension now lives in a variable template, `detail::dimension_of<Q>`, specialized for a specification with a parent, one with an equation, a kind, the engine's `open_factor` wrapper, and a derived specification. Only a base quantity still stores a `_dimension_`. The framework reads `dimension_of<Q>`, `get_dimension(qs)` returns it, and `quantity::dimension` stays a member. It is still an `auto` member, so the dimension is still computed once per quantity type, which is accepted because the member is public API of `quantity` and `quantity_point`.

The deprecated public member `quantity_spec::dimension` cannot be kept lazily: its type is the dimension, so declaring it computes it. mp-units 2.6 keeps it on the named specifications, where it has been deprecated, and loses it on `derived_quantity_spec`, which is what every intermediate result is. That costs about half of the gain until V3 removes the member: with it dropped everywhere the tree read -8.7 %, -12.0 % and -12.4 % at the C++23 median, and the `isq.h` umbrella -11.6 % instantiations instead of -5.3 % (measured one revision earlier, with the public constructor described below).

**The combined tree**, all eleven kept changes with the deprecated member still on the named specifications, against `72b75d99e7`, whole TU (24 workflows at C++20, where `text/output_format_advanced` has no row):

| | instantiations | constant evaluations | constraint checks |
|---|---:|---:|---:|
| C++20, median [worst .. best] | -4.2 % [-1.2 .. -30.7] | -9.7 % [-6.2 .. -23.0] | -6.3 % [-4.3 .. -23.4] |
| C++23 | -5.0 % [-1.8 .. -31.3] | -10.4 % [-6.3 .. -23.3] | -8.8 % [-3.9 .. -22.6] |
| C++26 | -5.0 % [-1.7 .. -31.2] | -11.8 % [-7.0 .. -23.8] | -8.8 % [-3.8 .. -22.4] |

Every row is down on all three columns on every standard. `control/core_only`, which defines no quantity, gains the least on instantiations and constraint checks, and nearly all of that is the concatenation constructor. Selected rows at C++23:

| workflow | instantiations | constant evaluations | constraint checks |
|---|---:|---:|---:|
| `umbrella/isq_umbrella` | 19,854 -> 18,803 (-5.3 %) | 42,481 -> 38,057 (-10.4 %) | 299,756 -> 280,014 (-6.6 %) |
| `umbrella/si_umbrella` | 8,335 -> 7,989 (-4.2 %) | 24,172 -> 21,975 (-9.1 %) | 131,008 -> 120,448 (-8.1 %) |
| `scaling/typed_broad_064` | 20,699 -> 14,223 (-31.3 %) | 72,650 -> 55,688 (-23.3 %) | 386,931 -> 299,676 (-22.6 %) |
| `scaling/specs_broad_064` | 4,591 -> 3,506 (-23.6 %) | 10,835 -> 8,518 (-21.4 %) | 85,460 -> 66,657 (-22.0 %) |
| `safety/typed_quantities` | 16,920 -> 14,285 (-15.6 %) | 46,495 -> 37,563 (-19.2 %) | 255,319 -> 213,094 (-16.5 %) |
| `isq/derived_spec_conversions` | 16,287 -> 13,857 (-14.9 %) | 44,038 -> 35,860 (-18.6 %) | 243,532 -> 205,633 (-15.6 %) |
| `generic/generic_interfaces` | 12,163 -> 10,678 (-12.2 %) | 35,356 -> 29,815 (-15.7 %) | 191,577 -> 164,840 (-14.0 %) |
| `scaling/broad_064` | 19,162 -> 17,393 (-9.2 %) | 69,278 -> 60,130 (-13.2 %) | 373,337 -> 334,308 (-10.5 %) |
| `real_life/storage_tank` | 32,654 -> 28,878 (-11.6 %) | 87,207 -> 74,642 (-14.4 %) | 509,719 -> 447,080 (-12.3 %) |
| `real_life/glide_computer` | 19,232 -> 16,746 (-12.9 %) | 70,482 -> 61,093 (-13.3 %) | 352,332 -> 309,820 (-12.1 %) |

Without the lazy dimension and the concatenation constructor the tree reads -1.7 %, -9.3 % and -4.9 % at the median. The tree builds and passes the 110 tests and the header-set verification on gcc 15 at C++26, and the static tests on gcc 12 at C++20. Clang's own test presets, MSVC, the module build and the gate itself were not run, and nothing here is a wall-time number.

**The rejections.** `explicit(!implicitly_convertible(...))` looks like the friends' return type, a computed expression in a declaration, and splitting the constructor in two made it slightly worse: the condition was already cheap and two constrained candidates cost more than one. A defaulted template argument in a deduction guide was expensive on the one guide `ed5c8eb52c` fixed and free on the ones that were left.

**What a symbol concatenation constructs.** `operator+` on `basic_fixed_string` filled a local array and returned `basic_fixed_string<CharT, N + N2>(txt, it)`, the iterator-pair constructor. That constructor is a template constrained on `std::input_iterator`, `std::sentinel_for` and the value type, and each result size is a new class whose constructors are declared and overload-resolved again. Concatenation now builds its result through a private non-template constructor taking `(std::nullptr_t, const CharT*)`. The first probe had it public, and that removed 43 instantiations, 466 constant evaluations and 1,629 constraint checks from 23 of the 25 workflows, `control/core_only` included (7.5 % of its constant evaluations, 1.9 % of the SI umbrella's). The two text workflows and the two real-life programs saved 32, 262 and 1,027. The saving doesn't grow with the 674 prefixed symbols, and it was not traced to its source. Three spellings were tried before the one that stayed. A constructor spelled `(const CharT*, std::size_t)` saved 32 constant evaluations in `core_only` instead of 466. Presumably the iterator-pair template is still a candidate there, its first constraint passes for the pointer, and the second one is evaluated before the candidate is rejected, while with `std::nullptr_t` first the candidate fails on its first constraint. A private constructor reached through `friend struct detail::fixed_string_iface;` compiles on clang 23 and gcc 15 and is rejected by gcc 12 (gcc 13 accepts it): the operators are hidden friends of the non-template base, and gcc 12 doesn't extend the friendship of a class to the friend functions defined in it. A public constructor with an exposition-only tag type worked everywhere, and put a constructor and a tag into the documented surface of a class that mirrors P3094. The kept spelling is the private constructor reached through a private static member of the befriended base, `fixed_string_iface::concat<CharT, N>(ptr)`, which the hidden friends call. A member of the befriended class has the access on gcc 12 too. Against the public tag it costs 3 instantiations per TU and saves 6 constant evaluations and at least 405 constraint checks.

**How to find the next one.** In the trace, sum the instantiations nested under each `InstantiateClass` event by the class template's name, and compare the list with what a definition of that class should need. `reference<>` with six `expr_fractions` chains under it, when declaring a reference needs none, was visible that way. The rule for the codebase: in a class template, a member or a friend whose declaration computes something (a return type, a parameter type, an `explicit` operand, the initializer of an `auto` member) is paid once per specialization, so it has to be either trivial or deferred. Deferring means a template parameter the declaration depends on, a declared type in front of the initializer, or a variable template outside the class.

**One corpus fix on the way.** `real_life/glide_computer` had stopped compiling against master: its two coordinate formatters compared a quantity with a literal `0`, which mp-units #885 replaced with `mp_units::zero`. The frozen snapshot now carries that one edit and says so in its header. It compiles only from that change on, so a comparison against an older ref loses the row.

## 37. A non-dependent local in a function template is paid for by every TU

mp-units #900 made an origin offset that doesn't fit its representation type a compile error. Its merge (`ca6ca9aac6`) turned the gate red on `control/core_only`, the workflow that includes the framework and defines nothing: +3.4 % constraint checks (43,253 -> 44,722), with instantiations and constant evaluations in the advisory band. A TU that uses no point could not have called the new check, so the cost had to sit in the header itself.

`bench.py attribute ca6ca9aac6^1 ca6ca9aac6 --workflows control/core_only` named it. The instantiations that moved were `std::optional<>` and its five libc++ bases, `std::cmp_less` and `std::cmp_greater`, and the constant evaluations were in libc++'s `optional` and `cmp.h`. Two `consteval` function templates of the new check, `exact_value_in` and `exact_sum_in`, declared a local each:

```cpp
constexpr std::optional<std::uintmax_t> multiplier = try_get_value<std::uintmax_t>(factor);
if (!multiplier || !std::in_range<std::intmax_t>(*multiplier) || ...) return {};
```

The initializer depends on the template parameters, and the type doesn't. A non-dependent construct is checked where the template is defined ([temp.res]), so clang completes `std::optional<std::uintmax_t>` at that point, and resolves and instantiates the `std::in_range` calls, whose argument `*multiplier` has a non-dependent type too. Every TU that includes the header pays for that, whether it instantiates the template or not. Declaring the locals `constexpr auto` makes their type dependent, through the initializer, and the work waits for an instantiation. Locally, clang 23 and libc++ (whose counts differ from the CI runner's):

| `control/core_only` | instantiations | constant evaluations | constraint checks |
|---|---:|---:|---:|
| before #900 (`db9aab77ef`) | 2,207 | 5,774 | 50,388 |
| master with #900 (`b0655bccc0`) | 2,240 | 5,832 | 50,872 |
| master, the two locals `auto` (mp-units `8ac55a3b5e`) | 2,208 | 5,778 | 50,522 |

The 134 constraint checks that stay (+0.27 %) are the declarations #900 added. No baseline was re-recorded for #900.

**The same spelling advice, inverted.** §36 defers a static data member of a class template by writing its type in front of the initializer, `decltype(...)` instead of `auto`. A member's declaration is instantiated with every specialization, and `auto` forces the initializer to be evaluated to learn the type. A local of a function template is the opposite case. A written type that names no template parameter is resolved at the definition, and `auto` is what defers. Both follow from one rule. The cost lands wherever the compiler first has to know a type, so a type that is not needed yet should depend on something that is not known yet.

**How to find the next one.** A workflow that defines nothing, `control/core_only` or an umbrella, should show no instantiation of a template its headers merely use inside a function template. In its `attribute` table, any `std::` class template that appears or grows between two refs (`optional`, `array`, `pair`, `tuple`, `basic_string_view`) points at a non-dependent type in a template body. The grep that follows is for `constexpr std::` and `const std::` declarations inside function templates whose initializer is dependent.

## 38. Magnitude operations that form their result type once

§20 traced the CODATA bill to `unit_magnitude` and found that one constant, with its uncertainty and two canonical-unit computations, materialized 110 distinct magnitude types, because the pack merge of `*` formed a specialization for nearly every suffix of every product. §20 removed the friend tax those types paid, but not the types, and mp-units #922 removes them.

Each magnitude type is now read once into a `consteval` descriptor, an array of terms (base, exponent, value, symbol), each memoized per element, the array per type. `*`, `/` and `common_magnitude` run one sorted merge over two descriptors, `pow` rescales the exponents, and the result is a plan of `{source element, exponent}` pairs. The result type is then formed in one pack expansion that indexes the operand elements as a type pack (`__type_pack_element`, C++26 pack indexing, or a `type_list` leaf on GCC 12 and 13). No step recurses through a pack, and no intermediate magnitude type exists.

Equality needed its own fix. `a == b` on two magnitudes was a function template over two `UnitMagnitude` parameters, so every comparison deduced and checked both the normal and the reversed candidate, about 16 constraint checks per comparison and 5,656 in `si.h` alone. Now every `unit_magnitude` converts to a `magnitude_identity` that holds the address of a per-type token, and one non-template hidden friend compares the two tokens.

Clang 23 and libc++, C++26, whole TU, mp-units `7af1984eb4` (#922 and the follow-up below) against `878d5d4a9a`, from `Compile cost` run 47059981507:

| workflow | instantiations | constant evaluations | constraint checks |
|---|---:|---:|---:|
| `umbrella/codata_umbrella` | 50,768 -> 33,272 (-34.5 %) | 130,353 -> 113,344 (-13.0 %) | 531,878 -> 411,192 (-22.7 %) |
| `umbrella/codata_2022_umbrella` | 26,955 -> 18,982 (-29.6 %) | 66,567 -> 59,715 (-10.3 %) | 310,914 -> 256,962 (-17.4 %) |
| `constants/codata_expressions` | 16,280 -> 14,122 (-13.3 %) | 44,922 -> 42,908 (-4.5 %) | 238,642 -> 220,570 (-7.6 %) |
| `umbrella/si_umbrella` | 8,119 -> 7,588 (-6.5 %) | 22,291 -> 22,060 (-1.0 %) | 123,832 -> 119,025 (-3.9 %) |
| `umbrella/si_units_umbrella` | 5,049 -> 5,023 (-0.5 %) | 12,508 -> 12,698 (+1.5 %) | 95,925 -> 95,843 (-0.1 %) |
| `control/core_only` | 2,292 -> 2,249 (-1.9 %) | 5,874 -> 5,855 (-0.3 %) | 53,398 -> 53,165 (-0.4 %) |

C++20 and C++23 are within 1.3 percentage points of these. The saving grows with the number of magnitude operations a TU performs (`scaling/define_constants_016`, `_064` and `_256`: -9.1, -16.3 and -33.6 % instantiations), so `codata_umbrella` loses a third of its instantiations and `core_only` 1.9 %. Peak memory of `codata_umbrella` in C++23, measured locally on a revision before the follow-up, fell from 758 to 563 MiB on clang 23 and from 954 to 730 MiB on gcc 15. On gcc, `si_umbrella` and `codata_lean_umbrella` rose by about 25 MiB each. Wall time, measured locally with the peak memory, was below the laptop's noise and is not reported.

On the whole TU, the only number that rose is the constant evaluations of `si_units_umbrella`. It defines about 96 entities, mostly quantity specifications, and performs few magnitude operations. Forming a result by indexing costs a fixed few constant evaluations per element (the index, the exponent and the element as template arguments), which the old recursion apparently did not pay as constant evaluations. With few operations to save on, the fixed cost shows.

Two smaller costs turned up on the way. A `std::string_view` member in the term cost about 2,000 constraint checks per TU with libc++ in C++23 and C++26, through its range constructor, so the symbol is held as two C strings. libc++'s `std::integer_sequence` derives from a base that evaluates every index again, so the index lists come from `__make_integer_seq` into a plain pack.

The last constraint fix of #922 added a check that every result exponent fits `int` to `*`, `/` and `pow`, as a second conjunct after the existing validity check. A valid call then evaluated two atoms for its checks, and each atom is a constant evaluation. Measured locally against the same tree without the check, that cost about 1 % of the constant evaluations in `si_umbrella` and `si_units_umbrella` and 2.6 % in `codata_umbrella`, and the gate of #922, against the same `878d5d4a9a` baselines, showed `si_units_umbrella` at +2.66 % (+1.5 % in the table above). The follow-up `7af1984eb4` folds both checks into one atom: `*` and `/` test `ok()` of their plan, and `pow` compares one enumerator. The diagnostic that names the failed check is chosen only after the atom is false. That removed the constant evaluations the check added and about half of its constraint checks. It costs 1 to 10 instantiations per TU. In `generic/custom_representation`, the one row the gate blocked, the workflow's own code (the use basis) went from 370 to 381 instantiations (+3.0 %) while the whole TU lost 4.1 %. The follow-up accounts for 2 of the 11 and #922 for 9. Those 9 match the fixed cost of a magnitude operation, one merge plan and one materialization each, in a workflow that performs too few of them to recover it. As before, `pow` reads its check from a variable template rather than calling the `consteval` function in its requires-clause, because Clang 17 and 18 reject that call there.

**How to find the next one.** In a `-ftime-trace` or in `bench.py attribute`, look for a class template with thousands of specializations that no source line names, the way `unit_magnitude` showed up in §20. Such a template is usually the intermediate of a recursive algorithm over a pack. If the data the algorithm needs fits in a `consteval` value, compute in values and form only the final type.

## 39. A unit product paid for the quantity of its operand

`unit * unit` and `unit / unit` are found through argument-dependent lookup in `reference_operators`, the base that units and `reference` share. The same base holds the six operators that make a quantity from a value and a reference: `Rep * R`, `Rep / R`, their deprecated offset-unit twins, and the deleted `R * Rep` and `R / Rep`. With a unit on both sides, all six are candidates. Their constraint was `RepresentationOf<get_quantity_spec(R{})> Rep` in the template head, or `RepresentationOf<std::remove_cvref_t<Rep>, get_quantity_spec(R{})>` in the requires-clause, and `get_quantity_spec` of a derived unit runs an `expr_map` that turns each factor into a quantity specification. The first atom of `RepresentationOf` is `representation_enabled<T>`, which is false for every unit, and the argument was computed anyway. It showed up in the per-shape costs taken for the symbolic-expression rewrite: `kilo<gram> * pow<2>(metre) / pow<2>(second) * metre / gram` took 172 instantiations, and 68 of them were nested under the constraint checks of these candidates.

Clang 23.1.7, libc++, C++26, instantiations nested in the parse of one probe function per shape:

| form of the constraint | `m * g * s` | `(m * s) / (g * s)` | five-factor product | corpus |
|---|---:|---:|---:|---|
| master | 54 | 137 | 172 | |
| requires-expression around `RepresentationOf` | 45 | 67 | 104 | constraint checks +10.3 % on `scaling/broad_256` |
| `SomeRepresentation<Rep>` gate first | 45 | 67 | 104 | +600 to +680 constraint checks in every TU |
| `!Reference<Rep>` first | 45 | 67 | 104 | +2 constant evaluations and +5 checks per defined constant |
| `RepresentationOf` behind a concept over the two types | 54 | 137 | 172 | |
| `representation_enabled<Rep> &&` in front of the old check | 45 | 67 | 104 | whole TU down everywhere, use basis up (below) |

A variable template around the check also saved the instantiations, but its diagnostic says only that the variable is false. The last row is what shipped: each of the six candidates gains a leading `detail::representation_enabled<Rep>`, the type-constraint moves into the requires-clause behind it, and `RepresentationOf<Rep, get_quantity_spec(R{})>` stays as it was. A rejected `std::string * si::metre` still reports `RepresentationOf<std::string, ...>` and the reason under it.

Corpus, whole TU, clang 23.1.7 and libc++, C++26, against `54dbad386b`:

| workflow | instantiations | constant evaluations | constraint checks |
|---|---:|---:|---:|
| `umbrella/codata_2022_umbrella` | 26,955 -> 23,872 (-11.4 %) | 66,567 -> 61,483 (-7.6 %) | 310,915 -> 253,214 (-18.6 %) |
| `umbrella/codata_lean_umbrella` | 9,430 -> 8,234 (-12.7 %) | 22,122 -> 20,300 (-8.2 %) | 138,844 -> 117,641 (-15.3 %) |
| `umbrella/codata_umbrella` | 50,768 -> 46,459 (-8.5 %) | 130,353 -> 123,481 (-5.3 %) | 531,879 -> 458,896 (-13.7 %) |
| `constants/codata_expressions` | 16,280 -> 15,320 (-5.9 %) | 44,922 -> 43,423 (-3.3 %) | 238,643 -> 220,433 (-7.6 %) |
| `umbrella/si_umbrella` | 8,119 -> 7,619 (-6.2 %) | 22,291 -> 21,602 (-3.1 %) | 123,833 -> 114,825 (-7.3 %) |
| `umbrella/si_units_umbrella` | 5,049 -> 4,754 (-5.8 %) | 12,508 -> 12,092 (-3.3 %) | 95,926 -> 90,171 (-6.0 %) |
| `real_life/glide_computer` | 17,119 -> 16,563 (-3.2 %) | 62,342 -> 61,514 (-1.3 %) | 314,697 -> 304,558 (-3.2 %) |
| `scaling/define_constants_256` | 16,584 -> 16,093 (-3.0 %) | 44,658 -> 43,715 (-2.1 %) | 195,044 -> 185,372 (-5.0 %) |
| `scaling/broad_256` | 40,786 -> 40,155 (-1.5 %) | 200,872 -> 199,763 (-0.6 %) | 1,001,845 -> 987,524 (-1.4 %) |
| `control/core_only` | 2,292 -> 2,284 (-0.3 %) | 5,874 -> 5,850 (-0.4 %) | 53,399 -> 53,314 (-0.2 %) |

No whole-TU count went up on any workflow in C++20, C++23 or C++26. The medians in C++23 are -3.2 % class instantiations, -5.0 % function instantiations, -2.0 % constant evaluations, -4.8 % constraint checks and -2.5 % declarations, and C++20 gains a little more (-6.4 % constraint checks). The CODATA headers gain most because each of their constants is defined from products and quotients of units. The quantity-specification shapes did not move.

**What the gate measured.** The CI gate of mp-units #924 failed on all three standards: `generic/custom_representation` +7.3 % instantiations, `generic/dimensionless_and_angles` +7.0 %, `constants/codata_expressions` +4.3 %, and six more rows past the 3 % band. The gate compares the use basis, a workflow minus its include twin, and the comparison above was of whole TUs. Both are true at once. `custom_representation` is -429 instantiations as a TU, its include twin is -456, so its use basis is +27. The systems headers define units as products of units, and each product used to compute `get_quantity_spec` of its operand as a side effect. A workflow that later wrote `value * si::metre` found that result already there. Now nothing computes it until a quantity needs it. All 27 instantiations are that machinery (`get_quantity_spec`, `expr_map`, `get_kind_tree_root`), none of them in `reference_operators`. The extra atom adds its own few constant evaluations on every accepted `value * unit`. Sharing it between the six candidates through one concept took about 50 constraint checks off and left the failing instantiation and declaration rows where they were, so it was not kept.

With modules the BMI is built once, so the shift is sharper. Clang 23.1.7, C++26, `import std`, against `e605245244b`:

| | instantiations | constraint checks | declarations |
|---|---:|---:|---:|
| `bmi/mp_units.systems` | 59,565 -> 54,244 (-8.9 %) | 744,794 -> 657,627 (-11.7 %) | 840,369 -> 778,290 (-7.4 %) |
| `constants/codata_expressions` | 3,191 -> 3,635 (+13.9 %) | 62,263 -> 69,827 (+12.1 %) | |
| `scaling/broad_016` | 2,055 -> 2,226 (+8.3 %) | 66,314 -> 68,892 (+3.9 %) | |
| `generic/custom_representation` | 290 -> 329 (+13.4 %) | 13,064 -> 13,594 (+4.1 %) | |

The BMI computed the quantity specification of every unit used in a product, and every importer got it for free. A project needs a few of them, and now each TU pays for the ones it uses. A TU as heavy as `codata_expressions` uses up the BMI saving in about 12 importers, a typical one in 130 to 250. That arithmetic treats the old behavior as a cache, and it was not one: the headers computed those specifications because six rejected candidates touched them, not because anything chose what to precompute. Done on purpose, the same idea would put every unit symbol and every derived unit and quantity into the BMI, and every header-mode TU would pay for all of it. The counts also leave out what a bigger BMI costs each importer to load. The BMI should hold what the library defines, and a TU should compute what it uses. The maintainer kept the change for that reason and for the size of the BMI: `mp_units.systems` held about five times the declarations of `std` (4.9 times before, 4.6 after), and a BMI that size is an argument against standardizing the library.

**The warm list.** A second commit of #924 chooses what the BMI precomputes. `mp-units-systems.cpp` already computed the canonical units of a short list for #887, and now it computes their quantity specifications too. The list grew from 32 to 55 units, chosen by what everyday, automotive and engineering code uses: the SI base and named units, `km`, `cm`, `mm`, `mile`, `inch`, `g`, `t`, `ms`, `min`, `h`, `d`, `L`, `mL`, `km/h`, `mi/h`, `kW`, `kW h`, `kPa`, `MPa`, `bar`, `N m`, `°C` and `deg`. A first draft took the units the corpus happens to use, and the maintainer rejected it: some workflows exercise niches that most projects never touch. The recorded run at `25be144` (Compile cost run 47111793750) against `7af1984`, clang 23.1.6:

| | instantiations | constraint checks | declarations |
|---|---:|---:|---:|
| `bmi/mp_units.systems` | 59,565 -> 55,101 (-7.5 %) | 744,793 -> 670,156 (-10.0 %) | 838,496 -> 786,568 (-6.2 %) |
| `parity/kinetic_energy` | 440 -> 361 (-18.0 %) | | |
| `parity/unit_conversions` | 493 -> 422 (-14.4 %) | | |
| `isq/kind_safe_interfaces` | 1,060 -> 968 (-8.7 %) | | |
| `safety/simple_quantities` | 894 -> 830 (-7.2 %) | | |
| `constants/codata_expressions` | 3,191 -> 3,394 (+6.4 %) | 62,263 -> 65,369 (+5.0 %) | |
| `scaling/specs_broad_016` | 238 -> 272 (+14.3 %) | 2,806 -> 3,241 (+15.5 %) | |

The BMI is still smaller than before #924, and an importer that uses common units is cheaper than before. The rows that stay up use what the list leaves out on purpose: CODATA constants, and in `specs_broad` the products `isq::duration * isq::length`, `isq::length * isq::thermodynamic_temperature` and `pow<2>(isq::duration)`, which the systems BMI used to compute while working out the specifications of its derived units.

**The census counted a computation.** On the pull request, C++20 `umbrella/si_units_umbrella` failed the gate with constant evaluations at +3.6 % on the residual basis, while its raw count fell 4.3 % (12,755 -> 12,201). The census counts `mp_units::quantity_spec<...>` class instantiations as specifications the headers define. `kind_of_<Q>` of a derived Q derives from `quantity_spec<kind_of_<Q>, Q{}>`, so every kind a header computed was counted too. #924 removed 11 of them from that TU, the census priced 11 fewer specifications at 88.57 evaluations each, and the residual turned a drop into growth. The codata umbrellas carried 71 such entries and showed false room to tighten. C++23 and C++26 did not count them at all, so the error was in one standard only. `37bff10` skips that prefix, and with it the census is the same on both sides of #924 in every workflow. A census taken from the compiler is only as good as the assumption that each counted specialization is a definition. A library change that moves computed work from one place to another tests that assumption.

The first version that passed the gate had two more pieces: `!Reference<Rep>` after `representation_enabled`, and the `RepresentationOf` check behind a concept over the two types. A review of the comment explaining them found that neither did anything. `disable_representation` is already true for every `SymbolicConstant`, so `representation_enabled` rejects units, references, magnitudes and quantity specifications by itself, and the concept wrapper alone saves nothing (the fifth row). Removing both changed no shape count and no corpus row.

This does not match §35. There, `(!Quantity<Value>) && RepresentationOf<Value, get_quantity_spec(R1)>` cost as much as the bare check although the first conjunct was false, and only a requires-expression saved the substitution. Here a false leading atom was enough to keep `get_quantity_spec(R{})` from being computed, while the same atom inside `RepresentationOf` was not. Why the two cases differ is not explained yet.

**C++20 paid more.** The shapes re-recorded for the symbolic-expression rewrite at mp-units `af5f4736ab` (clang 23.1.7, libc++) show that the rejected candidates cost C++20 more than C++26: `(m * s) / (g * s)` 176 -> 67 instantiations against 137 -> 67, the five-factor product 204 -> 104 against 172 -> 104. After the fix both standards land on the same numbers, and the 104 instantiations of the five-factor product are all expression normalization (`type_list_merge_sorted_impl` 7, `type_list_push_front_impl` 7, `expr_less_impl` 6, `expr_consolidate_impl` 6, `expr_simplify` 6, `type_list_map_impl` 6, about fifteen more at 2 to 4). `type_list_merge_many_sorted_impl`, 12 of the old 172, is gone with the `get_quantity_spec` it served. What a unit product costs is now what the symbolic-expression engine costs, which makes the shape table a clean baseline for that rewrite.

**How to find the next one.** Probe the expressions whose operands are never values, unit by unit and spec by spec, and look for instantiations nested under the constraint check of a candidate that ends up rejected. A candidate whose constraint passes a `consteval` result of one template parameter to a concept is the suspect, and the fix to try first is the cheapest rejecting atom in front of it, measured on the corpus before the requires-expression. Read the result on the use basis and on the modules arm as well as on whole TUs: work that a header did for every unit is work the TU does for its own units once the header stops.

## 40. Three overloads that took longer than 25 minutes

The order rule of mp-units representations was spelled as three nested concepts: `Vector = Scalar || (order == 1 && ...)`, `Tensor = Vector || (order == 2 && ...)`. Nesting makes `Scalar` subsume `Vector` and `Vector` subsume `Tensor`, so an overload on `Scalar` beats one on `Vector` for a `double`. It also makes each concept a disjunction of conjunctions with about 70 atoms, most of them from `std::copyable` and `std::equality_comparable`. Ranking such overloads means comparing normal forms, and from clang 21 on that cost grows about twentyfold for every ten atoms (`todo/conversion-engine/llvm-subsumption/` in mp-units has the 71-line reproducer).

Measured on master `af5f4736abc`, C++26, one overload set per TU, seconds including 9-16 s of header parsing, on a loaded laptop:

| overload set | clang 20 | clang 21 | GCC 15 | clang 21, values |
|---|---:|---:|---:|---:|
| none (header cost) | 10.9 | 9.4 | 6.1 | 12.6 |
| `detail::{Scalar,Vector,Tensor}Representation` | 64.7 | > 1500 | 7.4 | 13.6 |
| `utility::{Scalar,Vector,Tensor}` (public) | 19.3 | > 1500 | 5.3 | 17.1 |
| `utility::{Vector,Tensor}` (public) | 18.9 | 1,048 | 5.1 | 16.5 |

The first row is the test mp-units disabled on clang 21-23. The other two are the public concepts a user may overload on, and nothing in the library does, which is why no workflow ever saw it.

The fix that keeps every answer is to make each concept a conjunction of values in the opposite direction: `Tensor = slot<T, tensor>`, `Vector = Tensor<T> && slot<T, vector>`, `Scalar = Vector<T> && slot<T, scalar>`, where `slot` reads a per-type mask computed once. Subsumption only needs the atoms of `Tensor` to be a subset of those of `Vector`, and it is: three atoms, nothing to expand. Values alone, one atom per concept, would have made all three sets ambiguous. A prototype of the conjunctive form gave byte-identical verdicts for 39 concepts over 56 types, and identical choices in ten overload sets.

A value atom costs a diagnostic: clang says the variable is false and stops. Writing each slot as `slot<T, tensor> || requires { requires TensorStructure<T>; }` keeps the old explanation. The second operand is evaluated only when the slot is empty, clang prints the reasons under a nested requirement, and for subsumption a requires-expression is one atom. Nesting it at several levels printed the same cause up to three times, so it belongs at one level only.

What the satisfaction work costs outside ranking, clang 23.1.7, libc++, C++23, median over 51 workflows on the use basis:

| arm | constant evaluations | constraint checks |
|---|---:|---:|
| order axis as values (conjunctive chain) | -0.5 % | -4.0 % |
| plus the whole validity check as one cached value | -8.0 % | -15.9 % |
| ceiling: character from the traits alone, no algebra checked | -9.7 % | -18.1 % |

Instantiations do not move in any arm, which is why the gate never flagged this header. With modules and `import std` the first arm takes 13.8 % of the constraint checks off the whole TU, more than with headers, because the BMI has already paid the parsing. The single cached value reaches 80-90 % of the ceiling, `scaling/broad_256` loses 45 % of its constant evaluations, and three text workflows gain 1.3-1.4 %, all in standard-library concept atoms and not yet attributed. All options were ruled in favour on 2026-12-03, and a fresh-context implementation (uncommitted in mp-units, worktree `rep-concepts`) measured, clang 23.1.7, median on the use basis: constant evaluations -8.1 / -8.0 / -7.8 % at C++20/23/26 and -8.5 % with modules, constraint checks -20.2 / -15.8 / -15.9 % and -23.8 %, instantiations and declarations flat. Every overload set ranks within 1.4 s of the include-only TU on clang 21 and 23. The three `text/` rows that rose turned out to be a move, not a cost: on master the standard-library checks were paid while the headers were parsed, which the include twin also pays; now the formatting code pays them first, so they show on the use basis and fall on the whole TU. One more diagnostic detail: a nested requirement as the explanation printed the cause five times on clang 23, and a compound requirement over `std::type_identity<T>` (`{ std::type_identity<T>{} } -> Explain;`) prints it once. The LLVM report is llvm/llvm-project#248700.

## 41. A sign that only a canceled factor can change

mp-units #926 derives the sign of a quantity equation from its factors, and an operation that knows more than the factors records it as a tag leading the arguments of `derived_quantity_spec`: `pow<2>(isq::electric_current)` is non-negative, while `isq::electric_current * isq::electric_current` is not. To place the tag, every `*`, `/`, `pow` and `inverse` asked `sign_of` of both operands and, through `attach_sign`, of the result. The re-record at `f2d8a91` accepted the cost: the `specs_broad` slope rose from 10.3 to 14.4 declarations and from 23.0 to 29.2 instantiations per specification.

`attribute` on `scaling/specs_broad_016`, `25be1440e5` against `f2d8a91852`, put `sign_of`, `strip_sign` and `attach_sign` at the top, 52 of the 102 new instantiations, and a new `derived_quantity_spec_core` at 13. The workload creates no tagged type at all. Every step is a plain `a * b` of two ISQ base quantities, so all of that work ended in "no tag".

For operands without a tag or a kind, a tag can only be needed where a factor disappears. A merged exponent keeps its factor and the factor's sign (`length * length`), and so does a factor that stays. Only a canceled factor can leave the factors saying something other than the operation: `I / I` is a signed `dimensionless`, `length / length` a non-negative one. So mp-units #930 compares factor counts. A result with as many factors as both operands together is returned as computed, and anything shorter, a merge or a cancellation, takes the old path. `pow` skips the sign for an odd power, which keeps the sign of its base, and `inverse` skips it always. The untagged `derived_quantity_spec_impl` spells out its members again instead of inheriting `derived_quantity_spec_core`, which only the rare tagged specifications keep, and a `consteval` `has_sign_flag()` became the `is_sign_tagged` variable it returned.

Clang 23 and libc++, C++23, use basis, measured locally:

| row | before #926 (`25be1440e5`) | master (`294e85dbde`) | #930 |
|---|---:|---:|---:|
| `scaling/specs_broad_256` instantiations | 5,940 | 7,530 | 6,304 |
| `scaling/specs_broad_256` function declarations | 2,655 | 3,710 | 2,905 |
| `scaling/specs_broad_256` constraint checks | 69,713 | 84,102 | 76,295 |
| `scaling/specs_broad_256` constant evaluations | 10,041 | 10,717 | 10,315 |
| `scaling/typed_broad_256` instantiations | 31,046 | 32,769 | 31,730 |
| `umbrella/isq_umbrella` instantiations, whole TU | 18,748 | 20,180 | 18,938 |

Against the `f2d8a91` baselines, the `specs_broad` slope falls from 29.2 to 24.5 instantiations and from 14.4 to 11.3 declarations per step, and `typed_broad` from 127.8 to 123.7 instantiations. About three quarters of the instantiations #926 added are gone and half of the constraint checks. `specs_broad_016` keeps 14 instantiations and 355 constraint checks over `25be1440e5`. `generic/dimensionless_and_angles` keeps its cost. It pays for new result types: `sin()` returns `possibly_negative(dimensionless)[one]` and `abs()` a `non_negative` one, each a new `quantity` with new conversions.

Two mistakes on the way. The first comparison asked `counts` for `origin/master`, and `checkout()` reuses a worktree by the ref's name, so it measured a checkout from before #926 and made the change look like a regression. `checkout()` now keys the worktree by the commit the ref resolves to, so a moving ref is measured where it points now. The first version also moved the test into a helper, `finish_product`, one more function instantiation per operation (16 in `specs_broad_016`), and declared the product `constexpr QuantitySpec auto`, one more `QuantitySpec` check per operation (256 constraint checks in `specs_broad_256`). The test is now inline and the local plain `auto`.

**What is left, and why it stays.** `attribute` of #930's merge (`f8ce1f25fb`) against its first parent (`98764d9a90`) on `specs_broad_016` names the cut alone, since both trees have the same line numbers: -88 instantiations (`sign_of` -16, `strip_sign` and `attach_sign` -14 each, `derived_quantity_spec_core` -13, `derived_quantity_character` -11) and -510 constraint checks. What stays is the merges. Steps 0 and 8 of the series are `length * length` and `time * time`, which shorten the factor list without cancelling anything, so they take the old path. A stub that skips the sign on every untagged, kind-free product removes exactly the 14 instantiations left over `25be1440e5`, and 304 of the 355 constraint checks. That stub is wrong, because a merge of a signed factor needs the tag (`isq::electric_current * isq::electric_current` is not `pow<2>`), so its saving is an upper bound: `specs_broad_256` -104 instantiations (1.6 %) and -3,999 constraint checks (5.2 %), `typed_broad_256` -28 and -3,429 (0.1 % and 0.4 %), `umbrella/isq_umbrella` -23 and -1,048 (0.1 % and 0.4 %), `real_life/glide_computer` 0 and -12. A correct version would have to tell a merge from a cancellation, or a signed factor from a non-negative one, without the sign machinery, and that test costs about as much as the work it skips. The thread is closed with the merges kept on the old path.

**How to find the next one.** When a feature adds a decision to every operation, ask which inputs can change the answer, and test for them first with something the operation already has, here the lengths of two type lists.

## 40. Rewriting the symbolic-expression engine: three costs the counts hid one at a time

The engine that normalizes every product, quotient and power of units, dimensions and quantity specifications (`symbolic_expression.h`, `bits/type_list.h`) was rewritten from a brief by an implementer that never saw the old code. The oracle (423,151 result types over ISQ, SI and the dimensions, gcc-15 C++20/26 and clang-21 C++26) stayed byte-identical in every round. The baselines are mp-units `af5f4736ab`, clang 23.1.7, libc++, recorded in `todo/symbolic-expression/baseline-2026-12-03/` of the mp-units checkout.

**Round 1: fewer classes, more declarations.** The first design computes each result in one constant evaluation and names the result type once, by indexing the operand packs through calls to declared-only functions in `decltype`. Class instantiations fell 29 % (median, whole TU) and the five-factor unit product went from 104 instantiations to 26. Function declarations rose 11 % (up to +33 % on the use basis, about 30 workflows past the CI band), because every distinct call is one more function declaration, and constant evaluations rose on the use basis by up to 7.8 %. Wall time on seven workflows, five interleaved runs pinned to one CPU: about 1 % either way, below a noise floor of 4.4 % (clang) and 17 % (gcc). Header parsing dominates: `parity/kinetic_energy` takes 1,974 ms and its include twin 1,895 ms, so what the engine can save is a share of the last 100 ms.

**Round 2: the same plan, named by classes.** The result types, the numerator and denominator lists and most list algorithms became partial specializations of class templates; three stayed functions, because the class form cost more constraint checks per mention than it saved. The operation became a type, the plan function `constexpr`, operands already in order are returned without re-indexing, and respelled terms are memoized per atom and exponent. Each piece was ablated on a 13-workflow subset before it was kept. Headers, C++26 medians on the whole TU: class instantiations -22 %, function instantiations -14 %, constant evaluations -5.5 %, constraint checks -13 %, function declarations -3.3 %, no row past +1 % on either basis in C++20, C++23 or C++26. Wall time moved the right way and stayed below the noise floor (clang -1.6 %, gcc -1.1 %; `scaling/specs_broad_256` about -7 % on both); peak memory fell 4.4 %.

**Round 3: what a BMI keeps of an `auto` return type.** Under modules the round-2 tree failed: the `define_constants_*` importers gained exactly 107 function declarations and about 1,650 declarations each, whatever their size, while instantiating exactly what master does. All of it was loaded from the BMIs. A result returned as `auto` had the type of the expression that built it, and the BMI stores that spelling with everything it names: the alias, the plan, the pack indexing with its index expressions, and the specialization of the operation it came from. Every unit, dimension and quantity specification defined in a module carries such a type, so naming one `named_unit` in an importer cost 746 declarations. Returning every result as `expr_value<T>`, a variable template `template<typename T> constexpr T expr_value{};` whose type is only `T`, took `define_constants_016` from +1,645 declarations to -934 and from +107 function declarations to -195, with no header row moving. `-Xclang -dump-deserialized-decls` crashes clang 21 and 23 on these BMIs, so the cause was found by bisecting importers and module contents.

Two smaller costs came out of the same search. An alias to a class member costs two constraint checks per mention in a template definition, the member written out one (25 against 15 for ten mentions). A recursive merge sort kept for the tests cost every TU 201 declarations to parse; an insertion sort built on slice and join does not. Final modules arm against master: `bmi/mp_units.systems` class instantiations -29 %, constraint checks -27 %, declarations -13 %; `bmi/mp_units.core` declarations +0.9 %; function declarations in importers no longer rise anywhere.

What is left: constant evaluations +2 to +3 % on the whole TU of the text-output workloads (`include/*+output_workload` 2,362 -> 2,434, `text/output_printf`, `text/output_ostream`), within 1 % on their use basis. That workload computes about 15 results in the importer, and the indexed design pays one evaluation per term of a result plus three per operation. The maintainer accepted it: text output is never the fast path, and the corpus prints only because printing is how an example shows that it works.

**How to find the next one.** A count that falls in one column can rise in another: read all of them, on both bases and on the modules arm, before a design is kept. Under modules, check what an importer loads, not only what it instantiates: a type that remembers how it was computed is paid for by everyone who names it.

## 42. 2.5.0 against master on a quiet machine

The reference run of 2026-12-21: native Ubuntu on a Core Ultra 9 285H, the performance governor, `bench.py time` pinned to one CPU, best of 3, mp-units `v2.5.0` against master `116caae9a6`, clang 23.1.8 and GCC 16.2. The corpus totals spread 0.1 % between repetitions, so every difference below is above the noise. Results in `results/native-20261221/`.

Over the 69 workflows both trees can build:

| compiler | v2.5.0 | master | change | peak memory, v2.5.0 → master |
|---|---:|---:|---:|---:|
| clang 23 | 164,568 ms | 101,253 ms | -38.5 % | 2,858 → 871 MiB |
| GCC 16 | 102,078 ms | 82,805 ms | -18.9 % | 1,258 → 633 MiB |

Half of the workflows are 31 % to 39 % faster on clang and 17 % to 23 % on GCC; on clang, `parity/kinetic_energy` 2,035 → 1,234 ms, `include/cstdio+si` 1,908 → 1,166 ms. The largest gains are where the work grows with use: `scaling/typed_broad_256` 15,909 → 5,394 ms on clang (-66 %) and 6,055 → 2,993 ms on GCC (-51 %), `isq/overload_sets` 4,608 → 2,302 ms (-50 %) and 2,395 → 1,592 ms (-34 %).

Nine rows grew, and they split into three groups.

- **More library.** `umbrella/isq_atomic_and_nuclear_physics_umbrella`, +136 % on clang and +118 % on GCC: its header defined no quantity in 2.5.0 and defines 36 now, from ISO 80000-10. `isq/mechanics.h` also includes `isq/shared_quantities.h` now.
- **A fixed cost of the core on GCC.** `control/core_only` 590 → 689 ms on GCC (+17 %, peak 225 → 274 MiB) and 645 → 686 ms on clang (+6 %); `include/cstdio+spec_workload` follows it. The slope fell: `scaling/specs_broad_256` is 22 % faster on GCC and 33 % on clang. So what grew is what every TU pays before it defines anything, about 100 ms on GCC, and that alone covers `specs_broad_016` (+10 % on GCC).
- **Both together.** The ISQ umbrellas: `isq_umbrella` +19 % on clang and +26 % on GCC, `isq_mechanics_umbrella` +25 % and `isq_thermodynamics_umbrella` +23 % on GCC. `thermodynamics.h` has the same 52 specifications in both trees, so on GCC most of its +200 ms is the core.

What the 100 ms on GCC consists of is not measured. The counts that the gate reads are clang's, and clang shows less than half of it. The maintainer ruled it out of scope (2026-12-21): a fixed 100 ms per TU is below what a user notices. The same day he ruled out the `import mp_units;` build on clang 20, twice as slow as with 2.5.0 in the weekly run, because the work goes to the newest compilers and an old one that is slower is a reason to upgrade.

**How to find the next one.** A total that falls by a third can hide a row that grows by a sixth. Read the control workflow first: what it gains is paid by every TU of every user.

## 43. The metacost rules against real TUs: nothing left to take

metacost prices four patterns whose cost grows with the work: a call that clang evaluates again in arithmetic or in a `constexpr` local, non-dependent work in a template body, a pack reduced by recursion, and a long chain of dependent aliases on GCC. The audit of 2026-12-21 looked for each in mp-units master `7969d61`, clang 23 and libc++, C++26, on nine workflows (`real_life/glide_computer`, `isq/overload_sets`, `scaling/typed_broad_064`, `umbrella/isq_umbrella`, `isq/derived_spec_conversions`, `constants/codata_expressions`, `affine/temperature_points`, `generic/dimensionless_and_angles`, `parity/kinetic_energy`). The traces were read at granularity 0, top-level evaluations only, and an evaluation counted as repeated when the same source location was evaluated again under the same enclosing instantiation.

- **Repeated evaluations** take 1.2 % to 2.8 % of a TU, spread over many sites. The largest are `pow_check_of` (5 to 8 ms in every TU), `explicitly_convertible` in `quantity_spec_conversion.h:105`, whose comparison in a `consteval` return gets the extra `EvaluateForOverflow` (up to 10 ms in `isq_umbrella`), and `unit_conversion_impl.h:186` with the same shape (2 ms).
- **Non-dependent work in a body**: no site stands out by count. The site evaluated most often, `unit_definitions.h:1044` (about 675 times per TU), costs 6 to 8 ms.
- **Packs reduced by recursion**: `factor_of_kind`, `type_list_sort_impl` and `type_list_unique_impl` recurse, but over the factors of one equation, and none of them shows among the deep recursions of the traces.
- **Dependent alias chains**: the longest in the headers has 6 steps (`quantity_spec_equation_conversion.h:472`), far below where GCC turns quadratic.

What the traces do show is algorithmic. The deepest self-recursions are the conversion engine's, `best_expansion` to depth 22 and `reduce` to 16 in `isq_umbrella`, with 1.4 to 1.7 s inclusive of a 6.1 s TU: the definition-time check of `QUANTITY_SPEC`, left to the V3 engine. `get_canonical_unit_impl` recurses to depth 12 in `codata_expressions` (310 ms of 4.3 s), following how deep units are defined in terms of other units.

One fixed cost turned up in every TU: `std::text_encoding::literal().mib()`, which `text_tools.h:170` and `unit_magnitude_text.h:77` evaluate on every call, and the tables of libc++ `<text_encoding>` behind it, together about 60 to 150 ms per TU on clang. Keeping the answer in a variable or dropping the header did not move the CPU time of five workflows beyond the noise of a loaded WSL machine (best of 7, interleaved: -5 % to +3 % on clang, -4 % to +7 % on GCC, the unchanged variant included). It is below the threshold the maintainer set the same day, so it stays.

**How to find the next one.** A rule priced on an empty body names what to look for in a real TU; the trace says whether it is there. Here the library already followed the rules, and what remains is the algorithm.

## Talk skeleton

Most compile-time talks are about IWYU, qualified lookup, forward declarations, and PCH hygiene. That
material is fine and thoroughly covered. This one is about the layer above it: **what to measure, why
the obvious metric misleads you, and how to make CI hold the line** — with a real regression, real
wrong predictions from named people who were reasoning sensibly, and numbers for all of it.

1. **The challenge.** Chip Hogg's table: mp-units 10× the nearest competitor, and the author's own
   reaction to master being 10–31% slower than the release he'd already shipped past. Nobody was
   careless — nothing was watching. (§0)
2. **We did not start from garbage.** ~2x already won in 2024 by memoizing consteval metafunctions,
   qualified calls done in Feb 2026, header closure trimmed in July 2026. Everything that follows is
   what is left *after* that — which is why it is subtle. (§0)
3. **What a comparison table cannot tell you.** "15 / 15" is not equal work — a cross-library corpus
   encodes its author's feature set. Put the six safety levels on the slide and the 10× becomes a
   question with a denominator: mp-units' level-6 headers were compiling level-2 code. (§0)
4. **Headers, not use.** 4474 ms vs 74 ms. Where the cost actually lives, and what that implies about
   which benchmark you should build. (§0, §4)
5. **The second hard problem: too much data.** Thousands of correct numbers and no way to tell whether
   the commit was good. Seven presentation bugs that each shipped a false reading — and why analysis
   belongs *inside* the instrument, not after it. (§3)
6. **The metric you want is the one you cannot use.** `bmi/std` varying 56% on identical work. (§2)
7. **What is deterministic**, and proving it — 105 cells, 0 mismatches. (§2)
8. **The twist: counts don't predict time.** 0.69 correlation; one workflow at rank 6 vs rank 17. (§2)
9. **Intercept vs slope.** Why one TU can't answer, and the 3.0 vs 53.3 per-step spread. (§4)
10. **"Modules make the problem go away."** 15–30% and 40–70% are big — and not that. Plus the
   inverted intuition: mp-units' systems BMI is 2× the standard library's. (§0, §6)
11. **Following the lying metric to the optimizer** — and finding two thirds of the "code" was mangled
   names. Settles "object size doesn't matter" with numbers. (§7)
12. **A one-line constraint change worth 4 instantiations per user expression.** (§8)
13. **The advice everyone gives, checked** — and why this suite cannot verify it. (§10)
15. **What a unit definition costs** — 1, 12.6, and 114.2 instantiations for base, prefixed and derived.
    Declaring is free, composing is everything — and inclusion cost and user cost turn out to be one
    mechanism, so one fix pays twice. (§12)
16. **What we gate now, and what we deliberately don't** — including a metric rejected for being 0.97
    correlated with one we had. (§2, §11)
18. **Building the instrument with an agent**: what to trust, what to check. (§9)
19. **Six PRs, one red gate, three costs that were not the features.** The gate's rows said +9 to
    +14 %; the use-basis attribution said a `string_view` operator, a concept that should have been a
    bool, and a constructor competing with `42 * m`. Meanwhile constraint checks fell by half and the
    compiler's memory by a fifth, and no gated column could say so. (§32)
20. **Parentheses do not make an atom.** Five builtin traits in one parenthesized expression were
    five constraints, evaluated per type; one variable template made them one, 12 % of an ISQ
    umbrella's constant evaluations. Plus the two follow-ups that measured zero. (§33)
21. **The time lens.** Charge each trace event its own time and constraint checking is 27 % of a
    real translation unit, concentrated at call sites of `quantity`'s operators, invisible to
    every count. Plus a 31 ms prime sieve that ran in every TU. (§34)
22. **A rejected atom does not stop substitution.** One expression per function, the events under
    it as a tree: the two `Value` overloads of `operator+` cost 6 ms to be rejected, the same with a
    false first conjunct in front of them, nothing once the rest sits in a requires-expression.
    Short-circuiting saves the evaluation; only the requires-expression saves the substitution. (§35)
23. **Write the type, or write `auto`?** A class template's member pays for `auto` with every
    specialization; a function template's local pays for a written type in every TU that includes
    it. Both follow from where a type first has to be known. A red gate on an empty TU, traced to
    `std::optional<std::uintmax_t>` in two lines. (§36, §37)
24. **Compute in values, form the type once.** A product of magnitudes recursed through two packs and left a type behind at every step. One `consteval` merge over arrays and one pack expansion take up to a third off the instantiations of the CODATA headers, and a token comparison replaces a two-candidate `operator==`. Where few operations run, the fixed cost of the indexing shows instead. (§20, §38)
25. **The candidate that can never win still pays.** A product of two units also tried the six operators that make a quantity from a value, and each one computed the quantity of a unit before finding out that a unit is not a value. One cheap atom in front took 68 of 172 instantiations off a five-factor unit product and almost a fifth of the constraint checks off a CODATA header, while the TUs that use units pay for their own. Two more pieces in the first version did nothing, which a review of its comment found. (§35, §39)
26. **Subsumption is paid for in the normal form, not in the answer.** Three overloads on public concepts took more than 25 minutes on clang 21, and none of the workflows noticed, because nobody in the library ranks overloads. Turning the nested disjunctions into a conjunction chain of cached values kept every answer and made the ranking free; keeping the old concept as a failure-only operand kept the diagnostic. (§40)
27. **Ask the question only where the answer can change.** A sign derived for every product cost a quarter more instantiations per quantity specification, although no product in the workload ever needed a sign tag. Only a canceled factor can change the answer, and comparing the lengths of two type lists the operation already had took three quarters of the cost away. (§41)
28. **The answer to the opening slide.** On a quiet machine, master builds the corpus 38.5 % faster than 2.5.0 on clang and 18.9 % on GCC, with about a third of the peak memory on clang and half on GCC. The control workflow grew: 100 ms on GCC that every TU pays before it defines anything. (§42)
29. **The rules, checked against the library they came from.** Four patterns that metacost shows growing with the work, looked for in nine real TUs: repeated evaluations take 1 % to 3 %, and the other three are not there. What is left is the conversion engine's algorithm. (§43)

**Blog-length cut:** §0 down to the 2.5.0-vs-master table as the hook, then §2 (metric choice,
including the 0.69 and 0.97 correlations) and §6 (the `output_format` chase, ending on the
code/metadata split and the three refactors). One self-contained argument — *the number everyone counts
is not the number that costs you* — which needs no mp-units background at all.

## Open threads

- **§40 text rows** (explained in §40: a move from the include twin into the workflow). The cached validity value raised `text/output_format`, `text/output_println` and `text/output_format_advanced` by 0.5-1.4 % constant evaluations, all in `convertible_to`, `same_as`, `totally_ordered` and `assignable` atoms. Some type that master never asked a structural question now gets asked; `attribute --why` on one of those atoms names it.

- **Why §39 and §35 disagree.** A false leading atom stopped `get_quantity_spec(R{})` from being computed in §39 and did not stop `get_quantity_spec(R1)` in §35. A probe with both shapes in one TU on the same clang would say whether the difference is the argument (a reference type versus a non-type template parameter of a `quantity`), the place (template head versus requires-clause), or the compiler build. Wall time for §39 is not measured either: a `Compile cost` dispatch with `compare_ref` set to `54dbad386b` gives it.
- **Timing for §36.** The sweep has counts only, taken on a loaded laptop. A `Compile cost` dispatch
  with `compare_ref` set to `72b75d99e7` gives the wall time of the combined tree on the fleet, and
  the gate run on the same tree says whether any use-basis row moved up.
- **Re-record `real_life/glide_computer`** (§36): its source changed (`mp_units::zero` in two
  formatters), so its baseline rows describe a program that is no longer in the corpus.
- **The `basic_fixed_string` concatenation constructor** (§36): the 466 constant evaluations it
  removes from nearly every TU were not traced to the concatenations that pay them, and neither was
  the smaller saving in the TUs that format text.
- **The deprecated `quantity_spec::dimension`** (§36): kept on the named specifications through
  mp-units 2.6. Removing it in V3 is worth the other half of the lazy-dimension gain, and the numbers
  for that tree are in §36.
- **The nesting audit as a tool** (§36): the per-class sum of nested instantiations was done with
  scratch scripts on two workflows. As `bench.py attribute --nested` it could be run on every class
  template of the framework. `quantity::dimension` and `quantity::quantity_spec` are `auto` members
  of the most instantiated class of all and were not priced.
- ~~**Timing confirmation for §34 and §35** on an idle machine or on the fleet: `bench.py time
  98c055d044 <kept commit> --reps 5 --pin` for `glide_computer`, `custom_origins`, `codata_expressions`
  and `broad_064`, or a `Compile cost` dispatch with `compare_ref` set to the parent, whose arms
  measure both refs in one session. The counts are in; the time is the claim the talk would make.~~
  Done 2026-10-17 on the fleet (dispatch 39042038069), recorded at the end of §35. Wall time was flat
  within noise on every configuration. The kept pieces moved the counts and left the time where it was.
- ~~**Constraint checks count cache hits** (§35): a rejected candidate emits hundreds of
  `CheckConstraintSatisfaction` events at 0 ms. The gated column is still deterministic and still
  moves with real changes, but the self-time view is what a reader needs beside it. Report both, or
  report the count with its self time per workflow from the same trace.~~ Done 2026-10-17: the same
  traced compile now yields the checks' exclusive time (`walk_trace`), printed by `counts`
  (`constr_ms`), by `check` beside the constraint-checks rows on their basis, and by `attribute` as a
  fourth table, by location. It is not gated, and `update` strips it from the baselines.
  On `glide_computer`, 98c055d044 -> 9ffaf3e1fa, that table reads 2,188 -> 1,484 ms (use basis,
  loaded laptop), `format_arg_store.h:162` 115 -> 58 ms and `unit_magnitude.h:571` 33 -> 0.4 ms.
- ~~**The per-candidate probe belongs in the runner** (§35): one expression per function, warm-up copy,
  event tree with exclusive time, per-candidate summary. `bench.py probe "a + b" ...` against any
  ref.~~ Done 2026-10-17: `bench.py probe 'a + b' '2.0 * a' --ref <ref>`, with `--tree` for the
  nesting. Five shapes cost 7 s.
- ~~**Measure in both modes, and against two anchors.** Every gate and every `report` compares the tree
  against the previous snapshot of itself. A second anchor, a named release such as `v2.5.0`, would
  show the user what a year of work bought and what it cost, and keep the "previous snapshot" delta
  from hiding a slow drift. Both anchors, both bases (use and residual), one page.~~ Done 2026-10-17
  in part: the scheduled run measures `v2.5.0` beside master, and `summary` renders the range table
  and the previous-run table on one page when it has both. The tables stay corpus totals over the
  intersection. Per-basis columns (use and residual) were not built.
- ~~**Gate the modules build** the way the headers are gated: the `bmi/*` rows carry counts already, and
  nothing fails when `mp_units.systems` grows.~~ Done 2026-10-17: a `cxx26-modules` gate arm; `bmi/*`
  rows gate on their totals, with the census recorded, and sit outside the median alarm. The arm
  records its own baseline file on its first run and opens the PR that adds it.
- ~~**A report a user can read first**: the page opens on the price list, which answers "what does
  using this cost"; a reader coming from a release note wants "what changed for me since the version I
  run", which is the two-anchor table above with the five findings on top.~~ Done 2026-10-17 as far
  as the two anchors go: the range table (since the release) opens the comparison, the previous-run
  table follows, both sets of findings sit under `## What changed`. One merged table was not built.
- **Gate `CheckConstraintSatisfaction`** (§32): deterministic, the largest mover of the 2.6 batch
  (-41 to -62 % per workflow) and invisible to every gated column. The cost of adding it is one
  more number per row to explain.
- **Attribution for constant evaluations** (§32): `bench.py attribute` diffs instantiations by
  entity. The two scripts that found the 2.6 costs, a twin-subtracted per-location diff and the
  nesting-based credit of an evaluation to its enclosing instantiation, belong in the runner.
- **What a `QuantitySpec` check costs** (§32): the concept is `derived_from` plus five
  `SymbolicConstant` traits plus an exclusion, seven atoms, and the `isq.h` umbrella checks it on
  1,579 distinct types, about 11,000 of its 57,000 constant evaluations. A single `__is_base_of`
  would do for the framework's own hierarchy; whether the trait guard earns its cost is a design
  question, not a measurement.
- **Accessor functions instantiated per type** (§32): `admitted_character<>` (352 instantiations in
  the `isq.h` umbrella), `get_dimension<>` (299), `get_quantity_spec<>` and `get_unit<>` are
  `consteval` function templates that read one member. Each distinct argument type is a function
  instantiation. Reading the member directly where the framework already holds the type, or a
  variable template, would make them free; the public spellings stay.
- **Fold-based concepts under C++26** (§32): P2963 normalizes a fold over constraints per operand.
  `reference.h:263`, `unit_definitions.h:706`, `get_associated_quantity.h:33` and
  `vector_components.h:106` carry such folds in requires-clauses. Where no subsumption is needed, a
  variable template keeps them atomic; measure each at `-std=c++26` before touching it.
- Re-record baselines at the `v2.6.0` tag once it exists.
- **A `mp_units.codata` module unit** (§24): the header split keeps the constants off every TU that
  does not ask for them, and packaging the same sources as a module hands the whole table to every
  consumer of `import mp_units;` - 54% of the systems BMI, +10.3 s and +73 MB. The measurement is
  done; the decision is the library's.
- The `uncertain<T>` representation and `measurement_of` (`mp-units/utility/uncertain.h`) are what the
  codata uncertainties are *for*, and no workflow uses them. A `generic/uncertain_representation.cpp`
  next to `custom_representation.cpp` would price a representation type that carries a second value
  through every operation - the corpus currently measures only representations that are one number.
- The remaining magnitude cost after §20: with the class fully empty, the codata TU is down to
  4.6 s (gcc) / 7.2 s (clang), and what remains is `multiply_impl`'s head/tail recursion minting a
  specialization per suffix of every product plus NTTP pack construction (§17's cluster, now the
  top item). A merge that computes the result pack in one consteval step and instantiates only the
  final type is the measured next lever.
- `quantity`/`quantity_point` carry many hidden-friend operators per specialization (§20's math).
  They are call-site-dominated in typical code, but a TU instantiating thousands of quantity types
  would hit the same wall; worth a specialization-count check before declaring them safe.
- V3: hierarchy trees via language features (inheritance, aggregation) instead of template tricks, and
  a reflection-based implementation (g++-16 only so far). Both are exactly the kind of change the
  emitted-code and constant-evaluation gates exist to watch, since both trade instantiations for other
  work — and GCC's constant evaluator is currently the weak spot.
- The three `formatter<quantity>` refactors in §6.
- **A safety-level corpus axis** (§0): the same problem solved at each of the six levels, so "what does
  quantity-kind safety cost?" has an answer. Currently the most valuable missing measurement, and the
  one that would let a level-2 user see what levels 4-6 are charging them.
- ~~Whether the "lean header" advice still earns its ergonomic cost after the July perf work.~~
  Answered in §23: it does, but only after fixing a 25% per-symbol bug first, and the lean include
  now carries the symbols most code wants (`si/core.h` 7037 vs `si.h` 9625). ~~What remains open is
  the same question for `isq.h`, whose domain-targeted sub-headers have never been measured.~~
  Answered in §25: the seven chapter umbrellas are in the corpus, and a chapter costs 34.5-119.1
  instantiations per spec depending on how many of its specs carry equations.
- Single-pass `merge_many` in the value domain (§17): ceiling measured at ~700 instantiations, about
  2.8%, needing a value-key extractor that reproduces `expr_less` semantics. Deliberately not built,
  because the pairwise form is predicted a wash and the `type_list_unique` result is direct evidence for
  that prediction.
- The fatter targets the same attribution exposes (§17): the `expr_fractions`/`expr_simplify`/
  `expr_consolidate` cluster at ~1800 instantiations, and `std::pair` plus `try_extract_common_base` at
  ~1500 in the ingredient matcher. Both are what the reflection work aims at, and both are large enough
  that a value-domain rewrite has headroom the short-list operations lack.
- Symbol name length as its own metric (§19): mp-units type spellings reach 451 characters inside
  libc++'s formatter symbols, and they are the same spellings that make diagnostics unreadable. The
  measurement is cheap and already in the object scan; it is not built because there is no candidate
  change to test it against, and because the object-size payoff is bounded at 67 KB of 440 KB.
