# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

The official compile-time performance suite for mp-units (see README.md for user-facing docs).

## Working rules

- `docs/findings.md` is the agent's own source material for later articles and talks, and
  Mateusz does not review it. Commit and push findings yourself, one logical commit each, with
  numbers that can be traced to a run or a commit.
- Everything else (the runner, the workflows, CI, baselines) is committed only on an explicit
  "commit" and pushed only on an explicit "push". Baselines also need his OK on the justified
  rows first. Never create PRs or repos on GitHub.
- NEVER write to `/mnt/d/Claude` (the shared drive) without asking first. It is a deliberate
  inter-repo/inter-machine/inter-OS exchange point, not scratch space - temporary files go to the
  session scratchpad. The one standing exception is this repo's `memory/` symlink, which lives
  there by design.
- Timing measurements: always interleave arms (rep-major, arm-minor), take best-of-K,
  single-threaded, quiet machine; never compare a fresh number against one measured earlier.
- Instantiation counts (clang `-ftime-trace -ftime-trace-granularity=0`, count
  InstantiateClass + InstantiateFunction events) are bit-deterministic for a pinned compiler
  - they are the gated metric; wall time never gates.

## Commands

There is no build system: `runner/bench.py` invokes the compiler directly on each workflow TU
with `-I<repo>/src/{core,systems,utility}/include`. `counts`/`check`/`update` require clang (they
parse `-ftime-trace` and `-print-stats` output and exit with a clear message on any other compiler);
`time`, `report`
and `summary` work with any compiler - GCC builds the whole corpus, it just cannot produce counts.

```bash
R="--repo ~/repos/mp-units --cxx clang++-23"

runner/bench.py $R counts                                  # deterministic counts, all workflows
runner/bench.py $R counts --workflows isq/ affine           # substring filters (single workflow)
runner/bench.py $R counts --output results/counts.json      # machine-readable
runner/bench.py $R counts WORKTREE v2.5.0                   # refs side by side + delta column
runner/bench.py $R time WORKTREE v2.5.0 v2.4.0 --reps 3     # interleaved A/B (quiet machine)
runner/bench.py $R check                                    # two-sided gate (exit 1 on regression)
runner/bench.py $R check --report results/report.json       # + machine-readable deltas
runner/bench.py $R update                                   # re-record every entry
runner/bench.py $R update --workflows isq/ affine           # re-record only these
runner/bench.py $R report WORKTREE v2.5.0 --output r.json   # the PAGE on stdout, JSON via --output
runner/bench.py $R report --full-output full.md             # + the complete per-workflow tables
runner/bench.py $R report --machine-tag ab-1                # license same-machine wall comparisons
runner/bench.py summary r1.json r2.json --full-output f.md  # merge reports (also -> STEP_SUMMARY)
runner/bench.py $R attribute v2.5.0 master --workflows isq/kind_safe_interfaces   # why it moved: by entity,
                                                            # then constant evaluations and constraint checks by source line
runner/bench.py $R attribute --workflows scaling/broad_016 scaling/broad_256      # slope, by entity
runner/bench.py $R attribute --workflows parity/unit_conversions --why 'quantity_spec_concepts.h:64:24'
                                                            # which instantiations trigger the evaluations at a line
runner/bench.py $R probe 'a + b' '2.0 * a' 'p - b' --ref master  # one expression, candidate by candidate:
                                                            # the events under its parse with their self time
runner/bench.py $R probe 'a + a' --tree --depth 3 --min-us 500   # the nesting itself
runner/bench.py $R check --workflows parity/unit_conversions   # a PARTIAL gate: one row, for local investigation
runner/bench.py --std c++26 --cxx g++-16 $R report          # any compiler/standard
runner/bench.py $R --std c++26 --import-std counts          # `import std;` instead of std headers
runner/bench.py $R --std c++26 --modules --import-std report   # consume mp-units as C++20 modules
```

`report` and `summary` emit the PAGE on stdout - two screens that answer "what does using this cost
and did it move" - and the complete per-workflow tables ONLY via `--full-output` (the artifact
copy). This split exists because the full fleet rendering measured 1,417 lines / 1,241 table rows,
which no human reads: the page is what gets read, the artifact (page markdown + full tables + one
JSON per arm) is what gets diffed, quoted and computed on. The page's sections, in order: `## What
changed` (see below), the per-configuration comparison table, ONE row per configuration with
UNICODE BARS (`` `████` `` for deterministic counts, softer `` `▒▒` `` for wall clock; full-width
glyphs only - partial-width blocks and the light-shade track render ragged in enough fonts to have
failed review), the `## Price list` split into one table per question (including headers / defining
entities / writing code), `## C++20 modules` (the per-interface breakdown first, because
`mp_units.systems` IS the cost of modules), and `## The safety ladder`, which renders ONLY from a
payload pair sharing a `--machine-tag`. No Mermaid anywhere: bar-tables carry several measurements
per row, keep the number beside its bar, need no legend and cannot break with a renderer update.
Every table's caption states what the metric IS and how it was MEASURED, at the point of use.

A run measuring TWO REFS answers a different question - not "what does this cost" but "what did
these changes do to that cost" - so the page reshapes rather than gaining a column. Its headline is
the PRICE DIFF: `## What changed in the price list` puts every price the run measured on both refs
side by side (`define one measured constant 91.9 -> 88.1 (-4.1%)`), ranked by how much it moved,
with unmoved rows COUNTED not listed and rows existing on only one ref named as added/removed. This
is why `price_list_rows` returns NUMERIC values in a dict (`value`/`unit`/`note`) rather than
pre-formatted strings: a price list of strings can be printed but not subtracted, and old payloads
are read back through `price_rows()`, which recovers the number from the text. The biggest mover is
ATTRIBUTED automatically (`--attribute-top`, default 1): a comparison run already has both refs as
worktrees, so the entity diff behind its headline costs two traced compiles and nobody reruns
anything by hand. Under the diff, the level tables stay (`## Price list - levels at <ref>`), the
ladder's cells gain `(was N)`, and the modules interface table shows the BMI's own evolution - which
is where a systems-module split would appear. Wall time in a range run is trustworthy in a way it
never is across arms: both refs are measured in ONE session, interleaved rep-major on one machine.

WALL-CLOCK IDENTITY IS EXPLICIT, NEVER INFERRED: every GitHub runner reports the same generic
hostname while the actual CPUs differ by vendor and model (one run's fleet spanned Xeon 8573C,
EPYC 7763 and EPYC 9V74 under one name), so cross-arm time deltas are noise - the fleet's
`raw_doubles` control row measured a 40% machine disparity on identical work. Only payloads sharing
an explicitly passed `--machine-tag` (set by a job that ran both measurements on one VM, like CI's
`modules-ab`) may have wall clocks compared; `same_machine()` is the single arbiter.

`## What changed` holds at most a handful of ranked, plain-language
findings (compile failures first, then the corpus-wide movement, then the declaration count moving
by something the instantiation count does not explain - emitted ONLY when the two disagree, since
that is the whole reason the metric exists - then constant-vs-marginal cost
diverging, then a wall-clock noise warning derived from the `bmi/std` control row, then what modules
buy, then how much of an improvement is really the compiler, then how many `n/a` cells exist and
why) - because these summaries get shared with people who do not know
the library. NEVER put a number in a finding
without saying what follows from it. A finding that names a tradeoff must compute where it flips: an
intercept that improved while the slope worsened is reported as the CROSSOVER (how many distinct unit
types a file needs before the change stops paying, against the largest workflow measured), because
"a file using many units loses" was false when the crossover was ~4500 and the corpus tops out at 256.

Under `What changed` comes ONE per-configuration summary table, and which one depends on what the run
measured, never on what was passed: a run measuring two refs gets the RANGE (`v2.5.0 -> master` inside
each arm, both sides from one interleaved session, so even wall time is a real A/B), and a run
measuring one ref gets the previous CI run as a control (`--previous`, matched by configuration key).
A range run is never summarized against the previous run INSTEAD of its range - that compares master
with master, prints "nothing moved", and contradicts every cell of the report below it - but it may
be summarized against it AS WELL: with `--previous` present, the range table comes first and `## Since
the previous run` follows it, so the page carries two anchors, the release the run measured against
and the previous snapshot. The scheduled run measures `v2.5.0` beside master for that page, and a
reader coming from a release note gets "what changed since the version I run" above "what changed
since last week". A weekly delta alone can hide a slow drift. Corpus totals in either
table are summed over the entries BOTH sides measured; summing each side's own set turned a -19.0%
range into -6.7% by counting workflows that do not exist on the older ref. Module-interface totals are
deliberately NOT intersected: a module unit the newer ref has is a real cost of building it. Its
columns are instantiations, DECLARATIONS, the broad slope and wall time (`SUMMARY_METRICS`): a
declaration-only change moves the second and nothing else, and this is the one table every reader
sees, so leaving it out would summarize such a change as "nothing moved" above a report of cells
saying otherwise.

Every emitted markdown paragraph is ONE line - in `bench.py`, in the workflow files' `echo` blocks
into `$GITHUB_STEP_SUMMARY`, and in anything else GitHub renders (issue bodies, PR descriptions,
comments). GitHub turns a newline inside a paragraph into a line break, so source-wrapped prose
reaches the reader as a ragged column. Wrap in the SOURCE with Python implicit string concatenation
(adjacent literals, one per source line) and keep the emitted line unbroken. This file and the other
checked-in `*.md` stay hard-wrapped; only generated output follows the rule.

`report`/`summary` render a `## Price list` section per configuration right under `What changed`
(the rows travel in the report JSON per ref, so `summary` merges them across arms), and put every
modules measurement in its OWN `## C++20 modules` section - interface
builds (time, memory, size on disk, instantiations, each with a total row) first, then the consumers
- because a `bmi/*` row interleaved with workflows is noise to every configuration that has no
modules, and the corpus grows a column per compiler. Column headers there drop the tokens all of
them share. A configuration with extra tokens (`-importstd`, `-modules-importstd`) is rendered with
a percentage against the PLAIN build of the same compiler - headers, no `import std` - never against
an intermediate configuration, so a modules delta says what modules are worth against how the library
is consumed today rather than against one step along the way. No plain build in the run means no
percentage, not an incremental one. Those
deltas are consumer cost only - the interface build is paid once per configuration, and the modules
section says so above the table. Everything else renders one table per metric PER COMPILER FAMILY (clang, gcc, other - the supported
set grows, so a single wide table stops being readable). Refs are ordered by measured library version,
oldest first; with exactly two refs each cell becomes `old -> new (change)` so the delta is read rather
than computed. `n/a` means the workflow's `REQUIRES` floor excludes that ref, `FAIL` means it applies
and did not compile - never collapse those two, a FAIL is a finding.

Consumption is a configuration axis, driven by the corpus's two-macro preamble (the same one
mp-units' examples use): `--import-std` defines `MP_UNITS_IMPORT_STD`, `--modules` defines
`MP_UNITS_MODULES`. Both need a BMI pre-step, which `build_modules()` runs once per ref before any workflow, building
only the module units THAT ref has (`mp_units.utility` arrived in 2.6, so a comparison against
v2.5.0 must not demand it): the standard library's module, then mp_units.core/systems/utility and the umbrella. Its
cost is reported as `bmi/*` rows (time, peak memory, size on disk, and instantiation counts from a
traced build) - under modules the consumer instantiates almost nothing because the work happened in
the BMI, so omitting those rows would make modules look free. The std module is built with a MINIMAL
flag set - no `-O2`, no `MP_UNITS_*` macros - because it is not part of mp-units and because GCC 16
ICEs in consumers otherwise. GCC finds BMIs via `gcm.cache` relative to the working directory, so
those compiles run with `cwd` set to the BMI directory.

`attribute` answers WHICH, where `counts` answers how many: it groups instantiation events by the
entity instantiated (template arguments collapsed) and diffs exactly two measurements - two refs of
one workflow ("what did this library change cost"), or two workflows of one ref ("what does the
bigger one instantiate", which is how a scaling slope gets attributed). Pairs are ordered by library
version, so a delta always reads old -> new. This is the tool that turned "slope +9.8%" into
`type_list_merge_many_sorted_impl +5.5 per step`; reach for it before guessing at source. It prints
FOUR tables: instantiations by entity, then constant evaluations and constraint checks by SOURCE
LOCATION (those two events carry no entity, only where the expression or the constraint sits; the
checkout's path is stripped so one line of one header is one row on both sides), then the constraint
checks' exclusive time by the same locations. For a workflow with
an include twin every table is on the USE BASIS - each side minus its own twin, key by key, which is
how the gate prices it - and the caption says so. The basis is not a detail: across the 2.6 batch the
whole TU of parity/unit_conversions LOST 6,524 constant evaluations while its use cost gained 406
(findings §32), both right, only one of them the gate's. `--why <regex>` asks the next question of
ONE measurement: which enclosing instantiation triggers the constant evaluations at a location.
An evaluation event carries nothing but a location, so each is credited by timestamp nesting to the
innermost Instantiate*/Parse* event still open when it fired (events sorted by `(ts, -dur)`, a
stack of open contexts popped as they end). That is what named §32's three costs from locations in
libc++ that said nothing by themselves. `--full-args` keeps template arguments in the entity table and
the `--why` rows, for the one question collapsing hides: which specialization.

`probe` answers HOW MANY CANDIDATES of an operator's overload set a call pays for and what each costs,
which neither of those can; the trace never names a candidate, so which overload a row is gets read
off the events nested under it (`--tree`) and the overload set. A workflow's trace charges constraint checking to call sites (findings §34: 27% of
`glide_computer`'s attributed self time, at `a + b` and `q * unit`) and never says which overload was
being checked. The probe compiles each expression shape as one function in a tiny TU over a fixed
fixture (`a`/`b` two units of one dimension, `i` an integral representation, `l` a typed quantity, `p`
a point), twice, cold and then the identical expression warm, and reads the events nested under each
parse with their EXCLUSIVE time (`walk_trace`, duration minus the children's, by timestamp nesting).
Among the top-level events under the cold parse, the costly ones are one candidate's constraint check
or the selected body each. Reading its output takes three facts from §35. The second identical expression is free, so a
real TU is a stream of first occurrences. The gated constraint-check COUNT includes cache hits at 0 us,
so a rejected candidate with 500 checks and 3 ms and one with 500 checks and 0 ms are the same number
to the gate, which is why `counts`, `check` and `attribute` print the checks' self time beside the
count. That time is not gated and not recorded in the baselines (`update` strips
`constraint_self_ms`), and `check` shows the current run's alone because a wall clock recorded on
another machine cannot be compared with this one's. And a rejected atom does not stop substitution.
That is a mechanism the probe shows, and whether a change built on it stays is decided by the gate on
the corpus: the `Value` overload rewrite won on three workflows and turned the gate red on
`scaling/broad_*`, `define_constants_*` and others, for two reasons, one of them the accepted path
(§35).

FIVE metrics are gated, all bit-deterministic and all from ONE traced compile: template
instantiations (frontend work), constant evaluations (`EvaluateAsConstantExpr` - what a constexpr
implementation trades instantiations for), constraint checks (`CheckConstraintSatisfaction`, one
event per concept the compiler checks - the cost of a constrained interface; it is the number that
moved most in the 2.6 batch, -41 to -62% per workflow on the use basis, while no other column saw it,
see findings §32; its floor is provisional and a baseline file that predates it reports the rows as
`not recorded`, never as a regression), `function_decls` (declarations, see below) and `code_bytes`.
The same compile also yields the ENTITY CENSUS (distinct specializations of the definition
scaffolding templates - see Gate semantics) and, for every workflow with a body, its INCLUDE TWIN
(the `include/*` rows), which together are what let the gate charge growth at cost and gate only
what got slower. `code_bytes` is every SHF_ALLOC section of the object file -
what reaches the binary; `object_sizes()` also computes `symbol_bytes`, the symbol/string/reloc
remainder, which is neither gated nor rendered - see below). Emitted code is gated because instantiation
counts are a FRONTEND metric and cannot see codegen: `text/output_format` spends ~31% of its time in the optimizer while
ranking 6th of 21 on instantiations and 17th on wall time. NEVER gate the object file's total size -
for that workflow it is 440 KB of which only 147 KB is code and 293 KB is mangled names (662 symbols
averaging 101 characters), and the two shrink by unrelated means: code by instantiating fewer copies
of a write path, metadata by keeping details out of the symbol table. Every workflow except the
formatting family emits 27-93 bytes, so `code_bytes` is a TRIPWIRE for a constexpr helper that stops
folding away - a change that lowers instantiations while raising cost.

`function_decls` is gated because instantiation counts cannot see a DECLARATION. It comes from
`-Xclang -print-stats`, which clang prints for the same `-ftime-trace -c` compile the other counts come
from (verified byte-identical to a clean compile, so the AST census costs no second invocation) -
`ast_stats()` parses `decls total`, `Function decls` and `types total` off stderr. NEVER pair it with
`-fsyntax-only` instead: skipping codegen drops 16 decls and 10 types on isq/kind_safe_interfaces, which
would make these numbers describe a different compile than the ones beside them. `Total bytes` of AST is
deliberately not parsed - it moved ±0.03% with no consistent sign on the arms that moved everything else,
because fewer declarations are offset by the added base subobject. The mechanism the metric exists for:
a hidden friend declared in a class template is REDECLARED BY EVERY SPECIALIZATION, so hosting it in a
non-template interface base removes `friends x specializations` declarations and instantiates nothing
differently. Findings §22 measured three such conversions at -206 to -747 declarations per TU
(2.1-3.3%) with instantiations moving EXACTLY 0 and constant evaluations by 2-12 out of 37k-222k. Wall
time cannot substitute: pinned with taskset on WSL2 the repeat spread was 16-30% against a sub-3%
effect. The oracle for any change here is arithmetic, not a baseline - `runner/bench.py counts` on
scaling/broad_256 must charge exactly 476 for `quantity`'s two vector-component `get()` friends
(2 x 238 specializations), and every step of the §22 table equals `friends x specializations` to the
declaration.

A gate must catch the library getting SLOWER without firing when it GROWS - adding a class or a
function is normal evolution, and a gate that goes red on it gets rebaselined away until it catches
nothing. `function_decls` qualifies for a structural reason: `-print-stats` counts what THIS TU built,
so an entity a workflow never includes costs it nothing. Measured on `feat(systems): essential SI unit
symbols header` (mp-units 77cca13c1, a new 328-line header): +0.00% on isq/kind_safe_interfaces,
scaling/broad_256 and umbrella/si_umbrella, and +3 declarations out of 200k-750k on `decls_total`.
Inside a header a workflow DOES include, declaring costs 1 and using costs many - so this metric is if
anything more growth-tolerant than instantiations, which every new unit definition moves in every
umbrella workflow. The one case where it moves in bulk - a new class template with hidden friends that
a workflow specializes - is the cost it exists to price, not a false positive. Apply the same test to
any metric proposed for `GATED`: what does a purely additive library change do to it?

Each gated metric carries a MINIMUM ABSOLUTE MOVEMENT (third field of `GATED`) that must be exceeded in
addition to the percentage band, because a percentage on a small number is not a measurement:
`code_bytes` has a median of 145 across the corpus, so a 1% band resolves to 1.4 bytes. Its floor is 512
bytes - a helper that stops folding moves it by thousands, so the floor costs no sensitivity. The
opposite case is `function_decls`, whose floor is 0 and has to be: its SMALLEST value in the corpus is
8269 (umbrella/si_lean_umbrella), so CI's 1% band already resolves to 83 declarations and repeats are
bit-identical - any floor below that would never once bind, and a floor that never binds is decoration
rather than a threshold. Derive a floor from the corpus spread, never by analogy with another metric.
`symbol_bytes`
is neither gated nor rendered (`UNRENDERED`): it is a SECOND SHADOW of what `code_bytes` already gates, not a
second axis. It ranks the corpus 0.98 with `code_bytes` and moved on exactly the same workflows across
v2.5.0 -> master on all eight counting configurations - never once alone. "Names explode, so gate names" does
not survive the decomposition (findings §19): of text/output_format's 293 KB only 105 KB is names, the rest
being 24 B per symbol, 24 B per relocation and 64 B per section - counts of emitted entities. For the other
26 workflows the number is a ~1.3 KB floor of ELF scaffolding. It stays in the payload because it is free
and `counts` still prints it. A gate must catch code getting SLOWER, not code getting BIGGER. Peak RSS is measured and
reported but deliberately NOT gated - it correlates 0.97 with instantiations, so it would only ever
fire when they already had. The other two `-print-stats` numbers are not gated either, and the reason is
DILUTION rather than redundancy: each is a mixture of the two mechanisms the sharp metrics own, measured
on the two arms that isolate one each - the hidden-friend conversions moved `function_decls` -2.1 to
-3.3% while `decls_total` moved -0.3 to -0.8%, and forcing `MP_UNITS_API_NO_CRTP=0` on
isq/kind_safe_interfaces moved instantiations +2.2% while `decls_total` moved +3.4%. The one thing only
`decls_total` can see - a non-function member added to a widely-specialized class template - it sees at
1/23rd the resolution (one member alias on `quantity` is 238 declarations out of 310759, i.e. 0.08%), so
no band would ever catch it. It IS rendered, as the whole-AST context under the gated row.
`types_total` is RETIRED outright (no longer parsed or stored): rank 0.997 with `decls_total`, same
direction and smaller magnitude on both arms, no design decision in the library adds types without
declarations - a metric with no consumer is storage, not measurement. Old baselines still carry it
and comparisons skip a metric absent from either side. Wall time is quiet-machine-only (rank correlation with counts is just
0.69) - and `time` now prints each arm's own repeat-to-repeat spread beside the between-arm delta,
plus a verdict when the delta is smaller than the spread, because a 2% difference is meaningless on a
host whose repeats vary by 20%. `--pin CPU` binds each compile with taskset, which halved the spread
on WSL2 (23-31% -> 8-12%); the floor there is still 20-27% for a corpus total, so no single-digit
effect is measurable under a VM at all. Counts are `-std`-dependent, so the gate keeps the standard its baselines were recorded with.
A metric absent from either side of a comparison is skipped, so baselines predating a metric do not
read as change. `-ftime-trace` inflates time ~11-15% and memory ~12-17%, so counts come from a
traced compile and time/memory from an untraced one - NEVER report both from one compile.

`update` without filters is authoritative (drops entries whose workflow is gone) but blesses the
sub-band drift of every other workflow too - that is the one way baseline creep can happen, since
`check` itself always compares against the committed file. `update --workflows` moves only the
matching entries and lists the rest under `not_re_recorded`. Neither form overwrites a reviewed
number with `n/a`/`FAIL`, so re-recording against an older ref cannot erase newer workflows.

Fixed compile flags: `-O2 -DNDEBUG -DMP_UNITS_API_CONTRACTS=0 -DMP_UNITS_API_THROWING_CONSTRAINTS=0`
plus `-std=<--std>` and `-stdlib=libc++` for clang; add anything else via `--extra-flags`. The
throwing-constraints pin matters: that path targets an unadopted constexpr-exceptions extension (the
standard C++26 feature is NOT SFINAE-friendly and is a different thing), yet mp-units auto-enables it
on `__cpp_constexpr_exceptions`, which GCC 16 defines at `-std=c++26` - leaving it unpinned would
have one arm measuring a different library configuration than the rest.

Baselines are keyed by the WHOLE configuration, not the compiler - compiler, `--std`, `--stdlib`,
`--config-label`, and a digest of `--extra-flags`:

```text
clang23-cxx23-libcxx     clang23-cxx23-libstdcxx     gcc15-cxx26
clang23-cxx23-libcxx-fmtlib-d2da0f   (--config-label fmtlib --extra-flags=-DMP_UNITS_API_STD_FORMAT=0)
```

`runner/bench.py --cxx <c> [...] key` prints the file a configuration resolves to - use it instead of
hardcoding names (the CI guard step does). `check`/`update` derive the key (override with
`--baseline-key`), and refuse to compare against numbers recorded with a different
`cxx`/`std`/`stdlib`/`config_label`/`extra_flags`, so each configuration keeps its own reference file
and a formatting-backend or stdlib swap can never be silently compared against another one. Pass
extra flags attached (`--extra-flags=-DFOO=1`): argparse reads a detached `-D...` as an option. `results/` and `.worktrees/` are gitignored scratch space.

## Layout

- `workflows/<category>/<name>.cpp` - benchmark TUs; each is a standalone, idiomatic,
  compile-only-cost `main()` with no test framework. Categories: parity (cross-library
  basics), isq (hierarchies, kind-safe APIs, `kind_of` edges, vector/complex fields, fractional
  exponents), affine (quantity_point, origins), generic,
  text, scaling, systems (DEFINING units, not consuming them - umbrella measures inclusion),
  constants (computing WITH measured constants: arbitrary-rational magnitudes, so every product is a
  unit the framework has never seen - the one axis `scaling/broad` deliberately holds fixed),
  umbrella (churn-expected, excluded from the median regression alarm, gated on the census-priced
  residual; includes per-chapter ISQ umbrellas, whose rows are read as MARGINAL diffs because
  chapters include their dependencies - mechanics contains space_and_time), control (core_only: the
  framework intercept every umbrella row and per-entity price is read against; it defines nothing,
  so its census is empty by construction), safety (ONE flight profile at four safety rungs -
  raw_doubles / simple_quantities (levels 1-4) / typed_quantities (adds level 5) /
  affine_quantities (adds level 6) - identical std includes and identical printed values on every
  rung, so adjacent use-cost diffs price each safety increment and raw_doubles doubles as the
  adoption-cost control; never let the rungs' computations drift apart, comparability IS the
  workload), real_life (frozen snapshots of mp-units' own example programs - they price the MIX of
  features in one TU, not production SIZE, which is the scaling series' axis; a production file
  reads as intercept + slopes x its size. NEVER include them from the measured checkout - a
  workflow whose source changes with the ref compares different programs and calls it a
  regression). Workflow preambles are STRUCTURED by convention -
  comments, then `#include <mp-units/compat_macros.h>`, then the `#ifdef` import/include branches,
  then the first line of C++ - because `workflow_preamble()` splits on exactly that shape to
  generate the include twin; user code above the includes would silently land in the twin.
- The `codata` series is read like `scaling/`: `umbrella/codata_lean_umbrella` (the 25 essential
  constants), `codata_2022_umbrella` (one full adjustment) and `codata_umbrella` (all three) are
  nested includes, so the differences are the marginal cost of a constant DEFINITION and of a second
  table of the same constants at different measured values. `constants/codata_expressions` includes
  the lean tier and nothing more, so the difference against its umbrella is use cost, not inclusion
  cost - never move it to `<mp-units/systems/codata.h>`, which would bury the former in the latter.
- `report`/`summary` derive a `## Marginal cost of user code` section from the series: slope (per
  step) and intercept per shape, per configuration, with the delta in comparison mode. That is where
  a slope regression becomes visible, and the worked example is now CLOSED: v2.5.0 -> master improved
  every intercept ~9% while the broad slope went 118.7 -> 130.3 per step (+9.8%), so `scaling/broad_256`
  showed only -0.2% where every other workflow reported ~-20% - a unit-heavy TU getting nothing from the
  release. Bisected to `e061bf0ef` (`disable_real`/`NotQuantity` -> `disable_representation`, +2.79 per
  step: `RepresentationBaseline` leads with `!disable_representation<T>`, evaluated per overload
  candidate for `mag * unit`, so each new unit type is a fresh instantiation) and fixed by `a7c9754a7`
  (compiler builtins in `SymbolicConstant`). Measured 2026-09-14 at `8abd57958`: 119.51/step at c++26
  against v2.5.0's 118.7, i.e. +0.7%. Both earlier leads were wrong - `490d18b64` is worth +1.60, not
  +4.0, and `703235d1d` +0.31. The gate covers the slope numerically: at the 1% band on broad_256, a
  further regression of >=1.4 instantiations per step trips it.
- `scaling/` is a SERIES, not a set of independent workflows: `<shape>_<steps>.cpp` at 16/64/256 over
  `scaling_workload.h`. Read sizes against each other - the difference divided by the difference in
  steps is the marginal cost of user code, which is the only way to separate it from the constant
  cost of inclusion. `narrow` keeps five quantity types warm (3.0 instantiations/step), `broad` COMPOSES a distinct
  derived unit per step - `base_a * pow<e>(base_b)` - at 119.5/step on c++26 (124.8 on c++23, 130.1 on
  c++20 - the slope is standard-dependent, so always say which); never "fix" broad to reuse
  units, that erases the axis it exists to measure. It must not scale magnitudes either (an earlier
  `mag<I+1> * unit` made each step a new magnitude, so ~12% of its slope was prime factorization
  rather than unit diversity - a user reaches for `m / s`, not a new scaling factor). The
  `define_*` shapes (units / specs / constants over `define_workload.h`) are the DEFINITION-side
  series: one entity defined per line, names minted from `__LINE__`, because a definition cannot be
  stamped out by a template loop without changing what is measured. Their slopes are immune to
  library growth by construction - the entities live in the workflow - so they carry the tightest
  bands and are never rebaselined for growth. The reference unit stays FIXED for units and specs
  (the broad lesson); the constants shape VARIES its magnitude per line on purpose, factorization
  being what a measured constant is.
- Only `*.cpp` files are workflows, so a category may carry a shared header. `text/` does:
  `output_workload.h` holds the quantity computations that output_printf / output_ostream /
  output_format / output_println all print. Those four differ ONLY in the output facility -
  that is what makes their counts comparable, so never add a quantity operation to one of
  them; change the shared header (which changes all four together) instead.
- Workflow conventions: `// REQUIRES: mp-units >= X.Y` floor; `<name>@X.Y.cpp` variants for
  older API spellings (single branch, NO per-version branches); runner injects
  `-DMP_UNITS_BENCH_VERSION=<major*100+minor>` for compat shims. `select_workflows()` resolves
  base-vs-variant per detected library version and yields `None` (reported `n/a`) below a
  workflow's floor - that is why comparing refs never means comparing different sources.
- `runner/bench.py` - subcommands: time (interleaved A/B across git refs; WORKTREE = the
  checkout as-is), counts, check (two-sided gate), update (re-record baselines), attribute (why a
  number moved), probe (what one expression costs, by candidate).
- `baselines/instantiations-<key>.json` - reviewed baseline file, keyed by pinned compiler.

## Gate semantics (bench.py check)

All bands below are percents and default to 2, overridable per invocation (see CI - strict here,
loose in mp-units). The invariant every rule below serves: RED MEANS SLOWER, NEVER BIGGER - the
library adding units, constants or quantity specs must pass an untouched gate, and only a change
that makes existing work more expensive may fail it. Three mechanisms deliver that, and each row of
the gate table names which one it used in its `basis` column:

- `use` (every workflow with a body): the gated number is the workflow MINUS ITS INCLUDE TWIN - an
  empty-main TU with the identical include preamble, generated by `measure_counts` and measured once
  per distinct include set (the `include/*` rows). A system header gaining entities moves workflow
  and twin equally and cancels; what remains is the cost of the code the workflow itself writes.
  Twin identity is the preamble's DIRECTIVES (not its text - leading comments differ across a
  family), and the twin subtraction stays valid when a workflow's include set changes, because each
  side subtracts its own twin.
- `residual` (`umbrella/`, whose workflows ARE their include sets): the baseline is replaced by
  baseline + census growth priced at the recorded per-kind ENTITY RATES, and the remainder gates.
  The census (see `CENSUS_KINDS`) counts distinct specializations of the definition scaffolding
  templates (`named_unit`, `prefixed_unit`, `quantity_spec`, `named_constant`, point origins) off
  the same traced compile as every other count - clang emits exactly one InstantiateClass event per
  distinct specialization (verified events == distinct on six umbrellas), so it is bit-deterministic
  and free. One caveat, discovered by the define-series: under the deducing-this API (the default on
  every gate compiler) a leaf spec's base is `quantity_spec<parent>`, so SIBLING leaf specs share one
  specialization and the census's quantity_spec kind counts distinct base FORMS, not defined names.
  Both sides of every comparison count the same way, which is all the residual needs - but never
  read that census column as "number of specs the chapter defines". Rates are recorded by `update`
  into the baseline file (`entity_rates`, per metric) from
  the `RATE_AXES` pairs - workflow pairs whose include sets differ in almost nothing but one kind
  (codata_2022 -> codata for constants, si_lean -> si for prefixed units, isq_atomic -> si_units for
  named units, space_and_time -> isq for specs, in that order because later axes subtract kinds priced
  by earlier ones; an axis with a significant unpriced side kind is skipped rather than mispriced).
  Named units come BEFORE specs, and neither starts from `core`: si/units.h drags in ~30 ISQ specs to
  name its units against, so derived from core the named_unit rate was a RESIDUAL of the spec rate -
  raising the latter from 49 to 97 drove the former to -2.92 on c++20. isq_atomic carries that same
  spec population with only the core's 3 units, so the pair cancels the specs instead of pricing them.
  On c++20 it stays impure (no deducing-this, so leaf specs do not collapse and the censuses differ by
  31) and is skipped rather than mispriced - which is the rule working, not a gap. The
  spec axis starts from a CHAPTER, never from `core`, and that is not a detail: growth adds specs on
  top of an ISQ population that is already large, where each new spec meets the constraint algebra of
  every spec already defined. Priced from an empty core the rate is 48.3 (space_and_time is the
  cheapest chapter in the corpus; electromagnetism is 93.0), while the marginal cost of the rest of
  ISQ on top of space_and_time is 97.0 - so a core-based axis charged a purely additive ISQ chapter
  at half price and the gate went red on growth it was built to absorb.
  With an unchanged census the residual IS the plain total, so no sensitivity is lost on the common
  run; every census move is itemized under `### census changes` with what it was priced at.
- `total` (control/ by design; any entry whose baseline predates twins and censuses): the raw
  number, the pre-redesign behavior.
- `bmi/*` (the module interface builds, gated by the `cxx26-modules` arm) is the one deliberate
  exception to "never bigger": it gates on its TOTAL. Every importer pays the whole BMI, so when it
  grows every importer pays more, and nothing in a modules configuration can price its census - the consumer
  umbrellas there instantiate next to nothing, so no rate can be derived. The library gaining a
  chapter therefore goes red on `bmi/mp_units.systems` and is re-recorded, where a header umbrella
  absorbs it as residual. The census IS recorded for those rows (`trace_counts` counts it off the
  BMI's own trace), so a residual pricing is possible once a rate source exists; until then
  `### census changes` lists residual rows only and a BMI's growth arrives as a plain total. They are
  out of the median alarm like umbrellas.
- Per-workflow growth on the gated basis > `--slack` (AND past the metric's absolute floor) -> error
  naming the count, the spread across metrics and the worst case. ONE annotation, not one per workflow: a
  uniform change used to
  emit 52 identical `::error::` lines that buried the finding, and the per-metric table already carries
  every delta with its headroom.
- Anything past the advisory band gets ATTRIBUTED, not just measured: `check` materializes the
  baseline's recorded `mp_units_sha` as a worktree and runs the `attribute` machinery on the worst
  `--attribute-top` (default 3) workflows, so a red gate arrives with the entities that moved it
  (`### what got slower, by entity`) instead of a bare percentage. Costs two traced compiles per
  named workflow, paid only when something moved. On a shallow clone (CI) it first tries
  `git fetch --depth 1 origin <sha>` - GitHub serves arbitrary commits - and only failing that
  degrades to a warning.
- `check` emits CONCLUSION-FIRST, because CI's first output used to be three hundred rows of
  evidence with the verdict underneath: a `## compile-cost gate: FAILED/OK` block opens with a
  "what moved" table (regressions, slope regressions, worst advisories - name, basis, values,
  delta), then the attribution, the census changes, the PRICE LIST (the corpus reduced to what one
  thing costs) and the slope table; the full per-workflow tables come LAST and collapsed - a
  `<details>` block in the step summary, a `::group::` fold in the raw log. The one-per-finding
  `::error::`/`::warning::` annotations carry the same facts for the checks UI and are deliberately
  NOT mirrored into the summary, which is what used to dump the conclusions under the tables.
  Single-ref `counts` keeps the price list at the end of its own output.
- Marginal cost per step from the `scaling/` series > `--slope-slack` (default `--slack`) -> error. This is
  the band that distinguishes "the library grew a feature" from "the library got slower": a feature lifts
  every total a little, only a real regression lifts the slope. Keep it TIGHTER than `--slack`, because
  totals must stay loose enough for the library to gain features. Gating totals alone also under-reacts:
  the slope is ~62% of `scaling/broad_256`'s total, so a +2% slope move shows there as +1.2% and a 2%
  totals band misses it entirely. `SLOPE_GATED` names which metrics get this treatment and the noun each
  is counted in: instantiations (125.0/step on `broad`, 307.4 on `typed_broad` - the same computation
  with typed references, so the difference IS the level-5 tax per derived quantity - 51.3 on
  `specs_broad` (bare spec expressions, the constraint-algebra component), 3.0 on `narrow`; on the
  definition side 1.0 per bare named unit, 0.0 per leaf spec and 28.6 per bare constant) and
  DECLARATIONS (74.2 and 1.0).
  Declarations are there because the slope is the only form of the metric a purely additive library change
  cannot move at all - a new class or function costs a workflow the same at 16 unit types as at 256, so it
  lifts the intercept and leaves the per-step cost alone. A ZERO slope is a number to protect, not a gap:
  `slope_deltas` takes the delta against max(base, 1), so define_specs going from 0.0 to 1.0
  instantiations per step reads as +100% and trips the band instead of being skipped for the division. `code_bytes` is excluded for having no slope (87
  bytes flat across the series); `EvaluateAsConstantExpr` has a real one (~585/step) and is a candidate,
  left out until that slope has been reviewed across configurations - a band on a number nobody has looked
  at is how a gate goes red for a reason no one can explain.
- Median growth across non-umbrella workflows (each on its gated basis, so normally a median of
  use-costs) > `--median-alarm` -> framework-wide regression error (should almost never be
  rebaselined away).
- Growth > `--advisory-slack` but within `--slack` -> `::warning::` only, never fatal. This is how
  a loose gate still reports borderline growth (and names the repo that will go red on it).
- Improvement > `--tighten-notice` -> `::warning::` annotation + GITHUB_STEP_SUMMARY entry
  suggesting baseline tightening (visible on the run page, never buried in logs).
- Every `check` prints (and posts to `GITHUB_STEP_SUMMARY`) a table of measured value vs baseline,
  delta, the limit and the HEADROOM left before that limit - the distance to the bands has to be
  visible by observation, not inferred from a pass/fail line.
- `check` iterates the *baseline* keys, so a newly added workflow is ungated until an
  `update` records it; a workflow that stops compiling is reported as `FAIL` by
  `measure_counts` and skipped by the gate rather than failing it.

## CI

- `.github/workflows/ci-compile-cost.yml` - three job kinds. `gate`: the DEFAULT clang, named once
  in `GATE_CLANG` (23 since mp-units added it; 22 is skipped, see `measure` below) at
  `-std=c++20/23/26`, one arm per standard matching the three reviewed baseline files, plus a
  `cxx26-modules` arm (`--modules --import-std`) whose baseline file gates the `bmi/*` rows. An arm
  whose baseline file does not exist records it (`update`) and hands it to the `tighten` job as a
  `bootstrap-*` artifact, which the job takes even when another arm is red (a first recording
  blesses nothing), where `tighten-*` re-records wait for a fully green gate. Gating starts with
  the run after the merge. A new configuration's file is
  created only this way because a file recorded on a laptop carries another clang snapshot, and
  declaration counts differ by several percent between snapshots. That one
  value also drives the re-record PR and `modules-ab`, so the default compiler moves in one place -
  but baselines for the new compiler must exist BEFORE it moves, because `check` refuses to compare
  across configurations, and mp-units' own `ci-compile-time.yml` pins the same version in
  `CLANG_VERSION`. counts, TIGHT bands (`SLACK: 1`, `MEDIAN_ALARM: 0.5`), growth fails the build, an
  improvement past `TIGHTEN_NOTICE` opens the re-record PR (never from a `pull_request` event, never
  when a regression is present), `check` runs with `continue-on-error` so reactions happen before a
  final step fails the job, and a guard skips measuring ONLY on a `schedule` when the baseline's
  `mp_units_sha` already describes the checked-out tree - a push or dispatch always measures,
  because the table is the point of the run, and a skipped arm writes a summary saying why it has no
  table (an empty job summary reads as a bug). `measure`: one runner per compiler -
  clang++-17/18/20/21/23 and g++-14/15, plus g++-16 as `experimental: true` -> `continue-on-error` -
  all at `-std=c++26`, each uploading a `report --output` artifact. That set is mp-units' supported
  compilers that can do c++26; clang 16 (spells it c++2c), gcc 12/13 (no c++26, and gcc 13 has no
  `<print>`), clang 19 (unsupported by mp-units) and clang 22 are out. The 21/23 adjacency is not a
  typo: clang 22 still fails to compile the library, for a reason unrelated to the NTTP `decltype`
  bug mp-units fixed for 23 in `9109af58b`, so the fleet skips it exactly as mp-units' own matrix
  does. Nothing in the install step needs to know a version - it derives one from `matrix.cxx` and
  hands it to `llvm.sh`, which maps it to the matching `llvm-toolchain-<codename>-<n>` suite. The
  gate jobs also always upload their `results/report.json` (`gate-report-<std>`): the gate page
  points at it for per-workflow evidence instead of carrying 270 collapsed rows. `modules-ab`: ONE
  runner measuring headers and `--modules` back to back with a shared `--machine-tag` (and
  `--config-label ab`), because that tag is the only thing that licenses same-machine wall-clock
  sections - the safety ladder and the modules consumer time - and hostnames provably cannot (same
  name, three CPU models in one fleet). `report`: `needs: [measure, modules-ab]`, `if: always()`,
  downloads the arm artifacts, posts the `bench.py summary` PAGE into `GITHUB_STEP_SUMMARY` AND
  uploads that same page plus the `--full-output` per-workflow tables plus the per-arm JSON as the
  `compile-cost-report` artifact - a job summary cannot be downloaded, diffed against last week's,
  or pasted into a talk, and a 1,400-line table cannot be read on a page. The markdown files are
  named after the refs they measured.
- Dispatch inputs: `ref` and optional `compare_ref` (measured by every measure arm alongside the
  first; the gate arms and `modules-ab` stay single-ref). The
  scheduled run sets `COMPARE_REF` to the last release (`v2.5.0`, moved by hand when one ships), so
  the weekly page has both anchors. It doubles that run's fleet minutes, once a week, on purpose.
- Bands are CLI flags (`--slack`, `--median-alarm`, `--tighten-notice`, `--advisory-slack`, all
  percents), NOT constants: the same baseline file is read strictly here and loosely there.

## mp-units checkouts

The runner materializes detached worktrees per ref under `.worktrees/` (gitignored) from the
`--repo` path (default: a local mp-units clone, e.g. ~/repos/mp-units). The library version is
parsed from `src/CMakeLists.txt` in each checkout and drives both variant selection and the
injected `MP_UNITS_BENCH_VERSION`.
