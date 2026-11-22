---
layout: "../../../layouts/DocumentLayout.astro"
title: "Local AI Fabric"
description: "Local AI Fabric 0.0.1 experimental source preview and the limits of its workspace validation."
locale: "en"
eyebrow: "0.0.1 / EXPERIMENTAL SOURCE PREVIEW"
lead: "A coordination layer for bringing local models into development workflows."
logo: "laf"
---

## What LAF does

Local AI Fabric (LAF) connects local models and development tools. Its Router gives clients an entry point for selecting a model and checking whether the local service is ready. LAF coordinates existing inference engines rather than replacing them.

## What was checked in 0.0.1

In one private workspace, we verified the plugin entry and repeated a read-only Router status check after updating it. This check did not load a model or run inference.

That is a limited workspace verification, not a general installation test or an inference benchmark. A clean-host installation, broader compatibility, production operation, and support commitments are outside this preview.

## Explore the source

[View the 0.0.1 source tag on GitHub](https://github.com/i-pp/laf/tree/0.0.1) · [Browse the LAF repository](https://github.com/i-pp/laf)

The source preview is not a generally available plugin release. The tag does not provide access to the private workspace or its services.
