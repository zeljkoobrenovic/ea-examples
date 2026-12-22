# Odido enterprise architecture

Architecture ID: `odido`. Group: `telecom`. Status: review draft, version 1.0.
Baseline December 2026; target December 2029.

**This is an illustrative, independent model.** It is not Odido's architecture,
organization, roadmap or decision log. It was written to show what a complete
TOGAF-style architecture repository looks like for a realistic company. Treat
every system name, vendor assignment, programme, decision, metric and date as
invented unless it is listed under "Public facts" below.

## Request for architecture work

Modelled sponsor: Chief Digital & IT Officer, with the Transformation Portfolio
Board. Purpose: give the 2027-2029 "One Stack" transformation a shared target
state, a sequenced roadmap and a traceable link from business objectives to
work packages, applications and technology.

## Scope

In scope: consumer mobile, home internet (fibre on partner networks and
Klik&Klaar 5G FWA) and TV for the Odido, Ben and Simpel brands; business
mobile, connectivity, managed networks, unified communications and IoT; all
customer-facing and back-office IT, OSS, integration, data, cloud and security.

Out of scope: radio and core network design (only service and OSS boundaries),
spectrum and site economics, partners' own systems, legal-entity structure.

ADM depth (see `preliminary/governance.json`): full for Vision, Business,
Application and Phases E/F; medium for Data, Technology, G and Requirements;
light for Preliminary and H.

## Public facts used as framing

These were checked against public reporting in December 2026 and are used only
as context:

- T-Mobile Netherlands and the Tele2 mobile brand were rebranded to Odido in
  September 2023; Ben and Simpel continue as separate brands.
- Tele2 Netherlands was merged into T-Mobile Netherlands in 2020, after the 2019
  combination.
- The company was acquired from Deutsche Telekom by Apax Partners and Warburg
  Pincus (2022/2023); later reporting describes Apax taking full control.
- Odido sells internet and TV over partner fibre networks including Open Dutch
  Fiber and DELTA Fiber, plus wholesale access from KPN and others.
- Odido won 100 MHz in the 3.5 GHz auction that closed in July 2024.
- In March 2024 Netcracker announced that it would lead Odido's BSS
  consolidation onto Netcracker Digital BSS.

## Inventions

Everything else is invented for illustration, including:

- the application inventory (66 applications), vendor names marked "(modelled)",
  and all lifecycle, TIME, fit and cost ratings;
- the organization units, headcounts, stakeholders' concerns and governance bodies;
- every objective baseline and target (for example 214 applications at baseline,
  18% of subscriptions on Digital BSS);
- the five programmes (One Stack, Fibre & Home, Digital Care, Business & IoT,
  Run Better), 25 work packages, dates and budget bands;
- all architecture decisions, dispensations, change requests, requirements and risks.

## Architecture story

Four plateaus structure the roadmap:

1. **Baseline 2026: three stacks, one brand.** The T-Mobile, Tele2, Thuis fixed
   and value-brand BSS stacks still run side by side, with two ESBs and two
   contact-centre platforms.
2. **Transition 1 (end 2027): single front door.** The Tele2 BSS, Avaya and
   Teradata are switched off; one serviceability hub covers every fibre partner;
   NIS2 controls are complete.
3. **Transition 2 (end 2028): legacy BSS off.** The T-Mobile and fixed bases are
   migrated, convergent billing and S/4HANA go live, the ESBs are retired, and
   FWA activation is zero-touch.
4. **Target 2029: composable, cloud-smart Odido.** The brands run as tenants of
   one platform, and the data-centre footprint is reduced to network-adjacent
   workloads. IoT and 5G slicing are scaled.

## Open questions for the architecture board

1. Should the value brands share the core BSS as tenants, or keep a lightweight
   stack? ADR-015 is still proposed.
2. Is a single network service orchestrator still right for enterprise SD-WAN
   (CR-005)?
3. Which traffic-data workloads require sovereign hosting (ADR-014)?
4. Can delivery capacity sustain the overlap between the T-Mobile, fixed and ERP
   migrations in 2028 (risk-capacity)?

## Verification

From the project root, run:

```sh
python3 eascapes.py validate odido
python3 eascapes.py stats odido
python3 eascapes.py build odido
```
