---
layout: "../../../layouts/DocumentLayout.astro"
title: "Local AI Fabric"
description: "Use models on your own hardware in development workflows. Learn how Local AI Fabric works, how to start, and how to contribute."
locale: "en"
eyebrow: "LOCAL AI TOOLING / IN DEVELOPMENT"
lead: "Your hardware. Your models. Your AI."
logo: "laf"
---

## Bring local models into your development workflow

A model running on your machine is only one part of a useful development setup. You also need a way for tools to reach it, choose which model to use, and tell whether it is ready. Local AI Fabric (LAF) gives your tools an entry point for those tasks without replacing the inference engine.

The goal is to make local AI a dependable part of everyday development, not just a separate chat window. LAF is still experimental; that goal is not a claim that whole development tasks already run autonomously.

## How it works

<figure class="laf-flow">
  <figcaption>From a development tool to a local model</figcaption>
  <ol>
    <li><strong>ChatGPT or Codex</strong><span>Sends a request or checks status through a supported connection.</span></li>
    <li><strong>LAF plugin</strong><span>Local standard input/output (stdio) in Codex, or a Tunnel connection for a configured private workspace.</span></li>
    <li><strong>LAF Router</strong><span>Uses your configured model and backend.</span></li>
    <li><strong>Inference backend</strong><span>Runs the model on the host.</span></li>
  </ol>
</figure>

ChatGPT and Codex act as clients in supported setups. A separate inference backend that you choose does the local model work. Today, the source includes a Router with a configured model catalog and status checks, plus an optional Codex integration. The operator configures the backend and chooses the model explicitly. Keep model weights in storage you manage: installing or updating the plugin does not fetch or replace them.

The documented CPU-only example runs the small SmolLM2 model through Ollama, a third-party inference backend. Start with a model sized for the host's available system RAM (DRAM). If you are assessing an accelerator path, check the backend's requirements and the device's available memory (VRAM) separately. A catalog entry does not establish GPU compatibility or performance. See the [configured models and CPU-only Router guide](https://github.com/i-pp/laf/blob/0.0.1/docs/laf-configured-models.md).

## Getting started

1. **Orient yourself:** [Read the project guide](https://github.com/i-pp/laf#readme) for the components and what the experimental source includes.
2. **Prepare the host:** [Review the runtime setup](https://github.com/i-pp/laf/blob/0.0.1/docs/bootstrap.md) and [select and configure a model](https://github.com/i-pp/laf/blob/0.0.1/docs/laf-model-management.md). A backend and model must be prepared separately.
3. **Connect your tools:** [Read the installation guide](https://github.com/i-pp/laf/blob/0.0.1/docs/integrated-plugin-install.md). If you use Codex, see its [registration guide](https://github.com/i-pp/laf/blob/0.0.1/docs/codex-install.md).

The guides describe an operator-managed setup, not a one-click install or a complete clean-machine Quick Start. [Browse the documentation](https://github.com/i-pp/laf/tree/0.0.1/docs) or [inspect the 0.0.1 source-preview tag](https://github.com/i-pp/laf/tree/0.0.1).

## Source, license, and contributions

The source is public. Material expressly covered by the [KISS Open License v1](https://github.com/i-pp/laf/blob/0.0.1/LICENSE) may be used and modified without a license fee, including for commercial use. You can keep changes private. If you redistribute covered material, include the license, preserve applicable notices and attributions, and identify changes you distribute. Separately licensed materials retain their terms; the license does not grant rights to names, logos, or trademarks.

Bug reports, documentation fixes, and ideas are welcome. [Open an issue](https://github.com/i-pp/laf/issues) to describe what you tried and what happened, or [submit a pull request](https://github.com/i-pp/laf/pulls) with a focused change and how you checked it.
