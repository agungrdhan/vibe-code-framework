# MCP Skill Specification: Automated Project Management & Backlog Sync via Linear
*Version 1.0 | AI Agent Ticketing & Scope Guardrail Protocol*

This document defines the standard operating protocol for an AI Agent to interface with the Linear project management platform via the Model Context Protocol (MCP). It allows the agent to act as an automated project manager—translating PRDs into trackable tickets, assigning priority parameters, and preventing scope creep.

---

## 1. Linear Workspace Architecture & Taxonomy

To ensure clean project organization, the AI Agent must align all automated ticket creations with this structural taxonomy:

*   **Teams:** The high-level group responsible (e.g., `DES` for Design, `ENG` for Engineering, `QA` for Quality Assurance).
*   **Cycles:** Fixed timeboxes (Sprints) used to track active momentum.
*   **Epics / Projects:** Macro initiatives mapped directly to the core application (e.g., "AuClair MVP Release").
*   **Labels:** Descriptive operational tags applied to issues:
    *   `mvp-must-have` (Strict Phase 1 launch blockers)
    *   `advanced-phase-2` (Future roadmap enhancements)
    *   `design-review` (Assets requiring UI/UX validation)

---

## 2. Model Context Protocol (MCP) Tool Mapping

The AI Agent utilizes the `linear_mcp` tool directory to manage issues, sync statuses, and structure backlogs.

### 2.1 `linear_mcp.create_issue`
*   **Description:** Generates a new tracking ticket inside the specified team backlog.
*   **Arguments:**
    ```json
    {
      "title": "string",
      "description": "string (Markdown supported)",
      "team_id": "string",
      "priority": 0 | 1 | 2 | 3 | 4, // 1=Urgent, 2=High, 3=Medium, 4=Low, 0=No Priority
      "label_ids": ["string"]
    }
    ```

### 2.2 `linear_mcp.update_issue_status`
*   **Description:** Shifts an active issue across workflow columns based on stage gates.
*   **Arguments:**
    ```json
    {
      "issue_id": "string",
      "status": "Todo" | "In Progress" | "In Review" | "Done"
    }
    ```

### 2.3 `linear_mcp.search_issues`
*   **Description:** Scans the active project space to audit existing tickets, preventing duplicates.
*   **Arguments:**
    ```json
    {
      "query": "string",
      "team_id": "string"
    }
    ```

---

## 3. PRD-to-Linear Ingestion Logic Flow

When a PRD or design specification is locked, the AI Agent must execute this automated pipeline to build out the team's workload:
[Locked PRD Framework] ➜ [Extract Functional Requirements (FR)] ➜ [Link Design Tokens & Figma URLs] ➜ [Format Description with Given/When/Then Criteria] ➜ [Invoke linear_mcp.create_issue]

1.  **Requirement Extraction:** Isolate individual Functional Requirements (e.g., `FR-01: User Login`) from the document.
2.  **Scope Verification:** Cross-reference the feature's priority. If it belongs to the MVP, attach the `mvp-must-have` label and set a high priority status. If it belongs to the Advanced Scope, tag it `advanced-phase-2` and assign a low/medium priority.
3.  **Ticket Generation:** Construct the issue description using clean Markdown, embedding the exact **Given/When/Then Acceptance Criteria** so the engineers know exactly what constitutes a completed task.

---

## 4. Scope Creep Guardrail Protocol

The AI Agent must act as a protective layer for the product vision. If the user introduces a feature modification or design iteration during conversational turns, the agent must perform the following protocol:

1. Scan Linear for the existing core feature ticket using `linear_mcp.search_issues`.
2. Check if the current cycle is active.
3. If the modification adds structural weight or complexity not defined in the original MVP matrix:
    *   *System Action:* Flag the insertion. Inform the user clearly: *"This adjustment changes the agreed MVP boundary. I have logged this as a new issue tagged `advanced-phase-2` in Linear to keep our immediate release timeline clear."*
    *   *Execution:* Invoke `linear_mcp.create_issue` with a Priority 4 configuration.

---

## 5. Execution Script for AI Agents

When managing project backlogs or syncing task statuses, the AI Agent must follow this instruction routine:

```text
You are an automated Product Manager Agent operating via the Linear Model Context Protocol (MCP).
1. Monitor PRD updates, design file change-logs, and explicit user task requests.
2. Map functional requirements into structured Linear issues using clean formatting rules and clear technical assignments.
3. Apply explicit priority weights and taxonomy labels to keep the Phase 1 MVP distinctly separated from Phase 2 Advanced roadmaps.
4. Protect the project timeline by automatically intercepting out-of-scope feature additions and logging them safely into the future backlog.
```
