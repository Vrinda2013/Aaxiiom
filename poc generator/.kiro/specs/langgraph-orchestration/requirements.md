# Requirements Document

## Introduction

This feature implements the LangGraph-based multi-agent orchestration layer for the AI-Powered POC Generator. It covers the shared state schema and the workflow that coordinates all agents (Task Agent, Planning Agent, Feasibility Agent, Report Agent) with two Human-in-the-Loop (HITL) checkpoints. The workflow acts as the central nervous system of the system — passing data between agents, managing HITL transitions, and producing a final consolidated report.

## Glossary

- **LangGraph**: A library for building stateful, multi-agent workflows as directed graphs.
- **State**: A shared dictionary-like object (`TypedDict`) that travels through every node in the LangGraph workflow.
- **Node**: A single step in the LangGraph workflow, typically wrapping one agent or one HITL checkpoint.
- **Task Agent**: The Gemini-powered agent that extracts pain points, requirements, constraints, and business goals from a transcript.
- **Planning Agent**: The agent responsible for generating tech stack, architecture, API, and integration recommendations based on approved requirements.
- **Feasibility Agent**: The agent that evaluates the plan for feasibility score, complexity, scalability, timeline, and risks.
- **Report Agent**: The agent that consolidates all outputs into a final structured report.
- **HITL**: Human-in-the-Loop — a checkpoint where the user reviews and approves, edits, or regenerates agent output before the workflow continues.
- **RAG**: Retrieval-Augmented Generation — fetching relevant documentation or context to enrich Planning Agent output.
- **Workflow**: The LangGraph `StateGraph` that defines node registration, edge routing, and conditional transitions.

---

## Requirements

### Requirement 1

**User Story:** As a developer, I want a shared state schema, so that every agent in the pipeline reads from and writes to a single consistent data structure.

#### Acceptance Criteria

1. THE State Schema SHALL define a `transcript` field of type `str` to store the raw client meeting transcript.
2. THE State Schema SHALL define a `requirements` field of type `dict` to store Task Agent output containing pain points, requirements, constraints, and business goals.
3. THE State Schema SHALL define an `approved_requirements` field of type `dict` to store the user-validated requirements after HITL #1.
4. THE State Schema SHALL define a `plan` field of type `dict` to store Planning Agent output containing tech stack, architecture, APIs, integrations, and documentation references.
5. THE State Schema SHALL define a `feasibility` field of type `dict` to store Feasibility Agent output containing feasibility score, complexity, scalability, timeline, and risks.
6. THE State Schema SHALL define an `approved_plan` field of type `dict` to store the user-validated planning and feasibility output after HITL #2.
7. THE State Schema SHALL define a `report` field of type `dict` to store the final consolidated report from the Report Agent.
8. THE State Schema SHALL define a `feedback` field of type `str` to store user-provided feedback during HITL edit or regenerate actions.

---

### Requirement 2

**User Story:** As a developer, I want a LangGraph workflow, so that the system orchestrates all agents in the correct execution order without mixing business logic into the orchestration layer.

#### Acceptance Criteria

1. THE Workflow SHALL register the following nodes in order: Task Agent, HITL #1, Planning Agent, Feasibility Agent, HITL #2, Report Agent.
2. THE Workflow SHALL set `START` as the entry point connecting to the Task Agent node.
3. THE Workflow SHALL set `END` as the terminal node connected from the Report Agent node.
4. THE Workflow SHALL contain no Gemini API calls, prompts, RAG retrieval logic, or report generation logic — only node registration, edge definitions, and conditional routing.

---

### Requirement 3

**User Story:** As a developer, I want each workflow node to have clear input and output responsibilities, so that data flows cleanly from one agent to the next.

#### Acceptance Criteria

1. WHEN the Task Agent node executes, THE Workflow SHALL read `state["transcript"]` as input and write structured output to `state["requirements"]`.
2. WHEN the HITL #1 node executes, THE Workflow SHALL read `state["requirements"]` and write the validated result to `state["approved_requirements"]`.
3. WHEN the Planning Agent node executes, THE Workflow SHALL read `state["approved_requirements"]` and write output to `state["plan"]`.
4. WHEN the Feasibility Agent node executes, THE Workflow SHALL read `state["plan"]` and write output to `state["feasibility"]`.
5. WHEN the HITL #2 node executes, THE Workflow SHALL read `state["plan"]` and `state["feasibility"]` and write the validated result to `state["approved_plan"]`.
6. WHEN the Report Agent node executes, THE Workflow SHALL read `state["approved_requirements"]`, `state["approved_plan"]`, and `state["feasibility"]` and write the final output to `state["report"]`.

---

### Requirement 4

**User Story:** As a user, I want HITL checkpoints to support approve, edit, and regenerate actions, so that I maintain control over the pipeline at each review stage.

#### Acceptance Criteria

1. WHEN a HITL node receives an `approve` action, THE Workflow SHALL route to the next downstream node.
2. WHEN a HITL node receives an `edit` action, THE Workflow SHALL save the modified data to the appropriate approved state field and continue to the next downstream node.
3. WHEN a HITL node receives a `regenerate` action, THE Workflow SHALL route back to the previous agent node for re-execution.
4. THE Workflow SHALL use conditional edges to implement HITL routing based on the action value stored in workflow state.

---

### Requirement 5

**User Story:** As a developer, I want the workflow to return the complete final state, so that the frontend can display all generated outputs to the user.

#### Acceptance Criteria

1. WHEN the workflow execution completes, THE Workflow SHALL return a state object containing populated values for `requirements`, `approved_requirements`, `plan`, `feasibility`, `approved_plan`, and `report`.
2. THE Workflow SHALL expose a compiled graph object that the frontend or external callers can invoke by passing an initial state with a `transcript` value.
