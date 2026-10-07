# cordanaLLM/praetor Wiki Portal

Welcome to the official repository governance wiki for cordanaLLM/praetor.

## Governance Lifecycle Architecture

<figure class="praetor-figure" id="fig-governance-lifecycle" data-figure="governance-lifecycle" aria-describedby="fig-governance-lifecycle-text">
<picture>
<source media="(prefers-reduced-motion: reduce)" srcset="https://cordanallm.github.io/praetor/assets/figures/governance-lifecycle.static.svg" width="678" height="662">
<img src="https://cordanallm.github.io/praetor/assets/figures/governance-lifecycle.svg" alt="The governance lifecycle spans context compilation, policy resolution, and verification gating." width="678" height="712" loading="lazy">
</picture>
<figcaption>Governance Lifecycle</figcaption>
</figure>
<p><a href="https://cordanallm.github.io/praetor/wiki/Home/#fig-governance-lifecycle">Open the interactive figure</a></p>
<details class="praetor-figure__text" id="fig-governance-lifecycle-text"><summary>Text description</summary>
<ul>
<li>Vendor Projections: CLAUDE.md (&lt; 300 LOC), .cursor/rules/*.mdc, .github/copilot-instructions.md, .windsurfrules, .gemini/GEMINI.md, .codex/rules.md.</li>
<li>Boxes: AGENTS.md (Canonical Source), praetorctl compile-context, .standards.yaml (&amp; .standards.lock), Effective Policy (Lattice Supremum), .devcontainer &amp; Toolchain, praetorctl audit, praetorctl plan, praetorctl gate run, Gate stages, Ed25519 Exit-0 receipt.</li>
<li>AGENTS.md → praetorctl compile-context → CLAUDE.md.</li>
<li>praetorctl compile-context → .cursor/rules/*.mdc.</li>
<li>praetorctl compile-context → .github/copilot-instructions.md.</li>
<li>praetorctl compile-context → .windsurfrules.</li>
<li>praetorctl compile-context → .gemini/GEMINI.md.</li>
<li>praetorctl compile-context → .codex/rules.md.</li>
<li>.standards.yaml → Effective Policy → .devcontainer &amp; Toolchain.</li>
<li>Effective Policy → praetorctl audit.</li>
<li>Effective Policy → praetorctl plan.</li>
<li>praetorctl gate run → Gate stages → Ed25519 Exit-0 receipt.</li>
<li>Scenario 1, compile-context: AGENTS.md is transpiled to vendor-specific files. The single source of truth is read. Target-specific files are generated.</li>
<li>Scenario 2, policy: The lattice resolves standard definitions into effective policy. Manifest and lockfile are merged. Policy applies to the devcontainer toolchain, audit enforcement, and plan previews.</li>
<li>Scenario 3, gate run: praetorctl gate run executes the gated pipeline. The gate command triggers the verification cascade. A successful run mints a signed receipt.</li>
</ul>
</details>

The lifecycle has three flows. `praetorctl compile-context` reads `AGENTS.md` and writes
the vendor instruction files. `.standards.yaml` and `.standards.lock` resolve to one
effective policy, which the devcontainer toolchain, `praetorctl audit` and `praetorctl plan`
apply. `praetorctl gate run` runs the gate stages, and a passing run mints the Ed25519
Exit-0 receipt.

## Quick Navigation

| Document | Description |
| :--- | :--- |
| [HISS-Invariants](HISS-Invariants.md) | The High-Integrity Systems Standard (HISS) and the invariants AGENTS.md gates, with the rule and verification for each. |
| [HISS-Matrix](HISS-Matrix.md) | The full HISS catalog of 21 invariants, HISS-01 through HISS-21, with the enforcement and failure action of each. |
| [Architecture-Lattice](Architecture-Lattice.md) | Mathematical join-semilattice and Highest Standard Wins resolution. |
| [API-Reference](API-Reference.md) | CLI commands, MCP tools, and multi-forge driver specifications. |
