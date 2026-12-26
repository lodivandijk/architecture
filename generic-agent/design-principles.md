# Design principles

**In development · 26 December 2026**

The engineering choices below draw on [Lex Fridman’s conversation with Boris Cherny and Katelyn Lesse](https://lexfridman.com/boris-cherny-katelyn-lesse-transcript). The timestamps identify the relevant passages. The proposed applications are our own.

## Give each delegation a reason

At 1:01–1:06 Cherny discusses elapsed time and token expenditure. Lesse describes how separate agents can bring different evidence to a broad problem. Delegate for parallel work, independent judgement or a distinct body of context. Compare against a single run at a similar total token budget. Measure accuracy, elapsed time and cost separately.

## Keep the harness small

At 1:07:31 the discussion of the Bitter Lesson turns to prompts and planning aids that can be removed as models improve. Treat extra planning stages and retrieval heuristics as hypotheses. Retest their contribution after a model change.

At 2:07–2:09 Lesse describes the gap between requesting an action and carrying it out. The platform owns enforcement, execution, recovery and evidence. The model chooses how to pursue the goal within those bounds.

## Make behaviour inspectable

- Give the parent freedom to compose a task. Enforce access independently of model instructions.
- Keep original observations addressable when a notebook entry changes.
- Distinguish a successful tool call, a completed run and a correct business result.
- Preserve enough evidence for independent evaluation. Track the cost of descendants against the overall task.
- Use the [four graphs](graphs/graph-integration.md) where they help answer a design or evaluation question.

The [first decision](decisions/ADR-001-generic-agent.md) applies these principles to the implementation.
