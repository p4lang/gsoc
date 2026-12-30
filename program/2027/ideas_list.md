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

**Category 1: **
  - [Project 1.1: ](#project-1.1)


---

### <a name='project-1.1'></a> Project 1.1: End-to-End P4 Pipeline Debugger [⤴️](#index)

**Basic info**

![diffi-hard] ![size-l]

- Potential mentors
  - Primary: (TBD)
  - Support: 
- Skills
  - Required: C++, TypeScript or Python, strong debugging skills
  - Preferred: familiarity with the p4c IR or the BMv2 codebase, graph visualization libraries
- Discussion thread: (to be created)

**Alternative qualification task**

Pick one: build the parser state diagram for any program in `testdata/` from p4c's IR JSON output, or write a small script that renders one BMv2 packet trace as a stage-by-stage table/action summary. Share the result in the discussion thread.

**Project description**

Debugging a P4 program today means stitching together the source, compiler dumps, BMv2 CLI commands, and raw log output. No tool connects a misbehaving packet back to the program structure and pipeline state that produced it. This project builds that connection end to end. The hard part is deliberately not the web UI; it is the tooling work on the compiler and simulator side that makes the data usable in the first place.

There is relevant existing machinery, and the project should build on it rather than ignore it. BMv2 has shipped `p4dbg`, a gdb-based step debugger (`tools/p4dbg.py`), for years; it is powerful but niche and has no dedicated test coverage. p4c has `backends/graphs`, which produces dated Graphviz output with no stable machine-readable interface for other tools. And `DumpPipe`, a Tofino-invented pass that injects per-stage packet snapshots, was generalized to all backends in 2025 (p4c #5184); the structured packet trace format that landed in BMv2 during 2026 builds on that line of work. None of these pieces talk to each other or to the compiler's IR. This project turns them into one coherent workflow.

Three main pieces, roughly in order of how the summer would go.

1. *Stable compiler export formats.* The IR JSON emitted by `ir/json_generator.h` (re-readable via `--fromJSON`) and the output of `backends/graphs` are ad hoc today. Define a documented, versioned format that captures parser states and transitions, the pipeline structure, and table/action definitions, with tests that keep it honest as the IR evolves.

2. *A trace replay engine.* BMv2 merged a protobuf-based structured packet trace format in 2026 (#1418, #1433); it records each packet's journey as a recursive trace tree, but today the format is only consumed by shell-based tests. Build a replay library and CLI that turn a trace into a semantic walkthrough: for each stage, which tables matched, which action ran, and a field-level diff of the headers before and after. Wire it into the STF workflow so a failing test opens directly in the trace.

3. *Live pipeline state.* Connect to a running target through BMv2's Thrift control plane (or P4Runtime where available): inspect table entries, counters, and meters, and mutate them. Add a missing table entry from the tool, rerun the packet, and watch the fix land. This closes the loop developers currently perform by hand between code, `simple_switch` CLI, and logs.

A web app (React with a graph library such as Cytoscape.js) ties the three together: click a table in the IR graph, see its live entries, run a test, and replay the trace. The interaction design can take cues from mesh visualizers like Kiali (https://kiali.io), whose data model is hardwired to Istio and Kubernetes objects; we build a lightweight standalone app rather than fork one.

**Expected outcomes**

- A documented, versioned compile-time export format in p4c, covered by CI.
- A trace replay engine with field-level diffs, integrated with the STF workflow.
- Live inspection and mutation of BMv2 table/counter/meter state over Thrift.
- A web UI combining the three views, runnable with one command, plus a demo video and docs under `docs/`.

**Resources**
* `ir/json_generator.h`, `backends/graphs/`
* BMv2: https://github.com/p4lang/behavioral-model (Thrift API, structured packet trace)
* GSoC 2026 packet-trace project writeup (bmv2 repository)
* https://js.cytoscape.org/
* https://kiali.io (design reference only; we do not fork it)

---
