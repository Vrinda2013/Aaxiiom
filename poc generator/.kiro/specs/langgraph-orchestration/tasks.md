# Implementation Plan

- [x] 1. Implement AgentState schema in `state_schema.py`





  - Define `AgentState` as a `TypedDict` with `total=False` containing all 9 fields: `transcript`, `requirements`, `approved_requirements`, `plan`, `feasibility`, `approved_plan`, `report`, `feedback`, `hitl_action`
  - Add type annotations for all fields (`str`, `dict`, `Optional`)
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8_

- [ ]* 1.1 Write property test for state serialization round-trip
  - **Property 3: State serialization round-trip**
  - Use `hypothesis` to generate arbitrary AgentState-shaped dicts, serialize to JSON and back, assert equality
  - Tag: `# Feature: langgraph-orchestration, Property 3: State serialization round-trip`
  - **Validates: Requirements 1.1–1.8**

- [x] 2. Implement stub node functions for all agents in `workflow.py`


  - Create stub functions: `task_agent_node`, `hitl_1_node`, `planning_agent_node`, `feasibility_agent_node`, `hitl_2_node`, `report_agent_node`
  - Each stub reads its expected input field(s) from state and writes a placeholder dict to its output field
  - Stubs will be replaced by real agent imports later
  - _Requirements: 2.4, 3.1, 3.2, 3.3, 3.4, 3.5, 3.6_



- [ ] 3. Implement HITL routing functions in `workflow.py`
  - Write `route_hitl_1(state)` — returns `"planning_agent"` for approve/edit, `"task_agent"` for regenerate
  - Write `route_hitl_2(state)` — returns `"report_agent"` for approve/edit, `"planning_agent"` for regenerate
  - Unknown action defaults to the downstream node (treated as approve)
  - _Requirements: 4.1, 4.2, 4.3, 4.4_

- [ ]* 3.1 Write property test for HITL routing determinism
  - **Property 2: HITL routing is deterministic**
  - Use `hypothesis` to sample `hitl_action` from `["approve", "edit", "regenerate"]`, assert routing always returns the same next node for the same action


  - Tag: `# Feature: langgraph-orchestration, Property 2: HITL routing is deterministic`
  - **Validates: Requirements 4.1, 4.2, 4.3, 4.4**

- [ ] 4. Wire the LangGraph StateGraph in `workflow.py`
  - Create `StateGraph(AgentState)`
  - Register all 6 nodes with `graph.add_node()`
  - Add sequential edges: `START → task_agent`, `task_agent → hitl_1`, `planning_agent → feasibility_agent`, `feasibility_agent → hitl_2`, `report_agent → END`
  - Add conditional edges for `hitl_1` using `route_hitl_1` and for `hitl_2` using `route_hitl_2`
  - Compile graph: `app = graph.compile()`
  - _Requirements: 2.1, 2.2, 2.3, 2.4_

- [x]* 4.1 Write example test for workflow graph completeness




  - **Property 4: Workflow graph completeness**
  - Inspect `app.nodes` (or equivalent) and assert all 6 expected node names are present
  - Tag: `# Feature: langgraph-orchestration, Property 4: Workflow graph completeness`
  - **Validates: Requirements 2.1, 2.2, 2.3**

- [ ] 5. Checkpoint — Ensure all tests pass, ask the user if questions arise.

- [ ] 6. Replace stub node functions with real agent imports
  - Import `run_task_agent` from `backend.agents.task_agent` and wrap in `task_agent_node`
  - Import planning agent function (once implemented) and wrap in `planning_agent_node`
  - Import feasibility agent function (once implemented) and wrap in `feasibility_agent_node`
  - Import report agent function (once implemented) and wrap in `report_agent_node`


  - HITL nodes remain as pass-through functions that read `hitl_action` from state (set by frontend)
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6_




- [ ]* 6.1 Write property test for node output completeness
  - **Property 1: State fields are always present after node execution**
  - Use `hypothesis` to generate valid partial state dicts, pass through each node function, assert output field is non-empty
  - Tag: `# Feature: langgraph-orchestration, Property 1: State fields always present after node execution`
  - **Validates: Requirements 3.1, 3.2, 3.3, 3.4, 3.5, 3.6**

- [ ] 7. Expose compiled graph for frontend consumption
  - Ensure `workflow.py` exports `app` at module level
  - Add a `run_workflow(transcript: str) -> AgentState` helper function that invokes `app` with initial state `{"transcript": transcript}` and returns the final state
  - _Requirements: 5.1, 5.2_

- [ ] 8. Final Checkpoint — Ensure all tests pass, ask the user if questions arise.
