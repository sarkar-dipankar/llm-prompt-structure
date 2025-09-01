# Chain-of-Thought Prompting Elicits Reasoning in Large Language Models

## Overview

This seminal paper introduced Chain-of-Thought (CoT) prompting, a technique that encourages large language models to decompose complex reasoning tasks into intermediate steps. The authors demonstrated that this approach significantly improves performance on arithmetic, commonsense, and symbolic reasoning tasks.

## Algorithm

The Chain-of-Thought prompting technique involves providing a few exemplars in the prompt that demonstrate the desired reasoning process. Each exemplar includes:
1. A question or problem statement
2. A step-by-step reasoning process that leads to the answer
3. The final answer

When presented with a new problem, the model is expected to generate a similar chain of thought before providing the final answer.

Example format:
```
Q: There are 15 trees in the grove. Grove workers will plant trees in the grove today. After they are done, there will be 21 trees. How many trees did the grove workers plant today?
A: There are 15 trees originally. Then there were 21 trees after some more were planted. So there must have been 21 - 15 = 6. The answer is 6.
```

## Key Findings

1. **Emergent Ability**: CoT prompting is an emergent ability that appears with sufficiently large models (roughly 100B parameters). Smaller models do not benefit significantly from this technique.

2. **Performance Improvements**: The technique demonstrated significant performance improvements on benchmarks like GSM8K (grade school math), CommonsenseQA, and StrategyQA.

3. **Zero-shot CoT**: The paper also introduced a zero-shot variant where the prompt simply includes "Let's think step by step" which still provides performance gains.

## Comparison with Other Work

**vs. Standard Prompting**: Unlike standard few-shot prompting which directly maps inputs to outputs, CoT prompting explicitly models the intermediate reasoning steps. This makes the model's thinking process more transparent and often more accurate.

**vs. Few-shot Prompting**: While few-shot prompting provides examples, it typically doesn't show the intermediate steps. CoT prompting specifically structures examples to include the reasoning process.

**vs. Fine-tuning**: CoT prompting achieves performance improvements through prompt engineering alone, without requiring model retraining. This makes it more accessible than fine-tuning approaches.

**vs. Later Work**: 
- Compared to [The Prompt Report](./prompt-report.md), CoT is more focused on reasoning tasks rather than being a general prompting technique.
- Unlike [PE²](./prompt-engineering-prompt-engineer.md), CoT doesn't automate prompt generation but rather provides a human-designed prompting strategy.
- [Localized Prompt Optimization](./localized-prompt-optimization.md) could potentially be used to optimize CoT prompts, but CoT itself is a fixed prompting strategy.

## Impact and Future Directions

Chain-of-Thought prompting has become one of the most influential techniques in prompt engineering. It has inspired numerous variants and extensions, including:
- Self-consistency with CoT
- Tree-of-Thoughts
- Graph-of-Thoughts

The technique demonstrated that explicit reasoning can be elicited from language models through careful prompt design, opening new avenues for explainable AI and complex problem solving.