# ForgeHand

**A framework-agnostic execution environment for governed software engineering agents.**

## Overview

ForgeHand explores a fundamental problem in agentic software engineering: how do we delegate meaningful engineering work to AI systems while maintaining control, accountability, and confidence in the resulting work?

As AI models become more capable, the challenge increasingly extends beyond generating code. It involves managing execution environments, assembling relevant context, enforcing boundaries, verifying outcomes, and recovering from failures.

ForgeHand addresses these challenges through a modular, model-agnostic engineering execution environment. Its architecture separates execution from authorization, allowing independently developed capabilities to operate within defined engineering and governance contracts.

> **ForgeHand executes capabilities. The Governor authorizes their actions and completion claims.**

## Design principles

- **Model agnostic:** Avoid unnecessary dependencies on individual AI models or providers.
- **Framework agnostic:** Support independently developed workers, tools, and execution mechanisms.
- **Deterministic where possible:** Use conventional software when inference is unnecessary.
- **Bounded delegation:** Capabilities operate within established permissions and constraints.
- **Evidence-driven completion:** Completion claims require supporting evidence.
- **Human authority:** Preserve human oversight, escalation, and intervention.
- **Modularity:** Allow components to evolve independently through defined interfaces.
- **Recoverability:** Design for interrupted execution, inspection, and controlled recovery.

## Conceptual architecture

```mermaid
flowchart TD
    H[Human / External Orchestrator] --> F[ForgeHand: Engineering Execution Layer]
    F --> W[Workspace Management]
    F --> C[Context Assembly]
    F --> E[Execution Management]
    W --> G[Governance Layer]
    C --> G
    E --> G
    G --> T[Workers / Tools / Models]
    T --> R[Results and Artifacts]
    R --> G
    G --> H
```

ForgeHand is responsible for coordinating engineering execution. Governance is delegated to a separate control layer responsible for scope, authority, evidence requirements, budgets, escalation, and completion decisions.

This separation is intentional. The component performing work should not have unrestricted authority to determine whether that work is acceptable.

## Core capabilities

| Capability | Purpose |
|---|---|
| Workspace management | Establish isolated and identifiable engineering workspaces. |
| Context assembly | Provide relevant, bounded context for delegated work. |
| Execution management | Coordinate commands, workers, and engineering workflows. |
| Engineering profiles | Define specialized approaches to different engineering tasks. |
| Evidence collection | Produce inspectable artifacts supporting verification. |
| Governance integration | Separate execution capability from decision authority. |
| Resumability | Support controlled recovery from interrupted work. |
| Plugin architecture | Enable independently developed capabilities through defined contracts. |

## Engineering approach

ForgeHand does not assume every engineering task requires an AI model.

A conventional test runner, static analyzer, deterministic script, local model, or hosted reasoning model may each be appropriate depending on the problem.

The objective is to make these capabilities available within a consistent execution environment while maintaining visibility into how work is performed and evaluated.

The underlying hypothesis is that more reliable engineering agents may emerge as much from improvements in their surrounding infrastructure as from improvements in the models themselves.

## Relationship to ambient intelligence and edge AI

ForgeHand also represents one component of a broader investigation into distributed intelligent computing environments.

Within such an environment, reasoning, memory, orchestration, governance, and execution need not reside within the same process or physical machine.

A dedicated execution environment could make it possible to delegate work across available computing resources, including local hardware and remote workers, while preserving consistent operational boundaries.

This raises interesting questions around resource discovery, interoperability, distributed execution, and the role of deterministic software within intelligent systems.

These remain areas of active exploration rather than claims of completed functionality.

## Relationship to Animus

ForgeHand is designed as an independently usable execution environment and does not require Animus.

However, the projects share complementary architectural interests.

- **[Animus](https://github.com/Arete-Consortium/animus):** Coordination, orchestration, and governance of intelligent systems.
- **ForgeHand:** Controlled execution of engineering workflows.
- **[Memboot](https://github.com/AreteDriver/memboot):** Persistent, locally managed AI memory (archived repository).

Together, these projects explore how independently developed capabilities might cooperate within modular intelligent computing environments.

## Current development status

ForgeHand is under active development. The current implementation includes:

- A working execution kernel.
- Engineering and debugging profiles.
- Workspace isolation and lifecycle management.
- Command-based execution.
- Governance integration.
- Evidence collection and inspection.
- Controlled recovery mechanisms.
- A versioned plugin interface.
- Automated testing and engineering quality gates.

The initial execution environment does not require a language model to demonstrate its core harness mechanics.

Additional engineering profiles, distributed execution capabilities, and expanded integrations represent ongoing or future development.

ForgeHand's execution boundaries provide operational containment and policy enforcement. They should not be interpreted as a hardened security sandbox.

## Open questions

- How much engineering work can be delegated without requiring continuous inference?
- What constitutes sufficient evidence for an autonomous completion claim?
- How should authority be distributed across independent agents and execution environments?
- Can engineering execution contracts become portable across models and frameworks?
- How can distributed workers cooperate while preserving isolation, accountability, and recoverability?

## Collaboration

I'm interested in connecting with people working in agent infrastructure, engineering automation, distributed systems, edge AI, and AI governance.

ForgeHand is part of an ongoing investigation into how these disciplines might converge into more reliable and adaptable intelligent systems.

I welcome technical discussions, architectural feedback, and opportunities to collaborate.

Contact: jamesyng79@gmail.com

## Repository status

This repository provides a public architectural overview of ForgeHand. The implementation repository is currently private.
