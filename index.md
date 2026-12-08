---
title: "mTeSS-X: Scaling training portal federation for RIs through Multi-tenanting and Exchange"
toc: false
---

<div class="row">
  <div class="col-12 col-lg-8">
    <p>The mTeSS-X project (2024–2026) addressed the fragmentation of training resources across research infrastructures, science clusters and EOSC communities. Building on the open-source <a href="https://tess.elixir-europe.org/about">TeSS platform</a>, and its deployment in <a href="https://tess.elixir-europe.org/about">ELIXIR</a> and <a href="https://www.panosc.eu/training-catalogue/">PaNOSC</a>, the project demonstrated how training registries can share resources while retaining their own identity, curation and governance.
     </p>
    <p>The project delivered two complementary ways to federate registries:</p>
    <ul>
        <li><b>mTeSS spaces</b> let multiple communities run distinct, branded registries on one managed TeSS service.</li>
        <li><b>TeSS-X</b> lets independent TeSS and non-TeSS registries exchange metadata using a pull-based protocol.</li>
    </ul>
  </div>  
  <div class="col-12 col-lg-4"><img src="images/ri-350x160.svg" alt="Research Infrastructures for life sciences and photo neutron sciences" /></div>
</div>

These approaches can be combined, so communities can choose a model that fits their needs. The project deployed four operational TeSSHubs and piloted the approaches with more than ten national and thematic registries, including ELIXIR, PaN-Training, CERN HEP Training and NFDI’s DALIA.

<div class="row index-splash">
  <div class="col-12 col-md-4 col-lg-4">
    <h3>Shared registries</h3>
    <p>mTeSS and TeSSHub spaces provide each community with a distinct registry, URL and identity while sharing a managed service. Spaces can be public or private and retain independent content curation.</p>
  </div>

  <div class="col-12 col-md-4 col-lg-4">
    <h3>Interoperable exchange</h3>
    <p>TeSS-X uses OAI-PMH and the Training Registry eXchange (TRX) metadata model to let destination registries pull and filter materials and events from other registries, with source provenance retained.</p>
  </div>

  <div class="col-12 col-md-4 col-lg-4">
    <h3>Community-built foundations</h3>
    <p>More than 30 stakeholders from 20 countries helped shape the pilots and the minimal, schema.org-based TRX metadata model, designed to make exchange practical across different registries.</p>
  </div>
</div>

## Outcomes and next steps

The pilots showed that mirroring registries into spaces is a practical route to onboarding, while cross-registry discovery depends on well-curated metadata. Future work includes shared curation guidance, better metadata registration and enrichment, relevance filters, wider adoption, and sustainable governance for a federated training commons.

* [Learn how multi-space registries work](./multi-space)
* [Learn how TeSS-X exchange works](./exchange)
* [Learn how the minimum metadata model works](./trx)
* [Explore TeSSHub4EOSC](./tesshub4eosc)
* [Read the mTeSS-X final deliverable](https://doi.org/10.5281/zenodo.24836731)
* [View the project page on the OSCARS website](https://www.oscars-project.eu/projects/mtess-x-scaling-training-portal-federation-ris-through-multi-tenanting-and-exchange)

## TeSSHubs developed by the project

* [ELIXIR TeSSHub](https://tesshub.org/)
* [Helmholtz TeSSHub](https://tesshub.helmholtz.cloud)
* [CERN HEP Training TeSSHub](https://heptraining.cern.ch/)
* [TeSSHub4EOSC](https://tesshub4eosc.eu/)

## Project partners
<div class="row partners">
  <div class="col-6 col-md-3 col-lg-3">
    <a href="https://www.manchester.ac.uk/" title="The University of Manchester"><img src="images/logos/uom.png" alt="The University of Manchester"  /></a>
  </div>
  <div class="col-6 col-md-3 col-lg-3">
    <a href="https://www.hzdr.de/db/Cms?pOid=44909&pNid=0&pLang=en" title="Helmholtz-Zentrum Dresden-Rossendorf"><img src="images/logos/hzdr.png" alt="Helmholtz-Zentrum Dresden-Rossendorf" /></a>
  </div>
  <div class="col-6 col-md-2 col-lg-2">
    <a href="https://www.ul.ie/" title="University of Limerick"><img src="images/logos/ul.png" alt="University of Limerick" /></a>
  </div>
  <div class="col-6 col-md-2 col-lg-2">
    <a href="https://ut.ee/en" title="University of Tartu"><img src="images/logos/tartu.png" alt="University of Tartu" /></a>
  </div>
  <div class="col-6 col-md-2 col-lg-2">
    <a href="https://home.cern/" title="CERN"><img src="images/logos/cern.svg" alt="CERN" /></a>
  </div>
</div>

<!--
[The University of Manchester](https://www.manchester.ac.uk/), [Helmholtz-Zentrum Dresden-Rossendorf](https://www.hzdr.de/db/Cms?pOid=44909&pNid=0&pLang=en), [University of Limerick](https://www.ul.ie/), [University of Tartu](https://ut.ee/en)
-->

### Supporters

[ALBA Synchrotron](https://www.cells.es/en), [Bioconductor](https://bioconductor.org/), [BioFAIR](https://biofair.uk/), [ELIXIR Belgium](https://www.elixir-belgium.org/), [ELIXIR Europe](https://elixir-europe.org/), [Ersilia](https://www.ersilia.io/), [European Synchrotron Radiation Facility (ESRF)](https://esrf.fr/), [Helmholtz Metadata Collaboration (HMC) Hub Matter](https://helmholtz-metadaten.de/en), [OLS](https://we-are-ols.org/)


### Project team members
Carole Goble (Principle Investigator, The University of Manchester), Oliver Knodel (Helmholtz-Zentrum Dresden-Rossendorf), Finn Bacall (The University of Manchester), Phil Reed (The University of Manchester), Munazah Andrabi (The University of Manchester), Kenneth Rioja (CERN), Maria Doyle (University of Limerick), Hedi Peterson (TARTU ULIKOOL)
