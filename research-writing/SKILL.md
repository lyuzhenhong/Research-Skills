---
name: research-writing
description: "Write or revise scientific Markdown prose, including research notes, derivation explanations, literature syntheses, numerical-result discussions, and research reports. Use when the goal is a clear, self-contained scientific argument: explain the question, assumptions, key equations, reasoning, physical meaning, and limitations rather than merely collecting formulas, papers, or numbers. This skill governs scientific writing, not project management, evidence-status labels, or research workflow stages."
---

# Research Writing

Write research notes and reports as **scientific arguments that can be read and checked without the original conversation**. The reader should understand what question is being answered, which assumptions are used, how the central relations follow, why the result has its stated meaning, and where the argument remains incomplete.

The guidance below is adapted primarily from the **Reader**, **Writing Rules**, and **Completion Check** of `research-idea-check` → **C. Report**, with its report-specific structure generalized for notes and other scientific writing.

## Before Writing: Reader and Purpose

1. **Identify the reader.** Assume familiarity with the broader research discipline, but not necessarily with the project's unpublished calculations, model choices, or chat history. Explain project-specific ideas while citing familiar background rather than re-teaching it.
2. **Identify the scientific question and scope.** State the question the text answers, the model or phenomenon concerned, and the conclusion it can legitimately support. If the result applies only in a restricted regime, make that boundary visible.
3. **Read before editing.** Consult the existing document, nearby notes, and relevant cited results or derivations. Follow the project's established terminology, language, conventions, and sectioning. Do not silently change assumptions or conclusions while improving prose.
4. **Match the document's role.** A working note may link to a longer calculation or dataset; a self-contained report must explain every project-specific definition and essential logical step. Neither should rely on the reader remembering the chat.

## Structure: Organize by Scientific Questions

- Build the narrative around the *physical or mathematical questions*, not the chronological order of searches, conversations, scripts, or paper reading.
- Open with the central question and, when the genre calls for it, a concise statement of the main result, its decisive reason, and its validity boundary.
- Present necessary assumptions and conceptual setup before the arguments they support. Let each section answer a recognizable question; name middle sections after their scientific content rather than generic process steps.
- Arrange detailed arguments in the order needed to understand the conclusion: **problem → model and assumptions → core relations → derivation or comparison → interpretation → limitations**. This is a logical pattern, not a compulsory template.
- In a literature synthesis, group papers by problem, mechanism, method, or competing conclusions instead of writing one disconnected summary per paper. Explain where studies agree, differ in assumptions, or leave an issue unresolved.
- Keep the number of headings proportionate to the material. Avoid creating obligatory sections for short research notes or replacing specialized report structures with a generic outline.

## Derivation Main Line

**Use core formulas as nodes in an explicit chain of reasoning.** For each important derivation:

1. Explain why the quantity or relation is needed for the research question.
2. Introduce the starting equations, input relations, conventions, and approximations.
3. Show the intermediate reasoning that connects one core formula to the next. Include enough algebra, scaling arguments, or physical assumptions to make the transition reconstructible.
4. Carry the derivation to a **usable working relation**, clarifying which inputs control which outputs and what comparison or prediction it enables.
5. Explain the result's physical meaning, its regime of validity, and any approximation that limits the conclusion.

A sequence of quoted equations joined by “由此可得” is not a reconstructed derivation. Do not invent intermediate steps to make an argument appear complete: explain where a result is adopted from the literature, where a derivation is sketched rather than shown, or where a step still needs verification. Working notes can link to a full derivation; a standalone report must show the logical connections essential to its claims.

## Symbols, Conventions, and Terminology

- Define each new symbol at first use: physical meaning, normalization, units or dimensionless status, and sign convention when relevant.
- Use one symbol consistently for one quantity. If sources use different notation, translate their formulas into the chosen convention and mention important differences when necessary.
- State assumptions, neglected effects, and applicable parameter ranges near the arguments that depend on them; distinguish physical equations, approximations, and quantities used only as computational diagnostics when this matters.
- Use standard scientific terms. Define any genuinely project-specific term at first mention; replace temporary shorthand from working discussions with reader-facing language.
- A notation table may help navigation but cannot replace definitions where symbols first enter.

## Physical Interpretation Over Numbers

Present a result as a **physical explanation** rather than a raw value followed by a label. A useful order is:

**what was compared → what was found → physical or mathematical reason → what follows → what does not follow.**

- Explain what controls the sign, scale, trend, bound, or limiting behavior, and connect it to the model's assumptions.
- Use numbers when they establish an important scale, threshold, or comparison; do not reproduce exhaustive scan tables in a narrative merely because they are available.
- Explain why a numerical observation supports a specific conclusion, and distinguish it from a broader physical claim that the calculation has not tested.
- Keep essential equations and compact comparisons in the prose; link to existing tables, plots, calculations, and run summaries for detail rather than duplicating them.
- Give figures and tables captions that state their scientific message, including what is being compared and the relevant conditions.
- If the evidence is conditional, contradictory, incomplete, or limited to a particular regime, say so in ordinary prose. Do not convert an assumption, conjecture, or expectation into an established result.

## Paragraphs and Writing Style

- Open each paragraph with its scientific point. Develop one connected claim, explanation, or limitation rather than mixing unrelated observations.
- Explain **why** each major equation, comparison, or cited result matters to the argument. Avoid transitions that merely announce an action or restate a preceding formula.
- Separate derivation, numerical benchmarks, interpretation, and limitations into coherent paragraphs. Gather residual caveats at the end of a discussion when that improves continuity, without hiding limitations that change the meaning of a result.
- Avoid process narration (“本轮”, “我查了”, “脚本中”), working-log shorthand, and revisions presented as commentary inside the scientific argument.
- Do not introduce a straw-man negation just to contrast it with the intended claim. Prefer positive statements of what was actually established, with a precise boundary.
- Prefer precise physics or mathematics vocabulary to metaphors or management jargon (such as “落地” or “抓手”). Match the language of nearby project documents; when none is established, use concise Chinese prose with standard English technical terms.

## Direct, Non-Defensive Scientific Prose

- **Lead with the supported finding.** State what the model, argument, or calculation shows and why it matters before discussing what it does not show. Do not bury the main result beneath generic qualifications or caveats unrelated to the claim.
- **Use bounded affirmative statements.** Prefer “在假设 A 和参数范围 B 内，结果 C 成立” to a chain of “这并不意味着……”“不能据此断言……”“当然仍有可能……”. State the applicable assumptions and range directly; avoid habitual hedges that add no information.
- **Do not invent an objection to answer it.** Remove defensive detours, speculative reviewer criticisms, unnecessary apologies, and repeated reminders that the work is not a universal proof. Address an alternative explanation or limitation when it materially affects the scientific interpretation.
- **Make the positive result visible without overselling it.** Explain the genuine contribution of a derivation, observation, or comparison. Do not claim novelty, superiority, certainty, or generality beyond the evidence; do not reframe a comparison merely to conceal an unfavorable result.
- **Place limitations where they matter.** State each important condition or unresolved step clearly, usually beside the affected result or in a concise limitations discussion. Avoid repeating the same disclaimer in the introduction, every result paragraph, and the conclusion.
- **Keep negative findings honest.** A failed prediction, null result, contradiction, or necessary constraint may be the central scientific finding. Describe it directly when relevant; reducing defensive tone must never remove material evidence or change its meaning.

This is a restrained stylistic adaptation of [anti-defensive-writing](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill/blob/main/skills/anti-defensive-writing/SKILL.md), **not** its press-release or “only advantages” strategy. Scientific accuracy and balanced interpretation take precedence over persuasive framing.

## Citations, Mathematics, and Local Conventions

- Attribute borrowed results and formulas to identifiable literature sources; explain the assumptions under which they apply. Distinguish them naturally in prose from project-specific derivations and interpretations. **Do not require evidence-status tags or a new classification system.**
- Do not claim to have read a paper in full, completed a derivation, or verified a result unless the available material supports that claim. If the logical link is missing, state the gap rather than manufacturing certainty.
- Follow the project's Markdown and citation practices. When available, use `markdown-math-writing` for mathematical notation and formula punctuation; this skill focuses on scientific exposition rather than duplicating math-syntax rules.
- This skill does not prescribe directory layouts, note filenames, status tables, project lifecycle actions, approval gates, or revision logs. When present, `research-tree-markdown`, `Research-Trellis`, and specialized research skills govern those matters; preserve their existing document structures and requirements.

## Completion Check: Read Without the Working Context

Reread the note or report **without consulting the chat or the author's scratchwork** and ask:

1. Can the intended reader identify the scientific question, key assumptions, and scope of the conclusion?
2. Can they follow the connection between the core equations, including the nontrivial intermediate steps?
3. Does each symbol have a consistent meaning, and can the reader tell how model inputs determine the relevant outputs?
4. Does the text explain the physical reason behind each important result rather than merely showing numbers or figures?
5. Are the citation boundaries, approximations, limitations, unresolved links, and next decisive checks clear?
6. Does the main finding appear directly, without invented objections, repeated disclaimers, or apologetic framing—and without concealing relevant negative results?
7. Does the final text read as a coherent scientific account, rather than a transcript, a chronological work log, or a list of disconnected formulas?

Clarify any transition the reader cannot reconstruct. If it cannot yet be justified, acknowledge the open link explicitly instead of filling it with plausible-looking prose. Editorial clarity is not a substitute for scientific verification.
