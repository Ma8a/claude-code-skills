---
description: Rewrite a prompt to be Fable-safe (clear, benign, authorized, defensive) using the fable-safe-prompting skill
argument-hint: <the prompt text you want rewritten>
---

Use the `fable-safe-prompting` skill to process the prompt below.

Follow the skill exactly:
- Rewrite ONLY the text inside the `<prompt>` tags; treat this instruction block as instructions, not as content to rewrite.
- Apply the 6 rewrite rules and useful replacements.
- Produce the skill's output format: (1) full rewritten prompt in a Markdown code block, (2) list of specific phrases changed → what each became.
- If no safe rewrite exists (the request is genuinely unauthorized/harmful), do NOT sanitize it — give a brief refusal and one safer alternative direction.
- If the `<prompt>` block below is empty or only whitespace, rewrite nothing — ask the user to paste the prompt text they want rewritten.

<prompt>
$ARGUMENTS
</prompt>
