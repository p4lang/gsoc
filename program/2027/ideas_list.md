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

- [Project 1.1:](#project-1.1)

---

### <a name='project-3.1'></a> Project 3.1: A machine-readable standard for P4 architecture definitions [⤴️](#index)

**Basic info**

![diffi-hard] ![size-l]

- Potential mentors
  - Primary: (TBD)
  - Support:
- Skills
  - Required: C++, P4, ability to work from the language specification
  - Preferred: compiler frontend experience, interest in language design, participation in spec discussions
- Discussion thread: <https://github.com/p4lang/project-ideas/issues/4>

**Alternative qualification task**

Document the compiler-enforced constraints of one architecture (PNA or PSA) precisely, and file any discrepancies found as issues.

**Project description**

Every p4c backend re-implements its own knowledge of what v1model, PSA, and PNA are. Architecture checks are hand-coded in the frontend and in per-backend midends, and `p4include/` carries four divergent copies of `pna.p4` (top-level, bmv2, dpdk, tc) plus bmv2 and dpdk copies of `psa.p4`, with no architecture-neutral `psa.p4` at all. Tools hit the same wall: P4Testgen asked for a way to describe architectures generically (issue #4295, open since December 2023 with no implementation), so that a new target does not require hand-porting a test generator for each architecture.

The project is to design a machine-readable architecture description covering extern packages, package constructors, mandatory types and methods, and table and counter semantics, checked against the formal architecture definition in the P4 spec. Then wire it into p4c in three places: frontend validation of program-vs-architecture conformance generated from the description instead of hardcoded rules; p4test able to validate any declared architecture without a custom `programStructure` subclass; and P4Testgen deriving test targets from the description. A good first milestone already has agreement in issue #4304: a minimal test architecture plus a p4test-like validation target. The format should be developed jointly with the P4 specification working group, since the goal is an ecosystem-wide reference, not just an internal p4c data structure.

**Expected outcomes**

- An architecture-description format, with a loader and validator landed in p4c.
- v1model and PNA migrated to the new mechanism.
- Generic architecture validation in the frontend, and at least one P4Testgen target derived from a description.
- A proposal document ready for the P4 specification working group.

**Resources**

- <https://github.com/p4lang/project-ideas/issues/4>
- <https://github.com/p4lang/p4c/issues/4295> and <https://github.com/p4lang/p4c/issues/4304>
- `p4include/`, `frontends/p4/checkControl.h`, `backends/common/programStructure.*`, `backends/p4tools/common/lib/arch_spec.h`

---
