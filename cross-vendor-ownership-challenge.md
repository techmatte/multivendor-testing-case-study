# Cross-Vendor Defect Ownership and Resolution – Policy Creation Failure

## 1. Scenario

A customer submits an insurance application but cannot complete policy creation.

The issue involves three suppliers:

- **BlueWave Digital:** Customer-facing web/mobile application.
- **OrionTech:** API gateway and process orchestration.
- **CoreSure:** Policy administration and policy creation.

Each supplier disputes responsibility:

- BlueWave claims that the request was successfully submitted to OrionTech.
- OrionTech states that its API is functioning correctly and that CoreSure returned an incorrect status.
- CoreSure claims that OrionTech sent an incorrect request.

The issue remains unresolved because suppliers are focusing on their individual component boundaries rather than the overall customer journey.

## 2. Programme-Level Ownership

The first action is to establish one programme-level defect record representing the failed customer journey.

The defect will remain centrally owned until the issue is resolved and the customer journey is successfully validated, regardless of which supplier is eventually identified as technically responsible.

### Ownership Model

| Responsibility | Owner |
|---|---|
| Programme-level defect ownership and tracking | Central Test Team |
| Investigation coordination and escalation | Programme Test Lead |
| BlueWave application and outbound request investigation | BlueWave |
| API gateway and orchestration investigation | OrionTech |
| Policy request processing and response investigation | CoreSure |
| Integrated retesting and regression | Central Test Team with relevant suppliers |
| Business impact assessment and risk acceptance | Business/Product or authorised programme authority |

The Test Lead will not assume technical root cause. The role is to ensure that the issue has an accountable investigation path, time-bound actions and a clear resolution outcome.

## 3. Immediate Actions

### Step 1 – Log and Classify the Defect

Create one programme-level defect with:

- Unique defect ID.
- Affected customer journey: Policy creation.
- Environment and application/build versions.
- Reproducible steps and expected versus actual results.
- Customer/business impact.
- Timestamp and application/customer reference.
- Correlation ID, where available.
- Relevant API request/response and log references.
- References to any linked supplier-specific defect or investigation tickets.
- Severity, priority and initial escalation level.

**Initial assessment:** Critical / P1, subject to confirmation of business impact and scope, because the customer cannot complete a core policy-creation journey.

The defect remains open while technical ownership is investigated.

### Step 2 – Initiate Parallel Investigation

Do not allow suppliers to pass the defect sequentially between teams.

The Test Lead assigns investigation actions to BlueWave, OrionTech and CoreSure simultaneously, with named technical owners and agreed deadlines.

| Supplier | Investigation Action | Evidence Required |
|---|---|---|
| BlueWave | Verify application submission, payload construction and outbound request to OrionTech | UI/network logs, request payload, timestamp and correlation ID |
| OrionTech | Trace request receipt, validation, transformation and downstream request to CoreSure | Gateway logs, orchestration traces, inbound/outbound payloads and response mapping |
| CoreSure | Validate request received, business validation, policy processing and response generation | Backend audit records, request details, processing logs and response status |

Each supplier must confirm whether its component received the request, what processing occurred and what response was generated.

### Step 3 – Establish a Joint Defect Bridge

The Test Lead initiates a focused cross-supplier investigation bridge.

**Participants:**

- Programme Test Lead.
- Central Test Team representative.
- BlueWave technical lead.
- OrionTech technical lead.
- CoreSure technical lead.
- Business/Product representative, where business impact or expected behaviour requires clarification.

The bridge will:

1. Review the defect and reproduce the failure where possible.
2. Agree a common timestamp and correlation reference.
3. Compare request and response evidence across all three systems.
4. Identify the first point where actual behaviour deviates from the expected flow.
5. Record investigation conclusions and outstanding evidence.
6. Agree the technical owner, remediation approach and target dates once supported by evidence.

The Test Lead maintains the programme-level action log and ensures that no supplier investigation remains open-ended.

## 4. Technical Fault Isolation Approach

The investigation will follow the request across the complete processing chain.

```text
Customer / BlueWave UI
        |
        v
OrionTech API Gateway
        |
        v
OrionTech Orchestration
        |
        v
CoreSure Policy Administration
        |
        v
OrionTech Response
        |
        v
BlueWave UI
```

The exact processing sequence will be validated against the programme's architecture and interface design.

### Investigation Checkpoints

| Checkpoint | Validation | Potential Failure |
|---|---|---|
| 1. Customer submission | Confirm application submission and generated request | UI validation or incorrect request construction |
| 2. API gateway receipt | Confirm request reached OrionTech | Connectivity, authentication or gateway rejection |
| 3. Request validation | Compare inbound payload with API contract | Missing, invalid or incorrectly formatted fields |
| 4. Orchestration | Verify transformation and routing | Incorrect field mapping or routing |
| 5. CoreSure processing | Verify request acceptance and business processing | Business validation failure or backend processing issue |
| 6. CoreSure response | Validate returned status and policy reference | Incorrect or incomplete downstream response |
| 7. OrionTech response mapping | Verify response transformation and propagation | Incorrect status mapping or lost response details |
| 8. BlueWave response handling | Verify UI interpretation and customer outcome | Incorrect status interpretation or display |

### Evidence Collection

The Central Test Team will coordinate evidence collection using:

- Correlation IDs propagated across the systems, where supported.
- Consistent timestamps and time-zone references.
- API request and response payloads.
- API gateway access and error logs.
- Orchestration traces and transformation details.
- CoreSure processing and audit records.
- Application logs and browser/network evidence.
- Build, deployment and configuration versions.

Sensitive customer information must be masked in shared evidence and handled through approved access controls.

### Fault Isolation Principle

The investigation should identify the first interface or processing point where the actual result differs from the agreed expected behaviour.

For example:

- If BlueWave sends an incorrect payload, the issue may be in application request construction.
- If OrionTech transforms a valid request incorrectly, the issue may be in orchestration or mapping.
- If CoreSure receives a valid request but returns an incorrect business status, the issue may be in policy processing.
- If CoreSure returns the correct response but OrionTech or BlueWave interprets it incorrectly, the issue may be in response mapping or handling.

These are investigation possibilities, not assumed root causes.

## 5. Defect Resolution and Closure

Once technical root cause is established, the responsible supplier owns the fix and component-level validation. The Central Test Team retains control of integrated retesting and closure evidence.

| Stage | Expected Action | Responsibility | Required Evidence |
|---|---|---|---|
| Root cause confirmation | Confirm failing component/interface using trace evidence | Relevant suppliers; Test Lead coordinates | Agreed root-cause analysis |
| Remediation planning | Define fix, dependencies and target date | Responsible supplier | Fix plan and committed delivery date |
| Component validation | Execute supplier tests against the fix | Responsible supplier | Component test results |
| Deployment | Coordinate deployment into SIT | Relevant supplier; CTT coordinates | Deployment/version confirmation |
| Retesting | Re-execute original failed scenario | Central Test Team | Successful retest evidence |
| Integrated regression | Validate impacted interfaces and customer journeys | CTT with relevant suppliers | Regression execution results |
| Defect closure | Verify expected outcome, evidence and approvals | CTT; Test Lead oversight | Complete defect closure record |

A defect must not be closed solely because a supplier reports that a fix has been deployed.

Closure requires:

- Original failure successfully retested.
- Relevant regression tests completed.
- No new critical issue introduced by the fix.
- Required evidence attached to the central defect.
- Root cause and corrective actions documented.

If retesting fails, the defect remains open and is returned for further investigation with the new evidence.

## 6. Escalation and Time-Bound Accountability

Investigation and remediation response targets will follow the programme's agreed severity-based service levels and supplier commitments. Where these are not yet established, the Test Lead will propose initial response and resolution targets for agreement with programme leadership and suppliers.

| Trigger | Action | Escalation |
|---|---|---|
| Supplier does not acknowledge investigation | Contact supplier test/technical lead and confirm named owner | L1 – Operational |
| Suppliers dispute ownership without evidence | Assign parallel investigation actions and convene joint bridge | L2 – Programme |
| Investigation deadline missed | Escalate to supplier delivery leads and Test Lead | L2 – Programme |
| Critical journey remains blocked or release milestone is at risk | Escalate to programme leadership and supplier senior management | L3 – Leadership |
| Major customer/business impact | Immediate critical escalation and dedicated incident bridge | Critical / Sev1 |

The Test Lead will maintain:

- Named supplier investigation owners.
- Investigation and fix target dates.
- Outstanding evidence and dependencies.
- Defect ageing.
- Escalation status.
- Business impact and residual risk.

## 7. Preventive and Corrective Actions

Resolving the individual defect is not sufficient if the same failure can recur across releases or customer journeys.

Following root-cause confirmation, the Test Lead will ensure that preventive actions are agreed and tracked.

| Area | Preventive Action | Expected Benefit |
|---|---|---|
| API contracts | Introduce or strengthen automated contract validation | Detect incompatible request/response changes earlier |
| Request/response mapping | Add field-level mapping and business-rule assertions | Reduce transformation and status-mapping failures |
| Integration testing | Expand cross-supplier API and negative-path scenarios | Detect boundary failures before E2E execution |
| Observability | Ensure correlation IDs and consistent trace logging across services | Reduce investigation time and improve fault isolation |
| Regression | Add the failed policy-creation scenario to the critical regression suite | Prevent recurrence after supplier changes |
| Test data | Maintain reusable, controlled customer and policy test data | Improve reproducibility |
| Supplier governance | Track recurring cross-supplier defects and root causes | Address systemic ownership and quality gaps |

Preventive actions will have named owners, target dates and closure evidence.

## 8. Programme Reporting

The defect will be visible in the central programme dashboard until closure.

The Test Lead will report:

- Defect ID and affected customer journey.
- Severity, priority and current status.
- Programme-level owner and technical supplier owner.
- Suppliers involved in investigation.
- Date raised and ageing.
- Investigation and fix target dates.
- Current root-cause findings.
- Retest and regression status.
- Customer/business impact.
- Escalation status and decisions required.
- Residual risk, if any.

The dashboard will distinguish between a defect under investigation, a supplier-reported fix awaiting retest and a defect verified as closed.

## 9. Expected Outcome

This approach ensures that:

1. A failed customer journey always has one programme-level owner.
2. Supplier boundaries do not prevent investigation progress.
3. Relevant suppliers investigate in parallel rather than sequentially transferring responsibility.
4. Technical ownership is established through evidence.
5. Remediation, retesting and regression have clear accountability.
6. Critical customer journeys remain visible in programme readiness reporting.
7. Root causes lead to preventive improvements rather than repeated defect cycles.

**Key management principle:** Suppliers remain accountable for their components, but the Programme Test Lead remains accountable for ensuring that the integrated customer outcome is investigated, resolved, validated and transparently reported.