# Language Basics

This page introduces the core syntax and data model of **Ternlang**.

The language is built around **balanced ternary computation**, where uncertainty is a first-class computational state.

---

## Core Scalar Type: `trit`

The fundamental scalar type in Ternlang is `trit`.

A `trit` can take exactly three values:

| Value | Meaning | ML / Systems Interpretation |
|---|---|---|
| `reject` | negative | block / veto / false |
| `tend` | neutral | uncertainty / hold / abstain |
| `affirm` | positive | accept / proceed / true |

Example:

```ternlang
let signal: trit = affirm;
```

Unlike binary systems, `tend` is not null.

It is an explicit uncertainty state used for:

- abstention-aware inference
- safety gates
- delayed execution
- human review routing
- sparse model routing

---

## Variable Declaration

Variables are declared using `let`.

```ternlang
let x: trit = affirm;
let y: trit = tend;
let z: trit = reject;
```

Type annotations are explicit and strongly recommended.

---

## Functions

Functions are declared with `fn`.

```ternlang
fn classify(signal: trit) -> trit {
    return signal;
}
```

Function signature pattern:

```ternlang
fn name(parameter: type) -> return_type
```

Example with multiple parameters:

```ternlang
fn combine(a: trit, b: trit) -> trit {
    return consensus(a, b);
}
```

---

## Pattern Matching

Ternlang uses exhaustive ternary pattern matching.

Every `match` expression must cover all three states.

```ternlang
match signal {
    reject => { return reject; }
    tend   => { return tend;   }
    affirm => { return affirm; }
}
```

This is a compile-time safety guarantee.

Non-exhaustive matches are rejected by the compiler. :contentReference[oaicite:1]{index=1}

---

## Control Flow

### Match-based routing

Primary decision logic should use `match`.

```ternlang
fn triage(input: trit) -> trit {
    match input {
        reject => { return reject; }
        tend   => { return tend;   }
        affirm => { return affirm; }
    }
}
```

This is the preferred control structure for ternary state logic.

---

## Binary Compatibility Flow

For interoperability and legacy migration, binary control flow is supported.

```ternlang
if score > 0 {
    return affirm;
}
```

This is useful for:

- migrated Python logic
- SQL rule translation
- numeric threshold systems

---

## Built-in Ternary Operations

### Consensus

```ternlang
let result: trit = consensus(affirm, tend);
```

Expected output:

```text
tend
```

Consensus performs ternary aggregation.

---

### Deliberation Hold

```ternlang
let state: trit = tend;
```

This state indicates:

- insufficient evidence
- delayed action
- additional data collection required

This is central to uncertainty-aware ML inference.

---

## Minimal Function Example

```ternlang
fn gate(signal: trit) -> trit {
    match signal {
        reject => { return reject; }
        tend   => { return tend;   }
        affirm => { return affirm; }
    }
}
```

This pattern is widely used for:

- inference gates
- routing layers
- safety checks
- orchestration decisions

---

## Example: ML-style Classification Gate

```ternlang
fn classifier(confidence: trit) -> trit {
    match confidence {
        reject => { return reject; }
        tend   => { return tend;   }
        affirm => { return affirm; }
    }
}
```

Interpretation:

- `reject` → negative class
- `tend` → abstain
- `affirm` → positive class

This naturally supports selective prediction systems.

---

## Standard Library

Browse the standard library:

https://github.com/eriirfos-eng/ternary-intelligence-stack/tree/main/ternlang-root/stdlib

Key namespaces include:

- `std::*`
- `ml::*`
- `nn::*`
- `stats::*`
- `vision::*`
- `qnn::*`

:contentReference[oaicite:2]{index=2}

---

## Examples

Browse language examples:

https://github.com/eriirfos-eng/ternary-intelligence-stack/tree/main/ternlang-root/examples

Includes:

- medical triage
- infrastructure gating
- AI agent workflows
- financial decision pipelines

:contentReference[oaicite:3]{index=3}

---

## Next Pages

- [[Syntax Reference]]
- [[Standard Library]]
- [[BET Virtual Machine]]
- [[Sparse Inference Engine]]
