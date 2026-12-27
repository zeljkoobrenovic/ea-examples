# BUX enterprise architecture

Architecture ID: `bux`. Group: `financial-services`. Status: review draft, version 1.0.
Baseline December 2026; target December 2029.

**This is an illustrative, independent model.** It is not BUX's architecture,
organization, roadmap or decision log. It was written to show what a complete
TOGAF-style architecture repository looks like for a regulated fintech inside a
banking group, and to serve as the portfolio-centric view of BUX beside the
customer-centric BUX domain in **productscape-examples**. Treat every system
name, vendor assignment, programme, decision, metric and date as invented unless
it is listed under "Public facts" below.

## Request for architecture work

Modelled sponsor: CEO of BUX, with the ABN AMRO Integration Board. Purpose: give
the 2027-2029 integration cycle ("One Group, One BUX") a shared target state,
decide which capabilities move onto ABN AMRO group platforms, sequence the
control and clean-up work, and trace objectives to work packages, applications
and technology.

## Scope

In scope: every BUX client proposition (Basic, Plus and Prime tiers; stocks,
ETFs and ETPs; Investment Plans and Prime plans; interest on cash; stock
lending; inbound portfolio transfer; the planned BUX Savings), client service and
operations, and the back-office capabilities a product team would not own:
finance and accounting, treasury, prudential and regulatory reporting,
procurement and ICT third-party management, HR and workplace, security
operations and workforce identity.

Out of scope: ABN AMRO banking outside the BUX relationship, the internal design
of ABN AMRO Clearing and group platforms (only their service boundaries),
licence and capital structure, and advice to clients.

ADM depth (see `preliminary/governance.json`): full for Vision, Business,
Application and Phases E/F; medium for Data, Technology, G and Requirements;
light for Preliminary and H.

## Public facts used as framing

These come from the sources reviewed for the productscape BUX domain
(`productscape-examples/_config/product-domains/other/bux/_domain/sources.json`,
accessed 18 December 2026) and are used only as context:

- BUX is a mobile neobroker headquartered in Amsterdam, active in eight
  countries; a secondary source (NL Times, July 2024) cites about 500,000 clients.
- ABN AMRO completed its acquisition of BUX in 2024; BUX describes itself as part
  of the ABN AMRO group.
- BUX offers Basic, Plus and Prime tiers, market, limit, GTC and Zero Orders,
  fractional investing, Investment Plans from EUR 5 per asset, Prime Investment
  Plans with model portfolios created by J.P. Morgan Asset Management, interest
  on uninvested cash, opt-in stock lending and an inbound portfolio transfer.
- Client assets are held separately through BUX Custody and ABN AMRO Clearing.
- BUX stopped direct crypto in March 2024; crypto ETPs remain available.
- BUX announced savings accounts and term deposits developed with ABN AMRO; the
  launch date differs between public pages, so it is modelled as planned.
- French and Spanish financial transaction taxes are withheld on qualifying
  purchases, and Belgian taxes are partly withheld.

Regulatory framing (MiFID II, MiFIR transaction reporting, DORA from January
2025, the EU ban on payment for order flow, IFR/IFD, GDPR) is general public
knowledge, not a statement about BUX's compliance status.

## Inventions

Everything else is invented for illustration, including:

- the application inventory (60 entries: 52 applications in production at
  baseline, of which 3 are phasing out, plus 8 planned BUX or group platforms;
  11 are retired by the target), every vendor name marked "(modelled)", and all lifecycle, TIME, fit
  and cost ratings;
- the organization units, headcounts, stakeholders' concerns and governance bodies;
- every objective baseline and target (for example 61% automatic reconciliation,
  51 BUX-operated applications, 68% DORA control coverage);
- the five programmes (Control & Evidence, Group Rails, Savings, Simplify &
  Modernize, Clear Investing), 19 work packages, dates and budget bands;
- the hosting on AWS and every technology choice;
- all architecture decisions, dispensations, change requests, requirements and risks.

The productscape BUX model also says that hosting, vendors, databases and teams
are not established publicly; this model fills those gaps by invention.

## Architecture story

Four plateaus structure the roadmap:

1. **Baseline 2026: a fintech stack inside a bank.** Strong cloud-native client
   services (app, orders, plans, payments) on AWS; reconciliation and treasury
   on spreadsheets; run-off systems from direct crypto and older subscriptions;
   Java 8 and MySQL 5.7 under the execution gateway and the client money ledger;
   stand-alone SaaS for finance, support, workforce identity and security
   monitoring. ABN AMRO Clearing already provides clearing and custody.
2. **Transition 1 (end 2027): control & clean-up.** Reconciliation platform and
   evidence archive live, DORA evidenced, BUX Savings launched on the group
   savings ledger, case platform for client service, run-off systems retired.
3. **Transition 2 (end 2028): group rails.** Group CIAM, group finance and
   treasury, group SOC, Entra ID and M365; spreadsheet reconciliation and
   treasury retired; execution gateway and client money ledger replatformed.
4. **Target 2029: BUX on shared rails.** A lean BUX product platform beside group
   platforms for commodity capabilities, with automated transfers and country
   tax packs.

## Modelling notes

- Group platforms (ABN AMRO Clearing, group CIAM, savings ledger, finance, SOC,
  workforce identity) are owned in this model by the aggregated unit
  `org-abn-group`, which is not part of BUX.
- Applications have no hosting attribute in the metamodel; hosting is recorded on
  technology components (`hosting`) and reaches applications through
  `technologyIds`.
- Cost is the relative `costBand` (S, M, L, XL), as in the Odido example.
- No individual people are modelled: stakeholders are roles and organization
  units are aggregated.

## Open questions for the architecture board

1. Should BUX keep its own data platform beside the group data lake (ADR-012 is
   still proposed)?
2. Is a BUX Salesforce org the right client-service platform, or should BUX use
   the group CRM org directly (ADR-008)?
3. Can delivery capacity carry the 2028 overlap of savings, group migrations and
   replatforming (risk-capacity)?
4. When should outbound portfolio transfer be offered (CR-001)?

## Verification

From the project root, run:

```sh
python3 eascapes.py validate bux --strict
python3 eascapes.py stats bux
python3 eascapes.py build bux
```
