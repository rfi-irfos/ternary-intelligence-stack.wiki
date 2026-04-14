# Syntax Reference

This page defines the formal syntax structure of **Ternlang**.

For the formal grammar specification, see:

https://github.com/eriirfos-eng/ternary-intelligence-stack/blob/main/ternlang-root/spec/grammar.ebnf

---

## Lexical Structure

Ternlang source files use the `.tern` extension.

Example:

```text
program.tern
```

Source code is parsed into:

- tokens
- AST nodes
- BET bytecode instructions

---

## Comments

Single-line comments:

```ternlang
// this is a comment
```

Use comments for:

- logic documentation
- model assumptions
- safety gates
- experimental notes

---

## Identifiers

Identifiers are used for:

- variables
- functions
- modules
- namespaces

Example:

```ternlang
let signal: trit = affirm;
```

Valid examples:

```ternlang
my_var
safety_gate
expert13
consensus_score
```

---

## Primitive Types

### Trit

Primary scalar type:

```ternlang
trit
```

Possible values:

```ternlang
reject
tend
affirm
```

---

## Variable Declaration

Syntax:

```ternlang
let name: type = value;
```

Example:

```ternlang
let decision: trit = affirm;
```

Multiple declarations:

```ternlang
let a: trit = reject;
let b: trit = tend;
let c: trit = affirm;
```

---

## Function Definition

Syntax:

```ternlang
fn name(param: type) -> return_type {
    ...
}
```

Example:

```ternlang
fn classify(signal: trit) -> trit {
    return signal;
}
```

Multiple parameters:

```ternlang
fn combine(a: trit, b: trit) -> trit {
    return consensus(a, b);
}
```

---

## Return Statement

Syntax:

```ternlang
return value;
```

Example:

```ternlang
return affirm;
```

---

## Match Expression

Primary control structure for ternary logic.

Syntax:

```ternlang
match variable {
    reject => { ... }
    tend   => { ... }
    affirm => { ... }
}
```

Example:

```ternlang
match signal {
    reject => { return reject; }
    tend   => { return tend;   }
    affirm => { return affirm; }
}
```

All three arms must be present.

Non-exhaustive matches are compiler errors. :contentReference[oaicite:1]{index=1}

---

## Conditional Flow

Binary compatibility syntax is supported.

```ternlang
if score > 0 {
    return affirm;
}
```

Used for:

- translated Python logic
- SQL rule migration
- threshold classifiers

---

## Block Syntax

Blocks use braces:

```ternlang
{
    ...
}
```

Example:

```ternlang
fn gate(x: trit) -> trit {
    return x;
}
```

---

## Operators

### Assignment

```ternlang
=
```

Example:

```ternlang
let x: trit = affirm;
```

---

### Comparison

```ternlang
==
!=
<
>
<=
>=
```

Example:

```ternlang
if score >= 0 {
    return affirm;
}
```

---

### Logical Operators

```ternlang
&&
||
```

Example:

```ternlang
if valid && safe {
    return affirm;
}
```

---

## Function Calls

Syntax:

```ternlang
name(arg1, arg2)
```

Example:

```ternlang
consensus(affirm, tend)
```

---

## Module Imports

Syntax:

```ternlang
use std::module;
```

Example:

```ternlang
use std::math;
use nn::layers;
```

The resolver is built into the compiler frontend.

No runtime import I/O is required.

---

## Array / Tensor Indexing

Syntax:

```ternlang
tensor[row, col]
```

Example:

```ternlang
weights[2, 4]
```

Used for:

- tensors
- matrices
- sparse weights
- feature maps

---

## Sparse Directive

The inference runtime supports sparsity directives.

Syntax:

```ternlang
@sparseskip
```

Example:

```ternlang
@sparseskip
fn sparse_layer(x: trit) -> trit {
    return x;
}
```

This is used for sparse ternary inference optimization.

---

## Minimal Valid Program

```ternlang
fn main(signal: trit) -> trit {
    match signal {
        reject => { return reject; }
        tend   => { return tend;   }
        affirm => { return affirm; }
    }
}
```

---

## Formal Grammar

Full EBNF grammar:

https://github.com/eriirfos-eng/ternary-intelligence-stack/blob/main/ternlang-root/spec/grammar.ebnf

Specification directory:

https://github.com/eriirfos-eng/ternary-intelligence-stack/tree/main/ternlang-root/spec

:contentReference[oaicite:2]{index=2}

---

## Next Pages

- [[Standard Library]]
- [[BET Virtual Machine]]
- [[Sparse Inference Engine]]
- [[MoE-13 Orchestrator]]
