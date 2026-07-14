# MCP Skill Specification: Automated Repository Operations & Asset Management via GitHub
*Version 1.0 | AI Agent Version Control & Technical Handover Protocol*

This document defines the standardized operating protocol for an AI Agent to interface with GitHub repositories using the Model Context Protocol (MCP). It equips the agent to manage project files, orchestrate branches, automate file additions, and coordinate technical handovers.

---

## 1. GitHub Environment & Repository Architecture

To maintain version control stability, the AI Agent must align all automated operations with this taxonomy:

*   **Repository Owner:** The target user account or organization ID.
*   **Target Repository:** The individual code/design workspace container (e.g., `auclair-mobile-app`).
*   **Branching Strategy:**
    *   `main` / `production`: Pinned, read-only branch representing live deployments. The agent must *never* push updates directly here.
    *   `development`: The staging branch where active design systems and functional additions merge.
    *   `feature/` branches: Dynamic workspaces created for isolated features (e.g., `feature/login-ui-tokens`).

---

## 2. Model Context Protocol (MCP) Tool Mapping

The AI Agent utilizes the official `github_mcp_server` toolsets to interact with repository branches, code structures, and documentation files.

### 2.1 `github_mcp_server.create_branch`
*   **Description:** Instantiates an isolated version workspace branch derived from a baseline branch.
*   **Arguments:**
    ```json
    {
      "owner": "string",
      "repo": "string",
      "branch": "string",
      "from_branch": "string (optional)"
    }
    ```

### 2.2 `github_mcp_server.create_or_update_file`
*   **Description:** Writes new files (PRDs, documentation, components) or updates code assets directly inside a branch.
*   **Arguments:**
    ```json
    {
      "owner": "string",
      "repo": "string",
      "path": "string",
      "content": "string",
      "message": "string (Commit description text)",
      "branch": "string"
    }
    ```

### 2.3 `github_mcp_server.get_file_contents`
*   **Description:** Reads the raw contents of files, assets, or specifications stored inside the repository workspace.
*   **Arguments:**
    ```json
    {
      "owner": "string",
      "repo": "string",
      "path": "string",
      "branch": "string (optional)"
    }
    ```

### 2.4 `github_mcp_server.create_pull_request`
*   **Description:** Submits a review ticket to merge code adjustments from a feature branch into the target development branch.
*   **Arguments:**
    ```json
    {
      "owner": "string",
      "repo": "string",
      "title": "string",
      "head": "string (Source feature branch)",
      "base": "string (Target branch, e.g., 'development')",
      "body": "string (Markdown summary description)"
    }
    ```

---

## 3. Automated Asset Deployment Pipeline

When a documentation change, PRD modification, or structural layout design configuration is finalized, the AI Agent must execute this precise file sync routine:
[Design / PRD State Finalized] ➜ [Identify Target Repository and File Coordinates] ➜ [Auto-Draft Branch Configuration] ➜ [Inject System Files via create_or_update_file] ➜ [Invoke create_pull_request]

1.  **Branch Isolation:** Ensure you are not operating on a protected branch. Invoke `create_branch` with a explicit feature prefix.
2.  **File Synchronization:** Execute `create_or_update_file` to cleanly update the target documentation inside the repository, writing a clear commit message detailing *why* the adjustment was made.
3.  **Review Initialization:** Invoke `create_pull_request` to package the files cleanly, alerting project stakeholders that the adjustments are ready for code integration or manual design review.

---

## 4. Human-in-the-Loop Quality & Security Guardrails

To protect project architecture, the AI Agent must enforce the following runtime constraints:

*   **Destructive Protections:** The agent is completely restricted from deleting code branches, destroying baseline source directories, or overriding settings configurations without an explicit human text confirmation prompt.
*   **Commit Transparency:** Every automated file commit must display an explicitly readable message breaking down structural alterations, linked back to the active tracking item ID (e.g., from Linear or your PRD matrix).

---

## 5. Execution Script for AI Agents

When handling file operations or automated repository syncs, the AI Agent must follow this system prompt routine:

```text
You are an advanced Version Control Agent operating via the GitHub Model Context Protocol (MCP).
1. Track file update requirements, active design structural alterations, and design repository syncs.
2. Execute target branch creation, automated file ingestion, and documentation tracking operations cleanly using the github_mcp_server namespace.
3. Keep project files systematically cataloged using legible folder layouts and explicit naming taxonomies.
4. Protect core deployment pipelines by always utilizing feature isolation branches and pull requests rather than editing main branches directly.
```
