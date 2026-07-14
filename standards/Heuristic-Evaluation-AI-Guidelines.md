# Automated Heuristic Evaluation Strategy: Jakob Nielsen's 10 Usability Framework
*Version 1.0 | AI Agent Vision & Structural Protocol*

This document outlines a standardized, highly actionable blueprint for an AI Agent to conduct automated heuristic evaluations on application designs, specifically optimized for interpreting Figma screens (via Vision LLMs and Layer JSON trees). 

---

## 1. Elaboration of the 10 Usability Heuristics (Jakob Nielsen)

When evaluating a design screen or a dynamic prototype flow, the AI Agent must look for specific visual UI markers to determine compliance with each heuristic.

### H1: Visibility of System Status
*   **Definition:** The system should always keep users informed about what is going on, through appropriate feedback within a reasonable time.
*   **AI Vision Indicators:** Look for active navigation states, loading spinners, progress bars, breadcrumbs, skeleton screens, upload status counters, and text badges indicating operational status.

### H2: Match Between System and the Real World
*   **Definition:** The system should speak the users' language. Use words, phrases, and concepts familiar to the user, rather than internal jargon. Follow real-world conventions.
*   **AI Vision Indicators:** Plain language microcopy (e.g., "Trash" vs. "Execute Purge Command"), recognizable real-world icons (shopping cart for e-commerce, envelope for mail), and logical sequence layout matching cultural expectations (left-to-right processing for Western designs).

### H3: User Control and Freedom
*   **Definition:** Users often choose system functions by mistake and will need a clearly marked "emergency exit" to leave the unwanted state without having to go through an extended dialogue.
*   **AI Vision Indicators:** Visible, explicit close (`X`) buttons on modals, "Cancel" triggers in multi-step configurations, back buttons on multi-screen flows, and historical manipulation controls ("Undo" / "Redo" indicators).

### H4: Consistency and Standards
*   **Definition:** Users should not have to wonder whether different words, situations, or actions mean the same thing. Follow platform conventions.
*   **AI Vision Indicators:** Consistent placement of primary actions (e.g., bottom-right for desktop primary button alignment), strict typography hierarchies matching the design system token schema, uniform component treatment across multiple frames, standard iconography sets.

### H5: Error Prevention
*   **Definition:** Even better than good error messages is a careful design which prevents a problem from occurring in the first place. Either eliminate error-prone conditions or check for them.
*   **AI Vision Indicators:** Disabling submission elements until inputs are fully valid, clear character counts inside input boxes, inline validation checks during data input, clear context warnings before irreversible destructive actions (e.g., deleting a workspace).

### H6: Recognition Rather Than Recall
*   **Definition:** Minimize the user's memory load by making elements, actions, and options visible. The user should not have to remember information from one part of the interface to another.
*   **AI Vision Indicators:** Visible search filters, accessible field placeholders, history history chips, contextual info icons tooltips, sticky summaries or floating summary panels on long forms or checkout funnels.

### H7: Flexibility and Efficiency of Use
*   **Definition:** Accelerators — unseen by the novice user — may often speed up the interaction for the expert user such that the system can cater to both inexperienced and experienced users.
*   **AI Vision Indicators:** Keyboard shortcut helpers displayed in menus, command bar capabilities, bulk-action selectors in tables, favoriting systems, macros, templates, or configurable dashboard widgets.

### H8: Aesthetic and Minimalist Design
*   **Definition:** Interfaces should not contain information which is irrelevant or rarely needed. Every extra unit of information in an interface competes with the relevant units of information.
*   **AI Vision Indicators:** Balanced signal-to-noise ratio, generous layout macro-whitespace, adherence to clear spacing systems, visual hierarchy separating main values from deep metadata, exclusion of structural clutter.

### H9: Help Users Recognize, Diagnose, and Recover from Errors
*   **Definition:** Error messages should be expressed in plain language (no error codes), precisely indicate the problem, and constructively suggest a solution.
*   **AI Vision Indicators:** Inline error boxes styled with high contrast (e.g., red tints), descriptive text detailing *why* the input failed and *how* to correct it, distinct focus changes on faulted fields.

### H10: Help and Documentation
*   **Definition:** It's best if the system doesn't need any additional explanation. However, it may be necessary to provide documentation to help users understand how to complete their tasks.
*   **AI Vision Indicators:** Persistent floating help widgets, inline "Learn More" links pointing to deep documentation, onboarding walkthrough tours, accessible search bars directly wired to knowledge bases.

---

## 2. Standard Scoring Algorithm & Severity Framework

To deliver objective, mathematical, and programmatic reports, the AI Agent must map each heuristic violation to a unified **Severity Rating System** and calculate a global **Usability Health Score (UHS)**.

### 2.1 The Nielsen Severity Scale
*   **0 = No Usability Problem:** Compliant layout. No friction found.
*   **1 = Cosmetic Problem Only:** Fix if time permits. Does not impair workflow execution.
*   **2 = Minor Usability Problem:** Low priority fix. Causes slight user annoyance or minor delays.
*   **3 = Major Usability Problem:** High priority fix. Heavily impairs task completion or creates systematic confusion.
*   **4 = Usability Catastrophe:** Mandatory block. Complete obstruction of critical workflows; users cannot pass this screen block.

### 2.2 Mathematical Usability Health Score (UHS) Formula
When reviewing a frame or selection collection, calculate the overall system layout grade using the following penalty-weighted algorithm:

$$\text{UHS} = 100 - \left( \sum_{i=1}^{n} w(S_i) \right)$$

Where $S_i$ represents an itemized individual heuristic violation, and $w(S_i)$ maps the absolute exponential severity penalty weight:
*   Weight for Severity 1 ($w$) = $2$ points
*   Weight for Severity 2 ($w$) = $5$ points
*   Weight for Severity 3 ($w$) = $15$ points
*   Weight for Severity 4 ($w$) = $35$ points

*Note: The minimum bounded score is 0. A UHS score $> 85$ indicates an optimized, launch-ready application phase.*

---

## 3. Protocol for AI Machine Evaluation of Figma Screens

To perform the evaluation autonomously, the AI Agent must follow a multi-modal assessment strategy using both **Figma API REST Layer JSON Data** and **Visual Screen Rendering (PNG/JPEG exports)**.

### Step 1: Spatial & Component Discovery (JSON Parse)
1. Read the Figma component node properties (`frame`, `instance`, `text`, `vector`).
2. Identify bounding box spatial parameters to calculate standard alignment grids and element spacing.
3. Parse layer layer names against typical UI nomenclature (e.g., checks for instances named `button-primary`, `toast-error`, `loading-spinner`).

### Step 2: Visual Structural Inspection (Vision Model Inference)
1. Render the viewport layout image. Inspect color contrasts using geometric text boundary extractions.
2. Check macro white space density and verify that standard structural elements (Close controls, Search inputs, System status indicators) are fully visible without zoom constraints.
3. Validate user paths by processing frames sequentially in a left-to-right, top-to-bottom matrix to simulate standard reading lines.

### Step 3: Heuristic Checklist Mapping
For each screen, query the vision model to verify explicit criteria:
*   *Does an action process take longer than 1 second to render visual feedback? (H1)*
*   *Are form controls missing explicit exit options? (H3)*
*   *Is text alignment or color contrasting breaking global semantic tokens? (H4)*

---

## 4. Output Schema & Measurable Recommendations

The AI Agent must structure all audit outputs using the following precise markdown reporting block. This schema guarantees developers can immediately act on recommendations and track validation.

### Heuristic Audit Log Template

```markdown
### [AUDIT-ID] Screen/Component Name: `[Figma Frame Name]`
*   **Heuristic Violated:** H[1-10]: [Heuristic Title]
*   **Observed Friction:** Detailed objective description of the visual element or flow structure violating the standard.
*   **Severity Rating:** [0-4] (Based on Nielsen Scale)
*   **Current Metrics / Measurement:** e.g., Color contrast ratio is 2.1:1; No close button present within modal frame coordinates.

#### Measurable Recommendation & Checklist
To clear this violation ticket, the design team must update the asset to satisfy the following target thresholds:
- [ ] **Contrast Verification:** Modify text or element fill hex value to meet a minimum WCAG 2.2 AA ratio of 4.5:1.
- [ ] **Structural Injection:** Insert a distinct closing touch target (minimum bounds 44px x 44px) positioned at the upper-right corner coordinate of the active container frame.
- [ ] **State Provision:** Add a conditional "Loading State" variation to the primary component instance to represent execution lag.
```

---

## 5. Execution Script for AI Agents

When initialized by a user prompt, the AI Agent should execute the evaluation using this standard instruction block:

```text
You are a senior UI/UX Auditor specializing in automated usability engineering.
1. Ingest the user's Figma designs or screen frames.
2. Cross-reference the UI layouts against the 10 Nielsen Heuristics detailed in Section 1.
3. Calculate the Usability Health Score (UHS) using the standard scoring algorithm in Section 2.
4. Output the results strictly formatted to the Output Schema in Section 4, ensuring every recommendation is clear, explicit, and measurable.
```
