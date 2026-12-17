# P4 GSoC 2027 Ideas List

## Application process

Please check our [Contributor Guidance](/handbook/contributor_guidance.md) for detailed instructions.

## Potential mentors

⭐ = available as primary mentor

1. ⭐
2.

## FAQ

Note: you = contributors, we = mentors.

**Q1: Some mentors are listed as primary mentor for multiple projects. How does that work?**

For the application phase, we'd like to present more options for you to choose from. Eventually, depending on the applications received, they will decide on at most 1 project to commit to as a primary mentor.

**Q2: What do our project difficulties mean?**

[diffi-easy]: https://img.shields.io/badge/Difficulty-Easy-green
[diffi-medium]: https://img.shields.io/badge/Difficulty-Medium-blue
[diffi-hard]: https://img.shields.io/badge/Difficulty-Hard-red

- ![diffi-easy]: Basic coding skills are sufficient.
- ![diffi-medium]: CS undergraduate level knowledge/skills are required.
- ![diffi-hard]: Deeper and more specialized knowledge/skills are required.

**Q3: Project sizes are specifided in hours. How many weeks do they correspond to?**

[size-s]: https://img.shields.io/badge/Size-90_hour-green
[size-m]: https://img.shields.io/badge/Size-175_hour-blue
[size-l]: https://img.shields.io/badge/Size-350_hour-red

- ![size-s]: 8 weeks
- ![size-m]: 12 weeks
- ![size-l]: 12 weeks

**Q4: Some projects have an "alternative qualification task" section. What does that mean?**

It means for that specific project, instead of the general qualification task, you shall complete the alternative qualification task described in that section.

**Q5: Some "alternative qualification task" section says "demonstrate your XYZ skills through contributions to". What does that mean?**

It means we expect you to have made relevant contributions in order to demonstrate your XYZ skills. In your applicaiton, please briefly describe your contributions, and attach related links (e.g. pull requests on GitHub).

## Project ideas

### Index

**Category 1:**

- [Project 1.1: Ditch the garbage collector: modern memory management for p4c](#project-1.1)

---

### <a name='project-1.1'></a> Project 1.1: Finish the GC-less p4c: deterministic memory management for the whole compiler [⤴️](#index)

**Basic info**

![diffi-hard] ![size-l]

- Potential mentors
  - Primary: Fabian Ruffy (driving the no-GC migration, PR #5805)
  - Support: Chris Dodd (IR handle redesign, PR #5640)
- Skills
  - Required: advanced C++ (move semantics, ownership, smart pointers), patience for codebase-wide refactoring
  - Preferred: experience with sanitizers/CI, large-codebase refactor contributions
- Discussion thread: <https://github.com/p4lang/project-ideas/issues/15>

**Status (Dec 2026)**: ~half done — the core redesigns are in flight as open PRs by the mentors above (#5640 refcounted IR handles, #5805 no-BDWGC mode), with the supporting series #5797–#5979 merged Sept–Nov 2026. This project deliberately scopes the _remaining, explicitly-listed tail_, not the already-owned core migration.

**Project description**

p4c still defaults to the Boehm–Demers–Weiser conservative GC, with `lib/gc.cpp` overriding _global_ `operator new/delete` so every allocation — IR nodes, strings, containers, even Z3's — lands in GC-managed memory. This is increasingly a liability: peak RSS explodes on large programs before the collector engages (#5023), sanitizer jobs must work around GC quirks, and `cmake/Z3.cmake` outright refuses GC builds combined with system Z3 ≥ 4.12 on some platforms — blocking users of P4Testgen, the org's most active backend. The core team has started the escape: reference-counted `IR::Ptr<>` handles (#5640), a no-BDWGC mode with explicit ownership of compiler state (#5805), and a long series of merged per-component ownership fixes (#5797–#5979). **Your job is to land the last mile.** Scope, in collaboration with the mentors, covers: (a) backend-specific ownership migration and validation — porting the remaining backends (bf-p4c/tofino's large surface, p4tools symbolic state, p4fmt) to clean no-GC builds; (b) a _memory benchmark harness_ leveraging the existing allocation-tracing hooks in `lib/gc.cpp` (absl stack-trace based) to report peak RSS per compilation phase over the Gauntlet corpus, wired into CI with an `ENABLE_GC=OFF` test matrix; (c) a lifetime regression test suite and a written ownership guide so future contributors cannot reintroduce the leak patterns the GC currently hides; (d) flipping `ENABLE_GC` default to OFF once everything is green. Milestones are deliberately mergeable in parallel with #5640/#5805.

**Expected outcomes**

- All in-tree backend test suites pass with `ENABLE_GC=OFF`, leak-clean under ASan/LSan in CI.
- Published memory benchmarks showing peak-RSS/throughput deltas vs. GC builds on the standard corpus.
- Ownership-model documentation landed in `docs/`, and — stretch — the default flip.

**Alternative qualification task**

Contribute to the in-flight migration: fix a leak or ownership gap exposed by a no-GC build (branches of #5805 welcome help; see linked PRs) or land one `compiler-performance` issue.

**Resources**

- <https://github.com/p4lang/project-ideas/issues/15>
- <https://github.com/p4lang/p4c/pull/5640>, /pull/5805
- <https://github.com/p4lang/p4c/issues/5023>, /4872, /4674
- `lib/gc.cpp`, `ir/`, `cmake/BDWGC.cmake`, `cmake/Z3.cmake`, `docs/IR.md`

---
