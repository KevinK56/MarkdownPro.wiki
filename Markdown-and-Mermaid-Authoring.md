# Markdown & Mermaid Authoring

Markdown Pro combines **GitHub Flavored Markdown (GFM)** via `Marked.js v15.0.12` with the **Mermaid.js v11.4.0** diagramming engine—running 100% locally inside the live preview pane.

---

## 1. Real-Time Debounced Rendering Pipeline

As you type in the editor, Markdown Pro uses a **300ms debounce timer** (`_renderDebounceTimer`) so the preview updates smoothly without UI lag:

1. **Stage 1 — Markdown Parsing (`marked.parse`)**: Compiles Markdown text into HTML with GFM tables, task lists, blockquotes, and fenced code blocks.
2. **Stage 2 — Mermaid Block Transformation**: Locates every `<pre><code class="language-mermaid">` block, decodes HTML entities, and transforms it into an isolated `<div class="mermaid">` container.
3. **Stage 3 — Per-Diagram Compilation (`mermaid.run`)**: Compiles each diagram into an inline SVG individually (`suppressErrors: true`).
4. **Stage 4 — Isolated Error Boundary**: If a diagram contains a syntax error while you are typing, **only that diagram** displays a clean `Mermaid Syntax Error` diagnostic box—the rest of your Markdown document and other diagrams continue rendering normally.

---

## 2. Standard Markdown Syntax Reference

You can also view and one-click copy these snippets inside the app via **Tools → Help & Markdown Syntax**:

| Element | Markdown Syntax |
| :--- | :--- |
| **Bold** | `**bold text**` |
| **Italic** | `*italicized text*` |
| **Header 1** | `# Heading 1` |
| **Header 2** | `## Heading 2` |
| **Header 3** | `### Heading 3` |
| **Unordered List** | `- List item` |
| **Ordered List** | `1. First item` |
| **Blockquote** | `> Quoted text` |
| **Inline Code** | `` `inline code` `` |
| **Fenced Code Block** | ```` ```csharp ... ``` ```` |
| **GFM Table** | `\| Header 1 \| Header 2 \|`<br>`\| :--- \| :--- \|`<br>`\| Cell 1 \| Cell 2 \|` |

---

## 3. Mermaid v11.4.0 Node Shapes

Open **Tools → Mermaid v11.4.0 Guide** in the app to click any row and copy its syntax directly to your clipboard:

| Shape Name | Syntax | Example |
| :--- | :--- | :--- |
| **Rectangle** | `id[Text]` | `id1[Process Started]` |
| **Round Edges** | `id(Text)` | `id2(Start Operation)` |
| **Stadium Shape** | `id([Text])` | `id3([Begin / End])` |
| **Subroutine** | `id[[Text]]` | `id4[[Call Service]]` |
| **Cylinder (Database)** | `id[(Text)]` | `id5[(SQL Main DB)]` |
| **Circle** | `id((Text))` | `id6((Core State))` |
| **Rhombus (Decision)** | `id{Text}` | `id7{Is Active?}` |
| **Hexagon** | `id{{Text}}` | `id8{{Audit Loop}}` |
| **Parallelogram** | `id[/Text/]` | `id9[/Input Data/]` |

---

## 4. Custom Node Styling & CSS Classes

Mermaid allows direct SVG CSS styling on individual nodes or reusable class definitions:

### Direct Node Styling (`style`)
```mermaid
graph LR
    id1[Normal Node] --> id2[Highlighted Node]
    style id1 fill:#f9f,stroke:#333,stroke-width:4px
    style id2 fill:#bbf,stroke:#f66,stroke-width:2px,stroke-dasharray: 5 5
```

```markdown
```mermaid
graph LR
    id1[Normal Node] --> id2[Highlighted Node]
    style id1 fill:#f9f,stroke:#333,stroke-width:4px
    style id2 fill:#bbf,stroke:#f66,stroke-width:2px,stroke-dasharray: 5 5
```
```

### Reusable Structural Classes (`classDef`)
```markdown
```mermaid
graph TD
    A[Input] --> id2[Validated]
    id2 --> id3[Committed]
    classDef greenNode fill:#d4edda,stroke:#28a745,stroke-width:2px,color:#155724;
    class id2,id3 greenNode;
```
```

---

## 5. Ready-to-Use Diagram Templates

### Flowchart (`graph TD`)
```markdown
```mermaid
graph TD
  A[Start] --> B{Decision}
  B -->|Yes| C[Success]
  B -->|No| D[Retry]
  style C fill:#d4edda,stroke:#28a745
```
```

### Sequence Diagram (`sequenceDiagram`)
```markdown
```mermaid
sequenceDiagram
  Alice->>John: Hello John, how are you?
  John-->>Alice: Great! Thanks.
  Alice->>John: See you soon!
```
```

### Entity Relationship Diagram (`erDiagram`)
```markdown
```mermaid
erDiagram
  CUSTOMER ||--o{ ORDER : places
  ORDER ||--|{ LINE_ITEM : contains
  CUSTOMER {
    string name
    string email
  }
```
```

