# P4 GSoC 2027 Ideas List

## Application process

Please check our [Contributor Guidance](/handbook/contributor_guidance.md) for detailed instructions.

## Potential mentors

⭐ = available as primary mentor

1. ⭐ Jose Gomez ([@gomezgaona](https://github.com/gomezgaona))
2. Samia Choueiri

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

**Category 1: P4 applications**
  - [Project 1.1: P4-QUIC on BMv2: an open reference pipeline for QUIC visibility](#project-1.1)


---

### <a name='project-1.1'></a> Project 1.1: P4-QUIC on BMv2: an open reference pipeline for QUIC visibility [⤴️](#index)

**Basic info**

![diffi-medium] ![size-m]

- Potential mentors
  - Primary: Jose Gomez
  - Support: Samia Choueiri
- Skills
  - Required: P4, Python, basic networking
  - Preferred: QUIC, BMv2, Mininet, PTF
- Discussion thread: (to be created)

**Project description**

QUIC runs over UDP and encrypts almost all of its transport information. It identifies each connection with a Connection ID (CID) chosen by the endpoints, instead of the IP/UDP five-tuple. A connection can change its IP address or port and keep the same identity, so a switch that tracks five-tuples loses the per-connection view that operators need for accounting, troubleshooting and security monitoring.

[P4-QUIC](https://github.com/gomezgaona/P4-QUIC) parses QUIC headers in the data plane and tracks connections at line rate on Tofino. It learns the length of each CID from the handshake, so it can count packets and bytes per connection without decrypting any traffic. The current implementation needs a Tofino switch, which most students and researchers do not have.

This project ports the parser and per-connection tracking to the v1model architecture on BMv2. The contributor will build a Mininet testbed with aioquic traffic and write PTF tests that check the pipeline against known QUIC traces. The contributor will also implement two versions of the program, one that reads a fixed-length CID and one that learns the correct length from the handshake, and compare how many flow entries each version produces. The figure below shows the planned topology, where S2 runs the P4 program and S1 emulates delay, loss and a rate limit.

<img width="700" alt="Mininet topology with senders h1 to h100, switches S1, S2 and S3, and receivers h101 to h200" src="assets/p4-quic-topology.png">

The result will be an open, reproducible reference pipeline that the community can use for teaching, testing and new research on encrypted transport visibility.

**Expected outcomes**

- A v1model P4-QUIC program that runs on BMv2.
- A Mininet topology and scripts that generate QUIC traffic.
- A PTF test suite that checks the pipeline against known QUIC traces.
- A comparison of fixed-length and learned-length CID tracking, measured against the real number of connections.
- Documentation that lets a new user build, run and extend the pipeline.

**Resources**

- [P4-QUIC](https://github.com/gomezgaona/P4-QUIC), the current Tofino implementation
- [BMv2](https://github.com/p4lang/behavioral-model) and [PTF](https://github.com/p4lang/ptf)
- [aioquic](https://github.com/aiortc/aioquic), a QUIC implementation in Python
- [RFC 8999](https://www.rfc-editor.org/rfc/rfc8999) (version-independent properties of QUIC) and [RFC 9000](https://www.rfc-editor.org/rfc/rfc9000) (QUIC transport)

---
