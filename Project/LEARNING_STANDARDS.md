# LEARNING_STANDARDS.md

# Linux Engineering Learning Standards

## 1. Teaching Philosophy

The educational series must prioritize understanding over memorization.

The reader should understand:

- Why a technology exists.
- What problem it solves.
- How it works internally.
- How its components interact.
- How to observe its behavior.
- How to troubleshoot it.
- How to apply it in real systems.

The goal is to develop systems engineering knowledge,
not merely familiarity with Linux commands.

## 2. Zero-Knowledge Approach

Never assume previous Linux knowledge.

Introduce concepts progressively.

When introducing a new technical term:

1. Define it.
2. Explain its purpose.
3. Explain its context.
4. Connect it to previously learned concepts.
5. Use an understandable example.

Avoid unexplained terminology and circular definitions.

## 3. Explanation Depth

Use three complementary levels:

### Level A: Conceptual Understanding

Explain the idea, motivation, purpose, and relationships.

### Level B: Technical Understanding

Explain architecture, mechanisms, internal structures,
interfaces, execution flows, and implementation details.

### Level C: Practical Understanding

Demonstrate the concept through commands, experiments,
code, troubleshooting, and real-world scenarios.

Use all three levels where appropriate.

## 4. Examples

Examples must be meaningful and technically accurate.

Prefer:

- Real Linux terminal examples.
- Small reproducible experiments.
- C examples for system programming.
- Shell examples for administration and automation.
- Kernel documentation examples where appropriate.

Every non-trivial example must include an explanation.

## 5. Code Explanation Standard

For C and system programming examples:

- Explain every important include.
- Explain function declarations.
- Explain arguments.
- Explain return values.
- Explain error handling.
- Explain memory behavior.
- Explain resource ownership.
- Explain relevant system calls.
- Explain compilation.
- Explain execution.
- Explain expected output.

Do not assume familiarity with C when it is necessary
to understand an example.

## 6. Terminal Explanation Standard

For each command:

- Explain its purpose.
- Explain its syntax.
- Explain important options.
- Explain required permissions.
- Explain relevant files.
- Explain its effect on the system.
- Show representative output.
- Analyze the output.

## 7. Architecture and Diagrams

Use diagrams when they improve understanding.

Preferred formats:

- Mermaid flowcharts.
- Sequence diagrams.
- Architecture diagrams.
- Component relationship diagrams.
- Memory layout diagrams.
- Process lifecycle diagrams.

Every diagram must be explained in prose.

## 8. Practical Labs

Labs must have:

- Objective.
- Prerequisites.
- Environment.
- Required commands.
- Expected observations.
- Explanation.
- Verification.
- Cleanup instructions.
- Troubleshooting guidance.

Avoid unsafe modifications to the host system.

## 9. Scientific Accuracy

Distinguish between:

- Linux standards.
- Kernel implementation details.
- Distribution-specific behavior.
- Architecture-specific behavior.
- Version-specific behavior.

Never present an implementation detail as a universal rule.

Use authoritative documentation.

## 10. Content Quality

Avoid:

- Superficial definitions.
- Unnecessary repetition.
- Filler paragraphs.
- Unsupported claims.
- Unverified commands.
- Incorrect code.
- Artificially inflated chapter length.

Completeness means complete understanding,
not simply a large word count.

## 11. Persian Technical Writing

Use clear technical Persian.

Preserve standard English terminology.

Keep code, commands, paths, function names,
and technical identifiers in LTR format.

## 12. Final Educational Goal

The reader should be able to explain, inspect,
analyze, and troubleshoot the mechanisms studied.

The material should remain useful as a technical
reference after completing the learning series.

