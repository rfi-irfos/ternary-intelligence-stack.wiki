# Quick Start

This page provides the minimal setup and execution workflow for **Ternlang** and the **Ternary Intelligence Stack (TIS)**.

The objective is to:

- install the CLI
- run a `.tern` file
- validate ternary state execution
- compile BET bytecode
- verify local toolchain integrity

---

## Requirements

Before starting, ensure the following tools are available:

- Rust toolchain (`cargo`, stable)
- terminal environment (Linux / macOS / Windows)
- Git *(optional, for source build)*

Verify Cargo:

```bash
cargo --version
```

---

## Install the CLI

Install the Ternlang CLI via Cargo:

```bash
cargo install ternlang-cli
```

Validate installation:

```bash
ternlang --help
```

Expected command groups include:

```text
run
build
repl
fmt
audit
translate
```

---

## Create a Minimal Program

Create a new file:

```bash
touch quickstart.tern
```

Insert the following:

```ternlang
fn classify(signal: trit) -> trit {
    match signal {
        reject => { return reject; }
        tend   => { return tend;   }
        affirm => { return affirm; }
    }
}

let output: trit = classify(affirm);

match output {
    reject => { return reject; }
    tend   => { return tend;   }
    affirm => { return affirm; }
}
```

This defines a minimal ternary classification flow.

---

## Run the Program

Execute:

```bash
ternlang run quickstart.tern
```

Expected output:

```text
affirm
```

This validates:

- parser
- AST generation
- exhaustive ternary match logic
- BET VM execution

---

## Ternary State Space

| Trit | State | Interpretation |
|---|---|---|
| `reject` | negative | block / veto |
| `tend` | neutral | uncertainty / hold |
| `affirm` | positive | accept / proceed |

The `tend` state acts as a formal uncertainty carrier.

---

## Use the REPL

Launch the interactive shell:

```bash
ternlang repl
```

Example:

```ternlang
consensus(affirm, tend)
```

Expected output:

```text
tend
```

This performs a minimal ternary aggregation.

---

## Compile to BET Bytecode

Build bytecode output:

```bash
ternlang build quickstart.tern --output quickstart.bet
```

This validates:

- frontend compilation
- opcode lowering
- bytecode serialization

Output artifact:

```text
quickstart.bet
```

---

## Explore the Standard Library

Browse the full standard library modules:

https://github.com/eriirfos-eng/ternary-intelligence-stack/tree/main/ternlang-root/stdlib

This includes:

- `std::*`
- `ml::*`
- `nn::*`
- `stats::*`
- `vision::*`
- `qnn::*`

---

## Run an Example Program

Execute a built-in example:

```bash
ternlang run examples/05_medical_triage.tern
```

Browse the full example collection:

https://github.com/eriirfos-eng/ternary-intelligence-stack/tree/fd4f3f9417385396760ff62d52fda86ab0cb4b2b/ternlang-root/examples

Examples include:

- medical triage
- aerospace systems
- infrastructure control
- finance
- AI agent workflows

---

## Recommended Validation Workflow

```bash
ternlang run quickstart.tern
ternlang fmt quickstart.tern --write
ternlang build quickstart.tern --output quickstart.bet
ternlang repl
```

---

## Next Pages

- [[Language Basics]]
- [[Syntax Reference]]
- [[BET Virtual Machine]]
- [[Sparse Inference Engine]]
- [[MoE-13 Orchestrator]]
- [[REST API Reference]]
