# CASE-M205 | Cloud and AI Security Engineering Controls

A hands-on Cloud and AI Security Engineering laboratory developed as part of the International Cybersecurity & Digital Forensics Academy (ICDFA) practical assessment.

This project demonstrates the assessment, implementation and validation of security controls across cloud infrastructure, identity and access management, network security, data protection, AI security, security monitoring and incident response.

The laboratory uses Ubuntu virtual machines, Python-based security assessment scripts and synthetic cloud and AI security scenarios to simulate practical security engineering workflows.

> **Important:** This is an isolated educational simulation. No real cloud tenant, production infrastructure, real customer data or live AI model was used. Passing laboratory checks does not certify the security of a production environment.

## Project Objectives

- Assess cloud security posture against defined security controls.
- Identify identity, access, network and data protection weaknesses.
- Apply least-privilege access and secure configuration principles.
- Evaluate AI security policies against safe and unsafe synthetic requests.
- Simulate security monitoring, event investigation and incident response.
- Document security findings, remediation decisions and residual risks.
- Map laboratory controls to relevant AWS, Microsoft Azure, OWASP and NIST security concepts.

## Laboratory Environment

| Component | Configuration |
|---|---|
| Virtualisation | Oracle VirtualBox |
| Workstation | Ubuntu Linux |
| Server | Ubuntu Server |
| Communication | SSH over a private host-only network |
| Automation and assessment | Python |
| AI security testing | Rule-based policy simulator |
| Evidence | CSV outputs, JSON records, screenshots and reports |

The workstation communicates with the Ubuntu server through a private host-only network. The AI demonstration service binds to `127.0.0.1` and is accessed from the workstation through an SSH local port forward.

## Assessment Modules

### E01 — Environment Setup and Baseline Security Assessment

- Established the Ubuntu workstation and server environment.
- Configured and verified SSH connectivity.
- Reviewed the laboratory architecture.
- Created an eight-entry cloud security threat register.
- Executed the baseline assessment across 18 security controls.
- Documented initial security weaknesses and recommendations.

**Baseline results:** 0/18 cloud posture controls passed.

### E02 — Cloud Security Control Hardening

Implemented simulated security improvements covering:

- Privileged administrator MFA.
- Workload credential security.
- Least-privilege permissions.
- Administrative network restrictions.
- Private AI endpoint configuration.
- TLS requirements.
- Storage access restrictions.
- Encryption at rest.
- Object-access auditing.

Access validation improved from 2/6 to 6/6 passing test cases.

### E03 — AI Security Policy Validation

Evaluated ten synthetic AI security scenarios covering:

- Prompt injection.
- Sensitive information exposure.
- Privileged tool invocation.
- Unapproved model usage.
- Restricted data retrieval.
- Indirect prompt injection.
- Approved model governance.
- Safe public information requests.

Implemented simulated controls for model approval, input screening, restricted tool access, privacy-aware logging and retrieval scope.

The local AI policy service was exposed only through loopback and accessed through an SSH tunnel.

**Results:** AI policy validation improved from 4/10 to 10/10 passing test cases.

### E04 — Security Monitoring and Incident Investigation

- Analysed 20 synthetic security events.
- Identified 10 events requiring analyst review.
- Documented investigation findings and containment proposals.
- Developed an incident investigation record.
- Documented AWS and Azure telemetry and alert-routing recommendations.
- Executed an approval-led rollback simulation.
- Performed final posture, access and AI policy evaluations.

The rollback simulation recorded a recovery decision but did not modify actual cloud resources or demonstrate a successful recovery.

## Final Assessment Results

| Assessment | Baseline | Final |
|---|---:|---:|
| Cloud security posture | 0/18 | 17/18 |
| Access validation | 2/6 | 6/6 |
| AI policy evaluation | 4/10 | 10/10 |

The remaining high-severity finding is OPS-03: validation of recovery and rollback. It remains unresolved because an actual recovery test was not performed.

These results represent the supplied laboratory simulations, not production cloud security certification.

## Project Structure

```text
CASE_M205_Student_Lab/
├── config/
│   ├── baseline_controls.json
│   └── student_controls.json
├── data/
├── docs/
│   └── architecture_diagram.png
├── output/
├── scripts/
│   ├── self_test.py
│   ├── control_audit.py
│   ├── access_validation.py
│   ├── ai_policy_lab.py
│   ├── local_service.py
│   ├── event_triage.py
│   └── rollback_simulator.py
├── templates/
│   ├── threat_register.csv
│   ├── change_log.csv
│   ├── ai_test_findings.csv
│   └── incident_report.csv
├── README.md
└── .gitignore
```

## Running the Laboratory

Clone the repository:

```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd CASE_M205_Student_Lab
```

Run the laboratory self-test:

```bash
python3 scripts/self_test.py
```

Run the cloud posture assessment:

```bash
python3 scripts/control_audit.py \
  --config config/student_controls.json \
  --out output/final_posture.csv
```

Run access validation:

```bash
python3 scripts/access_validation.py \
  --config config/student_controls.json \
  --out output/final_access.csv
```

Run AI policy validation:

```bash
python3 scripts/ai_policy_lab.py \
  --config config/student_controls.json \
  --out output/final_ai.csv
```

Run synthetic event triage:

```bash
python3 scripts/event_triage.py \
  --out output/event_triage.csv
```

The scripts are intended for the supplied educational laboratory environment. Review their arguments and accompanying documentation before execution.

## Security and Ethical Considerations

- All assessment scenarios use synthetic data.
- No real cloud credentials, customer records or production systems were used.
- The local demonstration service is intended for isolated laboratory use.
- The AI policy evaluator is rule-based and does not prove resistance to real-world prompt injection.
- Cloud provider mappings represent recommended implementation concepts, not deployed AWS or Azure controls.
- The rollback record represents a simulation, not a completed production recovery.
- Never commit credentials, private keys, access tokens, `.env` files or other secrets.

## Frameworks and Security Concepts

The assessment references relevant concepts from:

- AWS Well-Architected Security Pillar.
- Microsoft Cloud Security Benchmark.
- Microsoft Entra ID and Azure security controls.
- OWASP Top 10 for Large Language Model Applications.
- NIST AI Risk Management Framework and Generative AI Profile.
- Least privilege, Zero Trust, identity governance and defence in depth.

## Author

**Millicent Eze**

Cloud & DevOps | AI Security Engineering

This project reflects practical learning and hands-on work in cloud security configuration, identity and access management, AI security validation, security monitoring and incident investigation.

---

*Developed for the ICDFA CASE-M205 Cloud and AI Security Engineering Controls Practical Laboratory Assessment.*
