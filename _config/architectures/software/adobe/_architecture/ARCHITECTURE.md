# Adobe enterprise architecture

Architecture ID: `adobe`. Group: `software`. Status: review draft, version 1.0.
Baseline December 2026; target November 2029.

**This is an illustrative, independent model, not an Adobe document.** It is the portfolio-centric
view beside the five Adobe productscapes in **productscape-examples**. It was written after them
and partly from them, so agreement between the two is not independent confirmation.

## Request for architecture work

Modelled sponsor: the portfolio board. Question: which services should the four product families
share, in which order, and what does each family have to change?

## Scope

In scope: the product platforms behind the enterprise offers, the services they share, and the
corporate systems that touch contracts and usage. Out of scope: consumer, student and education
offers, feature roadmaps of the families, and infrastructure detail.

## Public facts used

From public pages reviewed for the productscapes on 19 December 2026. Each domain lists them in
`_domain/sources.json`; none was checked again for this model.

- Product names and what the products do. Brand Visibility was called LLM Optimizer before.
- Coworker, Agent Orchestrator and the move from one to the other. Coworker user groups did not
  yet synchronise with the Admin Console in November 2026.
- Frame.io review replaces the older Workfront proof viewer for new customers.
- Acrobat Sign API credentials are managed apart from some other Adobe products.
- Experience Platform keeps profiles in Azure Cosmos DB and data in an Azure data lake. Acrobat AI
  features use Azure OpenAI. Knowledge Base and Analyzer run on AWS. Acrobat Sign uses AWS and Azure.
- Adobe completed the acquisition of Semrush in April 2026.

## Inferred

- The split into applications, the capability map and the data entities. Adobe does not publish these.
- That usage is counted in separate meters. Public pages describe generative credits, document
  transactions and AI credits; three separate systems are an assumption.
- That audit records are kept per product, and that brand rules overlap.

## Invented

- Everything marked "(modelled)", all ratings, fit scores, cost bands and criticality, and hosting not
  listed above.
- The organisation units, boards, stakeholder positions, objectives and their values.
- The four programmes, all work packages, dates, plateaus and retirements, including those of the
  proof viewer and Agent Orchestrator.
- All decisions, dispensations, change requests, requirements and risks.

## Architecture story

1. **Baseline 2026.** Strong families on a partly shared foundation. Agents already work across them.
2. **Transition 1, end of FY2027.** Shared meter and model gateway live; agent groups follow the
   Admin Console; older proof viewer closed.
3. **Transition 2, end of FY2028.** Three meters, the separate Acrobat Sign registration and Agent
   Orchestrator retired; audit hub live.
4. **Target, end of FY2029.** One audit trail and one source of brand rules.

## Open questions for the architecture board

1. Can one unit cover images, documents and agent work, or only one report?
2. Should Brand Intelligence be the source of brand rules while it needs a services engagement?
3. Should Adobe Analytics get a retirement date?
4. Should agents be able to prepare agreements?

## Verification

```sh
python3 eascapes.py validate adobe --strict
python3 eascapes.py build adobe
```
