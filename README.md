# Forgehand

**Research overview · Private implementation**

How can a reviewer tell whether a coding agent actually finished its task? Forgehand records what the worker changed and what it ran. A separate component, Loop Governor, decides whether the evidence meets the task requirements.

## A decision you can check

Suppose a worker exits successfully and two tests pass. The same run stops before the worker records completion. What should the reviewer see?

| Evidence | Decision |
| --- | --- |
| Two checks passed | Keep the test results. |
| The run stopped without a finish record | Keep the stopped status. |
| A release is requested | Withhold acceptance. A successful command cannot override a stopped run. |

This example comes from a [controlled coding exercise](https://aretedriver.github.io/arete-portfolio/#arete-mind-case-study). It illustrates the decision rule. This repository contains documentation only. There is no public executable or independent production qualification.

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
    H[Human / External Orchestrator] --> F[Forgehand: Engineering Execution Layer]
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

Forgehand is responsible for coordinating engineering execution. Governance is delegated to a separate control layer responsible for scope, authority, evidence requirements, budgets, escalation, and completion decisions.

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

Forgehand does not assume every engineering task requires an AI model.

A conventional test runner, static analyzer, deterministic script, local model, or hosted reasoning model may each be appropriate depending on the problem.

The objective is to make these capabilities available within a consistent execution environment while maintaining visibility into how work is performed and evaluated.

The underlying hypothesis is that more reliable engineering agents may emerge as much from improvements in their surrounding infrastructure as from improvements in the models themselves.

## Relationship to ambient intelligence and edge AI

Forgehand also represents one component of a broader investigation into distributed intelligent computing environments.

Within such an environment, reasoning, memory, orchestration, governance, and execution need not reside within the same process or physical machine.

A dedicated execution environment could make it possible to delegate work across available computing resources, including local hardware and remote workers, while preserving consistent operational boundaries.

This raises interesting questions around resource discovery, interoperability, distributed execution, and the role of deterministic software within intelligent systems.

These remain areas of active exploration rather than claims of completed functionality.

## Relationship to Animus

Forgehand is designed as an independently usable execution environment and does not require Animus.

However, the projects share complementary architectural interests.

- **[Animus](https://github.com/Arete-Consortium/animus):** Coordination, orchestration, and governance of intelligent systems.
- **Forgehand:** Controlled execution of engineering workflows.
- **[Memboot](https://github.com/AreteDriver/memboot):** Persistent, locally managed AI memory (archived repository).

Together, these projects explore how independently developed capabilities might cooperate within modular intelligent computing environments.

## Current development status

The private research implementation includes the following components.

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

Distributed execution remains an open research question.

Forgehand's execution boundaries provide operational containment and policy enforcement. They should not be interpreted as a hardened security sandbox.

## Open questions

- How much engineering work can be delegated without requiring continuous inference?
- What constitutes sufficient evidence for an autonomous completion claim?
- How should authority be distributed across independent agents and execution environments?
- Can engineering execution contracts become portable across models and frameworks?
- How can distributed workers cooperate while preserving isolation, accountability, and recoverability?

## Collaboration

I'm interested in connecting with people working in agent infrastructure, engineering automation, distributed systems, edge AI, and AI governance.

Forgehand is part of an ongoing investigation into how these disciplines might converge into more reliable and adaptable intelligent systems.

I welcome technical discussions, architectural feedback, and opportunities to collaborate.

Contact: jamesyng79@gmail.com

## Repository status

This repository provides a public architectural overview of Forgehand. The implementation repository is currently private.
