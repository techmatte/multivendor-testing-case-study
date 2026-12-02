# Multi-Vendor Test Governance and Strategy

## 1. Objective and Governance Principles

### Objective

Establish a centralised, integrated test governance model across the five suppliers delivering the Life360 insurance platform. The model will ensure consistent testing standards, clear accountability, coordinated execution and transparent quality reporting, enabling the programme to achieve end-to-end testing confidence before entering UAT.

### Governance Principles

1. **Centralised governance:** One Programme Test Lead owns the integrated test strategy, governance and programme-level quality oversight.
2. **Supplier accountability:** Each supplier remains accountable for the quality, component testing and defect remediation of its own deliverables.
3. **End-to-end ownership:** The Central Test Team coordinates and executes integrated customer-journey testing across supplier boundaries.
4. **Evidence-based quality:** Test completion and readiness decisions are supported by execution evidence, defect status and coverage.
5. **Single defect control:** Cross-supplier defects remain visible and tracked centrally until resolution.
6. **Business-focused validation:** Testing prioritises complete customer journeys rather than isolated component pass rates.
7. **Transparent risk management:** Blocked tests, dependencies, untested scope and residual risks are reported explicitly.

## 2. Testing Ownership Model

A central programme Quality Engineering (QE) function will provide integrated test leadership and execution control, supported by dedicated test resources and supplier subject matter experts (SMEs).

| Testing Stage | Accountable | Responsible | Central Test Team's Role |
|---|---|---|---|
| Component testing | Individual supplier | Supplier QA team | Review supplier evidence and readiness |
| System Integration Testing (SIT) | Central Test Team | Central Test Team and suppliers | Plan, coordinate and control execution |
| End-to-End (E2E) testing | Central Test Team | Central Test Team, supported by supplier SMEs | Own integrated customer-journey execution |
| Component regression | Individual supplier | Supplier QA team | Review regression evidence |
| Integrated regression | Central Test Team | Central Test Team and suppliers | Coordinate cross-system regression |
| UAT | Business/Product | Business users, supported by Central Test Team | Prepare scenarios, support execution and track defects |

### Ownership Boundaries

- The Programme Test Lead owns the integrated test strategy, governance and programme-level quality oversight.
- The Central Test Team owns integrated SIT/E2E planning, execution coordination, evidence consolidation and reporting.
- Suppliers own component quality, component testing, technical investigation and remediation.
- Business/Product owns business acceptance and UAT sign-off.
- Suppliers submit component test evidence; the Central Test Team independently reviews it before SIT entry.

## 3. RACI Matrix

### 3.1 Roles

| Abbreviation | Role | Primary Responsibility |
|---|---|---|
| TL | Programme Test Lead | Overall test governance and quality oversight |
| CTT | Central Test Team | Integrated test planning, SIT/E2E execution and reporting |
| BW | BlueWave Digital | Web and mobile applications |
| OT | OrionTech | API gateway and process orchestration |
| CS | CoreSure | Policy administration, premiums and payments |
| VP | VerifyPlus | Identity verification, KYC and sanctions screening |
| DF | DocuFlow | Document generation and delivery |
| BP | Business/Product | Business requirements and acceptance |

### 3.2 RACI – Planning and Governance

| Activity | TL | CTT | Relevant Suppliers | BP |
|---|---|---|---|---|
| Overall test strategy | A | R | C | C |
| Integrated test plan | A | R | C | C |
| Governance and quality reporting | A | R | C | I |
| Test ownership and RACI definition | A | R | C | C |
| Entry and exit criteria | A | R | C | C |
| Supplier readiness assessment | A | R | R | I |
| Programme escalation management | A | R | C | I |

### 3.3 RACI – Testing and Execution

| Activity | TL | CTT | Relevant Suppliers | BP |
|---|---|---|---|---|
| Component test planning | I | C | A/R | C |
| Component test execution | I | C | A/R | I |
| Component test evidence submission | I | C | A/R | I |
| Component evidence review | A | R | C | I |
| SIT planning and coordination | A | R | C | C |
| SIT execution | C | A/R | R | I |
| E2E test planning | A | R | C | C |
| E2E test execution | C | A/R | R | C |
| Component regression | I | C | A/R | I |
| Integrated regression | C | A/R | R | C |
| UAT preparation and coordination | A | R | C | C |
| UAT execution | C | R | C | A |
| Business acceptance and UAT sign-off | C | C | I | A |

### 3.4 RACI – Environment, Defects and Readiness

| Activity | TL | CTT | Relevant Suppliers | BP |
|---|---|---|---|---|
| Environment readiness coordination | A | R | R | I |
| Supplier component environment availability | I | C | A/R | I |
| Test data coordination | A | R | R | C |
| Supplier deployment execution | I | C | A/R | I |
| Integrated deployment coordination | A | R | R | I |
| Integrated smoke testing | C | A/R | R | I |
| Defect triage and prioritisation | A | R | R | C |
| Technical root-cause investigation | I | C | R* | I |
| Technical defect remediation | I | C | A/R* | I |
| Cross-supplier defect tracking | A | R | R | I |
| UAT readiness recommendation | A/R | C | C | C |
| Final UAT entry decision | C | C | I | A** |

*For technical investigation, each relevant supplier is responsible for investigating its own component and interface. Once the root cause is established, the responsible supplier becomes accountable for remediation.*

**The Business/Product role represents the proposed UAT entry authority. The actual approval authority should be aligned with the programme's governance structure.*

### RACI Governance Rules

- Each activity must have one clearly identified Accountable role.
- Multiple suppliers can be Responsible when activities require joint execution.
- The Test Lead retains programme-level accountability without taking over supplier component ownership.
- The Central Test Team independently reviews supplier evidence and controls integrated test execution.
- Business/Product retains authority over business acceptance and UAT sign-off.
- Technical defect ownership must be established through evidence, not supplier assumptions.

## 4. Integrated Test Planning

### 4.1 Planning Approach

Maintain one programme-level integrated test plan organised around end-to-end customer journeys rather than separate supplier test plans.

Each journey must identify:

- Business scenario and associated requirements.
- Systems and suppliers involved.
- Interfaces and dependencies.
- Test data requirements.
- Environment and deployment prerequisites.
- Test cases and execution ownership.
- Expected results and evidence.
- Defects, blockers and current execution status.

### 4.2 Five Areas of Coordination

| Area | Integrated Plan Coverage |
|---|---|
| Environments | SIT availability, connectivity, access, certificates, configurations and supplier dependencies |
| Deployments | Deployment calendar, supplier release versions, deployment sequence and smoke testing |
| Interfaces | API contracts, request/response validation, integration dependencies and error handling |
| Test data | Customer profiles, identity data, policy data, payment details, data setup and reset strategy |
| Business journeys | Application, identity verification, payment, policy creation, document generation and delivery |

### 4.3 Illustrative Customer-Journey Mapping

| Customer Journey | Suppliers Involved | Key Validation |
|---|---|---|
| Online insurance application | BlueWave, OrionTech | Application submission and data transfer |
| Identity and KYC verification | BlueWave, OrionTech, VerifyPlus | Identity checks and verification response |
| Premium payment | BlueWave, OrionTech, CoreSure | Payment processing and status updates |
| Policy creation | BlueWave, OrionTech, CoreSure | Policy creation and correct status returned |
| Policy document delivery | BlueWave, OrionTech, CoreSure, DocuFlow | Document generation, availability and delivery |

The detailed interface sequence and supplier participation will be validated against the programme architecture and agreed interface contracts.

### 4.4 Integrated Planning Controls

The Central Test Team will maintain:

- Consolidated test scenario and execution inventory.
- Supplier and interface dependency matrix.
- Integrated environment and deployment calendar.
- Common test data preparation plan.
- Daily execution and blocker tracker.

## 5. Entry and Exit Criteria

Entry and exit criteria will be defined for each test phase to prevent incomplete or unstable deliverables from progressing into integrated testing.

### 5.1 Component Testing

| Entry Criteria | Exit Criteria |
|---|---|
| Requirements and acceptance criteria available | All planned component tests executed |
| Code/build deployed in supplier test environment | All critical and high-priority tests passed |
| Component test data prepared | No unresolved critical component defects |
| Test cases reviewed and approved | Defects documented with evidence |
| Dependencies and interfaces identified | Component test summary and execution evidence submitted |

### 5.2 System Integration Testing (SIT)

| Entry Criteria | Exit Criteria |
|---|---|
| Supplier component testing completed | Planned SIT scenarios executed |
| Component test evidence reviewed by CTT | Critical interfaces and integrations validated |
| Required supplier builds deployed | Critical and high-priority scenarios passed |
| APIs, connectivity, access and certificates validated | No unresolved critical integration defects |
| Test data and environment ready | Failed and blocked tests have documented actions and ownership |
| Interface contracts and dependencies available | SIT execution and defect summary approved |

### 5.3 End-to-End Testing

| Entry Criteria | Exit Criteria |
|---|---|
| SIT exit criteria met | All mandatory customer journeys executed |
| Participating supplier components available | Critical customer journeys passed |
| Cross-system interfaces validated | No unresolved critical E2E defects |
| End-to-end test data prepared | Business outcomes and downstream data validated |
| Required deployments and configurations confirmed | Regression impact assessed and outstanding risks documented |

### 5.4 Regression Testing

| Entry Criteria | Exit Criteria |
|---|---|
| Fixes and changes deployed | Impacted regression tests executed |
| Fix evidence provided by supplier | Critical impacted journeys passed |
| Impact analysis completed | No new critical regressions |
| Regression test suite identified | Failed tests and residual risks documented |

### 5.5 UAT Readiness

| Entry Criteria | Exit Criteria |
|---|---|
| SIT and mandatory E2E exit criteria met | Business UAT execution completed |
| Critical business journeys validated | UAT defects assessed and dispositioned |
| Environment and test data ready | Business acceptance criteria met |
| Supplier readiness evidence accepted | Business sign-off or documented outstanding risks |
| No unresolved critical defects affecting UAT scope | UAT outcome and residual risk formally recorded |

### 5.6 Exception Handling

A phase should not automatically pass because a planned execution percentage has been achieved.

- Critical defects affecting mandatory business journeys prevent normal phase exit.
- High-priority defects require impact assessment and explicit approval before progression.
- Medium- and low-priority defects may remain open with an agreed workaround or mitigation.
- Blocked or unexecuted scenarios must be reported as untested, with an owner and target resolution date.
- Any proposed exception requires documented business impact, mitigation, accountable owner and formal approval.
- Risk acceptance must come from the authorised business or programme governance authority.
- A waiver does not convert an untested scenario into a passed test.

The thresholds and criteria in this section are proposed governance controls for this case study, not existing contractual SLAs or programme standards.

## 6. Supplier Quality Gates

Formal quality gates will verify supplier readiness and prevent incomplete or unstable deliverables from progressing into the next testing phase.

| Gate | Checkpoint | Required Evidence |
|---|---|---|
| Gate 1 | Component testing completion | Supplier test execution report, pass/fail results, defect summary and coverage |
| Gate 2 | SIT entry readiness | Deployment confirmation, environment readiness, API/interface validation, test data and component evidence approval |
| Gate 3 | E2E completion | Critical customer journey results, integration evidence, regression results and outstanding defect assessment |
| Gate 4 | UAT entry readiness | SIT/E2E exit evidence, supplier readiness, environment stability, defect position and residual risk assessment |

### Quality Gate Status

| Status | Meaning | Required Action |
|---|---|---|
| Green | Mandatory criteria met and supporting evidence accepted | Proceed to the next phase |
| Amber | Limited exceptions exist with documented mitigation and authorised risk acceptance | Proceed only with formal approval |
| Red | Mandatory criteria not met or unacceptable critical risk remains | Do not proceed; corrective action required |

### Approval Model

1. Suppliers submit readiness evidence.
2. Central Test Team independently validates the evidence.
3. Test Lead reviews exceptions and provides the programme-level readiness recommendation.
4. Business/Product or the authorised programme governance body approves business-risk acceptance and UAT entry.

## 7. Governance Forums and Meeting Cadence

The governance model will provide structured oversight across suppliers while keeping meetings focused on decisions, actions and blocker resolution.

| Forum | Frequency | Participants | Purpose |
|---|---|---|---|
| Daily SIT/E2E Stand-up | Daily | Central Test Team, supplier test leads | Review execution, blockers, dependencies and planned activities |
| Daily Defect Triage | Daily | Test Lead, CTT, relevant supplier leads, Business as needed | Review new defects, ownership, severity, ageing and resolution |
| Supplier Delivery Review | Twice weekly | Test Lead, all supplier leads, CTT | Review supplier commitments, deployments, readiness and delivery risks |
| Programme Quality Review | Weekly | Test Lead, programme leadership, Business/Product, supplier leads | Review quality dashboard, RAG status, residual risks and decisions |
| UAT Readiness Review | At each readiness checkpoint | Test Lead, CTT, Business/Product, programme leadership | Review evidence and make UAT readiness recommendation |

### Governance Expectations

Each forum must have:

- Defined agenda and required participants.
- Consolidated status report shared in advance.
- Documented decisions and actions.
- Named action owners and due dates.
- Escalation of overdue or unresolved items.

Meetings should drive decisions and remove blockers rather than simply collect status updates. Routine reporting should be shared through the central dashboard before the meeting.

### Immediate Critical Escalation

Sev1 defects or critical customer-journey failures must be escalated immediately without waiting for scheduled defect triage.

1. Notify the Test Lead and affected supplier leads immediately.
2. Initiate a dedicated incident/defect bridge where necessary.
3. Assign investigation actions to all relevant suppliers in parallel.
4. Establish a central incident owner and regular progress updates.
5. Escalate missed commitments or unresolved blockers to programme leadership.
6. Document root cause, corrective action and closure evidence.

## 8. Escalation and Decision-Making

### 8.1 Escalation Hierarchy

| Level | Trigger | Escalation / Action |
|---|---|---|
| L1 – Operational | Test blockers, failed deployments and unresolved test issues | Supplier test lead and Central Test Team |
| L2 – Programme | Cross-supplier ownership disputes, missed commitments and ageing defects | Programme Test Lead and supplier delivery leads |
| L3 – Leadership | Critical-path impact, repeated SLA breaches and unresolved high-risk issues | Programme leadership and supplier senior management |
| Critical / Sev1 | Major customer-journey failure or critical business impact | Immediate escalation to Test Lead, relevant supplier leads and programme leadership; dedicated bridge |

### 8.2 Decision-Making Principles

- Decisions must be based on evidence rather than supplier assumptions.
- Customer impact takes precedence over supplier boundaries.
- The Test Lead drives investigation and resolution but does not make unsupported technical root-cause assumptions.
- Suppliers must provide time-bound investigation and remediation commitments.
- Risk acceptance and release exceptions must be approved by the authorised business/programme authority.
- All decisions, owners, due dates and residual risks must be recorded centrally.

### 8.3 Cross-Supplier Investigation Control

For unresolved cross-supplier defects:

- The Test Lead has authority to assign investigation actions and deadlines to all relevant suppliers before technical ownership is established.
- The Central Test Team maintains one programme-level defect record linked to the affected customer journey.
- Each supplier investigates its own component and interface in parallel.
- Technical ownership is established using logs, payloads, correlation IDs and other investigation evidence.
- Once root cause is confirmed, the responsible supplier owns technical remediation.
- The Central Test Team coordinates retesting and impact-based regression.
- Missed investigation or remediation commitments are escalated through the agreed hierarchy.

The absence of confirmed technical ownership must never prevent investigation progress or leave a customer-impacting defect without programme-level control.

