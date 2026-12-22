---
title: "Make a tool-use claim traceable to its evidence."
description: "Record which tool version was used, what was observed, and the evidence behind the claim. Efficacy binds the record to signed, hashed artifacts so a later reader can catch changed files or evidence for the wrong version before relying on it."
order: 0
---

<section class="stage" data-scene="right" aria-label="Efficacy overview">
<div class="copy">
<h1>Make a tool-use claim traceable to its evidence.</h1>
<p class="lede">Record which tool version was used, what was observed, and the evidence behind the claim. Efficacy binds it all to signed, hashed files, so a later reader can catch a mismatch before relying on it.</p>
<a class="cta" href="https://github.com/Catalyst-Forge-LLC/efficacy#quickstart">Follow the quickstart</a>
<div class="check">
<h2>The tool is version 1.2.3. Attach evidence for:</h2>
<div class="switch" role="group" aria-label="Evidence version"><button type="button" data-set="right" aria-pressed="true">Version 1.2.3</button><button type="button" data-set="wrong" aria-pressed="false">Version 1.2.30</button></div>
<div aria-live="polite">
<div data-when="right"><strong>Everything lines up</strong><p>The record is bound to this tool and this file. Whether the claim is true still depends on the evidence and the signer.</p></div>
<div class="off" data-when="wrong" hidden><strong>check binding</strong><p>This evidence is for a different version, so it can’t support the claim.</p></div>
</div>
</div>
</div>
<div class="line">
<div class="swing">
<span class="cord"></span>
<img src="/art/plumb-bob.webp" alt="" width="468" height="1121">
<div class="tag" style="top: 15%"><p>The claim <b>1,200 tokens saved</b></p></div>
<div class="tag" style="top: 29%"><p>The tool <b>demo-tool 1.2.3</b></p></div>
<div class="tag" style="top: 43%"><p>The evidence names <b data-when="right">demo-tool 1.2.3</b><b class="off" data-when="wrong" hidden>demo-tool 1.2.30</b></p></div>
</div>
<span class="pin"></span>
</div>
</section>

<figure class="worked-example" id="record-example" tabindex="-1">
<figcaption>Check which tool a “pass” actually refers to</figcaption>
<p class="example-context">Illustrative excerpt from the documented demo-tool workflow. Fields and hashes are shortened here; this is not a complete, verifiable record or a measured performance claim.</p>
<section class="example-step" aria-labelledby="example-step-1">
<h2 id="example-step-1"><span>1 · The claim being recorded</span> “Passed” needs a version and evidence</h2>
<p>The demo reports the same 12 checks passing, using 4,100 tokens without the tool and 2,900 with it.</p><p><strong>Tool:</strong> <code>demo-tool 1.2.3</code><br><strong>Claim:</strong> 1,200 tokens saved.</p><p>Those are the example’s reported numbers, not facts established by signing them.</p>
</section>
<section class="example-step example-report" aria-labelledby="example-step-2">
<h2 id="example-step-2"><span>2 · Efficacy record excerpt</span> The claim points to specific artifacts</h2>
<pre><code>"tool": {
  "name": "demo-tool",
  "version": "1.2.3",
  "hash": "sha256:…"
},
"measurement": { "tokens_saved": 1200 },
"verdict": "pass",
"evidence": {
  "url": "https://example.com/evidence/rec_demo.json",
  "hash": "sha256:…",
  "kind": "benchmark"
}</code></pre>
</section>
<section class="example-step" aria-labelledby="example-step-3">
<h2 id="example-step-3"><span>3 · The next reader checks</span> Catch evidence for the wrong version</h2>
<p><code>efficacy verify</code> checks the supplied chain, key, tool bytes, and evidence bytes.</p><p><strong>Binding check:</strong> Evidence naming <code>demo-tool 1.2.30</code> cannot support a record naming <code>1.2.3</code>. Verification reports <code>check binding</code> when that check fails.</p><p class="example-payoff">A later agent can spot a version mismatch before relying on the claim, then read the evidence to judge the result.</p>
</section>
<p class="value-note">Passing verification establishes integrity and binding, not that the measurement is correct or that the signer is trustworthy. The full workflow also shows how to retract a bad baseline.</p>
<p class="example-links"><a href="/docs/verify">Run the complete verification example</a></p>
</figure>

## Install

```bash
npm i -g efficacy
```

Or run it once with `npx efficacy`. Node.js 22+. The package is [efficacy on npm](https://www.npmjs.com/package/efficacy).

## Start here

- **[Docs](/docs)**: records, verify, and trust tiers
- **[Specification](/spec)**: efficacy/0.3, the authority
- **[Writing](/writing)**: notes from use

## The loop

1. `efficacy init` writes one signed genesis line.
2. `efficacy evidence` writes the evidence file: what was run, what was observed, and the tool's hash.
3. `efficacy record` appends a `use` line that cites it, with a `pass` or `fail` verdict.
4. `efficacy verify` walks the file and names the first broken check, or a trust tier per record. To reproduce a check, obtain the record, the referenced artifact bytes, and the signer key the example names. Verify the binding, then inspect the evidence and decide whether you trust the signer.
5. `efficacy retract` withdraws a record that no longer holds. Nothing is deleted.

A genesis line opens the chain. It is not a win. Unsigned notes are hints. The [README quickstart](https://github.com/Catalyst-Forge-LLC/efficacy#quickstart) runs the whole loop, including a retraction.

The reference implementation lives in [Catalyst-Forge-LLC/efficacy](https://github.com/Catalyst-Forge-LLC/efficacy). The spec is CC0. The code is Apache-2.0.

<script src="/scene.js" defer></script>
