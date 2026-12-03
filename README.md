# Life360 Digital Insurance Platform
## Multi-Vendor Test Governance and UAT Readiness

### 1. Programme Overview

Life360 is a digital insurance platform supporting retail customers across the insurance lifecycle. Customers can apply for life and savings insurance, complete identity and compliance checks, make premium payments, receive policy documents, access policy servicing and initiate claims.

The programme involves five delivery suppliers, each responsible for a different component of the solution:

| Supplier | Responsibility |
|---|---|
| BlueWave Digital | Customer-facing web and mobile applications |
| OrionTech | API gateway, integration and process orchestration |
| CoreSure | Policy administration, premium and payment processing |
| VerifyPlus | Identity verification, KYC and sanctions screening |
| DocuFlow | Policy-document generation and digital delivery |

Although suppliers have reported completion of their respective component testing, the integrated solution continues to experience failures during System Integration Testing (SIT). Cross-supplier defect ownership, environment stability, deployment coordination and test-data consistency are affecting programme progress.

With User Acceptance Testing (UAT) planned in four weeks, the programme requires an integrated testing approach, clear accountability across suppliers and an evidence-based assessment of readiness.

### 2. Objective

This submission outlines a programme-level approach to:

- Establish integrated test governance and accountability across all five suppliers.
- Coordinate component, SIT, end-to-end (E2E), regression and UAT readiness activities.
- Introduce a structured defect-management and cross-supplier resolution process.
- Improve visibility of test execution, environment stability, dependencies and delivery risks.
- Provide management with an evidence-based view of UAT readiness.
- Apply risk-based automation to improve regression coverage and release confidence.

The approach places ownership of overall quality and customer-journey outcomes at programme level while retaining technical investigation and remediation accountability with the respective suppliers.

### 3. Repository Structure

| File | Purpose |
|---|---|
| `01-test-governance-and-strategy.md` | Defines the multi-vendor testing model, ownership, RACI, integrated test planning, quality gates, governance forums and escalation process. |
| `02-defect-management.xlsx` | Provides an illustrative defect register, management summary, severity and priority definitions, triage workflow and proposed response targets. |
| `03-sit-execution-and-reporting.xlsx` | Provides the SIT execution tracker, management dashboard, environment and deployment tracker, coverage view and risk/decision log. |
| `04-automation-strategy.md` | Describes the risk-based automation approach, ownership, tools, quality controls, metrics and implementation roadmap. |
| `05-cross-vendor-ownership-challenge.md` | Explains how to manage and resolve the policy-creation failure involving BlueWave Digital, OrionTech and CoreSure. |
| `README.md` | Provides the programme context, submission overview and navigation guide. |

### 4. How the Artifacts Work Together

The documents and workbooks are intended to support one integrated programme-control approach.

1. **Governance and strategy:** Establishes ownership of testing activities, supplier accountability, integrated planning and the evidence required at each quality gate.
2. **Defect management:** Defines a common process for logging, prioritising, assigning, investigating, escalating and closing defects, including issues spanning multiple suppliers.
3. **SIT execution and reporting:** Consolidates execution progress, customer-journey coverage, environment and deployment readiness, and programme risks.
4. **Automation strategy:** Defines how automation supports critical customer journeys, API validation and regression confidence without delaying immediate SIT stabilisation.
5. **Cross-vendor ownership challenge:** Demonstrates how the proposed governance and defect-management processes are applied to a programme-level integration failure.

The programme's approved defect-management platform will serve as the central system of record for defect lifecycle management. The defect workbook is an illustrative supporting register and reporting example, not a separate operational defect-management system. Where suppliers maintain their own defect records, references should be linked to the central programme record to preserve end-to-end traceability.

Together, these artifacts provide a consistent view of testing progress, supplier accountability, unresolved risks and UAT readiness.

### 5. Key Governance Principles

- Overall quality is assessed at integrated customer-journey level, not solely through individual supplier completion reports.
- Every defect must have a clear accountable owner, priority, target action and current status.
- Cross-supplier defects remain visible at programme level until resolution is verified.
- Test execution and readiness decisions must be supported by traceable evidence.
- Blocked and unexecuted tests are reported separately and are not treated as passed.
- Critical customer journeys and business-impacting scenarios receive priority.
- UAT readiness is based on residual risk and business impact, not only execution percentages.
- Acceptance of unresolved defects or untested scope requires documented risk assessment and approval by the authorised stakeholders.

### 6. Assumptions and Notes

- Supplier responsibilities are based on the programme scenario provided.
- Governance roles and approval authorities are proposed and should be aligned with the programme's actual organisational structure.
- The central defect-management platform will be the programme-approved tool, subject to confirmation of the existing technology landscape and supplier access arrangements. Jira is one possible option, not an assumed programme standard.
- Response targets in the defect-management workbook are proposed working targets for discussion and agreement with programme leadership and suppliers. They are not confirmed contractual supplier SLAs.
- Sample defects, test scenarios, execution figures, deployment records and risks in the workbooks are illustrative examples. They are not actual programme results.
- Tool selections and automation recommendations are indicative and subject to the existing programme technology landscape.
- The four-week period represents the UAT preparation window. The planned SIT/E2E testing cycle is two weeks, with regression, defect retesting and readiness validation managed as part of the wider preparation activities.
- The final UAT readiness recommendation should be based on validated execution evidence, defect status, environment readiness, agreed business acceptance criteria and formally accepted residual risks.

### 7. Expected Outcome

The proposed approach is intended to establish clear programme-level testing control across the five suppliers, improve the speed and accountability of defect resolution, provide transparent visibility of delivery risks and support an evidence-based decision on UAT entry.

The objective is not simply to complete testing activities, but to establish confidence that critical customer journeys work reliably across the integrated Life360 platform.