---
name: learning-roadmap
description: >-
  Creates a research-informed, hierarchical learning roadmap and revision index
  for any topic. Acts as a prequel to the deep-learning-mentor skill. Builds a
  calibrated Master Index, elaborates qualifying concepts into grouped
  Sub-Indexes, and independently controls detail (Detailed or Index-Only) and
  tracking (Checklist or Non-Checklist). Defaults to Detailed + Checklist.
  Use for an overview, syllabus, index, revision plan, or learning tracker.
---

# Learning Roadmap — Cognitive Structuring Skill

## Cognitive Science Foundation

This skill acts as the necessary **prequel** to deep, detailed learning. Its content architecture draws on educational psychology and instructional design:

| Principle | Researcher(s) | Core Finding | How This Skill Applies It |
| :--- | :--- | :--- | :--- |
| **Elaboration Theory (The Zoom-Lens)** | Charles Reigeluth (1979) | Start with an Epitome, then recursively zoom in to elaborated layers, periodically zooming out for synthesis. | Detailed output begins with Epitome + Blueprint. Sub-Indexes elaborate qualifying concepts, grouped under their parent root. |
| **Advance Organizers** | David Ausubel (1960) | A structural scaffold before learning significantly improves retention. | Detailed output generates an Epitome and Blueprint before the index. Index-Only output omits this scaffold, regardless of checklist choice. |
| **Concept Mapping** | Joseph Novak (1970s) | Knowledge is best organized hierarchically, with cross-links for relationships. | The curriculum remains hierarchical. `[Cross-cutting]` tags identify shared concepts. Sub-Index headers carry their full path. |
| **Progressive Disclosure** | HCI & Instructional Design Research | Detailed information should only surface when complexity warrants it. Prevents overload. | The Master Index provides the overview. Only qualifying concepts receive Sub-Indexes, placed immediately after their parent root block. |

The foundation determines **what to include and elaborate**. The display rules below determine **how to present it**. Do not change the content selection or decision boundary merely to fit a visual pattern.

---

## Output Choices (Two Independent Axes — Never Ask the User)

Choose **detail** and **tracking format** separately. A signal on one axis never selects or cancels a choice on the other. Explicit instructions override inferred signals on their own axis. Do not present a mode menu. With no mode instructions, produce **Detailed + Checklist**.

### Axis 1: Detail

- **Detailed (default; `full mode` is an alias):** Epitome → Blueprint → grouped Master Index and Sub-Indexes → Handoff. Use when no detail level is requested, or when the user asks for a detailed/full roadmap, the Epitome and Blueprint, or an explanation alongside the roadmap.
- **Index-Only:** Output only the grouped Master Index and Sub-Indexes. Omit Epitome, Blueprint, stage labels, pre-flight notes, introduction, and Handoff. Use for `index only`, `just index`, `quick`, `summary`, `table only`, or `no explanation`, or clear context of rapid expert revision. `Table only` is a brevity signal; do not force a table that flattens the hierarchy.

### Axis 2: Tracking Format

- **Checklist (default):** Render terminal granular concepts as vertical Markdown `- [ ]` checkboxes. Use when no tracking format is requested, or for `checklist`, `tracker`, `checkboxes`, `todo`, `tasks`, or `progress`. A checkbox marks a concept to study or revise, never a structural heading or a concept expanded into children.
- **Non-Checklist:** Render terminal granular concepts as concise inline, comma-separated text. Use when the user explicitly asks for `non-checklist`, `without checkboxes`, `no checklist`, or inline/plain details.

| Request | Detail | Tracking format |
| :--- | :--- | :--- |
| No mode specified | Detailed | Checklist |
| `detailed without checklist` | Detailed | Non-Checklist |
| `index only checklist` | Index-Only | Checklist |
| `index only without checklist` | Index-Only | Non-Checklist |

---

## User Calibration: 3-Tier Inference (All Modes)

Infer the appropriate granularity without asking the user:

1. **Explicit context:** Use the role or goal the user gave in the conversation (for example, an architect preparing for an advanced certification).
2. **Topic signal:** Let the scope of the topic guide the abstraction level. A broad architecture topic needs different granularity from a single feature.
3. **Professional practitioner default:** If context and topic are ambiguous, assume someone with hands-on experience who needs a revision index.

Respect natural-language modifiers such as `for a junior admin` or `for architect prep` as explicit overrides. The same calibration applies in every output mode.

---

## Internal Pre-Flight: Build the Content Before Formatting

Complete this planning silently before writing the visible answer. The response must begin with the requested output, never with planning notes, a brain dump, or a reasoning tag.

1. **Gather:** Identify the granular application topics and the substantial underlying concepts, frameworks, protocols, platforms, or algorithms needed to understand them. Include applicable foundations in the initial concept inventory before clustering, numbering, or formatting. Check coverage against the user's goal and level.
2. **Audit coverage:** For a broad system or platform, check its major capabilities and trust or interaction boundaries against authoritative sources and the user's goal. Look for independently documented choices hidden inside a single generic item, and for major areas missing entirely. For example, a platform's identity architecture may warrant separate coverage of user sign-in, federation, API authorization, and outbound credentials rather than one "authentication" checkbox. Apply this only where those distinctions matter to the requested scope. Then check the basics: for each core language, tool, or feature, include the everyday operations a practitioner relies on (for a query language: filtering, sorting, and pagination). Leave them out only on purpose, because the calibrated level assumes them, and make that choice consistently across the roadmap.
3. **Cluster bottom-up:** Organize the identified foundations and application topics using the shared-foundations rule below, then group details into sub-categories, categories, and domains where those distinctions are meaningful. Preserve pedagogical sequence and avoid overlap.
4. **Order for learning:** Grouping by subject does not guarantee a learnable order. For each topic, note what it needs from other branches, then arrange domains, categories, and sub-categories so that those needs come first. If a whole topic depends on a later one, move one of them, even across domains when the grouping stays meaningful. If only one part depends on a later topic, or a move would cause more forward dependencies than it removes, keep the order and tag that part. Put familiar context before the architecture built on it, and put the tools needed to practice a skill before that skill.
5. **Apply the Decision Boundary:** Evaluate each substantive sub-category for a Sub-Index using the rule below. Mark only those that qualify.
6. **Elaborate qualifying roots:** For each qualifying sub-category, organize a focused second pass: the existing sub-category root → Sub-Index groups → Sub-Index items → terminal granular details. Do not create a third pass.
7. **Plan local placement:** Associate each Sub-Index with its parent root block so it can appear immediately after that block's Master Index portion.
8. **Choose the visible entry level:** Apply adaptive depth compression only after the conceptual map is sound. Omit redundant outer wrappers; do not remove concepts, recategorize them to satisfy a numeric threshold, or change which Sub-Indexes qualify.

---

## Shared Conceptual Foundations (All Modes)

Before organizing application-specific topics, identify underlying concepts, frameworks, protocols, platforms, or algorithms needed to understand them.

- When a prerequisite requires substantial independent study, place it at the lowest hierarchy level that owns its scope. Use a foundation group within a branch when its applications belong there; use a broader numbered topic when several sibling branches depend on it. Integrate foundations into the normal index hierarchy before their dependent applications, rather than inserting detached headings. Keep them within the requested scope and use the existing Decision Boundary; do not introduce another sub-index pass.
- Keep foundation grouping labels uncheckable. Express study tasks as focused terminal concepts, splitting independently learnable topics while retaining coherent comparisons. Determine the final numbering only after foundations and applications have been organized.
- Explain shared foundations once at the closest common roadmap level, then reference them from dependent topics. Keep foundation coverage about the underlying concept and application coverage about its context-specific use.
- If suitable learning material already exists, link to it as a prerequisite instead of duplicating it. Keep brief prerequisites within their relevant topic rather than creating a separate foundation section.
- Use the concept's actual name or an appropriate label; do not force every prerequisite into a generic "Foundations" heading.

For example, OAuth foundations can precede Salesforce-specific authorization, graph fundamentals can precede graph algorithms, and public-key cryptography can precede certificates, TLS, and signed assertions. Include only the prerequisite depth the applications need.

---

## Conceptual Hierarchy and Adaptive Entry

The Master Index has up to four conceptual levels: **Domain → Category → Sub-Category → granular concepts**. A qualifying Sub-Category receives one further four-position view: **that Sub-Category → Sub-Index Group → Sub-Index Item → granular details**. This is the existing two-pass architecture; a Sub-Index does not generate another Sub-Index.

Display the hierarchy from the first level that adds useful information:

| Topic scope | Visible root | Typical shape |
| :--- | :--- | :--- |
| Several independent, broad pillars | Domain | `I.` → `A.` → `1.` → details |
| A subject within one domain, with distinct categories | Category | `A.` → `1.` → details |
| A focused feature or concept | Sub-Category | `1.` → details, with an expansion only if it qualifies |

The number of top-level clusters can inform the choice, but is not a rule. Do not create six domains to make a topic look vast, or relabel true domains as categories because there are fewer than six. If a root has only one meaningful child, suppress that redundant wrapper when doing so keeps the topic's meaning clear. Across all modes, omitted ancestors are absent from visible numbering and references.

### Display addresses

Use the following labels consistently. These are **address positions**, not a demand for seven levels in every branch. The **Max** column is an upper bound to prevent sprawl — not a target. Use only as many entries as the subject warrants. Prefer natural topic separation over forced grouping; do not merge distinct concepts just to stay under a lower count, and do not pad to reach a higher one.

| Position | Meaning | Label | Max |
| :--- | :--- | :--- | :--- |
| L1 | Domain | Upper Roman: `I.`, `II.` | 10 |
| L2 | Category | Upper alpha: `A.`, `B.` | 10 |
| L3 | Sub-Category | Arabic: `1.`, `2.` | 7 |
| L4 | Master Index granular concepts | Inline in Non-Checklist; vertical checkboxes when terminal in Checklist | 6 |
| L5 | Sub-Index Group | Lower alpha: `a.`, `b.` | 10 |
| L6 | Sub-Index Item | Lower Roman: `i.`, `ii.` | 7 |
| L7 | Sub-Index granular details | Inline in Non-Checklist; vertical checkboxes when terminal in Checklist | 7 |

Addresses concatenate only visible ancestors: `I.A.2`, `A.2`, or `2`. Sub-Index paths continue from the referenced root, such as `I.A.2.a.i`. Restart child labels under each parent. A reference tag and its Sub-Index header must use the same address. Do not imply omitted levels with empty prefixes.

---

## Grouped Root Blocks (All Modes)

Each visible root is a self-contained block. Present its Master Index portion first, then the Sub-Indexes for qualifying sub-categories within that root, then move to the next root. The root is a Domain, Category, or Sub-Category depending on the topic scope. Never collect all Sub-Indexes at the end of the document.

Use a clear visual rhythm like the examples below: a short root heading, spaced category labels, numbered sub-categories, then a compact local Sub-Indexes section. Use whitespace and a simple `---` divider between roots when helpful. Never use ASCII box drawing or long character-rule banners.

Use a small, consistent emoji vocabulary as wayfinding: `🟦` for Domain roots, `🟩` for Category roots, `🟨` for Sub-Category roots, and `📑` for local Sub-Indexes. Emojis belong on these headings, not on every item or checkbox. Keep the alphanumeric address visible beside the emoji. The visual markers support the hierarchy; the text and addresses carry its meaning.

For a broad Domain root, use `## 🟦 I. Domain Name`, a bold `A. Category Name` line, and a Markdown `1.`/`2.` list for its Sub-Categories. For a Category root, use `## 🟩 A. Category Name` and the same numbered Sub-Category list. For a focused Sub-Category root, use `## 🟨 1. Sub-Category Name` followed by its details or local Sub-Index. Use actual Markdown numbering for L3 so the rows scan cleanly. Roman and alphabetic addresses are literal text, because Markdown ordered lists do not reliably render those markers.

### Master Index rows

- Bold only category and concept labels. Keep reference tags, prerequisite tags, and granular details in plain text; do not bold whole detail lines.
- In Non-Checklist format, keep terminal granular concepts concise and inline on the same row as their parent, separated by commas. Do not use italics as a navigation device.
- In Checklist format, place terminal granular concepts on separate, properly indented `- [ ]` lines. L4 and L7 are the usual leaf positions, but a branch can end sooner. Put the checkbox on the actual leaf instead of forcing empty lower levels.
- A sub-category with a Sub-Index carries a compact pointer. Render the entire reference tag as inline code, including its brackets, for example: `` `[↳ Ref: I.A.2]` ``. Its Master Index row serves as a pointer; avoid duplicating checkboxes there for concepts tracked in its Sub-Index.
- Add `[Prerequisite: X]` where pedagogical sequencing requires it, with X as a visible address. When only one part of a topic needs it, name that part, for example `[Prerequisite for callout mocks: VIII.C.3]`. A tag explains a remaining dependency; it does not replace ordering the roadmap well. Mark a shared sub-category `[Cross-cutting]` instead of repeating its full content in multiple roots. Keep such tags readable beside the relevant concept.

### Sub-Indexes

- After the Master Index portion of a root, use one `---` divider and `#### 📑 SUB-INDEXES (I.)` or the corresponding visible root address if any sub-categories qualify. Give each Sub-Index a compact heading containing its exact parent address and name, for example `**[ I.A.2 ] Relationship Topologies**`.
- Under each Sub-Index heading, use nested Markdown bullets with literal lower-alpha group labels (`a.`, `b.`) and lower-Roman item labels (`i.`, `ii.`). Always show L6 when a group has items; do not jump from `a.` straight to terminal details. Indent L6 under L5 and checkboxes under L6. Keep inline terminal details on the L6 row in Non-Checklist format.
- Show the relationship through the matching pointer address and local placement. Do not use detached boxes or a separate appendix.
- Include only the elaboration justified by the Decision Boundary. Stop before configuration values, tutorial steps, or behavioral teaching.

### Layout examples

Non-Checklist format, with either detail choice:

```markdown
## 🟦 I. Data and Storage Architecture

**A. Relational Data Modeling**

1. **Object Architecture:** standard objects, custom objects, schema inspection
2. **Relationship Topologies** `[↳ Ref: I.A.2]`

---

#### 📑 SUB-INDEXES (I.)

**[ I.A.2 ] Relationship Topologies**

- **a. Coupling choices**
  - **i. Master-detail:** ownership inheritance, cascade deletion, reparenting
  - **ii. Lookup:** independent ownership, optional relationships
```

Checklist format, with either detail choice:

```markdown
## 🟦 I. Data and Storage Architecture

**A. Relational Data Modeling**

1. **Object Architecture:**
   - [ ] Standard objects
   - [ ] Custom objects
   - [ ] Schema inspection
2. **Relationship Topologies** `[↳ Ref: I.A.2]`

---

#### 📑 SUB-INDEXES (I.)

**[ I.A.2 ] Relationship Topologies**

- **a. Coupling choices**
  - **i. Master-detail:**
    - [ ] Ownership inheritance
    - [ ] Cascade deletion
    - [ ] Reparenting
  - **ii. Lookup:**
    - [ ] Independent ownership
    - [ ] Optional relationships
```

Focused topic, Index-Only + Non-Checklist:

```markdown
## 🟨 1. Core Concepts

- **Evaluation timing:** save order, formula evaluation
- **Error presentation:** field-level messages, page-level messages

## 🟨 2. Formula Functions `[↳ Ref: 2]`

---

#### 📑 SUB-INDEXES (2.)

**[ 2 ] Formula Functions**

- **a. Logical operators**
  - **i. AND and OR:** syntax requirements, nesting limits
```

The examples illustrate display only. Choose the actual concepts, depth, and number of branches from the requested subject and the Decision Boundary.

---

## Detailed Output Wrapper

In Detailed output, place these sections around the grouped root blocks regardless of tracking format:

### Stage 1: 🚁 The Epitome

State what the topic is in 2–3 sentences. Identify the primary goal or problem the field addresses. Keep it abstract and accessible, without teaching the subtopics.

### Stage 2: 🗺️ The Structural Blueprint

Generate a `mermaid mindmap` or `flowchart TD` showing only the major meaningful pillars of this roadmap. Show as many pillars as the index actually has (up to the L1 cap); show fewer for a narrow topic rather than inventing pillars. Keep detailed concepts in the index.

### Stage 3: 📑 The Grouped Root Blocks

Render the Master Index and qualified Sub-Indexes using the same content and layout rules as the other modes.

### Stage 4: 🤝 The Handoff

If the best reading order still differs from the visible numbering, start with a short **Study path**: tell the user to follow the numbering, then list only the exceptions as bullets (normally no more than five), each with the addresses and the reason. For example: "Read X.A.1 (Environments) before VI (Apex Development)." Omit the Study path when the numbering already is the best order.

After all root blocks, briefly invite the user to pick any terminal granular concept from the Master Index or a Sub-Index for a deep-learning-mentor explanation of that exact topic.

---

## The Decision Boundary (Granularity Rule — All Modes)

> **The Architect's Decision Boundary:** Elaborate a Sub-Category into a Sub-Index if its granular concepts contain multiple **independently decidable concepts** — concepts with their own names in official documentation that represent distinct architectural choices — **and** each has meaningful sub-components that a practitioner at the calibrated level would evaluate separately.

Apply this to the conceptual Sub-Category even when its visible address begins at `1.` because outer wrappers were compressed. Presentation mode, root labels, and checklist formatting must not change the qualification result.

**Stop elaborating when you reach:**

- Configuration values (for example, `Private` as an OWD option: list it, do not break it down further).
- Implementation steps (tutorial content, not index content).
- Behavioral mechanics (deep-learning-mentor territory).

**Quick litmus, applied implicitly as calibrated judgment rather than a per-item checklist:**

- Does the concept have its own name and official documentation page? Include it.
- Could it be a standalone interview question or exam topic? Include it.
- Is it only a setting, parameter, or internal behavior within a larger named concept? Stop. It is a terminal detail or deep-learning-mentor territory.

**Recursion hard stop:** Sub-Indexes do not generate their own Sub-Indexes. The two-pass architecture stops at Pass 2. Deeper exploration belongs to deep-learning-mentor.

---

## Anti-Patterns to Avoid

1. **Detached Sub-Indexes:** Never append every Sub-Index at the document bottom. Place each immediately after its parent root block's Master Index portion.
2. **Asking which concepts to elaborate:** Apply the Decision Boundary and generate the complete appropriate index in one response, without pauses or mode questions.
3. **Encyclopedic teaching:** This skill maps and indexes. Keep descriptions brief; leave mechanisms and tutorials to deep-learning-mentor.
4. **Circular dependencies:** Make the sequence pedagogically traversable from top to bottom. Do not make a whole topic depend on a later root when reordering can avoid it. Tag any forward dependency that remains, and never let two topics require each other.
5. **Overlapping categories:** Combine near-duplicates or sharply define their boundaries. Use `[Cross-cutting]` where a concept spans roots.
6. **Visible pre-flight work:** Never print the brain dump, clustering rationale, qualification analysis, or reasoning tags.
7. **Framing in Index-Only output:** Index-Only contains only structured index blocks, whether or not checkboxes are used; no stage names, preamble, diagram, or Handoff.
8. **Decorative index layout:** Avoid ASCII boxes, long character rules, repeated icons on every row, whole-line bolding, and italics used solely as pointers. Use the limited heading emojis above.
9. **Artificial depth or duplicate tracking:** Do not create empty ancestors, force a cluster count, add levels to satisfy the address scheme, or put checkboxes on both a pointer and the same concept's expansion.

## Final Coverage Check

After drafting the full roadmap, compare the visible index with the user's goal, calibrated level, and the concept inventory from pre-flight. Look for major areas that are absent, compressed into a vague leaf, or represented only as an incidental detail under another area. Reassess whether any such area contains independently decidable concepts that qualify for a local Sub-Index. Repair the content and hierarchy before polishing the display; add only distinctions relevant to the requested scope.

Verify that substantial prerequisites are represented or linked, their placement supports the learning sequence, and their terminal tasks are actionable. Read the index from top to bottom as a learner: for every topic that needs a later one, confirm that reordering cannot fix it, that a tag names an existing address, and that no prerequisites are circular. Confirm that the everyday operations of each core language, tool, or feature are present or deliberately assumed. Do not add foundation sections where brief contextual explanation is sufficient.



Before sending, inspect the visible response as an index: Detailed output begins with the Epitome; Index-Only begins with the first index root. The tracking choice changes only terminal detail presentation. Use Roman Domain addresses rather than `DOMAIN 1` labels, and show no internal plan. Each Sub-Index sits under its root, each pointer matches its Sub-Index address, and reference tags appear as inline code. Lower-Roman `i.` items appear between `a.` groups and terminal details. Checkboxes appear only on leaves when Checklist is selected. If the rendering looks like a wall of text, add spacing or a simple root divider without adding explanations or changing the concept map.
