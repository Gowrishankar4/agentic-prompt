# Spec format

Same sections, same order, every time. `context`, `task` and `acceptance_criteria` cannot be removed; teams add sections with `sections:` in config (inserted before `<references>`).

```xml
<spec id="<slug>" type="<subtype>" status="DRAFT">
<context>
  Who this is for, the current state (file paths for technical work), why it is needed now.
</context>

<task>
  One or two sentences: the outcome, stated as a deliverable.
</task>

<requirements>
  <requirement id="R1">Testable statement. Default: <value or config key>.</requirement>
  <requirement id="R2">…</requirement>
</requirements>

<constraints>
  Stack and versions, compatibility, performance budgets, deadlines, what must not change.
</constraints>

<acceptance_criteria>
  <criterion id="AC1" covers="R1">Observable check: given / when / then, or a command whose output proves it.</criterion>
  <criterion id="AC2" covers="R2">…</criterion>
</acceptance_criteria>

<out_of_scope>
  What will explicitly not change.
</out_of_scope>

<references>
  Files read, docs, tickets, designs — paths or links. No sensitive values.
</references>

<output_format>
  What is delivered and where: files changed, PR, document, report.
</output_format>

<assumptions>
  Choices made on "you decide" or by default — one per line, or None.
</assumptions>

<open_questions>
  <TBD: what is missing → ask <owner>> — one per line, or None.
</open_questions>
</spec>
```

## Rules

- Every `<requirement>` has a unique `id` (`R1`, `R2` …) and is a single testable statement.
- Every requirement is covered by at least one `<criterion covers="…">`; a criterion may cover several (`covers="R1 R3"`).
- Every `<TBD …>` anywhere in the spec is also listed in `<open_questions>`.
- `status`: `DRAFT` while interviewing → `APPROVED <YYYY-MM-DD> (<who>)` on approval.
- Numbers are quoted from the source, not paraphrased; defaults name their config key when one exists.

## Markdown format

`spec_format: markdown` uses the same section names as `##` headings, requirements and criteria as tables:

```markdown
## Requirements
| ID | Requirement | Default |
|---|---|---|
| R1 | … | … |

## Acceptance criteria
| ID | Covers | Check |
|---|---|---|
| AC1 | R1 | … |
```

## ASD-STE100 format (Simplified Technical English)

`spec_format: ste100` writes the same sections, the same IDs and the same coverage rules in [ASD-STE100](https://www.asd-ste100.org/) Simplified Technical English: a controlled form of English for technical documents. It is easy to read for reviewers, managers and people whose first language is not English, and it is hard to misread.

Writing rules to follow (the core of ASD-STE100):

- **Short sentences.** Instructions: 20 words or fewer. Descriptions: 25 words or fewer. Paragraphs: 6 sentences or fewer.
- **One instruction per sentence.** Write instructions as commands: "Show the refund button." / "Make sure that the total is correct."
- **Active voice** and simple tenses: present, simple past, simple future (`will`). No `-ing` verb forms except in technical names.
- **Simple, common words** with one meaning each: `use`, not `utilize`; `start`, not `initiate`; `show`, not `display` or `render`. Technical names (product, API, file and field names) stay as they are.
- **Keep the small words.** Do not drop `the`, `a` or `that` to make a sentence shorter.
- **Noun clusters of 3 words or fewer**: "the refund request page", not "the order refund request review page".
- **Vertical lists** for sequences and for more than two items.
- **Warnings first**, then the instruction: "CAUTION: Do not delete the table. Make a backup first."

Layout:

```markdown
# Spec: <title>
Type: <technical/general> · <subtype>. Status: DRAFT

## Context
<2–4 short sentences: who it is for, what exists now, why it is needed.>

## Task
<One sentence. The result, as a deliverable.>

## Requirements
- R1 — The order page shows a Refund button for delivered orders that are 30 days old or less.
- R2 — The customer selects one or more items and a reason.

## Constraints
- Use the existing payment gateway. Do not change it.

## Acceptance criteria
- AC1 (covers R1) — Open an order that is 31 days old. Make sure that the Refund button is not shown.
- AC2 (covers R2) — Select two items and a reason. Make sure that the request shows the two items.

## Out of scope
## References
## Output
## Assumptions
## Open questions
- TBD: Refunds above ₹5,000 — automatic or manual? Ask the product lead.
```

`<TBD …>` placeholders become `TBD: … Ask <owner>.` lines, and every one is listed under **Open questions**. The approval view uses the same rules. ASD-STE100 also has a dictionary of approved words; this skill follows the writing rules and prefers common words, but it does not check every word against the dictionary or certify compliance.
