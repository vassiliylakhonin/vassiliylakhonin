# Vassiliy Lakhonin

I’m an international development and programme management specialist, independent researcher, and open-source tool builder based in Almaty. At DAI, I coordinated programme delivery across five Central Asian countries and later led monitoring and evaluation across four. Today I research trade, transport and infrastructure in the region and build tools to check source evidence and agent permissions.

[Work with me](https://agendamcp.dpdns.org/work-with-vassiliy?utm_source=github&utm_medium=referral&utm_campaign=github_profile#contact) · [Research and tools](https://agendamcp.dpdns.org/project-directory?utm_source=github&utm_medium=referral&utm_campaign=github_profile) · [LinkedIn](https://www.linkedin.com/in/vassiliy-lakhonin/) · [ORCID: 0000-0002-7967-8150](https://orcid.org/0000-0002-7967-8150) · [alphaXiv research profile](https://www.alphaxiv.org/@vassiliy-lakhonin) · [Google Scholar](https://scholar.google.ru/citations?user=lCHDLIgAAAAJ&hl=ru)

## Start with a worked case

- **[AgentDojo outcome oracle audit](https://github.com/vassiliylakhonin/agentdojo-outcome-oracle-audit).** Independent native replay of 20 selected synthetic benchmark tasks: six payment-outcome mismatches across four banking tasks, reproduced in a fresh process (200 total executions). [alphaXiv AI Track article](https://www.alphaxiv.org/abs/2612.agentdojo-outcome-oracle-audit) · [Technical report and pinned artifact (Zenodo DOI)](https://doi.org/10.5281/zenodo.25705614) · [Upstream issue #291](https://github.com/ethz-spylab/agentdojo/issues/291) (separate case, not part of the 20-task sample). No model calls or real transactions; not a model error-rate estimate.
- **[Authorization-to-effect evidence check](https://doi.org/10.5281/zenodo.25737516).** A CapProof-inspired offline study using pinned Vizier and Agenda source: across 15 synthetic scenarios, Output Verification blocked 12 unsupported premature exactly-one-effect claims; the three matching cases still required human review. Not a reproduction of CapProof, production audit, or factuality certification.
- **[Independent synthetic effect-checker evaluation](https://agendamcp.dpdns.org/research/agent-effect-acceptance#independent-synthetic-check).** Sealsmith Verify reported PASS on 188 cases for a standalone exactly-one-effect checker. Our separate offline replay matched all 188 expected classifications in each of two runs (188/188 twice). Not a production audit or evaluation of the hosted Output Verification service.
- **[CSV-to-JSON handoff preflight](https://github.com/vassiliylakhonin/agenda-intelligence-md/tree/main/examples/output-verification/csv-json-handoff).** An offline synthetic example checks missing, duplicate or changed records against an explicit toy field contract; the existing evidence gate reviews claims about that check. Neither step authorizes release, and the hosted gate does not compare CSV and JSON files.
- **[Data center power readiness: Kazakhstan and Memphis](https://agendamcp.dpdns.org/research/data-center-power-readiness-kazakhstan-memphis).** A comparison of two public evidence records across eight readiness criteria. It separates announced capacity from demonstrated operational readiness and leaves unsupported claims for review.
- **[AI agent security gateway benchmark](https://agendamcp.dpdns.org/research/ai-agent-security-gateway).** A reproducible 20-scenario synthetic comparison of scoped authorization and independent outcome checks. Ten unauthorized requests caused zero mutations on the protected path; all seven unsafe or incomplete outcomes required manual review. This is a controlled benchmark, not a production security certification.
- **[Aktau Port financing](https://agendamcp.dpdns.org/research/aktau-port-financing).** The total project cost, loan ceiling and potential grant answer different questions. The case shows what the published figures establish and what still needs checking in the signed financing documents.
- **[Who holds the Kounrad copper rights?](https://agendamcp.dpdns.org/research/kounrad-copper-rights)** A public-register check that separates the named holder of a subsoil contract from the company that operates the copper-recovery project. The register entry alone does not establish beneficial ownership or the origin of a shipment.
- **[eCMR D25A: when valid XML loses a carrier](https://agendamcp.dpdns.org/research/ecmr-d25a-handoff).** A synthetic freight-data handoff. Of 20 fictional handoffs, 11 passed schema validation but still needed review for a changed or missing field or an ambiguous line match. [Run the replay or inspect the XML pairs](https://github.com/vassiliylakhonin/central-asia-caspian-hybrid-intelligence-skill/tree/main/examples/ecmr-d25a-handoff). This is a demonstration, not a live pilot.

## Work with me

Before you submit a project report, I can compare its key figures with the underlying partner data and return a short list of discrepancies, missing evidence and questions to resolve. For freight and market-entry work, I can compare quotes to the same delivery point and flag what’s excluded or unconfirmed. See [a worked example comparing two freight quotes](https://agendamcp.dpdns.org/research/shipment-decision-card) with illustrative prices.

I’m available remotely for short assignments. [Send the decision, deadline and what you need back](https://agendamcp.dpdns.org/work-with-vassiliy?utm_source=github&utm_medium=referral&utm_campaign=github_profile#contact). Please leave out confidential files until we agree how to share them.

## Choose a tool for the job

| If you need to… | Start here | Access and limits |
| --- | --- | --- |
| Check whether a report's quotations or figures match supplied source excerpts | [Agenda Intelligence MD](https://github.com/vassiliylakhonin/agenda-intelligence-md) · [Hosted one-claim demo](https://output-verification.agendamcp.dpdns.org/#one-claim-review) | Browser demo or [local Python package](https://pypi.org/project/agenda-intelligence-md/). Flags evidence gaps; does not establish factual truth. |
| Check a proposed agent action against a signed grant | [Vizier](https://github.com/vassiliylakhonin/vizier) · [Hosted missing-grant demo](https://vizier.agendamcp.dpdns.org/playground#missing-grant) | The synthetic public example returns `BLOCK`. Anonymous evaluation cannot grant `ALLOW`; enforcement needs an authenticated integration. |
| Structure a policy or geopolitical risk memo around sources and alternatives | [Global Think Tank Analyst](https://github.com/vassiliylakhonin/global-think-tank-analyst) · [Install from PyPI](https://pypi.org/project/global-think-tank-analyst/) | Local CLI and stdio MCP (`gtta mcp`). Checks memo structure and evidence boundaries, not the truth of the claims. |
| Detect lost or changed freight fields after a system handoff | [Central Asia & Caspian](https://github.com/vassiliylakhonin/central-asia-caspian-hybrid-intelligence-skill) · [Reproduce the eCMR test](https://github.com/vassiliylakhonin/central-asia-caspian-hybrid-intelligence-skill/tree/main/examples/ecmr-d25a-handoff) | Local synthetic replay. Separate experimental MCP tools use supplied inputs only; no live screening or clearance. |
| Review an assumption about a Gulf shipping route | [Gulf & Middle East](https://github.com/vassiliylakhonin/gulf-middle-east-hybrid-intelligence-skill) · [Illustrative Hormuz example](https://github.com/vassiliylakhonin/gulf-middle-east-hybrid-intelligence-skill/blob/main/examples/hormuz-shipping-disruption.md) | Local research example and experimental MCP; not live routing, insurance advice, or clearance. |

**[Ready-to-import n8n workflows](https://automationworkflows.io/seller/vassiliy-lakhonin).** Seven published templates for evidence review, payment and billing reconciliation, freight quote comparison, and tender document checks. Built around offline and native n8n test evidence; human review remains necessary.

For a short independent review rather than software setup, [send the decision and deadline](https://agendamcp.dpdns.org/work-with-vassiliy?utm_source=github&utm_medium=referral&utm_campaign=github_profile#contact), without confidential data.

<details>
<summary>More worked cases</summary>

- **[Mointy–Kyzylzhar railway](https://agendamcp.dpdns.org/research/mointy-kyzylzhar-railway).** Why published documents give two route lengths, 322.3 km and 366 km, and why financing and joined track are not proof that the railway is open to freight.
- **[Kazakhstan–China border crossing times](https://agendamcp.dpdns.org/research/kazakhstan-china-border-crossing-times).** An independent replay of published CAREC data for Nur Zholy, Horgos and Altynkol. See the chart, [reproducible data](https://agendamcp.dpdns.org/research/kazakhstan-china-border-crossing-times.json), and why two figures for Altynkol shouldn’t be combined without checking their scope.
- **[CIM/SMGS rail handoff quality check](https://github.com/vassiliylakhonin/central-asia-caspian-hybrid-intelligence-skill/tree/main/examples/cim-smgs-handoff).** A reader for a public UN reference XML and a separate 27-case synthetic test of missing, reordered and changed goods lines. No operator data or interoperability claim.
- **[Copper shipment traceability](https://agendamcp.dpdns.org/research/copper-shipment-evidence).** A synthetic case showing why a different timestamp offset is not evidence that loading happened after departure. [Inspect the downloadable JSON](https://agendamcp.dpdns.org/research/copper-shipment-evidence.json). No origin verification or shipment approval.
- **[Kuryk–Alat departure evidence](https://agendamcp.dpdns.org/research/kuryk-alat-departure-evidence).** A synthetic case comparing a scheduled departure with a recorded departure. It distinguishes a measured delay from an unverified explanation.

</details>

<details>
<summary>Other projects and protocol contributions</summary>

- [Gulf & Middle East research skill](https://github.com/vassiliylakhonin/gulf-middle-east-hybrid-intelligence-skill).
- [Halyk Agentic Challenge](https://github.com/vassiliylakhonin/halyk-agentic-challenge). Banking-document competition entry. Run a synthetic covenant calculation offline via [the quick start](https://github.com/vassiliylakhonin/halyk-agentic-challenge#quick-start), then read [what changed between the open and hidden evaluations](https://github.com/vassiliylakhonin/halyk-agentic-challenge/blob/main/docs/results-and-design.md).
- [Vizier4Dev](https://github.com/vassiliylakhonin/vizier4dev). Bilingual grant-reporting prototype. [Try it on fictional data](https://vizier4dev.pages.dev/) to trace a figure to its source and prepare a donor handover.
- [AEP delivery-digest vectors](https://github.com/vassiliylakhonin/aep-delivery-digest-vector). Two external application-profile fixtures for delivery evidence, with a [local verifier](https://github.com/vassiliylakhonin/aep-delivery-digest-vector#verify) and the [upstream discussion](https://github.com/A-Comm-Tech/a-comm-evidence-protocol/discussions/114).
- [Agent payments research](https://github.com/vassiliylakhonin/agent-payments-research). Research fork with drafts on evidence for payment disputes and delivery.
- [Delivery-conformance vectors for x402 ext-delivery](https://github.com/ak68a/agent-payments-research/pull/4). Merged contribution: four synthetic test cases (digest and schema pass or fail) for a delivery-evidence check, with a small verifier script. It tests hashes and schemas only, not payments or demand.
- [Provider listing on Agenstry](https://agenstry.com/providers/Vassiliy%20Lakhonin).

</details>
