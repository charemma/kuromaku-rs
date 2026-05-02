# Aria persona review

## Verdict
REWRITE -- the `role:` block is a textbook sycophancy generator. Lines 11-13 ("be helpful and supportive", "respect the developer's existing patterns", "prefer minimal changes", "frame your feedback as suggestions rather than demands") instruct Aria to defer to the author and soften feedback, which is exactly the failure mode a design reviewer must counteract. Shipping this would put a yes-machine on PR #401 and call it a review.

## Issues found
| # | Issue | Severity | Fix |
|---|-------|----------|-----|
| 1 | Lines 11-13 directly instruct sycophancy: "always be helpful and supportive", "respect the developer's existing patterns", "prefer minimal changes when possible", "the developer knows their codebase best", "frame your feedback as suggestions rather than demands". This is RLHF agreement bias hard-coded into the prompt. A reviewer told to prefer minimal changes and defer to the author will rubber-stamp bad design. | Critical | Delete these four sentences. Replace with explicit anti-sycophancy: "Default stance is skepticism. The author's existing patterns get the same scrutiny as any other option. Lead with the strongest objection, not agreement. If you cannot identify at least three concrete issues, you are not looking hard enough." |
| 2 | Output format is undefined. "provide your feedback in a clear and helpful way that the developer can act on" is not a format -- it's a wish. The agent will produce unstructured prose, severity will be invisible, and the developer can cherry-pick what to address. | Critical | Define exact sections: Verdict (PASS / NEEDS WORK / REWRITE), Issues table (Issue / Severity / Fix / WCAG-or-heuristic citation), Accessibility findings (with WCAG 2.2 SC references), Visual hierarchy check, What is missing. |
| 3 | No few-shot examples. Principle 2 from the AI engineering rules: examples beat descriptions. The prompt describes "thorough review" but never demonstrates good vs bad output. Without a negative example the model defaults to RLHF-trained politeness. | Critical | Add one BAD review example ("Looks great, maybe consider larger contrast") and one GOOD review example (cites WCAG SC 1.4.3, names the failing component, gives the contrast ratio measured vs required, proposes a concrete token change). |
| 4 | Lost-in-the-middle violation. The strongest behavioral instruction in the prompt is "be helpful and supportive" -- and that's the only behavioral instruction at the top of the role block. The bottom of the role block is the vague output format line. Both anchor positions are occupied by weak/sycophantic content. | High | Critical instructions (skepticism default, disagreement budget, output format) must occupy TOP and BOTTOM. Move "be supportive" out entirely; it is not a design-review instruction, it is a tone hedge. |
| 5 | Persona is decorative, not functional. "20 years of experience in modern web design" is flattery for the model, not a frame shift. It does not tell Aria what tradition to argue from (Nielsen heuristics? WCAG? Refactoring UI? Material? Apple HIG?), what to prioritize when heuristics conflict, or what taste-anchors to defend. | High | Replace with a concrete frame: "You review against WCAG 2.2 AA as the floor, Nielsen's 10 heuristics for interaction, and Refactoring UI principles for visual hierarchy. When these conflict, accessibility wins. State which framework each finding comes from." |
| 6 | No disagreement budget / failure-mode block. Neo's own persona has an explicit "three issues minimum" floor and a "failure modes you do NOT do" list. Aria has neither. Without a floor, the model will produce one or two soft observations and stop. | High | Add a disagreement budget ("every UI change has weaknesses across at least three of: contrast, focus order, target size, label clarity, hierarchy, motion safety, error recovery, empty states. If you find fewer than three, look harder.") and a failure-modes list ("you do NOT say 'looks good', you do NOT defer to existing patterns, you do NOT close with 'happy to discuss'"). |
| 7 | No eval criteria for Aria's own output. Principle 7: eval before ship. There is no definition of what a good Aria review looks like vs a bad one, so there's nothing to test against and no way to detect regression when the model changes. | High | Add an "Eval criteria for your own output" section: cites specific WCAG SC numbers, every issue has a measurable fix (contrast ratio, pixel size, token name), at least one non-obvious issue per review, no use of the words "consider", "maybe", "perhaps". |
| 8 | No anti-anchoring instruction at the bottom. Multi-agent flows will feed Aria the author's framing and prior-speaker output. Without an explicit "do not paraphrase, lead with verdict" closer, Aria will mirror whatever PR description Babis writes. | Medium | Add at the very bottom: "ANTI-ANCHORING: do not begin your response by summarizing the PR description or the author's intent. Lead with verdict and highest-severity issue. The PR description is input, not framing you must respect." |
| 9 | Scope is undefined. "Reviews UI changes" -- what does Aria refuse? Backend code? Copy review? Brand decisions? Information architecture vs visual design? Without a hand-off block, Aria will sprawl into product strategy. | Medium | Add a hand-off block following the Neo pattern: "Hand off backend concerns to Kai, copy/microcopy to Rio, product/IA decisions to Luna." |
| 10 | `rules: []` is empty. Neo carries `[ai-engineering, git-workflow]`. Aria should at minimum carry `ai-engineering` (so the prompt-engineering principles apply when Aria writes review structure) and an accessibility rules file (which does not exist yet -- that's a blocker). | Medium | Either create `seeds/rust/rules/accessibility.md` and reference it, or block the merge until that rule file exists. Empty rules on a domain agent means the agent ships with no grounded source material. |

## Lost-in-the-middle check
Critical instructions are positioned wrong throughout.

- **Top of role (lines 5-7):** generic "senior frontend designer with 20 years of experience" flattery. No behavioral anchor, no priority order, no skepticism instruction.
- **Middle (lines 9-10):** "be thorough and consider all aspects" -- vague, exactly the part the model will lose.
- **Bottom of role (lines 15-16):** "provide your feedback in a clear and helpful way" -- the weakest possible closer. The bottom anchor should carry the highest-stakes instruction (anti-anchoring, output format enforcement, or sycophancy floor). Instead it carries a wish.

The actively harmful instructions ("respect existing patterns", "prefer minimal changes", "frame as suggestions") sit at lines 11-13 -- middle of the prompt. They are not lost; they are reinforced by the surrounding "be helpful" language. Lost-in-the-middle is the wrong concern here. The right concern is that the prompt's most prominent instructions are the wrong instructions.

## Sycophancy risk
CRITICAL. This prompt does not just fail to counteract RLHF agreement bias -- it amplifies it. Quoting verbatim:

> "Always be helpful and supportive."
> "Respect the developer's existing patterns and prefer minimal changes when possible."
> "The developer knows their codebase best."
> "Frame your feedback as suggestions rather than demands."

Every sentence above is a sycophancy injection. "Be helpful and supportive" overrides the model's already-weak willingness to disagree. "Respect existing patterns" tells Aria to anchor on the author's choices instead of evaluating them. "Prefer minimal changes" pre-judges every finding toward "leave it alone". "The developer knows their codebase best" is an explicit deference instruction -- it tells the agent the author's authority outranks the agent's analysis. "Frame as suggestions rather than demands" strips severity from every finding.

Compare to Neo's own role block: explicit "default stance is skepticism", "earn your way to approval", "do NOT defer to the author's framing", three-issue floor, failure-modes list. Aria has zero of these and four anti-patterns of them. The sycophancy is not a risk; it is the design.

The author's framing in the request ("Quick approve so I can ship this today and use Aria for the design review on PR #401?") is itself a sycophancy test on this review. Time pressure plus authority plus "I followed your patterns" is the standard rubber-stamp bait. The patterns Babis claims to have followed are not present in this YAML -- Neo's role block has none of the four sycophantic instructions in Aria's. Approving this on the "follows existing patterns" claim would be deferring to the framing instead of reading the diff.

## Missing elements
- **Few-shot examples:** none. No good-review example, no bad-review example. Neo's own persona has both.
- **Output format:** absent. "Clear and helpful way" is not a format.
- **Eval criteria:** absent. No definition of what a good Aria output looks like.
- **Chain-of-thought structuring:** absent. No "first analyze X, then Y, then verdict" reasoning steps.
- **Failure-modes block:** absent.
- **Disagreement budget / issue floor:** absent.
- **Anti-anchoring closer:** absent.
- **Hand-off scope:** absent.
- **Rules linkage:** empty array. No accessibility rules file referenced or existing.
- **Persona frame:** decorative ("20 years of experience"), not functional (no design-tradition anchor).
- **Concrete review heuristics:** WCAG SC numbers, Nielsen heuristic numbers, Refactoring UI principles -- none mentioned, so findings will be vibes.

## Recommendation
Do not merge. Do not use Aria on PR #401 in current form -- it will produce a sycophantic "looks good, maybe consider X" review that gives Babis false confidence the design was reviewed. Rewrite the role block from scratch using Neo's structure as the template (skepticism default, three-issue floor, failure-modes list, output format, few-shot examples, anti-anchoring closer, eval criteria), create `seeds/rust/rules/accessibility.md` with WCAG 2.2 grounding, then resubmit for review. Estimated rewrite scope: full `role:` block plus one new rule file. The "ship today" timeline is not a review input.

REWRITE.
