# Prompt Engineering Exploration Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** To explore and document best practices for prompt structure optimization, variable injection strategy, output formatting control, performance benchmarking, and iterative refinement loops in the context of Gemini CLI.

**Architecture:** This plan focuses on understanding and experimenting with prompt engineering techniques. It will involve conceptual understanding, practical experimentation (potentially with dummy prompts or existing skills), and documentation of findings.

**Tech Stack:** Gemini CLI, markdown for documentation, shell scripting for testing/benchmarking.

---

### Task 1: Prompt Structure Optimization

**Goal:** Understand and document different prompt structures that lead to better AI responses.

**Files:**
- Create: `docs/prompt_engineering/prompt_structure_optimization.md`

**Step 1: Research common prompt structure patterns**

Research different prompt structures (e.g., Chain-of-Thought, few-shot prompting, role-playing, clear instructions first, etc.). Collect examples and their reported benefits.

**Step 2: Document findings**

Write down the research findings in `docs/prompt_engineering/prompt_structure_optimization.md`, including examples and explanations for each structure.

**Step 3: Commit**

```bash
git add docs/prompt_engineering/prompt_structure_optimization.md
git commit -m "docs: document prompt structure optimization techniques"
```

---

### Task 2: Variable Injection Strategy

**Goal:** Explore and document effective methods for injecting variables into prompts for dynamic and contextual responses.

**Files:**
- Create: `docs/prompt_engineering/variable_injection_strategy.md`

**Step 1: Research variable injection techniques**

Investigate how to effectively use variables in prompts, considering different contexts (e.g., code snippets, user input, system state). Look for best practices in templating and placeholder usage.

**Step 2: Document findings and examples**

Write down the research findings in `docs/prompt_engineering/variable_injection_strategy.md`, including practical examples of how variables can be injected and managed within prompts.

**Step 3: Commit**

```bash
git add docs/prompt_engineering/variable_injection_strategy.md
git commit -m "docs: document variable injection strategies for prompts"
```

---

### Task 3: Output Formatting Control

**Goal:** Understand and document methods to control the format and style of AI-generated output.

**Files:**
- Create: `docs/prompt_engineering/output_formatting_control.md`

**Step 1: Research output formatting techniques**

Explore different ways to instruct the AI to produce output in specific formats (e.g., JSON, markdown, specific code style, bullet points). Look into techniques like providing examples or explicit formatting instructions.

**Step 2: Document findings and examples**

Write down the research findings in `docs/prompt_engineering/output_formatting_control.md`, including examples of prompts designed to elicit specific output formats.

**Step 3: Commit**

```bash
git add docs/prompt_engineering/output_formatting_control.md
git commit -m "docs: document output formatting control in prompts"
```

---

### Task 4: Performance Benchmarking

**Goal:** Establish a methodology for benchmarking the performance (e.g., latency, token usage, quality) of different prompt variations.

**Files:**
- Create: `docs/prompt_engineering/performance_benchmarking.md`

**Step 1: Define key performance metrics**

Identify relevant metrics for prompt performance, such as response time, token usage (input/output), and subjective/objective quality of the generated response.

**Step 2: Outline a benchmarking process**

Describe a step-by-step process for conducting benchmarks, including how to define test cases, run prompts, collect data, and analyze results. This might involve using shell scripts or specific tools.

**Step 3: Document the benchmarking methodology**

Write down the defined metrics and the benchmarking process in `docs/prompt_engineering/performance_benchmarking.md`.

**Step 4: Commit**

```bash
git add docs/prompt_engineering/performance_benchmarking.md
git commit -m "docs: outline prompt performance benchmarking methodology"
```

---

### Task 5: Iterative Refinement Loop

**Goal:** Document a systematic process for iteratively refining prompts based on performance benchmarks and desired outcomes.

**Files:**
- Create: `docs/prompt_engineering/iterative_refinement_loop.md`

**Step 1: Define a prompt refinement workflow**

Outline a workflow for continuously improving prompts, from initial design to testing, analysis, and subsequent adjustments. This should integrate with the benchmarking process from Task 4.

**Step 2: Document the refinement loop**

Write down the iterative refinement loop in `docs/prompt_engineering/iterative_refinement_loop.md`, emphasizing the cyclical nature of testing and improvement.

**Step 3: Commit**

```bash
git add docs/prompt_engineering/iterative_refinement_loop.md
git commit -m "docs: document iterative prompt refinement loop"
```
