---
title: "TeSS-X: exchanging training resources between registries"
toc: false
---

<div class="objective"><p>
<span class="objname"><strong>TeSS-<span class="u">X</span></strong></span>:
independent registries pull selected training resources from one another.
</p></div>

<div class="row">
<div class="col-12 col-md-6 col-lg-6">
{% include image.html file="graphic-exchange.svg" alt="Graphic of training resource exchange between registries" class="graphic-objective" %}
</div>
<div class="col-12 col-md-6 col-lg-6">
<p>
TeSS-X uses OAI-PMH to let a destination registry harvest metadata from a source. The source does not push records. A destination can configure filters to select relevant materials and events, and schedule regular synchronisation.
</p>
<p>
The [Training Registry eXchange (TRX) metadata model](trx) provides a shared, schema.org-based description for exchange. Each harvested record retains its provenance and identifiers. The protocol can also connect TeSS registries to non-TeSS registries that expose OAI-PMH.
</p>
</div>
</div>

## What the pilots showed

TeSS-X supports both exchange between standalone registries and onboarding content into TeSSHub spaces. In practice, mirroring a source registry into a space has been a useful adoption path. Selective cross-domain exchange needs well-curated metadata: the ELIXIR-to-PaN-Training pilot required more than 50 filters to exclude irrelevant material. The project therefore identified curation guidance, better metadata quality and more effective relevance signals as important next steps.

The current exchange focuses on materials and events; learning paths are not exchanged. Read more about the [TRX metadata model](https://github.com/ElixirTeSS/TRX-metadata-model) and [shared TeSSHub spaces](./multi-space).
