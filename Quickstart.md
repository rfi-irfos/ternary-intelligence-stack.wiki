<html><head></head><body><pre><code class="language-md"># Quick Start

This guide provides a minimal setup and execution path for the **Ternary Intelligence Stack (TIS)** and **Ternlang** runtime.

The objective is to:

- install the CLI
- execute a `.tern` program
- inspect ternary state behavior
- compile to BET bytecode
- validate the local toolchain

---

## Requirements

- Rust toolchain (`cargo`, stable)
- Linux / macOS / Windows terminal
- Git (optional, for source build)

Check Cargo:

```bash
cargo --version
</code></pre><hr><h2>Install via Cargo</h2><p>Install the CLI package:</p><pre><code class="language-bash">cargo install ternlang-cli
</code></pre><p>Validate installation:</p><pre><code class="language-bash">ternlang --help
</code></pre><p>Expected command groups include:</p><pre><code class="language-text">run
build
repl
fmt
audit
translate
</code></pre><hr><h2>Create a Minimal Program</h2><p>Create a new file:</p><pre><code class="language-bash">touch quickstart.tern
</code></pre><p>Insert the following:</p><pre><code class="language-ternlang">fn classify(signal: trit) -&gt; trit {
    match signal {
        reject =&gt; { return reject; }
        tend   =&gt; { return tend;   }
        affirm =&gt; { return affirm; }
    }
}

let output: trit = classify(affirm);

match output {
    reject =&gt; { return reject; }
    tend   =&gt; { return tend;   }
    affirm =&gt; { return affirm; }
}
</code></pre><p>This defines a minimal <strong>ternary classification function</strong> over a single <code>trit</code> scalar.</p><hr><h2>Execute Inference</h2><p>Run the program:</p><pre><code class="language-bash">ternlang run quickstart.tern
</code></pre><p>Expected output:</p><pre><code class="language-text">affirm
</code></pre><p>This validates:</p><ul><li><p>parser</p></li><li><p>AST construction</p></li><li><p>pattern match exhaustiveness</p></li><li><p>BET VM execution</p></li><li><p>scalar ternary inference path</p></li></ul><hr><h2>Ternary State Space</h2><p>The runtime operates on balanced ternary state encoding.</p>
Trit | Semantic state | ML interpretation
-- | -- | --
reject | negative | suppress / veto
tend | neutral | uncertainty / hold
affirm | positive | accept / route

<p>This maps naturally to:</p><ul><li><p>classification confidence</p></li><li><p>abstention logic</p></li><li><p>uncertainty-aware decision routing</p></li><li><p>safety gating</p></li></ul><hr><h2>REPL Validation</h2><p>Launch the interactive shell:</p><pre><code class="language-bash">ternlang repl
</code></pre><p>Example test:</p><pre><code class="language-ternlang">consensus(affirm, tend)
</code></pre><p>Expected result:</p><pre><code class="language-text">tend
</code></pre><p>This operation performs a minimal <strong>ternary aggregation</strong>.</p><hr><h2>Compile to Bytecode</h2><p>Compile to BET bytecode:</p><pre><code class="language-bash">ternlang build quickstart.tern --output quickstart.bet
</code></pre><p>This validates:</p><ul><li><p>frontend compilation</p></li><li><p>opcode lowering</p></li><li><p>VM bytecode serialization</p></li></ul><p>Output artifact:</p><pre><code class="language-text">quickstart.bet
</code></pre><hr><h2>Run an Example Pipeline</h2><p>Execute a built-in example:</p><pre><code class="language-bash">ternlang run examples/05_medical_triage.tern
</code></pre><p>This provides a practical example of:</p><ul><li><p>state gating</p></li><li><p>hierarchical routing</p></li><li><p>multi-stage ternary decision flow</p></li></ul><p>Additional examples are available in:</p><ul><li><p>[[Example Library]]</p></li><li><p>[[Standard Library]]</p></li></ul><hr><h2>Toolchain Validation Workflow</h2><p>Recommended smoke-test sequence:</p><pre><code class="language-bash">ternlang run quickstart.tern
ternlang fmt quickstart.tern --write
ternlang build quickstart.tern --output quickstart.bet
ternlang repl
</code></pre><p>This validates the local development environment end-to-end.</p><hr><h2>Recommended Next Pages</h2><ul><li><p>[[Language Basics]]</p></li><li><p>[[Syntax Reference]]</p></li><li><p>[[BET Virtual Machine]]</p></li><li><p>[[Sparse Inference Engine]]</p></li><li><p>[[MoE-13 Orchestrator]]</p></li><li><p>[[REST API Reference]]</p></li></ul><hr><h2>ML / Data Science Context</h2><p>Ternlang is optimized for:</p><ul><li><p>uncertainty-aware inference</p></li><li><p>sparse ternary weight systems</p></li><li><p>abstention-capable classifiers</p></li><li><p>MoE routing</p></li><li><p>deliberative agent orchestration</p></li><li><p>safety-critical decision pipelines</p></li></ul><p>The <code>tend</code> state acts as a formal <strong>uncertainty carrier</strong> rather than a null fallback.</p><p>This is particularly relevant for:</p><ul><li><p>probabilistic reasoning</p></li><li><p>confidence thresholding</p></li><li><p>ensemble voting</p></li><li><p>human-in-the-loop review systems</p></li><li><p>explainable inference workflows</p></li></ul><pre><code></code></pre></body></html>