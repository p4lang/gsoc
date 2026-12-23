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

**Category 1: core P4 tooling**
  - [Project 1.1: Katran in P4: a real load balancer on p4c's eBPF back end](#project-1.1)


---

### <a name='project-1.1'></a> Project 1.1: Katran in P4: a real load balancer on p4c's eBPF back end [⤴️](#index)

**Basic info**

![diffi-medium] ![size-l]

- Potential mentors
  - Primary: (TBD)
  - Support: (TBD)
- Skills
  - Required: P4, C, Python
  - Preferred: eBPF, C++
- Discussion thread: [p4lang/p4c#4863](https://github.com/p4lang/p4c/issues/4863)

**Project description**

When I first ran Katran, a real load balancer, on p4c, no packet got through at all: 0 of 6 tests passed. I fixed the program and tested it with real packets until traffic actually flowed, and along the way I kept hitting compiler bugs that had nothing to do with my code. That is the work I want to keep doing. I want p4c to run real dataplane programs end to end, so the next person finds out from CI instead of from a network that quietly drops traffic.

**Expected outcomes**

- Connection tracking, so that when a server is added, the connections already open keep the server they started on and only new flows see the new server.
- Consistent hashing, so that when a server is removed almost only the flows that were on it move, instead of every connection being reshuffled.
- A differential test that sends the same packets through Katran's C implementation and the p4c version and compares the chosen server and the outer headers, with every mismatch either explained or fixed.
- The bugs this comparison exposes fixed upstream with regression tests, so the next person gets a failing test instead of traffic that silently disappears.
- A short guide to running real packet tests against the eBPF backend, so the setup does not have to be rediscovered from scratch.

**Resources**

- [Katran](https://github.com/facebookincubator/katran), the original load balancer in C
- [Dscano/P4-Katran](https://github.com/Dscano/P4-Katran), Davide Scano's P4 port
- [p4lang/p4c#6231](https://github.com/p4lang/p4c/pull/6231), the port as a p4c example with packet tests

---

