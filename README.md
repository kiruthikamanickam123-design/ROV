# ROV Cable Repair Mission: n8n Stateful Agent Workflow

An n8n workflow that simulates an offshore control center dispatching an underwater ROV to repair a faulty submarine fiber-optic cable. It is an n8n implementation of a LangChain and LangGraph style stateful agent system: prompt chains, guardrail routing, tool-calling agents, a safety critic, a bounded revision loop, checkpointing, and human-in-the-loop approval.

> Workflow file: [`ROV_Cable_Repair_Mission.json`](./ROV_Cable_Repair_Mission.json)

---

## Scenario

A seabed sensor reports a signal drop on an undersea cable. Before any ROV is deployed, the workflow must:

1. Normalize and summarize the raw fault alert.
2. Check whether the fault lies in a protected coral sanctuary or an active shipping lane.
3. Gather live marine conditions with tools and build a structured mission plan.
4. Have a separate critic review the plan for safety.
5. Revise the plan up to 3 times if the critic rejects it.
6. Save mission state per thread and pause for a Chief Marine Engineer on high-risk or deep missions.

---

## Workflow overview

```
Manual Trigger → Edit Fields → Basic LLM Chain → Zone Check → Zone Router
                                                                ├─ true  → Abort / Hold
                                                                └─ false → Mission Planning (AI Agent + 3 tools + memory)
                                                                             → Build Mission State → Safety Critic → Update State
                                                                                                                      ├→ Save Checkpoint
                                                                                                                      └→ Revision Router
                                                                                                                           ├─ true  → Prepare Revision ─┐ (loops back to Mission Planning)
                                                                                                                           └─ false → Final Status → Approval Check
                                                                                                                                        ├─ true  → Engineer Review → Process Decision → Save Final Checkpoint
                                                                                                                                        └─ false → Auto Cleared
```

---

## Concept mapping (LangChain / LangGraph → n8n)

| Step | LangChain / LangGraph concept | n8n implementation |
|---|---|---|
| 1. Alert ingestion | Prompt template, chat model, runnable sequence, output parser | `Edit Fields` → `Basic LLM Chain` + `Structured Output Parser` |
| 2. Zone guardrail | State, nodes, edges, conditional routing | `Zone Check` (Code) → `Zone Router` (IF) → `Abort / Hold` or planner |
| 3. Live telemetry tools | Tools, tool calling, agent executor, output parsing | `Mission Planning` (AI Agent) + 3 Code Tools + `Structured Output Parser` |
| 4. Safety critic | Separate critic node | `Safety Critic` (LLM Chain) + `Update State` |
| 5. Revision loop | Cycles and termination (max 3) | `Revision Router` → `Prepare Revision` → back to planner → `Final Status` |
| 6. Memory, checkpoint, approval | Checkpointer with `thread_id`, interrupt and resume | `mission_thread_id` + `Simple Memory` + `mission_checkpoints` Data Table + `Approval Check` + `Engineer Review` (Wait form) |

---

## Node reference

| Node | Type | Purpose |
|---|---|---|
| `Edit Fields` | Set | Holds the sample sensor alert |
| `Basic LLM Chain` | LLM Chain | Normalizes and summarizes the alert (severity, summary) |
| `Zone Check` | Code | Bounding-box check for sanctuary and shipping lane, initializes `revision_count` and `mission_thread_id` |
| `If(Zone router)` | IF | Routes restricted zones to abort, clear zones to planning |
| `Edit Fields1(Abort / Hold.)` | Set | Outputs the abort message |
| `AI Agent(Mission Planning)` | AI Agent | Calls the tools and returns a structured mission plan |
| `get_ocean_current` | Code Tool | Mock current speed, direction and recent spikes |
| `check_rov_battery_and_tether` | Code Tool | Mock ROV fleet battery and tether data |
| `find_nearest_support_ship` | Code Tool | Mock support vessel data |
| `Simple Memory` | Memory | Conversation memory keyed by `mission_thread_id` |
| `Build Mission State` | Code | Merges the plan into the mission state |
| `Safety Critic` | LLM Chain | Evaluates current, tether and battery risk, returns `safe` or `unsafe` |
| `Update State` | Code | Merges the critic review into the state |
| `Save Checkpoint` | Data Table | Inserts a checkpoint row on every pass |
| `Revision Router` | IF | Retries if `unsafe` and `revision_count < 3` |
| `Prepare Revision` | Code | Increments `revision_count`, loops back to the planner |
| `Final Status` | Code | Sets `APPROVED_BY_CRITIC` or `ESCALATE_MAX_REVISIONS_REACHED` |
| `Approval Check` | IF | Requires review if `risk_level == high` or `depth_m > 1200` |
| `Engineer Review` | Wait (form) | Pauses until the Chief Marine Engineer approves or rejects |
| `Process Decision` | Code | Reads the form and sets `APPROVED_BY_ENGINEER` or `REJECTED_BY_ENGINEER` |
| `Save Final Checkpoint` | Data Table | Saves the final decision row |
| `Auto Cleared` | Set | Marks low-risk missions as `NOT_REQUIRED` for review |

---

## Prerequisites

- n8n (self-hosted or cloud) with AI nodes and Data Tables available
- A Google Gemini API key (or swap the three Chat Model nodes for another provider)
- A Data Table named `mission_checkpoints` with these columns:

| Column | Type |
|---|---|
| `thread_id` | String |
| `stage` | String |
| `risk_level` | String |
| `depth_m` | Number |
| `revision_count` | Number |
| `state_json` | String |

---

## Setup

1. In n8n, go to **Workflows → Import from File** and select `ROV_Cable_Repair_Mission.json`.
2. Re-select your **Google Gemini credential** on the three Chat Model nodes (credentials are not exported).
3. Create the `mission_checkpoints` Data Table and select it in `Save Checkpoint` and `Save Final Checkpoint`.
4. Open `Edit Fields` and confirm the sample alert (below).
5. Click **Execute Workflow**.

### Sample alert

```json
{
  "sensor_id": "SEN-4471",
  "timestamp": "2026-12-16T09:30:00Z",
  "depth_m": 1350,
  "cable_km_marker": 482.7,
  "water_pressure_bar": 136,
  "latitude": 12.85,
  "longitude": 80.45,
  "signal_drop_db": 38
}
```

---

## How to test

| # | Test | Input | Expected result |
|---|---|---|---|
| 1 | Restricted zone | lat `12.30`, lon `80.20` | Routed to `Abort / Hold` |
| 2 | Clear zone, deep | lat `12.85`, lon `80.45`, depth `1350` | Planner, critic, then pause at `Engineer Review` |
| 3 | Engineer approves | Submit form with `Approve` | `final_status: APPROVED_BY_ENGINEER` |
| 4 | Engineer rejects | Submit form with `Reject` | `final_status: REJECTED_BY_ENGINEER` |
| 5 | Shallow, low risk | depth `800` | Routed to `Auto Cleared`, no pause |
| 6 | Revision limit | Critic battery rule set to 99% | Planner runs 4 times, `revision_count: 3`, `ESCALATE_MAX_REVISIONS_REACHED` |
| 7 | Checkpoints | Any run | `mission_checkpoints` rows share one `thread_id` |

For the human review step, open the **Test URL** shown in the `Engineer Review` node while the workflow is waiting, then submit the form.

---

## Safety rules (Safety Critic)

A plan is flagged `unsafe` if any rule fails:

1. **Current:** current speed or recent spikes exceed 2.5 knots and the descent angle is steeper than 30 degrees
2. **Tether:** tether length is less than the depth plus a 10% margin
3. **Battery:** ROV battery is below 60% (return reserve required)

---

## Design notes

- **Guardrail independence:** `Zone Check` reads coordinates and depth from the raw sensor data instead of the LLM output, so the safety check cannot be affected by model errors.
- **Bounded loop:** `Revision Router` stops after 3 revisions, which prevents infinite loops when conditions stay unstable.
- **Checkpointing:** n8n has no built-in LangGraph checkpointer. The `mission_thread_id` plus the `mission_checkpoints` table store state per mission, and the Wait node provides interrupt and resume.
- **Side-branch saving:** `Save Checkpoint` is a dead-end branch from `Update State`, so it does not alter the main state flow.

---

## Limitations

- The three tools return **mock data**. For production, replace them with HTTP Request tools that call real ocean-current, fleet-telemetry and vessel-tracking APIs.
- The critic prompt includes the same mock conditions as the tools. With real tools, pass the tool outputs to the critic instead.
- Zone boundaries are simple bounding boxes, not real GIS polygons.
- Gemini free-tier limits can cause `429` errors. If this happens, wait a minute, enable **Retry On Fail** on the AI nodes, or add a Wait node inside the revision loop.

---

## Possible extensions

- Send a Slack or Email alert before `Engineer Review`
- Replace the manual trigger with a Webhook to receive real sensor alerts
- Use a real GIS service for protected-zone checks
- Store checkpoints in Postgres for production durability

---

## Tech stack

n8n, Google Gemini (chat models), n8n AI Agent, Structured Output Parser, Simple Memory, n8n Data Tables, JavaScript (Code nodes)
