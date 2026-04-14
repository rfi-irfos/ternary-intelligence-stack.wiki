# Welcome to the Ternary Intelligence Stack Wiki

Welcome to the official technical documentation hub for the **Ternary Intelligence Stack (TIS)**.

This Wiki supports the ongoing development of **Ternlang** — a systems programming language, inference runtime, and deliberative AI framework built on **balanced ternary logic**.

While conventional computing systems operate on binary states (`0` and `1`), TIS introduces a third formal state for **uncertainty-aware computation**:

- `-1` → reject
- ` 0` → tend / hold
- `+1` → affirm

This additional state enables systems that can reason more honestly under incomplete, conflicting, or evolving evidence.

Rather than forcing every decision into a yes-or-no outcome, the stack is designed to preserve uncertainty as a **first-class computational signal**.

---

## What this Wiki is for

This Wiki serves as the central documentation space for the full TIS ecosystem.

Here you will find:

- architecture overviews
- crate-level documentation
- protocol specifications
- runtime and API references
- compiler and VM internals
- safety and compliance documentation
- deployment guides
- research notes and implementation rationale

The goal is to provide both **developer-facing documentation** and **technical context** for researchers, contributors, and enterprise adopters.

---

## What is the Ternary Intelligence Stack?

The Ternary Intelligence Stack is a modular ecosystem built around the **Ternlang language and runtime**.

It includes:

- **Ternlang Core** — lexer, parser, AST, VM
- **Balanced Ternary Execution (BET-VM)** — triadic virtual machine
- **Sparse inference runtime** with `@sparseskip`
- **MoE-13 deliberation engine**
- **MCP tools and API infrastructure**
- **protocol standards** such as TSON, TTP, and T-POSIX
- **hardware and FPGA integrations**
- **enterprise deployment modules**

The stack is designed for AI systems, safety-critical decision pipelines, research computing, and post-binary systems engineering.

---

## Why ternary logic?

Binary systems are excellent at deterministic computation.

However, modern AI and high-stakes reasoning systems often operate under uncertainty.

Traditional pipelines usually compress uncertainty into:

- forced confidence
- nullable values
- heuristic thresholds

TIS instead models uncertainty directly as part of the computation itself.

The `tend` state is not an error condition.

It is an explicit instruction to **pause, gather evidence, deliberate, or escalate to oversight**.

This makes ternary logic especially suited for:

- AI reasoning systems
- explainable agents
- compliance-sensitive workflows
- safety gating
- uncertainty-aware orchestration

---

## Documentation map

Start here depending on what you need:

### Getting started
- [[Installation Guide]]
- [[Quick Start]]
- [[CLI Commands]]
- [[Language Basics]]

### Architecture
- [[System Architecture]]
- [[BET Virtual Machine]]
- [[MoE-13 Orchestrator]]
- [[Sparse Inference Engine]]

### Standards & Protocols
- [[BET-ISA]]
- [[TSON]]
- [[TTP]]
- [[T-POSIX]]

### API & MCP
- [[REST API Reference]]
- [[MCP Server Tools]]
- [[Authentication and Keys]]

### Research & Compliance
- [[Whitepaper]]
- [[EU AI Act Compliance]]
- [[Safety and Audit Logging]]

---

## Project status

The Ternary Intelligence Stack is under active development by **RFI-IRFOS**.

This Wiki evolves alongside the codebase and is intended to document both stable releases and ongoing architectural work.

Contributions, technical discussions, and academic collaboration are welcome.

---

*The next frontier is not scaling alone — it is logic.*
