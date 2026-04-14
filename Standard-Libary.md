# Standard Library

This page provides an overview of the **Ternlang Standard Library (stdlib)**.

The standard library contains reusable modules for:

- core utilities
- mathematical operations
- machine learning
- neural network layers
- statistical methods
- signal processing
- optimization
- research workflows

Repository path:

https://github.com/eriirfos-eng/ternary-intelligence-stack/tree/main/ternlang-root/stdlib

---

## Overview

The stdlib is organized into domain-specific namespaces.

Primary groups include:

- `std::*`
- `classical::*`
- `ml::*`
- `nn::*`
- `stats::*`
- `vision::*`
- `rl::*`
- `qnn::*`

These modules are resolved at compile time.

---

## Core Namespace

The `std::*` namespace contains foundational utilities.

Example:

```ternlang
use std::math;
use std::logic;
```

Typical functionality includes:

- scalar transforms
- aggregation
- logic gates
- state transitions
- tensor helpers

---

## Logic Operations

Common ternary logic primitives:

```ternlang
consensus(a, b)
```

Example:

```ternlang
let result: trit = consensus(affirm, tend);
```

Expected output:

```text
tend
```

This is frequently used in:

- ensemble inference
- expert routing
- safety voting
- decision fusion

---

## Machine Learning Namespace

The `ml::*` namespace provides model-level utilities.

Example:

```ternlang
use ml::layers;
use ml::inference;
```

Typical components:

- inference layers
- sparse routing
- ternary classifiers
- uncertainty gates
- aggregation pipelines

---

## Neural Networks

The `nn::*` namespace provides neural network abstractions.

Example:

```ternlang
use nn::dense;
use nn::activation;
```

Used for:

- MLP layers
- sparse transforms
- ternary weight propagation
- activation routing

---

## Statistics

The `stats::*` namespace contains statistical and probabilistic operations.

Example:

```ternlang
use stats::distribution;
use stats::variance;
```

Typical use cases:

- variance estimation
- confidence scoring
- signal calibration
- evidence weighting

---

## Vision Modules

The `vision::*` namespace is used for visual ML workflows.

Example:

```ternlang
use vision::filters;
use vision::feature_extract;
```

Supports:

- image transforms
- sparse convolution workflows
- feature tensor routing

---

## Reinforcement Learning

The `rl::*` namespace supports sequential decision systems.

Example:

```ternlang
use rl::policy;
use rl::reward;
```

Typical applications:

- agent routing
- policy evaluation
- safety-constrained action gates

---

## Quantum / Qutrit Modules

The `qnn::*` namespace provides research-grade qutrit modules.

Example:

```ternlang
use qnn::qutrit_layer;
```

Used for:

- qutrit inference research
- quantum-classical bridge workflows
- ternary state superposition models

---

## Example Usage

```ternlang
use std::logic;
use ml::inference;

fn evaluate(signal: trit) -> trit {
    return consensus(signal, affirm);
}
```

---

## Repository

Browse the full standard library:

https://github.com/eriirfos-eng/ternary-intelligence-stack/tree/main/ternlang-root/stdlib

([github.com](https://github.com/eriirfos-eng/ternary-intelligence-stack/tree/main/ternlang-root/stdlib))
