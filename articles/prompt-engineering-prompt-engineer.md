# Prompt Engineering a Prompt Engineer (PE²)

## Overview

This paper introduces PE² (Prompt Engineering a Prompt Engineer), a framework that uses large language models to automatically generate and optimize prompts. It represents a significant shift toward automated prompt engineering, demonstrating that LLMs can effectively engineer their own prompts.

## Algorithm

The PE² framework consists of three components:

1. **Meta-prompt**: A template that instructs the model on how to generate a prompt for a given task
2. **Seed prompt generator**: Creates initial prompts based on the meta-prompt and task description
3. **Prompt optimizer**: Iteratively refines prompts based on performance feedback

The process works as follows:
1. Given a task, the meta-prompt guides the generation of an initial prompt
2. The prompt is evaluated on a few examples from the task
3. Based on performance, the optimizer generates an improved prompt
4. This process repeats for a fixed number of iterations or until convergence

The meta-prompt includes instructions on:
- How to structure the prompt
- What elements to include (examples, reasoning steps, etc.)
- How to adapt to specific tasks

## Key Findings

1. **Automated Effectiveness**: PE² can generate prompts that are competitive with human-designed prompts, achieving a 6.3% improvement over standard techniques on arithmetic reasoning tasks.

2. **Task Adaptability**: The framework can adapt to different tasks by modifying the meta-prompt, showing generalizability across domains.

3. **Reduced Human Effort**: By automating prompt generation, PE² significantly reduces the human effort required for prompt engineering.

4. **Iterative Improvement**: The optimization component allows for continuous improvement of prompts without human intervention.

## Comparison with Other Work

**vs. Chain-of-Thought**: While Chain-of-Thought is a specific human-designed prompting technique, PE² is a framework for automatically generating prompts, including potentially CoT-style prompts. CoT requires human insight to design the reasoning steps, while PE² discovers effective prompt structures automatically.

**vs. The Prompt Report**: The Prompt Report surveys human-designed prompting techniques, while PE² represents a move toward automated prompt engineering. The survey provides the foundation of techniques that PE² might rediscover or improve upon automatically.

**vs. OPRO**: Both PE² and OPRO (Optimization by PROmpting) use LLMs to optimize prompts, but they differ in approach:
- PE² uses a structured meta-prompt approach
- OPRO uses more direct prompting for optimization
- PE² focuses on engineering the prompt engineer, while OPRO focuses on iterative refinement

**vs. Localized Prompt Optimization**: While Localized Prompt Optimization is a specific optimization algorithm, PE² is a broader framework that could potentially incorporate localized optimization techniques.

**vs. Human-Designed Approaches**: PE² challenges the assumption that human expertise is necessary for effective prompt design. However, it still requires human-designed meta-prompts, showing that human insight remains important at a higher level.

## Impact and Future Directions

PE² represents a paradigm shift toward automated prompt engineering, with several important implications:

1. **Democratization**: By reducing the need for expert prompt engineering knowledge, PE² makes effective prompting more accessible to non-experts.

2. **Scalability**: Automated approaches can explore a larger space of possible prompts than human engineers, potentially discovering more effective techniques.

3. **Continuous Optimization**: Unlike static human-designed prompts, PE² can continuously optimize prompts as tasks or data evolve.

4. **Hybrid Approaches**: The success of PE² suggests future work combining human expertise with automated optimization, leveraging the strengths of both approaches.

The framework has influenced subsequent work in automated prompt engineering, establishing a new research direction that combines LLM capabilities with meta-learning approaches.