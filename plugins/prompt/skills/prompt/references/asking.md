# Asking questions — selectable options only

Every interview question is a multiple-choice question the user answers by **selecting** an option, never by typing codes. Do not list several questions with lettered options and ask for a reply like `1a, 2c, 3b`.

## Shape of every question

- One short question, one topic.
- 2–4 options. Each option: a label of 1–5 words, plus one line saying what choosing it means when the label alone is unclear.
- The recommended option first, marked `(Recommended)`. Recommend the smallest option that fits the request as written (see step 4 of the skill).
- Always a way to answer freely: the tool's built-in "Other", or an "Other — type your own" option.
- "You decide" is always acceptable: take the recommended option and record it under `<assumptions>`.

## Use the agent's selection tool

| Agent | How the user selects |
|---|---|
| Claude Code | `AskUserQuestion` tool — 1–4 questions per call, each with 2–4 options; "Other" is added automatically |
| Claude app (claude.ai, desktop, mobile) | the app's question or tappable-choice tool, when one is listed |
| Cursor, Codex, Gemini CLI, other agents | the agent's own question / choice tool, if it has one |
| No selection tool (chat only) | fallback below |

With a selection tool, `one_question_at_a_time: true` (default) sends one question per call; `false` sends up to 4 related questions in one call — each still its own selectable question.

## Fallback — no selection tool

Ask **one question per message**, options numbered `1`–`4`, recommended first. The user replies with one number or their own words. Never put a second question in the same message, so a reply is never a list of codes.

> How should refunds above the limit be handled?
> 1. Manual review queue (Recommended) — a person approves each one
> 2. Automatic, same as small refunds
> 3. Blocked — customer contacts support
>
> Reply with a number, or type your own answer.

## The last question — output format

When the interview is otherwise done, ask the spec format as one final selectable question, unless the format is already set (`spec_format` other than `ask`, the user named it, or a calling skill set it):

> Which format should the spec be written in?
> - XML (Recommended for agents) — structured sections and IDs that agents and tools read exactly
> - ASD-STE100 Simplified Technical English — short, plain sentences people read and review easily

Markdown is not offered here; teams that want it set `spec_format: markdown` in config. The answer sets the format for the spec and the approval view. Details: `references/spec-format.md` (XML, markdown) and `references/ste100-format.md` (ASD-STE100).

In `handoff` mode do not ask: the calling skill decides (Agentic Playbook uses XML).
