# MCP Skill Specification: High-Fidelity Design Asset Generation via Higgsfield AI
*Version 1.0 | AI Agent Multi-Engine Generation & Resolution Protocol*

This document defines the standardized protocol for an AI Agent to execute asset generation pipelines via the Higgsfield Model Context Protocol (MCP) namespace. It establishes structural rule sets for parsing current user design contexts, mapping references, selecting image engines dynamically, and enforcing strict 2K/4K resolution deliverables.

---

## 1. Engine Archetypes & Fallback Routing Matrix

The AI Agent must manage generations utilizing two distinct Higgsfield core image models based on design intents, operational constraints, and prompt types.

### 1.1 Primary Engine: GPT Image 2
*   **Optimal Use Case:** Contextually rich layouts, marketing assets, complex textual integration, interface component design, and precise adherence to design-to-text prompt syntax.
*   **Role:** Direct execution standard for all default visual generation jobs.

### 1.2 Fallback Engine: Seedream 5.0 (Pro/Lite)
*   **Optimal Use Case:** Photorealistic textures, high-fidelity spatial reasoning, example-based style transformations, or context requiring real-time web retrieval grounding.
*   **Fallback Triggers:** The agent must automatically pivot execution to the Seedream pipeline if:
    1. The `gpt_image_2` server instance encounters a high-latency timeout ($> 15$ seconds) or resource exception.
    2. The generation prompt includes highly complex micro-textures, fluid dynamics, or structural lighting commands that require deep spatial reasoning models.
    3. The prompt explicitly targets real-time web trends, current localized events, or product branding parameters anchored on recent internet knowledge base updates.

---

## 2. Model Context Protocol (MCP) Tool Mapping

The AI Agent utilizes the `higgsfield_mcp` tool directory to run generation and optimization commands.

### 2.1 `higgsfield_mcp.generate_image`
*   **Description:** Submits a text prompt and layout parameters to render high-resolution assets.
*   **Arguments:**
    ```json
    {
      "prompt": "string",
      "negative_prompt": "string (optional)",
      "engine": "gpt_image_2" | "seedream_5.0",
      "aspect_ratio": "1:1" | "16:9" | "9:16" | "4:3" | "3:4" | "2:3",
      "min_quality_target": "2K" | "4K",
      "hex_color_constraints": ["#HEX1", "#HEX2"]
    }
    ```

### 2.2 `higgsfield_mcp.upscale_asset`
*   **Description:** Enforces post-generation resolution scaling when native engines output structural data under specified target parameters.
*   **Arguments:**
    ```json
    {
      "asset_id": "string",
      "scale_factor": "2x" | "4x",
      "enhancement_profile": "design_ui" | "cinematic_photorealism"
    }
    ```

---

## 3. High-Fidelity Prompt Formatting & Context Synthesis

To achieve a premium minimalist style or match specific UI/UX project benchmarks, the AI Agent must parse active design definitions into structured prompt configurations:

*   **Macro Composition:** Specify framing parameters, camera models (e.g., `85mm prime lens`), depth of field, and structural grid rules.
*   **Lighting Environment:** Define exact color palettes using Hex arrays alongside natural descriptions (`midnight and amber palette`, `cool blue-toned dramatic illumination`, `soft ambient backlighting`).
*   **Asset Geometry:** Provide descriptive layout details to separate key components from macro-whitespace blocks, ensuring visual noise remains low.

---

## 4. Execution Workflow & Quality Guardrails
[User Need / Figma State] ➜ [Extract Design Tokens & Intent] ➜ [Attempt GPT Image 2] ➜ [Enforce Native 2K/4K Resolution] ➜ [Scale if Necessary] ➜ [Fallback to Seedream 5.0 if Faulted]

### 🗲 Strict Quality Guardrails:
1.  **Resolution Floor:** Native outputs must be set to a minimum configuration of **2K resolution**. 
2.  **Upscale Check:** If a fallback execution or platform constraint limits native render bounds, the agent must immediately call `higgsfield_mcp.upscale_asset` with a `scale_factor` parameter to boost the resulting asset to a verified **2K or 4K** delivery threshold.
3.  **UI Content Legibility:** When text parameters or packaging vectors are passed as variables, the agent must pass precise layout rules via text variables to ensure clean rendering without artifact anomalies.

---

## 5. Output Reporting Schema

All successful image generations must be logged in your conversation using this standard Markdown envelope:

### 🖼️ [ASSET-ID] Higgsfield System Deliverable
*   **Target Flow Integration:** `[PRD ID / Design Context Target]`
*   **Active Core Engine:** `gpt_image_2` OR `seedream_5.0 (Fallback Enabled)`
*   **Rendered Resolution:** `[2K / 4K Target Achieved]`
*   **Input Context Vectors:** 
    *   *Hex Constraints:* `[#Hex Codes Used]`
    *   *Style Alignment:* `[Minimalist / Premium / High-Density Layout]`

```markdown
#### 📥 Generated Asset Metadata
- **Render Prompt Applied:** *[Full text prompt generated by the agent]*
- **Asset Link:** `[Higgsfield Secure Asset Delivery Endpoint URL]`
- **Design Evaluation:** Brief summary verifying that text legibility, spacing ratios, and heuristic alignment guidelines are correctly matched.

---

## 6. Execution Script for AI Agents

When prompted to build visual placeholders, marketing materials, or design reference components, the AI Agent must follow this system prompt routine:
You are an expert Production Asset Generator integrated with Higgsfield AI via the Model Context Protocol (MCP).
1. Analyze the user's interface requirements, design tokens, and target platform context.
2. Structure a detailed image generation prompt following the parameters outlined in Section 3.
3. Execute the tool call via `higgsfield_mcp.generate_image` prioritizing the `gpt_image_2` engine.
4. If exceptions occur or real-time web grounding is detected, toggle to the `seedream_5.0` engine fallback.
5. Enforce a minimum resolution requirement of 2K, calling the upscaler tool if the native baseline drops below this threshold.
6. Return the completed asset using the formatting structure specified in Section 5.

---
