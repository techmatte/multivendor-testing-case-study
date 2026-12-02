# Multi-Vendor Test Governance and Strategy

## 1. Objective and Governance Principles

### Objective

Establish clear ownership and control of testing across the five suppliers delivering the Life360 insurance platform. The focus is to bring supplier testing activities together, coordinate end-to-end validation of critical customer journeys, resolve issues spanning multiple suppliers and provide a consolidated view of overall test progress and quality.

The objective is to ensure that UAT readiness is based on actual test results, defect status and known risks rather than individual supplier completion claims.

### Governance Principles

1. **Single point of programme accountability:** The Programme Test Lead is accountable for the integrated test strategy, governance, overall quality oversight and readiness recommendation.

2. **Supplier ownership of deliverables:** Each supplier remains responsible for testing the quality of its own components, providing supporting evidence and resolving defects attributable to its deliverables.

3. **Integrated testing across suppliers:** The Central Test Team coordinates SIT and end-to-end testing across supplier boundaries, with suppliers providing the required technical support and participating in investigation and resolution.

4. **Decisions backed by evidence:** Test completion and readiness are assessed using execution results, requirement and journey coverage, defect status and supporting evidence. Supplier-reported completion alone is not sufficient.

5. **Centralised defect management:** All defects are tracked through a common process. Issues involving multiple suppliers remain visible at programme level until ownership is established and the fix is verified.

6. **Focus on customer journeys:** Testing prioritises complete business journeys, such as application submission, KYC, premium payment, policy creation and document delivery, rather than relying only on individual component pass rates.

7. **Visibility of risks and untested scope:** Blocked and unexecuted tests, environment constraints, dependencies and unresolved defects are reported explicitly. Any residual risk or exception must be assessed and accepted by the appropriate authority before proceeding.

## 2. Testing Ownership Model

This model will provide integrated test governance and oversight across all five suppliers. The model brings together the Central Test Team and supplier testing teams to coordinate execution, validate quality and maintain accountability across the complete customer journey.

| Testing Stage | Accountable | Responsible | Central Test Team's Role |
|---|---|---|---|
| Component testing | Individual supplier | Supplier QA team | Review component test results, coverage, automation evidence and completion status |
| System Integration Testing (SIT) | Programme Test Lead | Central Test Team and relevant suppliers | Plan and coordinate integrated execution, including automated integration checks, track progress and validate results |
| End-to-End (E2E) testing | Programme Test Lead | Central Test Team and supplier SMEs | Coordinate and validate complete customer-journey execution, including automated E2E scenarios where appropriate |
| Component regression | Individual supplier | Supplier QA team | Review regression scope, automation coverage and execution evidence |
| Integrated regression | Programme Test Lead | Central Test Team and relevant suppliers | Define impacted journey coverage, coordinate manual and automated regression execution and consolidate results |
| UAT | Business / Product | Business users | Support scenario preparation, execution coordination, defect tracking and reporting, including automation support where appropriate |

### Ownership Boundaries

- **Programme Test Lead:** Owns the integrated test strategy, governance, overall quality oversight, supplier accountability and programme-level readiness recommendation.
- **Central Test Team:** Owns integrated test planning, SIT/E2E execution, test progress tracking, evidence consolidation and quality reporting.
- **Supplier Test Leads:** Remain accountable for component quality, component testing, technical investigation, defect remediation and supporting test evidence.
- **Business / Product:** Owns business acceptance criteria, UAT execution and final business acceptance.
- **Programme Management:** Supports delivery coordination, cross-supplier dependency resolution and escalation of programme-level risks.
- **Test Automation:** The Central Test Team defines the integrated automation approach and coordinates automation across critical customer journeys. Suppliers remain responsible for developing, maintaining and executing automation for their respective components and interfaces. Automation results are consolidated as part of overall test reporting.

### Testing Accountability

- Suppliers must complete component testing and provide evidence of execution, coverage and defect status before their components are considered ready for integration testing.
- The Central Test Team reviews supplier evidence and validates readiness against agreed entry criteria before SIT commencement.
- During SIT and E2E, suppliers remain responsible for investigating and fixing defects within their components, while the Programme Test Lead retains overall accountability for integrated test progress and quality.
- UAT entry readiness is assessed by the Programme Test Lead based on test results, outstanding defects, coverage and residual risks. Business / Product provides the business acceptance decision through the agreed programme governance.


## 3. Integrated Test Planning

### 3.1 Planning Approach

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

### 3.2 Areas of Coordination

| Area | Integrated Plan Coverage |
|---|---|
| Environments | SIT availability, connectivity, access, certificates, configurations and supplier dependencies |
| Deployments | Deployment calendar, supplier release versions, deployment sequence, release dependencies, compatibility and smoke testing |
| Interfaces | API contracts, request/response validation, integration dependencies and error handling |
| Test data | Customer profiles, identity data, policy data, payment details, data setup and reset strategy |
| Business journeys | Application, identity verification, payment, policy creation, document generation, servicing and claims initiation |
| Test automation | Automation scope across critical journeys, ownership, execution schedule, CI/CD dependencies, test data requirements and reporting of results |

### 3.3 Illustrative Customer-Journey Mapping

| Customer Journey | Suppliers Involved | Key Validation |
|---|---|---|
| Online insurance application | BlueWave, OrionTech | Application submission and data transfer |
| Identity and KYC verification | BlueWave, OrionTech, VerifyPlus | Identity checks, compliance screening and verification response |
| Premium payment | BlueWave, OrionTech, CoreSure | Payment processing and status updates |
| Policy creation | BlueWave, OrionTech, CoreSure | Policy creation and correct status returned |
| Policy document delivery | BlueWave, OrionTech, CoreSure, DocuFlow | Document generation, availability and delivery |
| Policy servicing | BlueWave, OrionTech, CoreSure | Policy details retrieval, updates and servicing transactions |
| Claims initiation | BlueWave, OrionTech, CoreSure | Claims submission, acknowledgement and correct downstream status |

The integrated plan will consider both web and mobile channels for applicable customer journeys. The detailed interface sequence and supplier participation will be validated against the programme architecture and agreed interface contracts.

### 3.4 Integrated Planning Controls

The Central Test Team will maintain:

- Consolidated test scenario and execution inventory.
- Supplier and interface dependency matrix.
- Integrated environment and deployment calendar.
- Supplier deployment dependency and release compatibility tracker.
- Common test data preparation plan.
- Daily execution and blocker tracker.
- Integrated automation execution plan covering automated smoke tests, API/integration checks and critical customer-journey regression, with clear ownership and execution dependencies.

## 4. Entry and Exit Criteria

Entry and exit criteria will be defined for each test phase to prevent incomplete or unstable deliverables from progressing into integrated testing.

### 4.1 Component Testing

| Entry Criteria | Exit Criteria |
|---|---|
| Requirements and acceptance criteria available | All planned component tests executed |
| Code/build deployed in supplier test environment | All critical and high-priority tests passed |
| Component test data prepared | No unresolved critical component defects |
| Test cases reviewed and approved | Defects documented with evidence |
| Dependencies and interfaces identified | Component test summary and execution evidence submitted, with results mapped to agreed requirements and acceptance criteria |

### 4.2 System Integration Testing (SIT)

| Entry Criteria | Exit Criteria |
|---|---|
| Supplier component testing completed | Planned SIT scenarios executed |
| Component test evidence reviewed by CTT | Critical interfaces and integrations validated |
| Required supplier builds deployed | All critical and high-priority test scenarios passed, except for formally approved deviations with documented impact and mitigation|
| APIs, connectivity, access and certificates validated | No unresolved critical integration defects |
| Test data and environment ready | Failed and blocked tests have documented actions and ownership |
| Interface contracts and dependencies available | SIT execution and defect summary approved |

### 4.3 End-to-End Testing

| Entry Criteria | Exit Criteria |
|---|---|
| SIT exit criteria met | All mandatory customer journeys executed |
| Participating supplier components available | Critical customer journeys passed |
| Cross-system interfaces validated | No unresolved critical E2E defects |
| End-to-end test data prepared | Business outcomes and downstream processing validated, including policy creation and document availability where applicable |
| Required deployments and configurations confirmed | Regression impact assessed and outstanding risks documented |

### 4.4 Regression Testing

| Entry Criteria | Exit Criteria |
|---|---|
| Fixes and changes deployed | Impacted regression tests executed |
| Fix evidence provided by supplier | Critical impacted journeys passed |
| Impact analysis completed | No new critical regressions |
| Regression test suite identified | Failed tests and residual risks documented |

### 4.5 UAT Readiness

| UAT Entry Criteria | UAT Completion Criteria |
|---|---|
| SIT and mandatory E2E exit criteria met | Business UAT execution completed |
| Critical business journeys validated | UAT defects assessed and dispositioned |
| Environment and test data ready | Business acceptance criteria met |
| Supplier readiness evidence accepted | Business sign-off or documented outstanding risks |
| No unresolved critical defects affecting UAT scope | UAT outcome and residual risk formally recorded |

### 4.6 Exception Handling

A phase should not automatically pass because a planned execution percentage has been achieved.

- Critical defects affecting mandatory business journeys prevent normal phase exit.
- High-priority defects require impact assessment and explicit approval from the authorised business/programme authority before progression.
- Medium- and low-priority defects may remain open with an agreed workaround or mitigation, documented owner and target resolution date.
- Blocked or unexecuted scenarios must be reported as untested, with an owner and target resolution date.
- Any proposed exception requires documented business impact, mitigation, accountable owner and formal approval.
- Risk acceptance must come from the authorised business or programme governance authority.
- A waiver does not convert an untested scenario into a passed test.

The thresholds and criteria in this section are proposed governance controls for this case study, not existing contractual SLAs or programme standards.

## 5. Supplier Quality Gates

Formal quality gates will verify supplier readiness and prevent incomplete or unstable deliverables from progressing into the next testing phase. The Central Test Team will independently review supplier evidence, while the Programme Test Lead provides the overall quality assessment and readiness recommendation.

| Gate | Checkpoint | Required Evidence |
|---|---|---|
| Gate 1 | Component testing completion | Supplier test execution report, pass/fail results, requirement coverage and outstanding defect summary |
| Gate 2 | SIT entry readiness | Deployment confirmation, environment readiness, API/interface validation, test data readiness and component testing evidence |
| Gate 3 | E2E completion | Critical customer-journey execution results, integration evidence, regression results and outstanding defect assessment |
| Gate 4 | UAT entry readiness | SIT/E2E exit evidence, consolidated supplier readiness, environment stability, defect position and residual risk assessment |

### Quality Gate Status

| Status | Meaning | Required Action |
|---|---|---|
| Green | Mandatory criteria met and supporting evidence accepted | Proceed to the next phase |
| Amber | Limited exceptions exist with documented mitigation and authorised risk acceptance | Proceed only after formal approval by the authorised authority |
| Red | Mandatory criteria not met or unacceptable critical risk remains | Do not proceed; corrective action required |

### Approval Model

1. Suppliers submit readiness evidence for the relevant quality gate.
2. The Central Test Team independently reviews and validates the evidence against agreed criteria.
3. The Programme Test Lead reviews the results, outstanding issues and exceptions, and provides the programme-level readiness recommendation.
4. Business/Product confirms that the UAT scope and business acceptance criteria are agreed. The authorised programme governance authority approves residual-risk exceptions and the decision to proceed to UAT.

Each gate decision must be recorded with the outcome, supporting evidence, outstanding exceptions, action owners, target dates and approval authority.

## 6. Governance Forums and Meeting Cadence

The governance model will provide structured oversight across suppliers while keeping meetings focused on decisions, actions and blocker resolution.

| Forum | Frequency | Participants | Purpose |
|---|---|---|---|
| Daily SIT/E2E Stand-up | Daily | Central Test Team, supplier test leads | Review test execution, environment availability, deployment dependencies, blockers and planned activities |
| Daily Defect Triage | Daily | Test Lead, CTT, relevant supplier leads, Business as needed | Review new defects, severity, ownership, investigation progress, ageing and resolution commitments |
| Supplier Delivery Review | Twice weekly | Test Lead, all supplier leads, CTT | Review supplier commitments, deployment plans, delivery dependencies, readiness and missed commitments |
| Programme Quality Review | Weekly | Test Lead, programme leadership, Business/Product, supplier leads | Review quality dashboard, RAG status, residual risks, key dependencies and decisions required |
| UAT Readiness Review | At each readiness checkpoint | Test Lead, CTT, Business/Product, programme leadership | Review readiness evidence, outstanding defects, untested scope and the UAT readiness recommendation |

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

## 7. Escalation and Decision-Making

### 7.1 Escalation Hierarchy

| Level | Trigger | Escalation / Action |
|---|---|---|
| L1 – Operational | Test blockers, failed deployments and unresolved test issues | Supplier Test Lead and Central Test Team to investigate and resolve |
| L2 – Programme | Cross-supplier ownership disputes, missed commitments and ageing defects | Programme Test Lead and supplier delivery leads to drive resolution |
| L3 – Leadership | Critical-path impact, repeated missed commitments and unresolved high-risk issues | Programme leadership and supplier senior management to agree corrective action and recovery plans |

**Immediate Critical Escalation:** Sev1 defects or major customer-journey failures must be escalated immediately to the Programme Test Lead, relevant supplier leads and programme leadership, without waiting for the normal escalation cycle. A dedicated investigation bridge should be initiated where necessary.

### 7.2 Decision-Making Principles

- Decisions must be based on evidence rather than supplier assumptions.
- Customer impact takes precedence over supplier boundaries.
- The Programme Test Lead coordinates investigation and resolution but does not make unsupported technical root-cause assumptions.
- Suppliers must provide time-bound investigation findings and remediation commitments.
- The Programme Test Lead provides the quality and readiness recommendation. Risk acceptance and release exceptions must be approved by the authorised business or programme governance authority.
- All decisions, accountable owners, due dates and residual risks must be recorded centrally.

### 7.3 Cross-Supplier Investigation Control

For unresolved cross-supplier defects:

- The Programme Test Lead has authority to assign investigation actions and deadlines to all relevant suppliers before technical ownership is established.
- The Central Test Team maintains one programme-level defect record linked to the affected customer journey.
- Each supplier investigates its own component and interface in parallel, providing findings within agreed timelines.
- Technical ownership is established using logs, payloads, correlation IDs, timestamps and other investigation evidence.
- Once root cause is confirmed, the responsible supplier owns technical remediation and provides fix evidence.
- The Central Test Team coordinates retesting and impact-based regression across affected customer journeys.
- Missed investigation or remediation commitments are escalated through the agreed hierarchy.

The absence of confirmed technical ownership must never prevent investigation progress or leave a customer-impacting defect without programme-level control.