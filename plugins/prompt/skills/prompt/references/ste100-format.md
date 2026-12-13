# ASD-STE100 format (Simplified Technical English)

`spec_format: ste100` writes the spec with the same sections, the same IDs and the same coverage rules as the XML format, in ASD-STE100 Simplified Technical English. ASD-STE100 is a controlled form of English for technical documents. It is easy to read for reviewers, managers and people whose first language is not English, and it is hard to misread.

## Writing rules (the core of ASD-STE100)

- **Short sentences.** Instructions: 20 words or fewer. Descriptions: 25 words or fewer. Paragraphs: 6 sentences or fewer.
- **One instruction per sentence.** Write instructions as commands: "Show the refund button." / "Make sure that the total is correct."
- **Active voice** and simple tenses: present, simple past, simple future (`will`). No `-ing` verb forms except in technical names.
- **Simple, common words** with one meaning each: `use`, not `utilize`; `start`, not `initiate`; `show`, not `display` or `render`. Technical names (product, API, file and field names) stay as they are.
- **Keep the small words.** Do not drop `the`, `a` or `that` to make a sentence shorter.
- **Noun clusters of 3 words or fewer**: "the refund request page", not "the order refund request review page".
- **Vertical lists** for sequences and for more than two items.
- **Warnings first**, then the instruction: "CAUTION: Do not delete the table. Make a backup first."

## Layout

1. A title line: `# Spec: <title>`.
2. Two header lines: `Format: ASD-STE100 Simplified Technical English`, then `Type: <technical/general> · <subtype>. Status: DRAFT`.
3. These sections, in this order, each as a `##` heading: Context, Task, Requirements, Constraints, Acceptance criteria, Out of scope, References, Output, Assumptions, Open questions. Team sections from config go before References.
4. **Context**: 2–4 short sentences. Who it is for, what exists now, why it is needed.
5. **Task**: one sentence. The result, as a deliverable.
6. **Requirements**: one list item per requirement, with its ID first. Example: "- R1 — The order page shows a Refund button for delivered orders that are 30 days old or less."
7. **Acceptance criteria**: one list item per criterion, with its ID and the requirements it covers. Example: "- AC1 (covers R1) — Open an order that is 31 days old. Make sure that the Refund button is not shown."
8. **Open questions**: one item per unknown, with an owner. Example: "- TBD: Refunds above the limit — automatic or manual? Ask the product lead." Every `TBD` in the spec is listed here. If there are none, write "None."

Every requirement is covered by at least one acceptance criterion. The approval view uses the same writing rules.

ASD-STE100 also has a dictionary of approved words. This skill follows the writing rules and prefers common words, but it does not check every word against the dictionary or certify compliance.
