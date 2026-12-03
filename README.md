# ALP Style Guide (AI Literate Programming)

## The Manifesto
ALP is a standard for Human-Computer Interaction (HCI) in the age of AI. It asserts that **Code is the Source of Truth**. The explanation is a byproduct—a justification of the source. We write code that is inherently explainable. If the AI cannot justify the code, or the human cannot grasp the logic, the code is over-engineered and must be simplified.

---

## Core Principles

### 1. Code as Source
- **Rule**: The source code is the primary artifact. The explanation is a secondary artifact.
- **Reason**: Software is executed by machines, but understood by humans and agents. The code must be the anchor of reality.

### 2. Explainability as a Quality Constraint
- **Rule**: Do not write code that the AI cannot explain or the human cannot understand.
- **Constraint**: If a block of code requires dense, internal comments to be understood, it is a failure of the source. The code should be so clear that the "What, How, Why" can be extracted externally.

### 3. Zero Noise (Clean Source)
- **Rule**: No comments (`//`, `/* */`, `#`) within code blocks.
- **Reason**: Comments are "noise" that can distract an AI's attention. We move all "literacy" out of the source and into the explanation block to keep the source pure.

### 4. Atomic Digestibility
- **Rule**: Every code block must be a complete, standalone unit.
- **Action**: Provide copy-pasteable files. Avoid diffs or partial snippets. Each block should be a self-contained "truth" of the system.

### 5. Anti-Over-Engineering
- **Rule**: No "infrastructure for the sake of infrastructure."
- **Action**: No custom file types, no extra linting tools, no complex documentation schemas. Use standard Markdown. The goal is a seamless interaction between the user, the agent, and the source.

---

## The ALP Structure

Every contribution must follow this structure:

--- File: [Path/To/File] ---
```[language]
[Code block with zero comments]
```
**[File Name]**
- **What**: [Summary of the source]
- **How**: [Mechanical justification of the logic]
- **Why**: [Rationale for this specific implementation]

---

## Workflow for AI Agents
1. **Generate Source**: Produce the clean, comment-free code block.
2. **Justify Source**: Provide the "What, How, Why" triad.
3. **Self-Audit**: If the AI cannot clearly explain a line of the generated source, the agent must rewrite that source to be simpler.
4. **Verification**: Ensure the source passes all existing tests.

## Workflow for Humans
1. **Validate Source**: Read the code block to ensure it meets the functional requirement.
2. **Verify Literacy**: Read the "What, How, Why" to ensure the AI's justification matches the human's intent.
3. **Execute**: Copy and paste the code block directly into the project.
4. **Test**: Run the test suite to confirm the source is correct.

