# Changelog

All notable changes to TIANSHU are documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/).
Versioning follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.0] - 2026-12-11

Phase 1 PoC complete: H1/H2/H3 all verified (2026-09-18), M1 closed
(2026-12-11) with the public benchmark data page and the PoC demo GIF.

### Added — PoC demo GIF, M1 closed

- `demo/poc-demo.gif`: the six-beat walkthrough rendered from the
  recorded asciicast with agg (80x24, github-dark, fps-cap 10, ~420KB);
  embedded in the main README and demo/README.md with the re-render
  recipe (including the --font-dir fallback for hosts missing agg's
  default font families). With the benchmark data page (2026-09-22)
  this closes the last M1 exit item: Phase 1 PoC complete.

### Fixed — mkstemp templates in CLI tests (parallel ctest collisions)

- `ti_info_calibrate_test.cc` and `ti_launch_flow_test.cc` built mkstemp
  templates with a trailing suffix (`.trec` / `.out`); mkstemp requires
  the last six characters to be `XXXXXX`, so it failed with EINVAL and
  the helpers silently returned the untouched template — every test in
  each suite shared one literal `/tmp/...XXXXXX...` path. Serial ctest
  passed; parallel runs collided (writer/reader/teardown races, 4
  TiInfoCalibrateTest failures under `-j8`). Templates now end in
  `XXXXXX` and the generated path is used as-is (ti-info reads records
  by content magic; the launch flow writes to whatever path
  TI_LAUNCH_TEST_OUT names). Same bug class as the pipeline cache-dir
  PID isolation fix.

### Fixed — Bazel disk cache location

- `.bazelrc` set `--disk_cache=%workspace%/.bazel/cache`, but `%workspace%`
  is only expanded in `try-import` paths, not in flag values: Bazel 9
  created a literal `%workspace%/` directory (3.7G of CAS) in the
  invocation cwd instead of a workspace-relative cache. The canonical
  rc no longer sets a disk cache; per-machine opt-in goes to
  `.bazelrc.local` (ADR-0004 layered overrides), as the example file
  already documents. Tool caches (`.mypy_cache/`, `.ruff_cache/`) are
  now gitignored.

### Fixed — SmallVec heap-overflow double free

- `SmallVec`'s overflow buffer was allocated with array `new T[]` and
  released with `delete[]` on top of the placement-new discipline —
  array `delete[]` runs `~T()` for every slot, so heap-backed vectors
  holding live elements destroyed them twice (a double free of
  `std::string` buffers inside `Lineage` hops). Invisible while hops
  stayed within the inline capacity (<= 4); deterministic once a
  feedback loop grew lineage past it — `full_chain_demo` aborted with
  a corrupted heap at HEAD. The overflow storage is now raw
  (`::operator new[]` / `::operator delete[]`), matching the inline
  buffer's discipline; `destroy_elements()` is the only destructor
  invocation. Regression-locked by two heap-backed unit tests
  (`tests/base/small_vector_test.cc`) and the integration repro
  (`tests/dsl/lineage_fanout_test.cc`, from()-bridge feedback shape)

### Added — dual-system E2E autopilot example

- `examples/e2e_ad_demo.cc`: the production E2E pattern on one
  declarative flow — a one-stage mock net (planner head consumes fused
  BEV tokens with a +25m depth bias, no structured perception
  interface), a System 2 semantic advisory join (the VLA slot: yield
  cap from redundant ranging), a rule safety shell (explicit brake
  budget + standstill guard), and a registered plant box closing the
  loop; layered closed-form counterfactuals (net alone impacts at
  cruise / +advisory at cap / +shell stops 3.6m short), dual SLA
  endpoints, three-branch per-message lineage. Documents a v0
  limitation found on the way: AllLatest joins are synchronizers, not
  latches — a slow directive rate-limits the whole downstream chain
  (dsl.md §7)

### Added — public benchmark data page (M1 close-out)

- `docs/06-benchmarks.md`: the Phase 1 verdict numbers in one public
  page — H2 five-shape same-round diffs (all <=0, fan-in -3817~-5841
  with the ADR-0037 equivalence semantics), H1 14-case byte-identical
  equivalence entry point, H3 two-round predictive-power table (7
  stages, eps <= 9.80%), gate semantics v3 summary, host/shield
  caveats, evidence index (r2-rounds/, h3-rounds/), and reproduction
  entries; linked from docs/README.md and the main README index

### Added — PoC demo kit (M1 close-out)

- `demo/poc-demo.sh`: six-beat walkthrough of the Phase 1 closed
  loop (ti verb discovery -> traceable_flow_demo whole loop ->
  `ti compile --emit-source` -> `ti launch` flow mode until SIGINT ->
  record/replay bit-identical -> `ti-info --lineage`/`--calibrate`);
  PACE env paces beats for screen recording, BIN_DIR overrides the
  build directory
- `demo/poc-demo.cast`: recorded asciinema v2 session of the full
  walkthrough (agg-convertible to GIF); `demo/README.md` maps each
  beat to the framework promise and ADR it demonstrates
- `examples/traceable_flow_decls.h`: flow declarations shared by the
  demo binary and the new provider; `examples/traceable_flow_provider.cc`
  (+ CMake `traceable_flow_provider` SHARED / Bazel
  `libtraceable_flow_provider.so`) registers demo_traceable /
  demo_traceable_lite at static init so the CLI faces are drivable
  via `--flows` without touching test providers

### Added — ti compile offline CLI (ADR-0030 M-B)

- new `ti-compile` binary (`ti-compile <flow-name>`): name-based
  dry-run trace (the build IS the trace, SLA verdict printed as a
  one-liner) followed by Pipeline::compile; prints valid/degraded
  (degraded carries a reason line, greppable by automation), the
  artifact .so path, and cache hit/miss; exports the .dag/.conf audit
  pair next to the artifact via IrGraph::export_dag/export_conf
- `--flows PATH` (repeatable): dlopen RTLD_NOW|RTLD_LOCAL provider
  .so files whose REGISTER_TRACEABLE_FLOW static-init nodes populate
  the process-local flow registry (the executable is linked with
  --export-dynamic so the registry head's inline static-local unifies
  across the dlopen boundary); `--list` prints registered names after
  provider loading
- `--cache-dir DIR` (default CompileOptions cache), `--compiler CXX`
  (default $CXX or c++), `--emit-source` (print the generated .gen.cc
  to stdout), `--no-fallback` (compile failure is rc 1 instead of the
  default degraded rc 0); exit codes: 0 success (valid or degraded
  fallback), 1 unknown flow (stderr lists registered names) / provider
  load failure / compile failure under --no-fallback, 2 usage errors
- CompiledFlow gains a read-only degraded_reason() getter (the three
  degrade sites in pipeline.cc record why the interpreter fallback
  was taken)
- the `ti` dispatcher verb probe list now includes compile and info
  (closes the documented gap where `ti info` dispatched but never
  appeared in the no-argument usage listing)
- tests: tests/cli/ti_compile_test.cc (7 cases, TI_BIN_DIR subprocess
  pattern) + provider library tests/cli/ti_compile_test_flows.cc

### Added — ti launch flow-name mode (ADR-0030 M-D)

- `ti-launch <flow-name> [--flows PATH]...`: the positional argument
  resolves to a DagConfig file path when it names an existing readable
  regular file (original behavior, backward compatible) and to a flow
  name otherwise; flow mode loads --flows providers (same dlopen
  semantics as ti-compile), dry-run builds the registered flow (SLA
  verdict one-liner), compiles it via Pipeline::compile (valid or
  degraded, printed), installs the compiled product on a FlowRuntime
  (install-only run, duration 0), then runs until SIGINT/SIGTERM with
  the launcher.cc directed-wait pattern (sigtimedwait 50ms naps +
  50ms run_sources windows; teardown follows the
  traceable_flow_demo.cc declaration order) and exits 0
- exit codes: 0 normal shutdown; 1 when the argument is neither a
  readable file nor a registered flow (stderr names both
  interpretations and lists registered names) and on parse/assembly
  failures; 2 on usage errors, including --mode given in flow mode
  (--mode stays a DAG-file-mode flag) and --flows given in file mode
- known v0 limitation (documented in cli.md 3.4): run_sources windows
  re-fire op/stateful bootstrap hooks once per window
- tests: tests/cli/ti_launch_flow_test.cc (4 cases, TI_BIN_DIR
  subprocess pattern) + provider library
  tests/cli/ti_launch_flow_test_flows.cc (tick_writer flow appending
  one line per message to $TI_LAUNCH_TEST_OUT)

### Fixed

- GCC 13 release CI leg red since 2026-09-17 (-Werror=free-nonheap-object):
  GCC 13 -O3 jump-threading merges attach_referenced_component's
  early-return path with the destruction of the braced-temporary
  vector<string> argument and misreports its sized delete as a free of
  a pointer with nonzero offset. Restructured the launch argument into
  a named vector (semantics identical); red/green verified against
  gcc:13 (13.5.0) with the exact CI flag set — braced temporary fails,
  named vector compiles — plus a full tianshu/src + tianshu/cli TU
  sweep (all green) and the local gates (gcc 15: cmake debug/release,
  ctest 357/357, bazel 36/36). Local compilers never showed it, which
  is why main stayed green locally while CI failed.
- pipeline_test bare-run cache collision under parallel ctest: the four
  pipeline acceptance cases each remove_all() then rebuild one fixed
  /tmp/tianshu-pipeline-test-cache directory, so concurrent invocations
  (gtest_discover_tests runs each case as its own process) raced on the
  same dir. The bare-run fallback is now PID-suffixed (TEST_TMPDIR
  sandbox runs unchanged); verified with six concurrent binary runs,
  all 4/4 green, plus full ctest 357/357 and bazel 36/36.
- SlaAnalyzer backtracker state leak across endpoints: worst_path()
  kept the previous endpoint's best path, so a later endpoint with a
  smaller deadline inherited an earlier endpoint's larger worst path
  as a false violation (multi-endpoint flows analyzed in declaration
  order). Fixed by resetting the per-walk best per endpoint; the H3
  rig's ascending-deadline endpoint sort is now deterministic-output
  only. Regression: SlaTest.EndpointsDoNotShareWorstPath (red-proven
  by disabling the fix).

### Per-message path specialization — M-C (ADR-0032)

- `FlowRuntime::wire_specialized(flow)` / `begin_specialize(flow)`: install
  per-message fast stages for closed single-producer map/join channels
  (plan derived from the Flow itself — no IR drift); op/stateful/span/from
  segments and multi-producer channels keep the generic wiring, mixed
  graphs compose through the shared consumer registry
- map/join/sink declarations now carry a typed `specialize` hook
  (host-side template instantiation next to `wire`); the generated
  `.gen.cc` installs via `begin_specialize` → per-kind declaration-order
  `specialize`/`wire` calls → `finalize` (registration order identical to
  `wire()`)
- fast stages: direct CacheBuffer registration (no DataVisitor wrapper on
  single-input stages), raw function-pointer erasure for captureless
  operators, per-channel single-writer seq counters, constant-id fan-out;
  `LineageInbox` (fixed ring, atomic head/tail) replaces the locked
  deque queue on single-writer channels
- H1 byte-equality locked by `tests/dsl/specialize_test.cc` (9 cases):
  five roadmap shapes, multi-producer map_to, mixed op segments, SLA
  generic fallback, history-narrowing contract, record content, replay
- semantic narrowing on specialized runs (documented in ADR-0032 D3):
  history capture only on channels with graph-declared observers
  (span data / stateful state); while recording is armed, fast fan-out
  falls back to the generic publish path so record files stay
  byte-identical
- fixed: `start_recording`/`stop_recording` now invalidate resolved
  publish contexts — recording armed after the first publish previously
  skipped capture silently on already-resolved channels; fixed: compiled
  SLA flows never armed their histogram collectors (arming now lives in
  `begin_specialize` too); fixed: `~FlowRuntime` now deregisters every
  stage from the process-wide DataDispatcher — two sequentially
  destroyed runtimes with identical flow names previously left dangling
  sinks that crashed the second runtime's first publish
- `resolve_publish_ctx` gains a thread-local pointer-identity cache
  (owner + content-snapshot + epoch validation)
- H2 gate recalibrated (ADR-0032 D5, option 1): p99 delta <= max(1%,
  2ns/hop absolute allowance); the handwritten gold standard in
  `benchmarks/codegen_vs_handwritten.cc` now carries the same lineage
  semantics as the DSL (root, per-hop add_hop with per-channel seq,
  join merge, per-consumer fan) — old lineage-free baselines are
  obsolete, re-baselining happens with the formal verdict (idle-window,
  shielded, three runs)
- version bumped to 0.1.1 (artifact cache key invalidation: generated
  install ABI changed)

Phase 1 PoC — in progress.

### H3 formally verified: PASS (2026-09-18, two-round predictive-power protocol)

- Phase 1's last hypothesis closed per ADR-0038: the calibration loop's
  round-A suggestion (WCET = 1.3 x median p99.9, three shielded runs)
  safely and usefully bounds round B's in-context p99.9 (three fresh
  shielded processes with the declarations and SLA installed) on all
  seven rig stages — hard gate B_r <= 1.3 x A_med holds on every
  round, B_med >= A_med on every stage, noise eps <= 9.80% (within the
  10% environment criterion). Evidence: h3-rounds/ (run-a/b archives,
  drift demos, h3_verdict.sh, REPORT.md).
- ti-info --calibrate gains --wcet NAME=US[,...]: DECLARED and RATIO
  columns plus DRIFT-HIGH / DRIFT-LOW verdicts against the suggestion
  (symmetric 3x reading of ADR-0029 D2, now machine-checkable):
  rc 3 on any drift, rc 2 on usage errors. ADR-0029 Phase 1
  acceptance demonstrated: 4x-inflated declarations -> 7 DRIFT-HIGH
  lines + rc 3; in-window declarations -> rc 0.
- New measurement rig benchmarks/h3_wcet_rig.cc (three branches, seven
  stages, deterministic spin kernels, ~50us..5ms) and shield runner
  tools/h3_shield.sh (h2_shield isolation recipe). New tests:
  tests/cli/ti_info_calibrate_test.cc (6 cases, TI_BIN_DIR subprocess
  pattern); full suite green (345 ctest + 34 bazel).

### H2 formally verified: PASS (2026-09-18, quiet-window verdict rounds)

- Formal verdict per the §6.1 v2 protocol, three shielded rounds
  (evidence r2-rounds/verdict-*): same-round diffs (compiled minus
  handwritten) are <= 0 on every p50 measurement across all five
  shapes — short -1/-1/-1 (three rounds identical), medium -40..-50,
  long -110..-111, fan-in -3817..-5841, fan-out -20..-30; p99
  negative everywhere except one fan-in scheduler-tail round (the
  documented ADR-0037 D3 environmental item). All v3 additive budgets
  (F <= 20 ns, k <= 2 ns/hop) satisfied at <= 0, and the
  workload-conditioned percentage corollary holds trivially at any W.
  The compiled artifact now meets or beats the same-semantics
  handwritten assembly on the adversarial empty-operator rig: linear
  parity comes from per-fn direct calls plus in-place direct-slot
  access, and the fan-in lead is the framework's join machinery
  (atomic inboxes + single-flight guard) genuinely outperforming
  reasonable handwritten mutex synchronization (ADR-0037).
- Roadmap/compiler module page/README status updated; H2 closed.
  Remaining Phase 1 tail: ti compile CLI, ti launch replay wiring,
  H3 (WCET estimation accuracy).

### In-place direct-slot access: all five shapes at-or-better than handwritten

- DirectSlot exposes value() — an in-place reference under the ADR-0036
  same-stack discipline. Fast map callbacks now add_hop directly in the
  slot storage and fast sink callbacks hand the reference straight to
  the user callback; non-direct slots keep the pop path, joins are
  unchanged (inbox pops are pairing semantics). This eliminates the
  remaining by-value pops on the hop path (the last identified
  relocation source after the rvalue round).
- Measured: fan-out diff 20 -> -10..-21 (compiled now FASTER — the
  in-place path performs fewer constructions than the handwritten
  rig's copy+move). Five-shape snapshot (3 rounds): short -9..+19 /
  medium -39..-110 / long -110..-140 / fan-in -3417..-6063 /
  fan-out -10..-20. H2 has converged from R1's +101..+460 all-FAIL to
  at-or-better everywhere; formal verdict numbers to be taken in a
  quiet window (direction consistent across 13 rounds). Lineage keeps
  its string representation per maintainer ruling (v1 ID proposal
  rejected). Full suite green (339 ctest + 33 bazel).

### Fan-out residual causally closed: rvalue lineage hand-off (8289927)

- Cause nailed with instruction-sampled perf: the entire 40 ns fan-out
  residual concentrated in std::string move construction (7.77% vs
  0.89% instruction share vs the handwritten rig ~= 30 ns/message) —
  the compiled path moved each Lineage ~17x per message (slot pop ->
  local -> by-value fan parameter -> slot push, times 4 branches) vs
  the rig's 4 in-place slot accesses, and every SSO string rides each
  move as an out-of-line constructor call.
- Fix: FastMap/FastJoin fan() and SourceEntry::publish_bytes take
  Lineage&& (no by-value materialization). Verified end to end: diff
  40 -> 20 ns (10-round mode, under load; quiet window pending for the
  formal number) and the string-move instruction share dropped 7.77%
  -> 1.66% exactly as the causal model predicts. Remaining ~20 ns =
  out-of-line DirectSlot::push virtuals (~2.48% share, 9-10 ns) plus
  round noise. No VERSION bump: H1 byte-equivalence holds (339 ctest
  + 33 bazel), artifacts unaffected (host-side internals only).

### Typed slot refs for fast stages (ADR-0036 follow-up) + VERSION 0.1.2

- Fast map/join/sink stages now pop their input lineage through a
  detail::SlotRef carrying the typed fast pointer (DirectSlot* /
  LineageInbox*, both final classes, so the call inlines) alongside the
  virtual interface pointer (locked-queue kinds keep the virtual pop).
  register_specialized_slot builds the SlotRef at creation — the typed
  pointer is set by construction, no downcasts. Motivation: the fan-out
  residual (+40 ns, 10/10 rounds identical in a quiet window) is real
  extra instructions (~2.8k/msg measured) with the virtual slot
  interface as the identified compiled-side-only component.
- VERSION bumped to 0.1.2 (runtime semantic change invalidates cached
  artifacts per the artifact contract); version.h macros gained #ifndef
  guards so the CMake-injected definitions no longer collide with the
  header fallbacks (-Werror redefined, second occurrence of that trap).
- Full suite green (339 ctest + 33 bazel, cold-cache pipeline included).
  Effect verification deferred to a quiet measurement window: under
  background load (~6.6) BOTH sides inflate ~2.2x and the same-round
  diff itself drifts 40 -> 61-89, violating the round-identity
  validity criterion; the quiet-window baseline is diff=40 exactly
  (prediction for this change: 28-34).
- Quiet-window verification (10 rounds): prediction MISSED — diff mode
  stays 40 (31-50 band) and the instruction delta (+~3k/msg) is
  unchanged, refuting the virtual-slot hypothesis. After two failed
  cuts (C1 ring locality, virtual pops) fan-out cutting stops per the
  two-strike discipline: m = 10 ns/branch stands, diffuse below
  instruction-level attribution. The typed-slot change is retained as
  behavior-neutral cleanup with the refuted hypothesis recorded.

### Gold-standard concurrency equivalence for fan-in (ADR-0037)

- Ruling 2026-09-17: "the comparison premise is equivalence" — the DSL
  declares one thread per source (ADR-0021), so all three fan-in
  implementations now drive with one thread per source, and the
  handwritten join pays real synchronization (per-join std::mutex,
  pending-root hand-off under the lock fixing a stale-root window,
  fixed lock order j1 -> j2 -> sink; both sides guard the sink
  capture). Linear and fan-out shapes are single-source and unchanged.
- Measured: p50 REVERSES to compiled leading — shielded compiled
  371 ns vs gold 4338 ns (11.7x: contended std::mutex futex
  sleep/wake collapse vs the never-sleeping atomic-inbox +
  single-flight design); unshielded 912 vs 1222, same direction.
  fan-in carries no excess overhead anymore — the framework's join
  machinery is a net advantage over reasonable handwritten
  synchronization. Threaded-shape p99/p999 under the 2-logical-CPU
  shield are scheduler-dominated (~3.3 ms tails, identical across
  implementations); p50 is the implementation signal for threaded
  shapes.

### Direct single-writer lineage slots for linear channels (ADR-0036)

- detail::DirectSlot: a plain-member single slot (no ring, no atomics,
  no modulo) for linear fast channels — in a synchronous cascade the
  push and its paired pop run on the same call stack, so the inbox
  protocol was pure overhead. register_specialized_slot now takes a
  slot kind from the channel plan: map/sink inputs get the direct
  slot, join inputs keep the atomic inbox (their pop fires on a
  different producer's stack — cross-thread pairing), everything else
  keeps the locked queue. H1 unchanged (339 ctest + 33 bazel).
- Measured (shielded, same-round diffs): linear shapes reach
  noise-band PARITY with the handwritten baseline — p50 short 0-10 /
  medium 11-29 / long 0-10 ns (two rounds had long exactly equal at
  671 = 671), p99 within -10..+30; marginal per-hop overhead k drops
  4.2 -> ~0-3 ns/hop, at/near the v3 budgets (k <= 2, F <= 20).
  fan-in still +120-130 ns (the join concurrency contract: atomic
  input pairing + single-flight guard + merge — a single-threaded
  handwritten rig skips these; gold-alignment ruling pending) and
  fan-out +50-71 ns (m ~= 10-17 ns/branch, attribution pending).

### Per-fn fast-stage instantiation — direct operator calls (ADR-0035)

- FlowChain::map/map_to/sink and FlowBuilder::join now carry the
  operator's own functor type F (deduced at the call site) alongside
  the message types; the specialize-hook factories
  (make_map/join/sink_specialize<T..., F>) hand F to new
  SpecializeBuilder::add_*_fn entry points, and FastMap/Join/SinkStage
  gained the F template parameter so the operator call `fn_(msg)`
  inlines with cross-call optimization restored. Passing a
  std::function degrades gracefully to the erased call; IR structure,
  stable hash, and the .gen.cc artifact contract are unchanged
  (instantiation happens inside the host-side hooks). raw_fn_ function-
  pointer extraction removed (subsumed by F).
- Same-round gate diff (shielded, gold at baseline): short 20 /
  medium 109 / long 130 / fan-in 130 / fan-out 70 ns; marginal
  per-hop overhead k ~= 4.2 ns/hop (was 6-8), matching the ADR's
  2-5 ns prediction. F-attribution: the gold first-bench cold-start
  hypothesis is rejected (isolated == in-rig 110 ns); earlier-session
  gold inflation was time drift (immediate re-run back at baseline);
  the envelope-model F ~ 80-90 ns mostly absorbs the gold side's own
  superlinear per-hop growth, not a compiled-side fixed cost.
- Full suite green: 339/339 ctest, 33/33 bazel.

### H2 gate semantics v3: additive promise + workload-conditioned percentage

- ADR-0034 (accepted): the headline promise is now two-layer. Main:
  compiled-vs-handwritten overhead is ADDITIVE, diff <= F + k*hops +
  m*fanout-branches, with budgets k <= 2 ns/hop (type-erasure dispatch
  floor, re-argued once ADR-0035 lands), F <= 20 ns/message (residual,
  attribution pending), m TBD. Corollary: P99 difference < 1% holds
  whenever per-message operator work W >= (F + k*hops)/1% — W measured
  as the sum of operator-body execution times, bounded by the declared
  WCET (ties into the ADR-0029 budget checks). Verdict reporting is
  dual-track (percentage + (F,k,m) decomposition from same-round diffs).
  Additivity proven empirically: an 18x workload probe left the absolute
  diff constant at 150-190 ns (evidence r2-rounds/heavy*).
- ADR-0035 (accepted, design; implementation next round): per-fn
  stage instantiation — specialize hook factories become
  make_map_specialize<TIn, TOut, F> with F the functor type known at
  the FlowBuilder call site, so FastMap/Join/SinkStages call the
  operator directly (inlinable) instead of through std::function. IR,
  stable hash, and the .gen.cc artifact contract are unchanged.
- README / overview / roadmap promise wording updated to the two-layer
  semantics.

### DataVisitor notify captures stay inline (join path refcount churn)

- data_visitor.h (all four arities): on_fuse is stored as a member and
  the registered notify captures only `this` (8 bytes, inline). The
  dispatcher copies the notify std::function per sink per dispatch;
  with a large capture the copy heap-clones the callable and deep-copies
  captured state — on join notify chains (which carry a shared_ptr box)
  that was 4 atomic refcount add/release pairs per message (~46 ns on
  the H2 fan-in shape). Same-round gate diff: fan-in 170 -> 150 ns;
  interpreted long drops ~170 ns (shared machinery); other shapes
  unchanged. A single-slot-inbox experiment (depth-1 linear slots)
  missed its prediction and was rolled back per the fix discipline —
  32-slot rings at ~100 B/slot stay L1-resident; the per-hop inbox cost
  is the head/tail atomic pair itself, not cache locality.

### Typed source entry (ADR-0033)

- `dsl::SourceEntry`: a direct publish for one flow-declared source
  channel. `FlowRuntime::bind_source_entry(flow, channel)` freezes the
  channel's install-time constants (id, history pointer, consumer
  slots — the same resolution finalize() applies to fast-stage
  fan-outs); each publish is a straight line that skips the generic
  entry segment (context hash + snapshot cache, per-channel push lock,
  SLA probe). Recorder-armed runs fall back to publish_bytes so record
  files stay byte-identical; history follows the ADR-0032 narrowing.
  Eligibility: no SLA endpoints, exactly one producer of kind source.
  H1 locked by tests/dsl/source_entry_test.cc (linear / fan-in /
  SLA-fallback / observer-history via span output).
- H2 rig: compiled drivers enter through SourceEntry (driver-role
  mirror of the handwritten rig's direct dispatch); gate diff under
  protocol v2 shrinks to 20/110/131/170/80 ns across the five shapes.

### H2 verdict protocol v2: thread-state warmer

- The H2 rig warms the thread state at startup (one thread created and
  joined), permanently clearing glibc's __libc_single_threaded so every
  benchmark — gold, interpreted, compiled — runs in the
  production-representative state (atomic mutex path, atomic shared_ptr
  refcounts). The verdict no longer depends on benchmark registration
  order; gold baseline re-taken under the unified state (short 110 ns,
  others unchanged from R1 — they already ran post-flip). Evidence in
  r2-rounds/.

### Install-only runs no longer spawn driver threads

- `FlowRuntime::run_sources(flow, duration)` with `duration <= 0`
  (install-only, the mode compiled artifacts use via
  `Pipeline::run(rt, flow, 0ms)`) no longer creates per-source threads
  or the fallback watcher thread; init hooks and `fallback_.declared`
  side effects are unchanged. Rationale: one `pthread_create`
  permanently clears glibc's `__libc_single_threaded`, which flips
  every `std::mutex` (and libstdc++ shared_ptr refcounts, via
  `__atomic_*_dispatch`) in the host process onto the atomic path —
  ~6 ns per lock pair, a measurable per-hop cost for single-threaded
  hosts. Measured on the H2 rig (shielded, three rounds): compiled
  p50 dropped 191→160 / 441→370 / 822→711 / 802→651 / 480→390 ns
  across the five shapes; verdict-relevant evidence in
  r1-rounds/attr/.

### H2 rig: fan-in / fan-out benchmark shapes (roadmap 1.3)

- benchmarks/codegen_vs_handwritten.cc: two new shapes round out the
  five-shape H2 verdict rig — fan-in (three sources fused by two nested
  binary joins; DSL v0 join is binary, so the roadmap's "(A,B,C)->D"
  converges via J1(A,B) + J2(J1,C)) and fan-out (one source feeding four
  branch maps; every delivery counts as one latency sample)
- the handwritten gold standard mirrors both shapes (staging-slot
  joiner; four consumer buffers on the source channel), keeping the
  three-way comparison apples-to-apples
- shielded validation (idle Zen5 core): compiled matches interpreted on
  both new shapes — the M-B wire-replay invariant extends to joins and
  multi-consumer fan-out

### Documentation — living architecture docs

- docs/arch/: as-built architecture tree — README (module status table +
  mandatory doc-sync maintenance contract), 01-architecture (layer map,
  logical-layer <-> code-directory mapping, message lifecycle, Mermaid),
  and 8 per-module pages (base / sched / core / transport / dsl / sla /
  compiler / cli), each with a fixed seven-section template grounded in
  current headers/tests/ADRs
- docs/README.md: guided tour with three reading paths; README.md doc
  index now links the arch tree; 00-overview §8 and 01-roadmap progress
  refreshed to the current phase state

### Two-input referenced components (ADR-0025 amendment)

- `from<TOut>(registry, chain0, chain1, out)`: TwoInputComponent fusion
  is now referenceable from flows — both input chains feed the
  component's visitor, and every publish carries both inputs' lineage
  (dual-queue pairing, branch merge — the DSL join provenance rule)
- IR/SLA lowering carries both input channels; shape mismatch yields
  an invalid chain at build

### Fallback degradation ladder (ADR-0031, v0)

- `with_fallback(name)` DSL verb (chain + builder): load-time fail-fast
  validation against the traceable-flow registry (unknown name /
  self-reference rejected at `build()`)
- `Flow::fallback_flow()` + `IrGraph::fallback_flow()`; `.conf` export
  carries `fallback_flow = "..."` (absent = none, backward compatible)
- `FlowRuntime::fallback_state()`: runtime watcher samples SLA miss
  counters every 20ms; each window with fresh misses on any endpoint
  fires a degradation event (declared name, event count, last offender).
  v0 signals only — hot-swap to the fallback flow is v1

### L4-PRIM — Data Structures (completed earlier in Phase 1)

- L4-PRIM-1..6: ObjectPool / CacheBuffer / AtomicHashMap / RWLock /
  SpinLock+TicketLock / BlockingCounter+Notification — all at 100% function
  coverage

### L4-SCHED — Scheduler

- L4-SCHED-1..3: callback-based Scheduler (priority queue + N workers, no
  coroutines per ADR-0019)

### L4-CORE — Node / Typed Messaging / DataFlow

- L4-CORE-5/6/7: DataVisitor (AllLatest fusion, 1-4 inputs) +
  DataDispatcher (channel_id -> buffer sinks, notify outside the lock) +
  DataNotifier; CacheBuffer gains type-erased CacheBufferBase::fill_bytes

- L4-TRANS-5: Message metadata (seq / timestamp / src_process_id / lineage_ptr)
- L4-CORE-1: MessageTraits<T> + POD auto-specialization
- L4-CORE-10: MessageConcept C++20 concept + TIANSHU_TRAITS_POD macro
- L4-CORE-2/3: typed Writer<T> / Reader<T> over transport layer
- L4-CORE-4: Node factory with typed create methods

### L4-TRANS — SHM Cross-Process Transport

- L4-TRANS-24: offset_ptr<T> — self-relative pointer, ASLR-safe (offset
  recomputed on copy/move; copying the raw offset is a latent bug)
- L4-TRANS-3: ShmSegment (shm_open/mmap RAII, payload-after-private-header,
  refcount + last-out-unlink) + SpscRing (lock-free SPSC byte ring with
  seq/timestamp metadata, wrap-marker, drop-on-full) + ShmChannel/ShmBackend
  (named segment per channel, 8 per-reader slots, atomic init state machine)
- L4-TRANS-4: wakeup via PTHREAD_PROCESS_SHARED condvar with
  CLOCK_MONOTONIC timed wait (100 ms fallback; immune to wall-clock steps)
- L4-TRANS-19: HybridTransport/Node TransportMode::kShm

Acceptance (fork-based benchmark, 64B messages):
- throughput 4.17M msg/s (bar: >= 1M) — 4x headroom
- RTT latency p50=58us p99=68us (bar: < 1ms)

Examples: shm_talker / shm_listener standalone cross-process demo binaries
(verified 35/35 messages, 0 dropped, ordered, zero /dev/shm residue).

### Record/replay substrate (ADR-0026 Phase C)

- RecordFile: append-only binary format (magic + per-message channel/
  seq/payload/lineage-text), save/load round-trip
- FlowRuntime::record_to(path): dumps every channel history ring
  (capture order); FlowRuntime::replay_from(records): re-publishes
  recorded SOURCE-channel messages through a fresh runtime — the live
  cascade rebuilds, intermediate channels recompute, and outputs match
  bit-for-bit
- record_replay_demo: live run (39 outputs) → file (78 messages) →
  replay through fresh runtime → 39/39 bit-identical, lineage rebuilt
  ('live/tick#38 -> live/~0#38')
- The same slice-query API now serves two substrates: in-memory rings
  (live) and record files (offline) — online == offline with one API

### Component lineage connection (ADR-0025 correction, live)

- WriterBase gains a lineage-carrying write(data, size, lineage_ptr);
  intra propagates it through the Message (SHM arm drops it —
  serialization stays the Phase 2 evolution)
- ComponentBase::set_input_lineage_provider: the from() bridge
  installs a mailbox whose pops pair 1:1 with the component's FIFO
  consumption; run_proc refreshes the parent before each proc and
  publish carries it — component outputs now DERIVE lineage instead
  of rooting
- Init-time publishes (empty parent) and provider-less components
  (plain DAG mode) still root exactly as before
- full_chain_demo: the feedback loop unrolls across the component
  boundary again — final chassis lineage traces to radar/front#0
  through every loop cycle (~3#k -> ~4#k -> chassis#k -> ...),
  restored v2 provenance inside the v3 registered architecture
- 1 new test: component-derived lineage + loop unrolling + bounded
  growth

### Slice inputs: trigger-aligned spans with range lineage (ADR-0026, M2)

- builder.span_join<Out>(trig, data, span_fn, time_fn, impl): on each
  trigger, materializes the data channel's bounded-history slice where
  time(msg) in [t0,t1] — Slice<T> is a framework-materialized member
  view (items + seq_lo/seq_hi + truncated flag), so the parent set is
  exactly known
- Output lineage merges the trigger branch with a RANGE branch:
  'lidar#0 -> comp#0 | imu#1..#19 -> comp#0' — 19 parents, one branch;
  empty slices omit the range branch
- lidar_imu_demo: 10Hz lidar x 200Hz IMU motion compensation, the
  canonical AllLatest-impossible shape — every frame gets exactly the
  19 IMU samples inside its sweep, lineage advances frame by frame
  (#1..#19, #21..#39, ...)

### from(): referencing registered components in flows (ADR-0025)

- builder.from<TOut>(name, channel, interval) references a registered
  TimerSourceComponent (driver); from<TIn, TOut>(name, chain, channel)
  references a Component<TIn, TOut> (read-write). Unknown name or shape
  mismatch -> invalid chain (valid() checkable)
- The three interop questions answered and implemented: thread ownership
  (input-driven components run on the publisher's dispatch thread;
  timer components keep their own threads), lifecycle alignment
  (launch at wiring; init() deferred to the init_hooks phase so the
  power-on report bootstrap works through the bridge), output pumping
  (intra reader -> publish_bytes with rooted lineage — component
  outputs are lineage roots; internal processing is opaque)
- Component output-channel injection: set_out_channel_override on
  ComponentBase (additive, cyber-compatible) — flow-declared channels
  override class-declared ones, so ONE driver class serves many
  instances; input channel alignment matches the L4 DAG model
- Quiesce semantics: ComponentBase::quiesce() (TimerComponent joins its
  thread); run_for quiesces all referenced components BEFORE returning
  — teardown never races an in-flight cascade (found via a reproducible
  SIGSEGV in the demo, 8-run zero-crash verified after)
- full_chain_demo rewritten: drivers + chassis now live in a separate
  registered device library (avp_devices.cc); the flow only names them
  + channels + pacing — the reuse story is closed end to end
- 4 new tests: unknown registration, shape mismatch, driver stream with
  rooted lineage, component closing the loop via init bootstrap

### DSL op primitive — renamed from box, terminology aligned (ADR-0024)

- box -> op: executes ADR-0002's layer terminology (L1 = Operator,
  Component stays the L4 assembly-layer reuse unit); lifecycle shape
  has direct precedent in Kafka Streams Processor (init/process/
  forward <-> on_init/handle/publish)
- Rejected names recorded: block (reads as "blocking" in a real-time
  framework), actor (collides with traffic actors in AD), model (NN
  inference ambiguity)
- Multi-port op semantics locked in the ADR (AllLatest multi-input,
  per-output typed OpPub + tuple-of-chains return, per-output lineage
  = merged input branches + own hop; 0-input stays source/from
  territory); implemented on demand

### DSL box primitive (ADR-0024)

- builder.box<TIn, TOut>(chain, name, impl): read-write node with
  lifecycle — the DSL-layer projection of cyber's chassis/actuator
  Component. on_init publishes at wiring time (feedback loops bootstrap
  without seed sources — kills the ghost-state mispairing the demo
  workaround had); handle transforms inputs like a map
- BoxPub<T>: publish handle valid inside on_init/handle; lineage is
  map-identical from handle (input + hop) and source-identical from
  on_init (rooted at the box channel)
- builder.tap<T>(name): handle-only channel declaration — breaks
  cycles in feedback graphs (join references the port before the box
  writing it is constructed)
- on_init hooks run AFTER all wiring: every consumer mailbox of a box
  output is registered before the bootstrap publication
- full_chain_demo: chassis rewritten as ChassisMain box (seed source
  and plant map_to deleted); the graph has no chassis source at all —
  the box IS the chassis
- 2 new tests: box lifecycle lineage semantics (init root / handle
  derived, exact strings), feedback bootstrap without any seed source
  (convergence band + loop hops present)

### Full-chain closed-loop demo (sensors -> perception -> prediction -> planning -> control -> chassis -> feedback)

- full_chain_demo: 2 radars + GNSS -> radar fusion join -> perception
  join (3-branch lineage) -> prediction -> planning joins the chassis
  state (feedback) -> control -> stateful plant integrating speed ->
  writes BACK into the chassis channel; speed converges 0 -> ~20 m/s
- FlowChain::map_to(channel, fn): map with an explicit output channel —
  feedback edges (a stage writing into a channel that others join on);
  map/map_to marked const (chains usable as const handles)
- Lineage loop policy (v0.5.1): root-deduplicated merge (longer branch
  wins — the fresh loop-carrying copy), kMaxBranches=8 cap; branches
  stay constant in closed loops, loop traversal visible as hops
- Chassis channel feeds planning AND observability sinks
  (multi-consumer); closed-loop convergence guarded by a new test

### Lineage v0.5 branches + DSL join (ADR-0021/0022 amendments)

- Lineage branch model: roots-per-branch DAG provenance; join merges
  both parents' branch sets, subsequent hops close every branch
  ("a#1 -> x#1 -> j#0 | b#5 -> j#0"); linear chains render byte-identical
  to v0 (root()/hops() accessors preserved)
- Per-consumer lineage mailboxes replace the single side FIFO: publish
  fans a copy out to every stage registered on the channel — multiple
  sinks/joins on one channel no longer steal from each other
- FlowBuilder::join<A, B, C>(chainA, chainB, fn): AllLatest fusion over
  two streams (DataVisitor<A, B>, L4-COMP-6 semantics); chains can be
  held and composed (fan-out DAG declarations)
- 3 new tests: branch merge format, two-sinks-on-one-channel (both see
  every message with full lineage), join E2E with divergent source
  rates (branch root seqs verifiably different)

### kAuto transport selection (L4-TRANS-21, ADR-0023)

- AutoWriter dual-publishes (INTRA zero-copy fan-out + SHM broadcast,
  near-free with zero SHM readers); kAuto readers pick INTRA when this
  process hosts a real writer on the channel, else SHM — correct for
  ANY reader/writer creation order, no discovery service needed
- IntraChannelRegistry: register_writer marks real publishers;
  reader-created phantom entries do not count (has_writer)
- 4 new tests: same-process INTRA preference (synchronous delivery),
  reader-before-writer ordering, fork cross-process SHM fallback,
  phantom-writer immunity

### Cross-process schema sidecar (ADR-0020 Phase 2)

- Schema blob codec: encode_pod_schema / decode_pod_schema serialize the
  POD field table (magic + type name + per-field descriptors,
  little-endian); defensive parse rejects truncated or corrupted blobs
- DecoderRegistry::register_schema: runtime-owned tables (deque-backed
  name storage keeps FieldDesc::name pointers stable across moves);
  replaces prior entries for the same type name
- SHM sidecar segment /tianshu_schema_<fnv1a> beside the ring buffer
  (ADR option b: zero changes to existing segment layout, one page per
  schema'd channel, release/acquire publication, idempotent first-writer
  semantics, lifetime tied to the writer process)
- Node::create_typed_writer<T> auto-encodes the table when T has
  TIANSHU_TRAITS_POD_FIELDS; ShmBackend::create_writer publishes it
- MonitorApp::add_channel auto-loads the sidecar at attach and exposes
  ChannelView.schema_type_name; ti-monitor renders decoded fields with
  NO --decode flag (the flag still overrides)
- Verified live: shm_talker (typed writer) + ti-monitor --once in two
  separate processes auto-decode ImuData fields cross-process

### ti-monitor field decoding (ADR-0020 Phase 1)

- Field table: FieldDesc (name/offset/type/count) + FieldType scalars
  (double/float/i32/i64/u32/u64/bool) + inline arrays (up to 16 shown);
  decode_pod walks payload bytes defensively (schema drift -> skipped
  fields, never OOB)
- TIANSHU_TRAITS_POD_FIELDS macro: opt-in specialization +
  auto-registration in DecoderRegistry at static init (noexcept path);
  TIANSHU_FIELD helper emits the descriptor entry
- DecoderRegistry: type-name lookup (idempotent registration), decode()
  fills a format-neutral FieldTreeView
- ti-monitor --decode TYPE: renders "name = value" fields in the TUI
  detail pane and --once output; falls back to hex dump when the type
  has no table (cross-process schema distribution = Phase 2)
- Verified: 8 new unit tests + fork E2E (same-binary registry -> SHM
  frames -> decoded az=9.81); shm_talker authors ImuData fields

### L1-DSL / L2-LIN — Declarative flow + automatic lineage (ADR-0021/0022)

- DSL v0: FlowBuilder chained API (source/map/sink + with_sla slot),
  strongly-typed Stream<T> edges (wiring mistakes are compile errors),
  Flow declaration graph (the L1 compiler's IR input subset);
  FlowRuntime interpreter drives the L4 DataDispatcher directly
  (synchronous cascade per ADR-0021 amendment), absolute-deadline
  source pacing, lambda wiring deferred via detail::make_* (two-phase
  lookup: FlowRuntime is incomplete in flow.h)
- Lineage v0: root hop + cascade hops per message; DSL maps append
  hops automatically (zero user code); side-FIFO keyed by channel
  (single-writer/single-consumer v0 constraint); describe() renders
  "ch#seq -> ch#seq -> ..." chains
- demos: dsl_demo (20 Hz source -> double -> scale -> sink with
  lineage printing); 5 test cases (graph shape, cascade values,
  lineage chain exactness, SLA no-op)

### L4-COMP / L4-MAIN — Component framework + DAG launcher

- L4-COMP-1/2/3/10: ComponentBase lifecycle; Component<M, Out> and
  TwoInputComponent<M0, M1, Out> with AllLatest fusion via DataVisitor;
  TimerComponent (absolute-deadline scheduling, no cumulative drift);
  TimerSourceComponent (sensor-driver DAG entry); ComponentFactory +
  TIANSHU_REGISTER_COMPONENT
- L4-MAIN-1: ti + ti-launch (unified CLI per ADR-0002 terminology
  amendment; mainboard/ts/tsctl/tictl rejected with rationale);
  DagConfig INI-subset parser (TOML-shaped for ADR-0025); Launcher with
  reverse-order shutdown and signal handling
- Hello DAG milestone: source (10 Hz) -> doubler chain verified 15/15
  end to end through the full stack — the TIANSHU equivalent of cyber's
  first component DAG

### Build & Tooling

- Dual GCC+Clang: compiler-conditional coverage flags, desktop-clang /
  coverage-clang presets, bazel :clang / :coverage-* configs
- Coverage pipeline: lcov --filter function --demangle-cpp (official fix
  for abstract-class D0 dead code, Itanium ABI issue #10); Clang
  source-based coverage as the accurate path (no D0 artifact, no template
  overcounting)
- rules_cc bumped 0.0.17 -> 0.2.17 to match the resolved bzlmod graph

### Verification

- 253/253 CMake tests (Clang + GCC), 22/22 Bazel tests
- Line coverage 96.5%, function coverage 100% (lcov, filtered)
- Zero-warning build on both compilers

---

## Phase 0 — Foundation

### Build System

- INFRA-BUILD-1: CMake project skeleton (C++20, GCC 15+ / Clang 21+)
- INFRA-BUILD-3: C++20 standard + compiler requirements enforced
- INFRA-BUILD-4: compile_commands.json auto-generated + symlinked to repo root
- INFRA-BUILD-7: Bazel workspace (bzlmod MODULE.bazel, no WORKSPACE)
- INFRA-BUILD-8: Bazel module organization (per-module BUILD.bazel + rules_cc)
- INFRA-BUILD-9: Bazel toolchain + .bazelrc config layers (5 profiles + sanitizer + feature flags)
- INFRA-BUILD-11: External deps via bzlmod (rules_cc / rules_python / googletest / google_benchmark)
- INFRA-BUILD-15: .bazelrc layered config (build:cpu/gpu/aarch64/asan/tsan/release/...)
- INFRA-BUILD-16: CMakePresets.json (11 presets: desktop/release/server/vehicle/embedded/mcu/asan/...)
- INFRA-BUILD-18: Build entry guard (CI lint detects wrap scripts → fail)

### Dependency Governance

- INFRA-DEPS-1: ALLOWED_DEPS.txt whitelist (googletest / google_benchmark / rules_cc)
- INFRA-DEPS-2: Dependency application process (ADR + review + CI guard)

### Profile System

- INFRA-PROFILE-1: 5 profiles defined (desktop / server / vehicle / embedded / mcu)
- INFRA-PROFILE-2: TIANSHU_PROFILE_* conditional compilation macros

### CI

- INFRA-CI-1: GitHub Actions workflow (dual build matrix CMake + Bazel)
- INFRA-CI-2: clang-format + clang-tidy + license-header + no-wrap lint
- INFRA-CI-12: commitlint (Conventional Commits) + PR title lint

### Testing

- INFRA-TEST-1: GoogleTest 1.17.0 (Bazel bzlmod + CMake FetchContent)
- INFRA-TEST-2: GoogleMock (bundled with GoogleTest since 1.10+)
- INFRA-TEST-3: Test fixtures (gtest_discover_tests + cc_test with size="small")

### Benchmark

- INFRA-BENCH-1: GoogleBenchmark 1.9.x (Bazel bzlmod + CMake FetchContent)
- 3 microbenchmarks: BM_VersionMajor / BM_VersionString / BM_BuildProfile (~1.5 ns/op)

### Documentation

- INFRA-DOC-1: 4 docs (00-overview / 01-roadmap / 02-development-plan / README)
- INFRA-DOC-3: ADR template + process (18 ADRs published: 0001-0018)
- INFRA-DOC-7: Bilingual document template (per ADR-0009)
- 3 evaluation reports: cross-machine / ForkSHM / console

### API

- INFRA-API-2: C ABI design (version.h: extern "C" + opaque handle pattern)
- INFRA-API-3: Public/private header separation (include/tianshu/ vs src/)
- INFRA-API-4: Error code pattern (tianshu_status_t convention established)

### Library Skeleton

- tianshu/include/tianshu/version.h: C ABI version API (5 functions + profile macros)
- tianshu/src/version.cc: Version implementation
- examples/hello_world.cc: Smoke example (prints version + profile)
- tests/hello_test.cc: 6 gtest cases (version API correctness)
- benchmarks/version_benchmark.cc: 3 microbenchmarks

### Tooling

- .clang-format (Google base + project overrides: 100 col / C++20 / Left pointer)
- .clang-tidy (zero rule suppressions, WarningsAsErrors: '*')
- .clangd (compile database paths + inlay hints)
- .pre-commit-config.yaml (12 hooks: generic + conventional-commit + clang-format + tianshu-lint)
- .bazelignore (exclude CMake build/ from Bazel glob)
- tools/format.sh (clang-format wrapper)
- tools/tidy.sh (clang-tidy wrapper)
- tools/lint.sh (license-header + no-wrap + no-chinese-comments guard)

### Architecture Decisions (18 ADRs)

| ADR | Title |
|---|---|
| 0001 | DSL form: fluent builder + auto trace (JAX / torch.compile style) |
| 0002 | Independent reimplementation, API-compatible with Cyber RT |
| 0003 | Dual build system: CMake + Bazel |
| 0004 | Build entry standardization: native bazel/cmake, no wrap scripts |
| 0005 | Lightweight multi-platform: 5 profiles + dep governance + OSAL/HAL |
| 0006 | GPU acceleration: design ready, implementation Phase 2/3 |
| 0007 | Multi-language SDK: C ABI + Python/Rust/Go/Node |
| 0008 | Message format: FlatBuffers/Protobuf/POD with feature flags |
| 0009 | Bilingual docs + English-only code comments and commits |
| 0010 | Transport abstraction + SHM allocator + INTRA + offset_ptr |
| 0011 | Structured async logging |
| 0012 | Unified parameter system (4-source priority + hot reload) |
| 0013 | Cross-machine transport: Zenoh + MCU via Zenoh-pico |
| 0014 | Console: design complete, implementation Phase 3 |
| 0015 | Service discovery abstraction: DiscoveryBackend pluggable |
| 0016 | Config format: TOML primary + YAML fallback + JSON export |
| 0017 | License: Apache-2.0 |
| 0018 | C++ style guide: Google base + clang-format/tidy enforcement |
| 0019 | Coroutine strategy: Phase 1 callback / Phase 2 C++20 stackless |

### Verification

- CMake: 32 targets built, 6/6 tests PASSED, zero warnings
- Bazel: 3 targets built, 1/1 tests PASSED, zero warnings
- clang-tidy: PASS (all clean, zero rule suppressions)
- clang-format: PASS
- pre-commit: 12 hooks all Passed

---

## 0.1.0 - 2026-08-10

Initial design baseline (18 ADRs + 3 evaluations + development plan).
Phase 0 engineering scaffold (dual build system + testing + CI + style).
