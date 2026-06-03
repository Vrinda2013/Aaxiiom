# Design Document — LangGraph Orchestration

## Overview

This design covers two files:

- `backend/schemas/state_schema.py` — the shared `TypedDict` state that travels through every node
- `backend/workflow.py` — the `StateGraph` that wires all nodes together with edges and conditional routing

The workflow does **not** contain any business logic (no Gemini calls, no prompts, no RAG). Each agent file is responsible for its own logic. The workflow only knows about: state fields, node functions, and routing rules.

---

## Architecture

```mermaid
graph TD
    START --> TaskAgentNode
    TaskAgentNode --> HITL1Node
    HITL1Node -- approve/edit --> PlanningAgentNode
    HITL1Node -- regenerate --> TaskAgentNode
    PlanningAgentNode --> FeasibilityAgentNode
    FeasibilityAgentNode --> HITL2Node
    HITL2Node -- approve/edit --> ReportAgentNode
    HITL2Node -- regenerate --> PlanningAgentNode
    ReportAgentNode --> END
```

---

## Components and Interfaces

### state_schema.py

Exports a single `TypedDict` class: `AgentState`.

All fields are optional (use `total=False` or `Optional` typing) so nodes can be invoked with partial state.

### workflow.py

Exports a compiled LangGraph graph: `app = workflow.compile()`.

Responsibilities:
- Import node functions from agent files
- Register all nodes with `graph.add_node()`
- Define sequential edges with `graph.add_edge()`
- Define conditional edges for HITL #1 and HITL #2 using `graph.add_conditional_edges()`
- Set entry point to `START → task_agent_node`
- Set terminal edge from `report_agent_node → END`

The routing functions read `state["hitl_action"]` (a dedicated routing field, see Data Models) to decide the next node.

---

## Data Models

### AgentState (TypedDict)

| Field | Type | Written By | Read By |
|---|---|---|---|
| `transcript` | `str` | Frontend / caller | Task Agent |
| `requirements` | `dict` | Task Agent | HITL #1 |
| `approved_requirements` | `dict` | HITL #1 | Planning Agent, Report Agent |
| `plan` | `dict` | Planning Agent | Feasibility Agent, HITL #2 |
| `feasibility` | `dict` | Feasibility Agent | HITL #2, Report Agent |
| `approved_plan` | `dict` | HITL #2 | Report Agent |
| `report` | `dict` | Report Agent | Frontend / caller |
| `feedback` | `str` | HITL nodes | Planning Agent, Task Agent (on regenerate) |
| `hitl_action` | `str` | HITL nodes | Conditional routing functions |

`hitl_action` is an internal routing field — values: `"approve"`, `"edit"`, `"regenerate"`.

```python
from typing import TypedDict, Optional

class AgentState(TypedDict, total=False):
    transcript: str
    requirements: dict
    approved_requirements: dict
    plan: dict
    feasibility: dict
    approved_plan: dict
    report: dict
    feedback: str
    hitl_action: str
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Prework Analysis

Before writing properties, each acceptance criterion was analyzed for testability:

**1.1–1.8 (State Schema fields):** Each field is a structural type constraint. These are verifiable by constructing `AgentState` instances with valid and invalid data and checking type/key presence. These are examples and edge cases, not open-ended properties.

**2.1–2.4 (Workflow structure):** Node registration and edge definitions are structural facts about the compiled graph object. Testable as examples by inspecting the compiled graph's node list.

**3.1–3.6 (Node I/O responsibilities):** Each node's read/write behavior is a functional property. Given any valid partial state as input, after node execution the expected output field must be populated. These are properties — they apply for all valid inputs, not just one example.

**4.1–4.5 (HITL routing):** Routing decisions are deterministic functions of `hitl_action`. These are properties — for any state with a given `hitl_action`, the routing function must always return the correct next node.

**5.1–5.2 (Final state completeness):** After a full workflow run, the state must contain all populated fields. This is a property over all valid transcripts.

**Property Reflection:**
- 3.1–3.6 (node I/O) each test a different node, so they are not redundant — each is kept separate.
- 4.1–4.4 (HITL routing per action) can be consolidated into one property: "for any HITL node and any action value, the routing function returns the correct next node."
- 5.1 and 5.2 can be combined: the compiled graph must exist and the final state must be complete.

---

### Property 1: State fields are always present after node execution

*For any* valid `AgentState` passed to a node function, after the node executes, the state field that node is responsible for writing must be a non-empty dict (or non-empty string for `feedback`).

**Validates: Requirements 3.1, 3.2, 3.3, 3.4, 3.5, 3.6**

---

### Property 2: HITL routing is deterministic

*For any* `AgentState` where `hitl_action` is set to one of `"approve"`, `"edit"`, or `"regenerate"`, the conditional routing function must always return the same next-node string for the same action value, regardless of other state field values.

**Validates: Requirements 4.1, 4.2, 4.3, 4.4**

---

### Property 3: State serialization round-trip

*For any* `AgentState` dict, serializing it to JSON and deserializing it back must produce an equivalent dict with identical keys and values.

**Validates: Requirements 1.1–1.8, 5.1**

---

### Property 4: Workflow graph completeness

*For any* compiled workflow graph, the set of registered node names must contain all expected nodes: `task_agent`, `hitl_1`, `planning_agent`, `feasibility_agent`, `hitl_2`, `report_agent`.

**Validates: Requirements 2.1, 2.2, 2.3**

---

## Error Handling

| Scenario | Handling |
|---|---|
| Agent node raises an exception | Exception propagates up; the caller (frontend) catches and displays the error |
| HITL node receives an unknown `hitl_action` | Routing function defaults to `END` to avoid infinite loops |
| State field is missing when a node reads it | Node should check for the field and raise a descriptive `ValueError` |
| Workflow invoked without a `transcript` | Task Agent node raises `ValueError("transcript is required")` |

---

## Testing Strategy

### Property-Based Testing Library

**`hypothesis`** — the standard Python PBT library. Each property test runs a minimum of 100 iterations.

Each property-based test must be tagged with a comment in this exact format:
`# Feature: langgraph-orchestration, Property {N}: {property_text}`

### Unit Tests

- Test that `AgentState` can be constructed with all fields, partial fields, and empty dict.
- Test each HITL routing function with all four action values.
- Test that the compiled graph has the expected nodes registered.
- Test that an unknown `hitl_action` routes to `END`.

### Property-Based Tests

- **Property 1:** Use `hypothesis` to generate random valid state dicts, pass them through stub node functions, assert the output field is populated.
- **Property 2:** Use `hypothesis` to generate `hitl_action` values from `["approve", "edit", "regenerate"]`, assert routing function always returns the same result.
- **Property 3:** Use `hypothesis` to generate arbitrary `AgentState`-shaped dicts, serialize to JSON and back, assert equality.
- **Property 4:** Run once (example test) — inspect compiled graph node names.

Both unit tests and property tests are complementary. Unit tests catch specific wiring bugs; property tests verify that routing and state contracts hold across all inputs.
