![CyberRed Module 01](assets/module-01-banner.svg)

# Module 01 — Ethical Hacking and Offensive Security Fundamentals

**Status:** Training plan — not yet qualified.  
**Platform:** CyberForge isolated cyber range.  
**Alignment:** CEH v13 concepts; independent, original training.

## Mission
Develop the judgment and repeatable methodology necessary to conduct an authorized security assessment, explain risk and produce verifiable evidence. Principles first. Tools second.

## Learning objectives
- Explain confidentiality, integrity, availability, threats, vulnerabilities, exposure, risk and controls.
- Distinguish ethical assessment from unauthorized activity; explain threat actors, attack surfaces and defensive responsibilities.
- Explain passive versus active assessment, test planning, evidence handling and reporting.
- Establish scope, rules of engagement, stop conditions and recovery requirements.
- Relate offensive findings to CyberBlue telemetry and defensive controls; evaluate AI-generated suggestions rather than treating them as evidence.

## Authorization and scope
Use only explicitly authorized, isolated lab assets and synthetic identities. Exclude the management network, public targets and existing protected SOC systems. Define permitted methods, time window, exclusions, emergency stop and evidence handling before testing. No destructive tests, real malware, or live credentials in this foundation exercise.

![Assessment lifecycle](assets/assessment-lifecycle.svg)

## Principles and methodology
AUTHORIZE → PLAN → EXECUTE → VALIDATE → REPORT → RESET → QUALIFY.

| Stage | Required outcome |
|---|---|
| Authorize | Written scope and rules of engagement |
| Plan | Asset inventory, risk hypothesis and expected observations |
| Execute | Benign, approved validation only |
| Validate | Compare expected versus observed evidence; record uncertainty |
| Report | Findings, impact, recommendations and limitations |
| Reset | Restore the designated disposable lab baseline and verify |
| Qualify | Independently repeat an assessment and explain decisions |

## Lab prerequisites
Existing authorized training workstation and designated disposable target, isolated networking, recoverable baseline and evidence storage. Confirm connectivity boundaries before testing. Planned domain controller, corporate workstation and Parrot OS are optional future capabilities; they are not required or claimed deployed.

## Practical exercises
1. Draft a rules-of-engagement document for a fictional organization. Identify in-scope assets, exclusions, permitted methods and stop conditions.
2. Map the approved lab trust boundaries from sanitized architecture notes. Identify where accidental scope violations could occur.
3. Select a benign connectivity or configuration verification on an explicitly approved disposable target. Predict the result and document the observation, distinguishing evidence from assumption.
4. Compare the observation against available defensive logs, or document a telemetry gap when visibility is unavailable.
5. Produce a finding with affected asset alias, evidence, impact, remediation and retest criteria. Verify baseline recovery.

## Knowledge gate
Explain the difference between threat, vulnerability and risk; why authorization precedes tool use; when testing must stop; why a failed test is not necessarily a security finding; and how evidence supports a conclusion.

## Independent qualification
Given a new fictional scope and a disposable authorized lab asset, independently produce a test plan, verify scope, perform a benign approved check, validate evidence, explain defensive implications, report the result and verify recovery. No guided walkthrough. Pass only when every criterion is demonstrated; record failures and retest.

## Portfolio evidence checklist
- [ ] Sanitized scope and rules of engagement
- [ ] Lab architecture and approved asset inventory
- [ ] Test plan, expected and observed results
- [ ] Redacted evidence and defensive correlation
- [ ] Findings and remediation recommendations
- [ ] Recovery validation and independent qualification record

## CyberBlue correlation
Use the [CyberBlue](https://github.com/AnthonyKSec/CyberBlue) defensive track to compare expected and observed telemetry. CyberPurple will extend this into repeatable control validation. Keep credentials, private addresses, personal data and proprietary course material out of public evidence.
