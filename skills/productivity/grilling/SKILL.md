---
name: grilling
description: Grill the user about a plan, decision, or idea in rounds using the framework's native question tool when available, with recommendations and plain-language explanations. Use when the user wants to stress-test their thinking or asks to be grilled.
---

# Grilling — native question tools

This fork adapts mattpocock/skills to each framework's native
interactive question tool. It preserves the design-tree interview, fact
finding, round-based batch questions, recommendations, and final confirmation
gate, but prefers interactive tool questions with a plain-text fallback.
Tool selection is portable across frameworks that load this skill.

Upstream reference: skills/productivity/grilling/SKILL.md in
https://github.com/mattpocock/skills, reviewed 2026-10-14.
Maintained at https://github.com/Wu-Jiayang/skills. Install from this fork to
retain the adaptation; installing upstream can overwrite these changes.

## Interview workflow

Interview the user until you reach a shared understanding. Map the subject as
a design tree: decisions branch into other decisions that depend on them.
Track settled decisions, open decisions, assumptions, and risks.

The frontier contains only decisions whose prerequisites are already settled.
Ask independent frontier questions together in one round using the available
native question tool's batch interface when supported. Wait for
the user's answers, then recompute the frontier. One-question rounds are also
valid when only one decision is ready or a complex issue needs focused attention.
Never include a question whose answer depends on another unresolved decision,
including another question in the same round. Follow contradictions or
unexpected answers instead of mechanically finishing a checklist.

## Interactive questions

- Prefer the current framework's native interactive question tool for every
  interview question and final confirmation. In OpenCode, use `question`.
  Other frameworks may expose `AskUserQuestion`, `request_user_input`, or a
  differently named tool. Select only a tool actually exposed in the current
  session and read its provided schema; never guess tool names or parameters.
- Batch independent questions when the actual tool supports it. OpenCode uses
  the `questions` array. If the tool accepts only one question, call it once
  per question and incorporate each answer before asking the next. Wait for
  the round's answers before asking questions they unblock.
- Provide 2–4 concrete options when meaningful. Put the recommended option
  first and label it `(Recommended)` (or the user's-language equivalent).
  Give your own recommendation for every question, with a brief reason and
  the main tradeoff in that option's description. If evidence is insufficient,
  state the uncertainty and recommend a provisional choice or a concrete
  fact-finding next step instead of inventing confidence.
- Explain complex questions, options, or concepts in everyday language inside
  the tool's question text or option descriptions. Explain what the choice
  means in practice and its main benefit or cost. Define unavoidable technical
  terms on first use, with a short example when helpful; do not rely on jargon.
- Use a short header and a specific question, respecting the actual tool's
  field and length constraints. Use built-in free-text support when available;
  do not add a duplicate Other option. Otherwise explicitly allow a custom
  answer through a supported mechanism or a follow-up text response.
- Match the user's language. Use multiple selection only when supported and
  choices really are compatible, not when choosing between alternatives.
- If no suitable question tool is exposed, it is disabled in the current mode,
  or a call fails, briefly explain the limitation and fall back to plain-text
  questions without requiring extra permission. Never pretend a tool call
  succeeded, bypass permissions, or repeatedly retry an unavailable tool.
  Number the independent questions in the round, give 2–4 concrete options
  when meaningful, mark your recommendation and explain its reason and main
  tradeoff, and explicitly allow custom answers. Preserve the same plain-language
  explanations and wait for answers before continuing. Use the same fallback
  for final confirmation.

## Facts, summaries, and completion

Finding facts is your job, not the user's. Investigate filesystem, code, tools,
or documentation yourself. When independent research benefits from delegation,
dispatch a sub-agent with a concrete fact-finding task. Research in progress is
an unsettled prerequisite: ask only questions that do not depend on its result.
Decisions belong to the user; do not silently settle them yourself.

Use ordinary text for brief acknowledgements and periodic summaries of settled
decisions, unverified assumptions, risks, and remaining branches. Summaries
must not replace questions through the selected tool or text fallback.

Stop when no open branch or unverified assumption needs another decision, or
the user asks to stop. Present a concise shared understanding, then use the
selected native question tool (or the text fallback) to ask whether it is
accurate and complete or needs revision.
Do not implement or otherwise act on the plan until the user confirms shared
understanding and authorizes that next action.
