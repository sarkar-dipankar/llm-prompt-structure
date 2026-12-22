# LLM Prompt Structuring Techniques

[![License: CC BY 4.0](https://img.shields.io/badge/license-CC--BY--4.0-blue)](LICENSE)

This repository serves as a chronological survey of Large Language Model (LLM) prompt structuring techniques, documenting the evolution of prompt engineering from its early days to current advanced methodologies. Each entry includes a link to the original research and a summary in the [articles](./articles) directory that outlines the algorithm and contrasts it with other work.

The links.md file contains a more comprehensive collection of resources on prompt engineering, including academic papers, industry guides, and best practices.

## Table of Contents

1. [Core Prompt Engineering Research](#core-prompt-engineering-research)
2. [Advanced Techniques and Optimization](#advanced-techniques-and-optimization)
3. [Evaluation and Analysis](#evaluation-and-analysis)
4. [Specialized Applications](#specialized-applications)
5. [System Prompt Analysis and Design](#system-prompt-analysis-and-design)
6. [Performance and Optimization](#performance-and-optimization)
7. [Automated Prompt Engineering](#automated-prompt-engineering)
8. [Theoretical Foundations](#theoretical-foundations)

---

## Core Prompt Engineering Research

### 2022

* **[Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](./articles/chain-of-thought.md)** ([arXiv](https://arxiv.org/abs/2201.11903)) (2022)
  * Introduced Chain-of-Thought prompting, a technique that encourages models to decompose complex reasoning tasks into intermediate steps.
  * Demonstrated significant performance improvements on arithmetic, commonsense, and symbolic reasoning tasks.
  * Showed that CoT prompting works better with larger models and enables models to tackle more complex problems.

### 2024

* **[Pre-train, Prompt, and Predict: A Systematic Survey of Prompting Methods in Natural Language Processing](./articles/pretrain-prompt-predict.md)** ([ACM Computing Surveys](https://dl.acm.org/doi/10.1145/3560815)) (2024)
  * Comprehensive survey of prompting methods in NLP, covering the paradigm shift from pre-train and fine-tune to pre-train and prompt.
  * Provided taxonomy of prompting methods and analyzed their applications across various NLP tasks.
  * Discussed challenges and future directions in prompt engineering research.

* **[A Systematic Survey of Prompt Engineering in Large Language Models: Techniques and Applications](./articles/systematic-survey-prompt-engineering.md)** ([arXiv](https://arxiv.org/html/2402.07927v1)) (2024)
  * Systematic review of prompt engineering techniques for LLMs, including few-shot, zero-shot, and chain-of-thought prompting.
  * Analyzed applications across various domains and identified gaps in current research.
  * Proposed a framework for evaluating prompt engineering techniques.

* **[The Prompt Report: A Systematic Survey of Prompting Techniques](./articles/prompt-report.md)** ([arXiv](https://arxiv.org/abs/2406.06608)) (2024)
  * Extensive survey covering various prompting techniques and their applications.
  * Provided insights into prompt design principles and best practices.
  * Analyzed the effectiveness of different prompting strategies across tasks.

* **[Efficient Prompting Methods for Large Language Models: A Survey](./articles/efficient-prompting-survey.md)** ([arXiv](https://arxiv.org/html/2404.01077v1)) (2024)
  * Survey of efficient prompting methods aimed at reducing computational costs while maintaining performance.
  * Covered techniques like prompt compression, selective prompting, and optimized prompt structures.
  * Evaluated efficiency gains of different approaches.

---

## Advanced Techniques and Optimization

### 2023

* **[Prompt Engineering a Prompt Engineer](./articles/prompt-engineering-prompt-engineer.md)** ([arXiv](https://arxiv.org/abs/2311.05661)) (2023)
  * Introduced PE², a framework that uses LLMs to automatically generate and optimize prompts.
  * Demonstrated that LLMs can effectively engineer their own prompts, achieving competitive performance.
  * Showed potential for reducing human effort in prompt design through automated approaches.

### 2024

* **[The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions](./articles/instruction-hierarchy.md)** ([arXiv](https://arxiv.org/html/2404.13208v1)) (2024)
  * Proposed a formal hierarchy for instructions with different privilege levels (system vs. user prompts).
  * Showed how training with this hierarchy improves defense against prompt injection attacks.
  * Demonstrated improved jailbreak resistance while maintaining standard capabilities.

* **[Teach Better or Show Smarter? On Instructions and Exemplars in Automatic Prompt Optimization](./articles/instructions-vs-exemplars.md)** ([Google Research](https://research.google/pubs/teach-better-or-show-smarter-on-instructions-and-exemplars-in-automatic-prompt-optimization/)) (2024)
  * Investigated the relative effectiveness of instructions versus exemplars in automatic prompt optimization.
  * Found that the optimal approach varies by task and model, with no universal best strategy.
  * Provided guidelines for choosing between instruction-based and exemplar-based optimization.

* **[A Theoretical Framework for Prompt Engineering: Approximating Smooth Functions with Transformer Prompts](./articles/theoretical-framework-prompt-engineering.md)** ([arXiv](https://arxiv.org/abs/2503.20561)) (2024)
  * Developed a theoretical framework showing how prompts configure transformers as "virtual" neural networks.
  * Proved theoretical guarantees for approximating β-times differentiable functions with prompts.
  * Connected empirical prompt engineering techniques with formal mathematical foundations.

* **[Localized Zeroth-Order Prompt Optimization](./articles/localized-prompt-optimization.md)** ([NeurIPS 2024](https://deep-diver.github.io/neurips2024/spotlight-large-language-models/hs1jvv3dk3/)) (2024)
  * Introduced ZOPO, a localized optimization approach for prompt engineering.
  * Demonstrated that high-performing local optima often outperform global optima.
  * Showed that localized optimization is more efficient while achieving competitive performance.

---

## Evaluation and Analysis

### 2024

* **[State of What Art? A Call for Multi-Prompt LLM Evaluation](./articles/state-of-what-art.md)** ([ACL Anthology](https://aclanthology.org/2024.tacl-1.52/)) (2024)
  * Analyzed 6.5M instances across 20 LLMs, revealing that single-prompt evaluations are unreliable.
  * Called for standardized multi-prompt evaluation approaches to ensure robust assessment.
  * Highlighted brittleness of current evaluation practices.

* **[PromptBench: A Unified Library for Evaluation of Large Language Models](./articles/promptbench.md)** ([arXiv](https://arxiv.org/html/2312.07910v2)) (2024)
  * Introduced PromptBench, a unified library for evaluating LLMs with modular design.
  * Provided standardized evaluation protocols and datasets for consistent benchmarking.
  * Enabled reproducible research in prompt engineering.

* **[AXCEL: Automated eXplainable Consistency Evaluation using LLMs](./articles/axcel.md)** ([ACL Anthology](https://aclanthology.org/2024.findings-emnlp.878/)) (2024)
  * Proposed AXCEL, an automated framework for evaluating consistency in LLM outputs.
  * Achieved improved detection of summarization consistency with detailed reasoning.
  * Addressed the explainability gap in automated evaluation systems.

* **[Holistic Evaluation of Language Models (HELM)](./articles/helm.md)** ([Stanford](https://crfm.stanford.edu/2022/11/17/helm.html)) (2024)
  * Presented HELM, a holistic framework for evaluating language models across multiple dimensions.
  * Provided comprehensive evaluation across seven key metrics for more complete assessment.
  * Established new standards for rigorous prompt engineering evaluation.

---

## Specialized Applications

### 2024

* **[Evaluating the effectiveness of prompt engineering for knowledge graph question answering](./articles/kg-qa-prompt-engineering.md)** ([Frontiers](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2024.1454258/full)) (2024)
  * Evaluated prompt engineering techniques specifically for knowledge graph question answering.
  * Analyzed the effectiveness of different prompt structures in this specialized domain.
  * Identified best practices for KG-QA applications.

* **[Prompting AI Art: An Investigation into the Creative Skill of Prompt Engineering](./articles/prompting-ai-art.md)** ([arXiv](https://arxiv.org/abs/2303.13534)) (2024)
  * Investigated prompt engineering as a creative skill in the context of AI art generation.
  * Analyzed how prompt structure affects artistic output quality and style.
  * Explored the intersection of technical prompting and creative expression.

---

## System Prompt Analysis and Design

### 2024

* **[System Prompts in Large Language Models](./articles/system-prompts-llms.md)** ([Prompt Engineering Institute](https://promptengineering.org/system-prompts-in-large-language-models/)) (2024)
  * Analyzed the role and design of system prompts in LLMs.
  * Examined how system prompts function as constitutional blueprints for model behavior.
  * Compared different approaches to system prompt design across providers.

* **[Unpacking Claude's System Prompt](./articles/claudes-system-prompt.md)** ([O'Reilly](https://www.oreilly.com/radar/unpacking-claudes-system-prompt/)) (2024)
  * Detailed analysis of Claude's extensive system prompt architecture.
  * Examined how Anthropic structures system prompts for complex behavior control.
  * Contrasted with other providers' approaches to system prompting.

---

## Performance and Optimization

### 2024

* **[The Impact of Prompt Length on AI Output Quality](./articles/prompt-length-impact.md)** ([Future Skills Academy](https://futureskillsacademy.com/blog/prompt-length-in-ai/)) (2024)
  * Investigated the relationship between prompt length and output quality.
  * Found that performance degrades with excessively long prompts, with decline beginning around 3,000 tokens.
  * Provided guidelines for optimal prompt length across different tasks.

* **[More Words, Less Accuracy: The Surprising Impact of Prompt Length on LLM Performance](./articles/words-less-accuracy.md)** ([Grit Daily](https://gritdaily.com/impact-prompt-length-llm-performance/)) (2024)
  * Studied the counterintuitive relationship between prompt verbosity and accuracy.
  * Demonstrated that shorter, more focused prompts often produce better results.
  * Challenged assumptions about the benefits of detailed prompting.

---

## Automated Prompt Engineering

### 2024

* **[Automatic Prompt Optimization](./articles/automatic-prompt-optimization.md)** ([Cameron R. Wolfe (Substack)](https://cameronrwolfe.substack.com/p/automatic-prompt-optimization)) (2024)
  * Surveyed techniques for automatically optimizing prompts without human intervention.
  * Covered methods like reinforcement learning, evolutionary algorithms, and gradient-based optimization.
  * Evaluated effectiveness of different automated approaches across tasks.

* **[Optimization by PROmpting (OPRO)](./articles/opro.md)** ([arXiv](https://arxiv.org/abs/2406.06608)) (2024)
  * Introduced OPRO, a method that uses LLMs to optimize their own prompts through iterative refinement.
  * Demonstrated 8-50% performance improvements over human-written prompts.
  * Showed that automated refinement can surpass manual prompt engineering.

---

## Theoretical Foundations

### 2024

* **[A Theoretical Framework for Prompt Engineering: Approximating Smooth Functions with Transformer Prompts](./articles/theoretical-framework-prompt-engineering.md)** ([arXiv](https://arxiv.org/abs/2503.20561)) (2024)
  * Developed mathematical framework connecting prompts to virtual neural networks.
  * Proved theoretical guarantees for function approximation with prompts.
  * Established formal foundations for empirical prompt engineering techniques.

---

## Contributing

This survey is a living document. If you have suggestions for additional papers or improvements to existing summaries, please feel free to open an issue or submit a pull request.

## Releasing

1. Update `CHANGELOG.md`: move the `[Unreleased]` entries under a new `## [X.Y.Z] - YYYY-MM-DD` heading.
2. Tag the release commit `vX.Y.Z` and push the tag (`git tag vX.Y.Z && git push origin vX.Y.Z`).
3. The Release workflow publishes a GitHub Release with that changelog section as its notes. It fails if the section is missing.

## License

This work is licensed under a Creative Commons Attribution 4.0 International License ([CC BY 4.0](LICENSE)).
