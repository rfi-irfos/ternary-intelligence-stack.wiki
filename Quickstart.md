<html><head></head><body><p>Absolutely — <strong>Quick Start</strong> should be the page that turns curiosity into the <em>first successful interaction</em>.</p><p>The rule here is simple:</p><blockquote><p>someone should be able to go from “what is this?” to “I ran my first <code>.tern</code> file” in under 3 minutes.</p></blockquote><p>That means:</p><ul><li><p>minimal theory</p></li><li><p>copy-paste ready</p></li><li><p>visible success fast</p></li><li><p>one tiny example</p></li><li><p>next steps links</p></li></ul><p>Here’s a clean <strong><code>Quick Start.md</code></strong> page in Markdown for your wiki.</p><hr><pre><code class="language-md"># Quick Start

Welcome to **Ternlang** — the balanced ternary programming language and runtime at the core of the **Ternary Intelligence Stack (TIS)**.

This guide gets you from zero to your first `.tern` program in just a few minutes.

---

## 1) Install the CLI

The fastest way to get started is through Cargo.

```bash
cargo install ternlang-cli
</code></pre><p>Verify the installation:</p><pre><code class="language-bash">ternlang --help
</code></pre><p>You should now see the available commands such as:</p><ul><li><p><code>run</code></p></li><li><p><code>build</code></p></li><li><p><code>repl</code></p></li><li><p><code>fmt</code></p></li><li><p><code>audit</code></p></li><li><p><code>translate</code></p></li></ul><hr><h2>2) Create your first <code>.tern</code> file</h2><p>Create a new file called:</p><pre><code class="language-bash">hello.tern
</code></pre><p>Paste the following code:</p><pre><code class="language-ternlang">fn decide(signal: trit) -&gt; trit {
    match signal {
        reject =&gt; { return reject; }
        tend   =&gt; { return tend;   }
        affirm =&gt; { return affirm; }
    }
}

let result: trit = decide(affirm);

match result {
    reject =&gt; { return reject; }
    tend   =&gt; { return tend;   }
    affirm =&gt; { return affirm; }
}
</code></pre><p>This is the simplest possible Ternlang decision flow.</p><hr><h2>3) Run it</h2><p>Execute directly from the terminal:</p><pre><code class="language-bash">ternlang run hello.tern
</code></pre><p>Expected result:</p><pre><code class="language-text">affirm
</code></pre><p>Congratulations — you just ran your first balanced ternary program.</p><hr><h2>4) Understand the three states</h2><p>Ternlang works with <strong>trits</strong> instead of binary booleans.</p>
Value | Meaning
-- | --
reject | negative / block / veto
tend | hold / insufficient evidence
affirm | positive / proceed

<p>Unlike binary logic, uncertainty is a native part of the computation.</p><p>This means the system can formally represent:</p><blockquote><p>“not enough evidence yet”</p></blockquote><p>instead of forcing a yes/no answer.</p><hr><h2>5) Try the REPL</h2><p>For quick experiments, launch the interactive shell:</p><pre><code class="language-bash">ternlang repl
</code></pre><p>Inside the REPL you can test expressions and logic flows live.</p><p>Example:</p><pre><code class="language-ternlang">consensus(affirm, tend)
</code></pre><p>Expected output:</p><pre><code class="language-text">tend
</code></pre><p>Perfect for learning and rapid prototyping.</p><hr><h2>6) Build bytecode</h2><p>Compile your program into BET bytecode:</p><pre><code class="language-bash">ternlang build hello.tern --output hello.bet
</code></pre><p>This produces executable bytecode for the <strong>Balanced Ternary Execution VM</strong>.</p><hr><h2>7) Try an example from the library</h2><p>Run one of the built-in examples:</p><pre><code class="language-bash">ternlang run examples/03_rocket_launch.tern
</code></pre><p>Or explore the example library:</p><ul><li><p>aerospace</p></li><li><p>medical triage</p></li><li><p>finance</p></li><li><p>infrastructure</p></li><li><p>AI agents</p></li><li><p>civic systems</p></li></ul><p>See: [[Example Library]]</p><hr><h2>8) Next steps</h2><p>Recommended next pages:</p><ul><li><p>[[Language Basics]]</p></li><li><p>[[Syntax Reference]]</p></li><li><p>[[Standard Library]]</p></li><li><p>[[BET Virtual Machine]]</p></li><li><p>[[MoE-13 Orchestrator]]</p></li></ul><hr><h2>Quick mental model</h2><p>Think of Ternlang as:</p><blockquote><p>systems programming + uncertainty-aware logic + AI orchestration</p></blockquote><p>It is designed for applications where a binary yes/no is not enough.</p><p>Examples include:</p><ul><li><p>AI decision systems</p></li><li><p>safety gates</p></li><li><p>medical triage</p></li><li><p>infrastructure control</p></li><li><p>explainable agents</p></li></ul><hr><p><em>Your first program compiled. Now let the trits do the thinking.</em></p><pre><code>
---