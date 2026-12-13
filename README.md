# Saptarshi Das

Computer science graduate from VIT Bhopal University researching systems security, verifiable telemetry, applied cryptography, and the reliability of autonomous systems.

## Education

**VIT Bhopal University** (2022–2026)  
B.Tech. in Computer Science and Engineering (Cybersecurity and Digital Forensics)  
Cumulative GPA: 8.51/10.00 | Degree conferred: October 2026

## Research Interests

Systems and network security; distributed systems and applied cryptography; verifiable security telemetry; isolation, runtime assurance, and emergent behavior of autonomous systems.

## Selected Research

Selected research projects and experimental prototypes are summarized below. Their underlying research code and supporting materials remain private or unpublished.

### Agent SOC — Verifiable Telemetry and Quorum Authorization (2026)
*Independent systems security project*

- Prototyped a loss-aware Linux log normalization pipeline targeting the Open Cybersecurity Schema Framework (OCSF), explicitly tracking unsupported records.
- Implemented SHA-256 Merkle inclusion proofs, hash-chained SQLite audit records, and independent Ed25519 multi-signature quorum verification for simulated response workflows.
- Examined checkpoint root inconsistencies caused by runtime UUIDs and timestamps across five paired replay cases, and documented gaps in privileged-action mediation.
- **Limitations:** Tested on isolated lab logs with no detection triggers fired during the evaluated runs. Runtime action execution uses single-signer authorization routed to a simulated containment worker rather than live infrastructure enforcement or end-to-end M-of-N verification; does not provide threshold cryptography, immutable storage, complete action mediation, or formal cryptographic proofs.

### Multi-Agent Reinforcement Learning and Dynamic Pricing (2026)
*Independent empirical investigation*

- Studied pricing behavior in a differentiated Bertrand duopoly using tabular Q-learning, multinomial logit demand, and numerically computed competitive and joint-profit benchmarks.
- Evaluated price responses to forced deviations across ten experimental seeds; 4 of 10 seeds met the specified response threshold, showing cross-seed variability.
- Compared memory-augmented and stateless agents; after fixing a discount-factor configuration error, the stateless baseline retained a mean normalized price markup of 0.1901 across five seeds, demonstrating the difficulty of attributing elevated prices to collusion.
- **Limitations:** Exploratory finite-horizon runs in symmetric two-player duopolies with discrete price grids and full observation of prior-period prices, without long-run policy convergence guarantees; results do not establish collusive intent or settled equilibrium behavior.

### Pi-Sniffer — Wireless Monitoring and Protocol Dissection (2025–2026)
*Undergraduate capstone work, four-member team | Supervisor: Dr. Ajay Kumar Phulre*

- Led a four-member team across research, implementation, and milestone coordination.
- Contributed to a Raspberry Pi Pico W MicroPython wireless scanner with an OLED display alongside a separate host-side offline 802.11 frame dissector using Python and Scapy.
- Benchmarked host-side replay of a 1,093-frame capture: median throughput of 1,283.4 frames/s across five runs and peak resident set size (RSS) of 80.79 MB.
- **Limitations:** Host packet dissection runs strictly on offline PCAP files rather than live monitor-mode sockets or a live Pico-to-host streaming link, and does not include machine-learning or Isolation Forest anomaly classification.

## Selected Technical Projects

### Offline Detection Rule-Change Validator (2026)
*Independent systems prototype*

- Built a Python CLI prototype to compare baseline and proposed detection rules against a bounded synthetic telemetry corpus using condition templates and SHA-256 input provenance checks.
- Designed the validator to abstain on unsupported rule syntax; recorded validation covers 11 passing unit tests and an isolated Linux VM demonstration.
- **Limitations:** Bounded offline evaluation over synthetic fixtures without live SIEM connectors or autonomous remediation.

### Organ Donation Records — Flask/Solidity Prototype (2025)
*Undergraduate course project*

- Contributed to an educational records application using Flask, local SHA-256 hash chaining, Fernet authenticated encryption, and a Solidity contract for event logging.
- Explored off-chain data protection and on-chain event recording.
- **Limitations:** Single-node local prototype without distributed consensus, persistent key-management custody, smart contract caller access control, or regulatory alignment guarantees.

## Technical Skills

| Area | Tools and Methods |
| :--- | :--- |
| **Programming** | Python, C/C++ (foundational), Bash, SQL, Git |
| **Security & Forensics** | Vulnerability assessment, ethical hacking, threat modeling, intrusion detection, detection-rule validation, security log analysis, network and mobile forensics (practical exposure), Metasploit, Autopsy |
| **Systems & Networking** | Linux, TCP/IP, IEEE 802.11, Scapy, Wireshark, Nmap, tcpdump, virtualized security labs |
| **Applied Cryptography** | Ed25519 signatures, multi-signature quorum verification, SHA-256, Merkle proofs, authenticated encryption |
| **Research & Analysis** | Tabular Q-learning, multi-agent simulation, numerical analysis, multi-seed evaluation, Pytest, performance profiling |

## Contact

- Email: ds.tech.advisory@gmail.com
