# Vassiliy Lakhonin

I’m an independent researcher and open-source tool builder in Almaty. I study Central Asian trade and transport corridors, and build tools for checking evidence and agent permissions. I’m testing where these tools help most: reviewing a research claim, updating a client memo, or checking whether shipment data survived a handoff.

## Start with a worked case

- **[Mointy–Kyzylzhar railway](https://agendamcp.dpdns.org/research/mointy-kyzylzhar-railway).** Why published documents give two route lengths, 322.3 km and 366 km, and why financing and joined track are not proof that the railway is open to freight.
- **[Kazakhstan–China border crossing times](https://agendamcp.dpdns.org/research/kazakhstan-china-border-crossing-times).** An independent replay of published CAREC data for Nur Zholy, Horgos and Altynkol. See the chart, [reproducible data](https://agendamcp.dpdns.org/research/kazakhstan-china-border-crossing-times.json), and why two figures for Altynkol shouldn’t be combined without checking their scope.
- **[eCMR D25A: when valid XML loses a carrier](https://agendamcp.dpdns.org/research/ecmr-d25a-handoff).** A synthetic freight-data handoff. Of 20 fictional handoffs, 11 passed schema validation but still needed review for a changed or missing field or an ambiguous line match. [Run the replay or inspect the XML pairs](https://github.com/vassiliylakhonin/central-asia-caspian-hybrid-intelligence-skill/tree/main/examples/ecmr-d25a-handoff). This is a demonstration, not a live pilot.
- **[CIM/SMGS rail handoff quality check](https://github.com/vassiliylakhonin/central-asia-caspian-hybrid-intelligence-skill/tree/main/examples/cim-smgs-handoff).** A reader for a public UN reference XML and a separate 27-case synthetic test of missing, reordered and changed goods lines. No operator data or interoperability claim.
- **[Copper shipment traceability](https://agendamcp.dpdns.org/research/copper-shipment-evidence).** A synthetic case showing why a different timestamp offset is not evidence that loading happened after departure. [Inspect the downloadable JSON](https://agendamcp.dpdns.org/research/copper-shipment-evidence.json). No origin verification or shipment approval.
- **[Aktau Port financing](https://agendamcp.dpdns.org/research/aktau-port-financing).** What published loan and grant ceilings tell us, and what still needs checking in the signed financing documents.

[Browse the research cases and tools](https://agendamcp.dpdns.org/project-directory).

## Tools you can try

- **[Agenda Intelligence MD](https://github.com/vassiliylakhonin/agenda-intelligence-md):** flags missing citations, altered quotations and numbers that do not match supplied excerpts. It does not verify factual truth. [Try one claim](https://output-verification.agendamcp.dpdns.org/#one-claim-review) or [install v1.27.2 from PyPI](https://pypi.org/project/agenda-intelligence-md/1.27.2/).
- **[Vizier](https://github.com/vassiliylakhonin/vizier):** check a proposed agent action against a signed grant. Blocking the action requires an enforcement integration. [Try a missing-permission example](https://vizier.agendamcp.dpdns.org/playground#missing-grant).

I’m open to remote research and short consulting assignments on Central Asian trade, transport and evidence quality. [Send me the question you need to answer](https://agendamcp.dpdns.org/work-with-vassiliy#contact).

<details>
<summary>Research skills, prototypes and protocol contributions</summary>

- Research skills: [Central Asia & Caspian](https://github.com/vassiliylakhonin/central-asia-caspian-hybrid-intelligence-skill), [Global Think Tank Analyst](https://github.com/vassiliylakhonin/global-think-tank-analyst), and [Gulf & Middle East](https://github.com/vassiliylakhonin/gulf-middle-east-hybrid-intelligence-skill).
- [Halyk Agentic Challenge](https://github.com/vassiliylakhonin/halyk-agentic-challenge). Banking-document competition entry. Run a synthetic covenant calculation offline via [the quick start](https://github.com/vassiliylakhonin/halyk-agentic-challenge#quick-start), then read [what changed between the open and hidden evaluations](https://github.com/vassiliylakhonin/halyk-agentic-challenge/blob/main/docs/results-and-design.md).
- [Vizier4Dev](https://github.com/vassiliylakhonin/vizier4dev). Bilingual grant-reporting prototype. [Try it on fictional data](https://vizier4dev.pages.dev/) to trace a figure to its source and prepare a donor handover.
- [AEP delivery-digest vectors](https://github.com/vassiliylakhonin/aep-delivery-digest-vector). Two external application-profile fixtures for delivery evidence, with a [local verifier](https://github.com/vassiliylakhonin/aep-delivery-digest-vector#verify) and the [upstream discussion](https://github.com/A-Comm-Tech/a-comm-evidence-protocol/discussions/114).
- [Agent payments research](https://github.com/vassiliylakhonin/agent-payments-research). Research fork with drafts on evidence for payment disputes and delivery.
- [Delivery-conformance vectors for x402 ext-delivery](https://github.com/ak68a/agent-payments-research/pull/4). Merged contribution: four synthetic test cases (digest and schema pass or fail) for a delivery-evidence check, with a small verifier script. It tests hashes and schemas only, not payments or demand.
- [Full agent and skills catalog on Agenstry](https://agenstry.com/providers/Vassiliy%20Lakhonin).

</details>

[Research portfolio](https://agendamcp.dpdns.org/work-with-vassiliy) · [LinkedIn](https://www.linkedin.com/in/vassiliy-lakhonin/)
