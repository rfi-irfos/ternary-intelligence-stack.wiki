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

- Rust toolchain (`cargo`, stable)
- Linux / macOS / Windows terminal
- Git *(optional, for source build)*

Verify Cargo:

```bash
cargo --version
```

---

## Install the CLI

Install via Cargo:

```bash
cargo install ternlang-cli
```

Validate installation:

```bash
ternlang --help
```

Expected command set includes:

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

Create a file:

```bash
touch quickstart.tern
```

Insert:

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
- exhaustive match logic
- BET VM execution

---

## Ternary State Space

| Trit | State | Interpretation |
|---|---|---|
| `reject` | negative | block / veto |
| `tend` | neutral | uncertainty / hold |
| `affirm` | positive | accept / proceed |

The `tend` state is a first-class uncertainty signal.

---

## Use the REPL

Launch the interactive environment:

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

## Run an Example

Execute a built-in example:

```bash
ternlang run examples/05_medical_triage.tern
```

Additional examples:

- [[Example Library]]
- [[Standard Library]]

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
