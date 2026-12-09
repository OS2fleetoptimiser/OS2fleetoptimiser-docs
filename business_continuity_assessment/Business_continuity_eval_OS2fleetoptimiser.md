# Business Continuity - OS2fleetoptimiser

_Documentation of what risks to business continuity a project exhibits and how that affects the readiness for a potential exit from the current supplier_

- **Solution**: OS2fleetoptimiser · **In-scope repositories**: <https://github.com/OS2fleetoptimiser/OS2fleetoptimiser-docs> and <https://github.com/OS2fleetoptimiser/OS2fleetoptimiser>
- **Prepared by**: Librelab ApS
- **Assessment prepared:** 2026-12-09.
- **Scope:** 60 risk entries across two supplier-exit scenarios (41 controlled transfer; 19 supplier failure). 17 Critical, 41 High, 2 Low.

## Exit-readiness assessment

| Post-exit capabilities                                                              | State                                                      | What risks are blocking?                                                                                                                                                                                                                                                                                        | Combined effort                |
| ----------------------------------------------------------------------------------- | ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| Can we keep developing the solution?                                                | Prerequisites must be in place and risks must be mitigated | Public source and documentation are referenced, but algorithm knowledge, tests, source completeness and skills are at risk. **CT:** R04, R06, R07, R10, R12, R20, R21, R27, R30, R31, R35, R39. **SF:** F02, F03, F05, F15.                                                                                     | CT: 88 days SF: 28 days extra  |
| Can we still build and release the solution?                                        | Prerequisites must be in place and risks must be mitigated | Public repository exists, but build parity, repeatable release process, dependency versions and test baselines are not assured. **CT:** R05, R06, R07, R10, R12, R13, R19, R20, R35, R38, R39. **SF:** F02, F05, F08.                                                                                           | CT: 96 days SF: 13 days extra  |
| Can the releases still be deployed to a production instance?                        | Prerequisites must be in place and risks must be mitigated | High-level setup documentation exists; environment configuration, deployment automation, account access and cutover/rollback are not assured. **CT:** R05, R06, R07, R09, R11, R13, R14, R15, R16, R17, R18, R19, R20, R23, R32, R35, R36, R38. **SF:** F02, F04, F05, F07, F08, F12, F16, F17, F18.            | CT: 135 days SF: 37 days extra |
| Can we still keep the source code and images secure?                                | Prerequisites must be in place and risks must be mitigated | Ownership, registry access, vulnerability scanning, security hardening and secret rotation are not demonstrated. **CT:** R05, R12, R13, R14, R15, R17, R19, R23, R25, R35. **SF:** F04, F05, F07, F08, F12.                                                                                                     | CT: 83 days SF: 23 days extra  |
| Can we ensure that we still keep the solution compliant with current governing law? | Prerequisites must be in place and risks must be mitigated | Data processing agreements, hosting sovereignty, code rights and access controls require verification. **CT:** R01, R08, R09, R14, R15, R17, R23, R29, R30, R35. **SF:** F04, F08, F12, F18, F19, F20.                                                                                                          | CT: 76 days SF: 42 days extra  |
| Can we maintain operations and recover service and data?                            | Prerequisites must be in place and risks must be mitigated | Backup/restore, recovery objectives, monitoring, data integrity, API access and recovery capability are not demonstrated. **CT:** R02, R05, R06, R09, R11, R14, R15, R16, R17, R18, R19, R20, R23, R25, R32, R33, R34, R35, R36, R38, R39. **SF:** F01, F02, F03, F04, F07, F08, F09, F12, F16, F17, F18.       | CT: 148 days SF: 60 days extra |
| Can we execute a controlled exit or emergency supplier takeover?                    | Prerequisites must be in place and risks must be mitigated | Contractual rights, alternative supplier, knowledge transfer, governance, budget, continuity policy and tested exit plan are not assured. **CT:** R01, R02, R03, R04, R05, R06, R17, R19, R20, R21, R22, R28, R30, R37, R40. **SF:** F01, F02, F03, F05, F06, F07, F08, F09, F10, F13, F15, F16, F19, F20, R21. | CT: 90 days SF 70 days extra   |
| Can we maintain customer support and stakeholder confidence?                        | Prerequisites must be in place and risks must be mitigated | Support communications, customer confidence, responsibilities and decision paths are at risk. **CT:** R17, R18, R24, R25, R26, R27, R28, R31. **SF:** F09, F13, F16.                                                                                                                                            | CT: 37 days SF: 18 days        |

**State**: ✅ yes · ⚠️ partly · ❌ no · ❓ unknown

**Combined effort**: sum of the effort on the issues blocking that capability (day ranges), counted once across rows. The combined effort in the ”Combined effort” column should not be summed up, as there are overlapping risks.

**Assessment basis:** CT = controlled transfer; SF = supplier failure.

**Overall exit readiness:** Not demonstrated. Validate the critical risks, ownership and access, independent build/deploy, data recovery, and compliance before relying on the assessment for handover approval.

Detailed description of each risk can be found in the spread sheet Risks_OS2fleetoptimiser.xlsx.

The row referenced in the Risk column is the row in the spread sheet.

**Top 5 prioritized risks**

| Risk Priority                                                             | Risks         | Risk Description                                                                                       |
| ------------------------------------------------------------------------- | ------------- | ------------------------------------------------------------------------------------------------------ |
| 1\. No Business Continuity Policy                                         | CT-R40/SF.21  | Establishes the governance and requirements for mitigating all other continuity risks.                 |
| 2\. Exit and handover provisions in the current contract are insufficient | CT-R01        | Negotiate a separate handover agreement with specific deliverables, timeline and price                 |
| 3\. Inadequate operational documentation                                  | CT-R05/SF-F02 | Prevents an independent supplier from taking over and operating the solution.                          |
| \*\*4. Key-person and algorithm knowledge dependency \*\*                 | CT-R04/SF-F03 | Essential business logic and specialist knowledge could be permanently lost.                           |
| \*\*5. Inability to restore data and operations \*\*                      | CT-R11        | Even with access to the source code, the service may be impossible to recover within defined timeline. |

## Risk matrix

| Risk                                                                                                                                                  | Likelihood | Impact | Risk rating          |
| ----------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------ | -------------------- |
| CT-R01 — Exit and handover provisions in the current contract are insufficient (row 2)                                                                | 3          | 5      | 🔴 **Critical** (15) |
| CT-R02 — The tender is delayed and the current contract expires before the handover (row 3)                                                           | 3          | 5      | 🔴 **Critical** (15) |
| CT-R03 — The current supplier does not cooperate in good faith or gives the handover low priority (row 4)                                             | 3          | 4      | 🟠 **High** (12)     |
| CT-R04 — Fleet analysis- and algorithm knowledge is concentrated in a few key people at the current supplier. (row 5)                                 | 4          | 5      | 🔴 **Critical** (20) |
| CT-R05 — Operational documentation is inadequate (row 6)                                                                                              | 5          | 4      | 🔴 **Critical** (20) |
| CT-R06 — The knowledge transfer period is too short (row 7)                                                                                           | 4          | 4      | 🔴 **Critical** (16) |
| CT-R07 — The production environment version differs from the code in the public repository and in the public documentation (row 8)                    | 4          | 4      | 🔴 **Critical** (16) |
| CT-R08 — Data processing agreements are not in place before data is moved (row 9)                                                                     | 3          | 5      | 🔴 **Critical** (15) |
| CT-R09 — Data migration fails or data is lost. Loss of data integrity. Data can not be trusted. (row 10)                                              | 3          | 5      | 🔴 **Critical** (15) |
| CT-R10 — Lack of automated tests leads to errors when changes are made (row 11)                                                                       | 4          | 4      | 🔴 **Critical** (16) |
| CT-R11 — Backup and restore procedures are not implemented at new supplier or Backups from old supplier can't be restored in new invironment (row 12) | 3          | 5      | 🔴 **Critical** (15) |
| CT-R12 — Outdated dependencies and technical debt (row 13)                                                                                            | 4          | 3      | 🟠 **High** (12)     |
| CT-R13 — No CI/CD pipelines or CI/CD and release process failures. Manual deployments. (row 14)                                                       | 4          | 3      | 🟠 **High** (12)     |
| CT-R14 — The Keycloak setup and role model documentation is inadequate (row 15)                                                                       | 3          | 4      | 🟠 **High** (12)     |
| CT-R15 — Secrets and keys for API's or other services remain with the old supplier (row 16)                                                           | 3          | 4      | 🟠 **High** (12)     |
| CT-R16 — Access to the fleet management systems' APIs is cut off (row 17)                                                                             | 3          | 4      | 🟠 **High** (12)     |
| CT-R17 — Unclear operational responsibility during the transition period (row 18)                                                                     | 3          | 4      | 🟠 **High** (12)     |
| CT-R18 — Downtime at cutover is longer than planned (row 19)                                                                                          | 3          | 4      | 🟠 **High** (12)     |
| CT-R19 — Domains, certificates, repositories and accounts are owned by the current supplier (row 20)                                                  | 3          | 4      | 🟠 **High** (12)     |
| CT-R20 — The new supplier underestimates the complexity or lacks competencies (row 21)                                                                | 3          | 4      | 🟠 **High** (12)     |
| CT-R21 — The new supplier's team is too small, so key-person dependency is repeated (row 22)                                                          | 3          | 4      | 🟠 **High** (12)     |
| CT-R22 — The handover costs more than budgeted (row 23)                                                                                               | 3          | 4      | 🟠 **High** (12)     |
| CT-R23 — The backend API is exposed without authentication in the new environment (row 24)                                                            | 2          | 5      | 🟠 **High** (10)     |
| CT-R24 — Customers lose confidence and leave the partnership (row 25)                                                                                 | 2          | 5      | 🟠 **High** (10)     |
| CT-R25 — Lack of monitoring and logging (row 26)                                                                                                      | 3          | 3      | 🟠 **High** (9)      |
| CT-R26 — Users and super users are informed too late or inadequately. Support processes and user communication breaks down (row 27)                   | 3          | 3      | 🟠 **High** (9)      |
| CT-R27 — Open defects, technical debt and Incident history are not handed over (row 28)                                                               | 3          | 3      | 🟠 **High** (9)      |
| CT-R28 — Unclear decision paths between OS2, customers and suppliers (row 29)                                                                         | 3          | 3      | 🟠 **High** (9)      |
| CT-R29 — New hosting does not meet data location and sovereignty requirements (row 30)                                                                | 2          | 4      | 🟠 **High** (8)      |
| CT-R30 — Unclear rights to code and components (row 31)                                                                                               | 2          | 4      | 🟠 **High** (8)      |
| CT-R31 — Further development stalls during the handover (row 32)                                                                                      | 4          | 2      | 🟠 **High** (8)      |
| CT-R32 — The new environment has insufficient capacity. Undocumtede node sizes for workloads at old supplier. (row 33)                                | 2          | 3      | 🟢 **Low** (6)       |
| CT-R33 — Recovery Point Objective (RPO) and Recovery Time Objective (RTO) are not agreed and tested (row 34)                                          | 2          | 3      | 🟢 **Low** (6)       |
| CT-R34 — Inability to reprocess and reconcile data (row 35)                                                                                           | 3          | 3      | 🟠 **High** (9)      |
| CT-R35 — Insufficient regression, integration and security testing (row 36)                                                                           | 3          | 3      | 🟠 **High** (9)      |
| CT-R36 — Cutover fails and rollback cannot be performed (row 37)                                                                                      | 3          | 3      | 🟠 **High** (9)      |
| CT-R37 — Handover is approved despite significant open risks (row 38)                                                                                 | 2          | 5      | 🟠 **High** (10)     |
| CT-R38 — Lack of parallel validation and baseline (row 39)                                                                                            | 3          | 3      | 🟠 **High** (9)      |
| CT-R39 — No approved reference calculations or test datasets (row 40)                                                                                 | 3          | 4      | 🟠 **High** (12)     |
| CT-R40 — No Business Continuity Policy (row 41)                                                                                                       | 4          | 4      | 🔴 **Critical** (16) |
| SF-F01 — No other supplier can take over quickly (row 2)                                                                                              | 4          | 4      | 🔴 **Critical** (16) |
| SF-F02 — The documentation is not good enough for a third party to take over the solution by it self (row 3)                                          | 4          | 4      | 🔴 **Critical** (16) |
| SF-F03 — The supplier loses the key staff who know the solution (row 4)                                                                               | 3          | 5      | 🔴 **Critical** (15) |
| SF-F04 — A cyberattack or ransomware leaves the supplier unable to operate (row 5)                                                                    | 3          | 5      | 🔴 **Critical** (15) |
| SF-F05 — OS2 has no access to source code, build pipeline or container images (row 6)                                                                 | 3          | 5      | 🔴 **Critical** (15) |
| SF-F06 — The supplier is acquired or changes strategy and terminates the agreement (row 7)                                                            | 3          | 4      | 🟠 **High** (12)     |
| SF-F07 — Domain, DNS, certificates and cloud accounts are registered to the supplier (row 8)                                                          | 3          | 4      | 🟠 **High** (12)     |
| SF-F08 — Passwords, keys and secrets are known only to the supplier (row 9)                                                                           | 3          | 4      | 🟠 **High** (12)     |
| SF-F09 — There is no tested exit and continuity plan (BCP) (row 10)                                                                                   | 3          | 4      | 🟠 **High** (12)     |
| SF-F10 — There is no budget for an emergency takeover (row 11)                                                                                        | 3          | 4      | 🟠 **High** (12)     |
| SF-F12 — Login and roles cannot be recreated (row 12)                                                                                                 | 3          | 4      | 🟠 **High** (12)     |
| SF-F13 — The supplier's performance declines gradually and failure is detected too late (row 13)                                                      | 3          | 4      | 🟠 **High** (12)     |
| SF-F15 — OS2 depends structurally on a single supplier (row 14)                                                                                       | 4          | 3      | 🟠 **High** (12)     |
| SF-F16 — The supplier goes bankrupt or ceases trading without notice (row 15)                                                                         | 2          | 5      | 🟠 **High** (10)     |
| SF-F17 — The hosting subcontractor or data centre fails (row 16)                                                                                      | 2          | 5      | 🟠 **High** (10)     |
| SF-F18 — Production data is inaccessible or withheld (row 17)                                                                                         | 2          | 5      | 🟠 **High** (10)     |
| SF-F19 — A legal dispute about termination delays the takeover (row 18)                                                                               | 3          | 3      | 🟠 **High** (9)      |
| SF-F20 — Procurement rules prevent a fast contract with a new supplier (row 19)                                                                       | 3          | 3      | 🟠 **High** (9)      |
| SF-R21 — No Business Continuity Policy (row 20)                                                                                                       | 4          | 4      | 🔴 **Critical** (16) |

**Traceability:** CT IDs refer to the worksheet ( Risks_OS2fleetoptimiser.xlsx) Controlled transfer; SF IDs refer to Supplier failure

Risk assessment criteria established per ISO/IEEC 27001:2022, 6.1.2; scales and rating bands defined below. Each risk rating maps to one label in the issue tracker: `risk:critical`, `risk:high`, `risk:low`.

**Likelihood**: chance of occurrence within 12 months of the supplier exiting: 5 almost certain · 4 likely · 3 possible · 2 unlikely · 1 rare

**Impact**: consequence for the solution if it occurs: 5 severe, a capability is lost · 4 major, we can't do something important · 3 moderate, slows us down · 2 minor, extra work · 1 negligible

**Risk rating**: likelihood × impact on a 1-5 scale, giving 1-25.

🔴 **Critical** (15-25): act before handover · 🟠 **High** (8-14): plan and schedule · 🟢 **Low** (1-7): accept for now
