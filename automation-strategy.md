# Automation Strategy – Life360 Multi-Vendor Insurance Platform

## 1. Objective

Establish a risk-based, maintainable test automation approach across the Life360 insurance platform to improve regression coverage, accelerate feedback, reduce repetitive manual execution and provide reliable evidence of end-to-end customer-journey quality.

Automation will support the overall testing strategy; it will not replace exploratory testing, business validation or manual testing where human judgement is required.

The approach will focus on three outcomes:

- **Earlier defect detection:** Validate supplier components and interfaces before issues reach integrated testing.
- **Faster regression cycles:** Enable repeatable validation of critical customer journeys following supplier deployments and defect fixes.
- **Consistent quality evidence:** Generate execution results that can be consolidated across suppliers for programme-level reporting and release decisions.

## 2. Automation Strategy and Scope

Automation will be prioritised based on business risk, execution frequency, stability and expected return on investment.

### 2.1 Automation Prioritisation

| Priority | Automation Scope | Rationale | Ownership |
|---|---|---|---|
| High | Critical API and integration validations | Detect interface, contract and data-mapping issues early | Relevant supplier; coordinated by CTT |
| High | Critical customer-journey regression | Protect policy application, KYC, payment and policy creation journeys | CTT with supplier support |
| High | Smoke and deployment validation | Quickly establish whether deployed builds and dependent services are ready for testing | Relevant suppliers and CTT |
| Medium | Repetitive functional regression | Reduce manual effort for stable, frequently executed scenarios | Relevant supplier / CTT |
| Medium | Cross-channel validation | Validate selected web and mobile journeys and consistency | BlueWave with CTT |
| Selective | Non-functional automation | Validate performance, resilience and security requirements where suitable tools and environments are available | Relevant specialist teams |

### 2.2 Initial Automation Candidates

| Business Area | Candidate Automated Checks | Expected Benefit |
|---|---|---|
| Online application | Mandatory field validation, submission, API response and application reference generation | Early detection of application and data-transfer failures |
| Identity / KYC | Valid and invalid identity responses, timeout handling and response mapping | Improved verification and negative-path coverage |
| Premium payment | Payment request, response handling, status validation and duplicate-submission checks | Reduced risk of incorrect payment status or duplicate processing |
| Policy creation | Policy creation request, response status, policy reference and downstream data validation | Protection of the critical policy-creation journey |
| Document delivery | Document generation trigger, metadata validation and delivery status | Earlier detection of document integration failures |

Automation candidates will be selected after reviewing the approved requirements, interface contracts, test data availability and stability of the relevant functionality.

## 3. Automation Ownership and Governance

A federated automation model will be used: suppliers remain responsible for automating and validating their own components, while the Central Test Team will define the integrated automation priorities, maintain visibility of cross-supplier coverage and dependencies, and ensure that automated results provide consistent evidence for programme-level quality decisions.

| Area | Supplier Responsibility | Central Test Team Responsibility |
|---|---|---|
| Component automation | Build and maintain component-level automated tests | Review coverage and evidence |
| API automation | Validate supplier APIs, request/response schemas and negative scenarios | Coordinate cross-system API and integration coverage |
| UI automation | Automate stable component-level user workflows | Prioritise critical customer-journey regression |
| Integration automation | Validate supplier interfaces and service interactions | Define and maintain programme-level integrated journey coverage across supplier boundaries, with supplier support for implementation and maintenance |
| Regression execution | Execute supplier regression following changes | Coordinate integrated regression across affected journeys |
| Execution reporting | Share results, failures and evidence | Consolidate programme-level automation status and risks |
| Maintenance | Maintain scripts impacted by component changes | Monitor integrated suite stability and recurring failures |

### Governance Controls

- Agree common automation standards, naming conventions, evidence requirements and reporting formats.
- Maintain traceability between automated scenarios, business requirements and customer journeys.
- Identify the supplier responsible for each automated component or interface check.
- Maintain a central inventory of automated tests, execution frequency, dependencies and ownership.
- Review failed automation results to distinguish genuine application defects from test-script or environment failures.
- Review automation coverage and maintenance effort periodically to ensure that the suite remains valuable and reliable.

## 4. Tools and Technical Approach

Tool selection will consider the existing supplier technology stack, application architecture, team capability, licensing, integration requirements and maintainability.

| Testing Area | Indicative Tools / Technologies | Usage |
|---|---|---|
| Web UI automation | Playwright, Selenium | Browser-based customer journey and functional regression |
| API automation | REST Assured, Postman | API validation, request/response checks and integration testing |
| Programming languages | Java, TypeScript / JavaScript | Test implementation based on the agreed framework and supplier stack |
| CI/CD integration | Jenkins, GitHub Actions or existing programme CI/CD tooling | Trigger automated tests after deployments and scheduled regression runs |
| Test and defect management | Programme-approved test and defect management platform (e.g. Jira, subject to approval) | Traceability, execution status and defect linkage |
| Performance testing | JMeter, Blazemeter or an approved performance-testing tool | Load, response-time and capacity validation where required |

The tools listed are indicative options, not assumptions about the tools already adopted by the five suppliers. The programme should first assess existing capabilities and avoid introducing multiple overlapping frameworks without a clear benefit.

### 4.1 Automation Execution Model

The proposed execution model is:

1. **Component level:** Suppliers execute automated component and API tests as part of their development and deployment cycles.
2. **Deployment validation:** Automated smoke checks validate service availability, connectivity and critical API responses after deployment.
3. **SIT:** The Central Test Team executes integrated API and service-level checks across supplier boundaries.
4. **E2E regression:** Critical customer journeys are automated where stable and suitable, with manual testing retained for scenarios requiring judgement.
5. **Reporting:** Results, failures, blocked executions and linked defects are consolidated into programme-level reporting.

### 4.2 CI/CD Integration

Automation should be integrated into supplier delivery pipelines and the integrated testing process.

- Trigger component tests following relevant code changes or build deployments.
- Execute smoke tests after deployments to shared SIT environments.
- Run critical API and integration checks before opening a wider execution window.
- Schedule broader regression suites after planned releases and significant fixes.
- Publish execution reports and retain logs, screenshots, API payload references and other relevant evidence.
- Prevent failed critical checks from being treated as successful deployment validation; route failures through the agreed defect process.

Automated pipeline results are supporting evidence. They do not independently establish SIT, E2E or UAT readiness.

## 5. Automation Quality and Maintenance

Automation reliability is essential. Unstable scripts and false failures can reduce confidence and consume more effort than they save.

The following controls will be applied:

- Prioritise stable, repeatable business scenarios before automating frequently changing functionality.
- Use maintainable page objects or equivalent reusable components for UI automation.
- Keep test data independent and repeatable, with controlled setup and cleanup.
- Validate API responses against agreed contracts and business rules rather than checking only HTTP status codes.
- Avoid hard-coded environment-specific values and credentials.
- Use appropriate waits and synchronisation rather than arbitrary fixed delays.
- Capture meaningful failure evidence, including logs, screenshots, request/response details and correlation IDs where applicable.
- Review flaky tests, quarantine them with an owner and target resolution date, and avoid counting quarantined tests as successful coverage.
- Revalidate automated tests when supplier changes affect interfaces, data structures or customer journeys.

### Failure Classification

| Failure Type | Example | Expected Action |
|---|---|---|
| Application defect | API returns an incorrect policy status | Raise or link a programme defect |
| Interface / contract issue | Request or response schema changes unexpectedly | Joint supplier investigation and contract validation |
| Environment issue | Dependent service unavailable | Record as blocked; restore environment and rerun |
| Test data issue | Customer or policy data unavailable | Correct data setup and rerun |
| Automation defect | Incorrect locator or assertion | Assign script fix to automation owner |
| Flaky test | Intermittent failure without consistent application defect | Analyse, stabilise and track separately |

## 6. Automation Metrics and Reporting

Automation reporting should measure business value and reliability rather than only the number of scripts created.

| Metric | Definition | Management Use |
|---|---|---|
| Automation coverage | Automated scenarios compared with agreed automation candidates | Shows progress against prioritised scope |
| Critical journey coverage | Critical customer journeys with reliable automated regression | Shows protection of business-critical flows |
| Automation pass rate | Passed automated executions divided by total completed automated executions (passed + failed), excluding blocked, cancelled and skipped executions | Highlights application and suite stability; review alongside failure classification |
| Execution duration | Time taken to execute agreed automated suites | Assesses regression feedback speed |
| Defect detection | Valid application defects identified through automated execution | Indicates contribution to early defect detection |
| Flaky test rate | Intermittent failures attributable to unstable tests | Measures automation reliability |
| Maintenance effort | Time spent fixing or updating automated tests | Identifies maintenance overhead |
| Pipeline feedback time | Time from trigger to actionable test result | Assesses usefulness of CI/CD integration |

Metrics should be segmented by supplier, application, interface and customer journey wherever practical.

Automation coverage must not be presented as overall test coverage or programme readiness. Manual, exploratory, business and non-functional testing remain part of the overall quality assessment.

## 7. Application of Automation to the Cross-Vendor Policy-Creation Scenario

The policy-creation failure described in the case study involves BlueWave, OrionTech and CoreSure. Automation can help detect and isolate similar issues earlier.

### Proposed Automated Validation

1. Validate the request generated by the BlueWave application against the agreed API contract.
2. Verify that OrionTech receives and transforms the request correctly.
3. Validate the request sent by OrionTech to CoreSure.
4. Verify CoreSure's response status, policy reference and relevant business fields.
5. Validate that OrionTech maps the downstream response correctly.
6. Verify that BlueWave receives and displays the correct policy-creation outcome.
7. Validate the resulting policy record and downstream state using approved data or API checks.

### Failure Diagnostics

Automated execution should capture:

- Test execution ID and timestamp.
- Customer/application reference used in the test.
- Correlation ID propagated across services, where supported.
- API request and response evidence, with sensitive data appropriately masked.
- Relevant gateway and orchestration trace references.
- Backend response and audit evidence, where accessible.
- Failed assertion and expected versus actual result.

This evidence can be attached to one programme-level defect and used to assign parallel investigation actions to the relevant suppliers.

### Preventive Automation Controls

- API contract tests to identify incompatible request/response changes.
- Negative tests for invalid, missing and unexpected field values.
- Integration tests for error handling and downstream response mapping.
- Regression tests for policy creation following supplier fixes.
- Automated validation of critical customer journeys after deployments.

Automation supports fault isolation, but the final technical root cause must still be established through evidence from the relevant systems.

## 8. Relevant Experience and Application to Life360

In my Quality Engineering experience, I have worked across UI and API automation, regression testing, CI/CD integration and integrated application testing. My experience includes technologies such as Java, Selenium, Playwright, REST Assured and Postman.

While leading QE activities across two internal application teams, I have focused on aligning test execution with business functionality, coordinating dependencies, improving regression coverage and maintaining visibility of quality risks.

The same approach can be applied to Life360:

- Use API-level validation to identify integration failures before they reach the UI.
- Use UI automation for repeatable, stable customer workflows.
- Integrate automated regression into deployment and release validation.
- Consolidate results across applications and interfaces rather than relying only on individual component reports.
- Use execution evidence and defect trends to guide prioritisation and release decisions.

For Life360, the additional programme-level requirement is to extend these controls across five independent suppliers, with agreed ownership, common evidence standards and central visibility of cross-supplier quality.

## 9. Implementation Roadmap

| Stage | Focus | Key Activities | Expected Outcome |
|---|---|---|---|
| Stage 1 – Assess | Establish baseline | Review supplier automation assets, tools, pipelines, coverage and ownership | Automation inventory and gap assessment |
| Stage 2 – Prioritise | Select high-value scenarios | Identify critical journeys, API dependencies, test data and stable automation candidates | Agreed automation backlog |
| Stage 3 – Align | Establish standards | Agree coding, evidence, reporting, execution and maintenance standards | Common automation governance |
| Stage 4 – Implement | Build and integrate | Extend API, smoke and critical journey automation; integrate with CI/CD | Repeatable automated execution |
| Stage 5 – Optimise | Improve reliability and coverage | Review failures, flaky tests, maintenance effort, execution time and coverage gaps | Sustainable automation capability |

During the four-week UAT preparation window, automation activities will run alongside the planned SIT/E2E testing cycles. The immediate focus will be on reviewing existing supplier automation, identifying gaps in critical customer journeys, stabilising high-value automated tests and establishing repeatable API and smoke-test execution. These activities will support the planned two-week testing cycle, with regression and readiness validation performed as part of the agreed testing and release activities. Scenarios that cannot be reliably automated within the available timeframe will remain covered through planned manual testing. Automation implementation must not delay mandatory testing or UAT readiness decisions.