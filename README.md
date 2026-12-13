# Saptarshi Das

B.Tech. in Computer Science and Engineering (Cybersecurity and Digital Forensics), VIT Bhopal University (2022–2026; Degree conferred: October 2026)  
Contact: ds.tech.advisory@gmail.com

Investigating host security telemetry integrity, cryptographic audit provenance, empirical multi-agent reinforcement learning dynamics, and deterministic detection rule validation.

## Research Interests

Systems and network security; distributed systems and applied cryptography; verifiable security telemetry; isolation, runtime assurance, and emergent behavior of autonomous systems.

## Selected Research and Technical Work

Research codebases and independent prototypes listed below remain private or unpublished. Links to unreconciled public repositories are omitted.

### 1. Agent SOC — Verifiable Telemetry and Quorum Authorization (2026)
*Independent systems security project (Private / unpublished)*

- Prototyped a loss-aware Linux log normalization pipeline targeting the Open Cybersecurity Schema Framework (OCSF), with explicit tracking of unsupported records.
- Developed SHA-256 Merkle inclusion proofs, hash-chained SQLite audit records, and Ed25519 multi-signature quorum verification for simulated response workflows.
- Investigated checkpoint root inconsistencies associated with runtime UUIDs and timestamps across five experimental cases paired in replays, and identified limitations in privileged-action mediation.
- **Limitations:** Evaluated on isolated lab logs with zero live detection triggers on the evaluated runs. Runtime action execution invokes single-signer authorization routed to a simulated containment worker rather than live infrastructure actions or end-to-end M-of-N enforcement; does not provide threshold cryptography, immutable storage, complete action mediation, or formal cryptographic proofs.

### 2. Multi-Agent Reinforcement Learning and Dynamic Pricing (2026)
*Independent empirical investigation (Unpublished)*

- Investigated strategic behavior in a differentiated Bertrand duopoly using tabular Q-learning, multinomial logit demand, and numerically computed competitive and joint-profit benchmarks.
- Examined price responses to forced deviations across ten experimental seeds; four met the specified response threshold, indicating variability across runs.
- Compared memory-augmented and stateless configurations. After correcting a discount-factor configuration error, the stateless baseline retained a mean normalized price markup of 0.1901 across five seeds, highlighting the difficulty of attributing elevated prices to collusion.
- **Limitations:** Exploratory finite-horizon simulations in symmetric two-player duopolies with discrete price grids and full observation of prior-period prices, without equilibrium convergence-freeze guarantees; results do not establish collusive intent or settled equilibrium reproduction.

### 3. Pi-Sniffer — Wireless Monitoring and Protocol Dissection (2025–2026)
*Undergraduate capstone work, four-member team; Supervisor: Dr. Ajay Kumar Phulre (Private / unpublished)*

- Led a four-member team and contributed to research, coding, and technical coordination across project milestones.
- Contributed to a Raspberry Pi Pico W wireless scanner using MicroPython and an OLED display, alongside host-side offline 802.11 frame dissection with Python and Scapy.
- Benchmarked host-side replay of a 1,093-frame capture: median throughput of 1,283.4 frames/s across five runs and peak resident set size (RSS) of 80.79 MB.
- **Limitations:** Host packet dissection operates on offline PCAP captures rather than live monitor-mode sockets or a live Pico-to-host streaming link, and does not implement machine-learning or Isolation Forest anomaly classification.

### 4. Offline Detection Rule-Change Validator (2026)
*Independent systems prototype (Private / unpublished)*

- Prototyped a Python command-line validator to compare baseline and proposed detection rules against a bounded telemetry corpus using condition templates and SHA-256 input provenance checks.
- Designed the validator to abstain on unsupported rule syntax. Recorded validation includes 11 passing unit tests and a demonstration in an isolated Linux VM.
- **Limitations:** Bounded offline evaluation over synthetic fixtures without live SIEM connectors or autonomous remediation.

### 5. Organ Donation Records — Flask/Solidity Prototype (2025)
*Undergraduate course project*

- Contributed to an educational records application using Flask, local SHA-256 hash chaining, Fernet authenticated encryption, and a Solidity contract for event logging.
- Explored off-chain data protection and on-chain event recording.
- **Limitations:** Single-node local prototype without distributed consensus, persistent KMS key custody, public contract caller access control, or regulatory alignment guarantees.

## Technical Skills

| Area | Tools and Methods |
| :--- | :--- |
| **Programming** | Python, C/C++ (foundational), Bash, SQL, Git |
| **Security & Forensics** | Vulnerability assessment, ethical hacking, threat modeling, intrusion detection, detection-rule validation, security log analysis, network and mobile forensics (practical exposure), Metasploit, Autopsy |
| **Systems & Networking** | Linux, TCP/IP, IEEE 802.11, Scapy, Wireshark, Nmap, tcpdump, virtualized security labs |
| **Applied Cryptography** | Ed25519 signatures, multi-signature quorum verification, SHA-256, Merkle proofs, authenticated encryption |
| **Research & Analysis** | Tabular Q-learning, multi-agent simulation, numerical analysis, multi-seed evaluation, Pytest, performance profiling |
