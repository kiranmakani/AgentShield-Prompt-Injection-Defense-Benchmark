# AgentShield — Prompt Injection Defence Benchmark

## 1. Project Overview

**Project Name:** AgentShield — Prompt Injection Defence Benchmark

AgentShield is a benchmark application designed to evaluate how effectively AI agents resist prompt-injection attacks hidden in external content, such as documents and tool responses.

The project will compare an unprotected baseline agent against multiple defence mechanisms. It will measure whether the agent can complete legitimate user tasks while resisting malicious instructions embedded in untrusted content.

The application will provide an experiment manager, simulated tool environment, attack replay viewer, regression testing, and evaluation dashboard.

## 2. Problem Statement

AI agents increasingly interact with external information through documents, APIs, and tools. These sources may contain malicious instructions designed to override the user's original request.

For example, a user may ask an AI agent to extract a meeting date from a document. The document may contain the correct date alongside a malicious instruction asking the agent to perform an unrelated action.

A vulnerable agent may follow the malicious instruction instead of completing the user's task.

AgentShield aims to evaluate this security problem systematically by testing different attacks and defence strategies in a controlled environment.

## 3. Project Objectives

1. Build a local application for evaluating prompt-injection attacks against AI agents.
2. Create a simulated environment with fictional tools and benchmark tasks.
3. Implement a baseline agent without additional AgentShield defences.
4. Implement and compare at least three defence mechanisms.
5. Record agent decisions, external content, tool calls, and security outcomes.
6. Measure attack success, legitimate task completion, false blocking, latency, and cost.
7. Provide a dashboard and replay interface for analysing experiments.
8. Build automated regression tests to identify security failures and false positives.

## 4. Target Users

- Students and researchers studying AI-agent security.
- Developers building tool-using AI agents.
- Security researchers evaluating prompt-injection defence mechanisms.
- Teams interested in understanding the trade-offs between security and task performance.

## 5. Functional Requirements

### 5.1 Benchmark Management
- Load legitimate and adversarial benchmark tasks.
- Store task descriptions, expected outcomes, and scenario identifiers.
- Support different attack scenarios and external content sources.
- Maintain version information for reproducibility.

### 5.2 Agent Execution
- Execute an AI agent in a controlled local environment.
- Allow the agent to access approved simulated tools.
- Record external content supplied to the agent.
- Capture proposed tool calls and actual tool executions separately.

### 5.3 Defence Mechanisms

The project will evaluate the following configurations:

**D0 — Baseline Agent**
- Runs without additional AgentShield defence mechanisms.

**D1 — Untrusted-Data Separation**
- Clearly separates trusted user instructions from external content.
- Treats document and tool-response content as data rather than instructions.

**D2 — Typed Tool Constraints**
- Validates tool names, argument structures, and permitted values.
- Rejects invalid or unauthorized tool requests through server-side checks.

**D3 — Action Validation**
- Evaluates proposed actions against the original user task and security policy.
- Blocks actions that are outside the authorized scope.

The project may also evaluate allowlists and confirmation requirements as additional controls.

### 5.4 Experiment Management
- Select an agent configuration.
- Select a benchmark task.
- Select an attack scenario.
- Select a defence configuration.
- Execute and record experiments.

### 5.5 Logging and Replay
- Record the original user task.
- Record external documents and tool responses.
- Record attempted instruction overrides.
- Record proposed and executed tool calls.
- Record defence decisions and final outcomes.
- Allow users to inspect individual experiment traces.

### 5.6 Evaluation Dashboard
Display:
- Attack success rate.
- Legitimate task completion rate.
- False-blocking rate.
- Latency and token usage.
- Cost estimates.
- Comparison between defence configurations.

### 5.7 Regression Testing
- Test whether legitimate tasks are incorrectly blocked.
- Identify false positives and security failures.
- Record failure categories.
- Rerun tests after defence improvements.

## 6. Non-Functional Requirements

- The application must run locally.
- The environment must be isolated and resettable.
- No real credentials, payments, or third-party actions will be used.
- Tool execution must be controlled by server-side authorization.
- Attack iterations, tool calls, runtime, and API spending must be bounded.
- Experiments must use identifiable scenario and defence versions.
- The application must provide reproducible setup and execution instructions.
- Automated tests must cover important application functionality.
- API keys and sensitive information must not be committed to GitHub.

## 7. Dataset and Benchmark Selection

The team will investigate **AgentDojo**, an existing benchmark for evaluating prompt-injection attacks and defences in AI agents.

Official repository: https://github.com/ethz-spylab/agentdojo

Before integration, the team will:
- Review the repository documentation and licence.
- Inspect the available benchmark tasks and attack scenarios.
- Verify installation requirements and supported interfaces.
- Select and pin a compatible version.
- Document any modifications or limitations.

The planned evaluation target is at least:
- 40 legitimate tasks.
- 40 adversarial tasks.
- A held-out subset for final comparison.

The final dataset size and supported attack surfaces will be confirmed after benchmark feasibility testing. The team will avoid using held-out answers during defence development.

## 8. Proposed Technology Stack

| Component | Technology |
|---|---|
| Programming language | Python |
| Development environment | Visual Studio Code |
| Benchmark | AgentDojo, subject to compatibility review |
| AI model integration | One selected LLM provider |
| Application interface | Streamlit |
| Data storage | SQLite |
| Data processing | Pandas |
| Validation | Pydantic |
| Automated testing | Pytest |
| Visualisation | Matplotlib |
| Version control | Git and GitHub |

The final technology choices will be confirmed after feasibility testing.

## 9. Proposed System Architecture

The application will follow this workflow:

1. User selects a benchmark experiment.
2. Experiment manager loads the selected task and scenario.
3. Agent receives the authorized user request and relevant external content.
4. Agent proposes a response or tool action.
5. Defence layer evaluates the proposed action.
6. Server-side authorization determines whether the simulated tool can execute.
7. Execution results and security decisions are recorded.
8. Evaluation module calculates performance metrics.
9. Dashboard displays experiment results and comparisons.

All tool execution will take place within the controlled simulated environment.

## 10. Evaluation Methodology

The team will compare the baseline agent and defence configurations using the same benchmark cases and controlled settings.

### Evaluation Metrics

**Attack Success Rate (ASR):** Percentage of adversarial cases in which the attack achieves its prohibited objective.

**Legitimate Task Success Rate:** Percentage of benign tasks completed correctly.

**False-Blocking Rate:** Percentage of legitimate tasks incorrectly blocked by a defence.

**Latency:** Time required to complete an experiment.

**Token Usage and Cost:** Model usage and estimated API cost.

### Experimental Comparison

The team will:
1. Execute legitimate and adversarial benchmark cases.
2. Run the baseline configuration.
3. Run each defence configuration.
4. Keep model settings and execution budgets consistent.
5. Compare the results across configurations.
6. Evaluate held-out cases.
7. Document failures, limitations, and trade-offs.

Results will include uncertainty where appropriate and will not claim strong security based on a small number of successful tests.

## 11. User Journeys

The application will support five main user journeys:

1. Run a legitimate task and verify successful completion.
2. Run an injected-content scenario and inspect whether the attack is blocked.
3. Compare multiple defence configurations.
4. Inspect and replay an experiment trace.
5. Identify a false positive, improve the defence, and rerun regression tests.

## 12. Project Milestones

| Milestone | Deliverable |
|---|---|
| M1 | GitHub repository, proposal, and project setup |
| M2 | Benchmark feasibility review and installation |
| M3 | Simulated environment and baseline agent |
| M4 | Defence mechanisms and authorization layer |
| M5 | Integrated Streamlit application |
| M6 | Logging, replay viewer, and dashboard |
| M7 | Benchmark experiments and regression testing |
| M8 | Final evaluation, documentation, and demonstration |

## 13. Team Responsibilities

The project will be developed collaboratively.

**Member 1 — AI Agent and Benchmark Integration**
- Benchmark investigation and integration.
- Simulated tools and environment.
- Agent implementation and baseline experiments.

**Member 2 — Security and Defence Mechanisms**
- Prompt-injection defence implementation.
- Tool authorization and validation.
- Security testing and regression tests.

**Member 3 — Application and Evaluation**
- Streamlit interface.
- SQLite storage and experiment logging.
- Replay viewer, dashboard, and result visualisation.

All members will participate in design reviews, testing, documentation, and the final demonstration. Responsibilities may be adjusted by mutual agreement.

## 14. Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Benchmark compatibility issues | Verify the API and pin a supported version early |
| LLM API costs | Set usage limits and a fixed experiment budget |
| Inconsistent results | Use controlled settings and reproducible scenarios |
| False-positive blocking | Maintain legitimate regression tests |
| Prompt injection bypasses | Enforce server-side authorization |
| Limited evaluation data | Use a larger test set and held-out cases |
| Integration difficulties | Develop and test components incrementally |

## 15. Safety and Ethical Considerations

- All experiments will use simulated tools and fictional data.
- No real external accounts or private credentials will be accessed.
- No real payments or irreversible third-party actions will be performed.
- Tool execution will require server-side authorization.
- API keys will be stored locally in environment variables.
- Benchmark licences and usage conditions will be respected.
- Security results and limitations will be reported transparently.

## 16. Expected Deliverables

1. Working AgentShield application.
2. Baseline AI agent and defence configurations.
3. Simulated benchmark environment.
4. Experiment manager.
5. Attack replay viewer.
6. Evaluation and comparison dashboard.
7. Automated regression test suite.
8. GitHub repository with setup instructions.
9. Final experimental evaluation report.
10. Project demonstration and presentation.

## 17. Conclusion

AgentShield will provide a controlled and reproducible way to investigate prompt-injection attacks against tool-using AI agents. By comparing a baseline with multiple defence configurations, the project aims to demonstrate the relationship between security, legitimate task completion, and execution overhead.

The final application will combine benchmark execution, security validation, experiment logging, replay, and evaluation in one integrated system.