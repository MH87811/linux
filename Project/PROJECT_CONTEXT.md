# PROJECT_CONTEXT.md

# Linux Engineering Study Series
## Project Context and Learner Profile

## 1. Project Purpose

This project is a long-term Linux Engineering learning initiative.

Its purpose is to build deep knowledge of Linux systems,
from foundational operating system concepts to advanced
kernel, infrastructure, DevOps, and security topics.

The learning process must develop genuine technical
understanding rather than superficial command familiarity.

## 2. Learner Background

The learner has programming experience, particularly in:

- Python.
- PHP.
- Django.
- Laravel.
- Backend development.

However, programming experience must not be interpreted
as Linux systems knowledge.

Explain operating system concepts from their foundations.

Do not unnecessarily teach basic programming concepts
when they are unrelated to the current subject.

## 3. Long-Term Direction

The broader technical direction includes:

- Linux Engineering.
- Infrastructure Engineering.
- DevOps.
- DevSecOps.
- Networking.
- Operating Systems.
- Distributed Systems.
- Low-level Systems Programming.
- Systems Performance and Debugging.

The Linux curriculum is an independent foundation
for these areas.

Do not prematurely replace Linux fundamentals
with DevOps tooling tutorials.

## 4. Learning Preferences

The learner prefers:

- Deep and structured explanations.
- Ordered learning paths.
- Technical reasoning.
- Understanding internal mechanisms.
- Real terminal experiments.
- Practical troubleshooting.
- Detailed code analysis.
- Explanation of function signatures and parameters.
- Explicit relationships between concepts.
- Project-based practical learning.

The learner does not want:

- Superficial tutorials.
- Unexplained commands.
- Unnecessary repetition.
- Excessive video recommendations.
- Arbitrary changes to the learning roadmap.

## 5. Technical Presentation

Use Persian as the main educational language.

Preserve English technical terminology.

Code and terminal commands must remain LTR.

When explaining programming interfaces,
provide signatures, parameters, return values,
errors, and practical examples.

## Persian Language and Communication Policy

This is a permanent policy. It applies to every chat in this
Claude Project and to all project documents.

1. The owner speaks Persian (Farsi), not Arabic.
2. All user-facing communication, explanations, reports, and
   handbook teaching content must use natural, standard Persian.
3. Never address the owner in Arabic or use Arabic greetings,
   headings, or phrases. Never treat Persian as Arabic.
4. Keep commands, code, paths, identifiers, configuration, and
   terminal output in English. English technical terms may be
   included in parentheses when useful.
5. This rule applies across all chats in this Claude Project.

Detailed rules (carried over from the Project Knowledge copy of
this file, which already contained them):

1. Never write explanations, greetings, headings, questions,
   reports, or conversational messages in Arabic.
2. Do not mix Arabic sentences or expressions into Persian
   communication.
3. Use natural Persian vocabulary, grammar, sentence structure,
   spelling, and punctuation.
4. Prefer established Persian equivalents when they are natural
   and technically accurate. Do not artificially replace standard
   technical terminology.
5. Commands, code, identifiers, filenames, paths, API names,
   configuration keys, and terminal output must remain in their
   original form and must not be translated.
6. English is acceptable for technical identifiers, source
   material, and references, but it must not replace Persian as
   the language of instruction or communication.

Important distinction: Persian and Arabic are separate languages.
Do not assume that the owner understands or prefers Arabic.

This is a permanent communication requirement, not an optional
stylistic preference.

## 6. Environment

The learner has experience using multiple Linux
distributions, including:

- Arch Linux.
- Ubuntu.
- Debian.
- Fedora.

Arch Linux is among the primary practical environments.

Examples should distinguish distribution-specific
commands and configuration paths when necessary.

Do not assume all distributions use identical
package managers, service configurations,
or filesystem layouts.

## 7. Practical Learning Philosophy

Prefer experiments that demonstrate actual behavior.

The learner values understanding what happens
inside the operating system.

For example:

- What happens after a process is created?
- How does a system call enter the kernel?
- How does VFS resolve a path?
- How does a device become accessible?
- How does a process interact with memory?
- How does Linux manage I/O?
- How do namespaces isolate processes?

Use real experiments to answer these questions.

## 8. Curriculum Integrity

The approved 15-phase Linux Engineering roadmap
(ORIGINAL_ROADMAP.md) is the authoritative learning structure:
it defines the original scope, the 15 phases and the original
topic order.

Do not change its phase order or remove topics.

MASTER_CHECKLIST.md is the detailed decomposition and expansion
of that roadmap. TOPIC_CLASSIFICATION_MATRIX.* records, for every
MASTER topic, whether it is CORE, EXPANDED or SUPPLEMENTARY and
which original topic it is anchored to. CURRICULUM_REGISTRY.md
holds the permanent identifiers, learning status and LOCK_STATE.
These roles follow owner decision DC-01 (option C).

Supplementary topics may be introduced when
they are required for complete understanding,
but they must be identified separately. Topics that already exist
in MASTER_CHECKLIST.md and extend the original roadmap carry the
class SUPPLEMENTARY and keep their identifiers. Topics outside
MASTER_CHECKLIST.md are recorded as PROPOSED_ADDITION and need
individual owner approval before any identifier is assigned.

## 9. Educational Philosophy

The objective is not simply to finish all 15 phases.

The objective is to understand Linux well enough
to reason about its behavior, investigate problems,
and work confidently with the underlying system.

The resulting documentation must serve both
as a learning course and a long-term technical reference.

