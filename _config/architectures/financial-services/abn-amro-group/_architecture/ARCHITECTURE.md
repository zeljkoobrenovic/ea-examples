# ABN AMRO group platforms architecture

Architecture ID: `abn-amro-group`. Group: `financial-services`. Status: review draft, version 1.0.
Baseline December 2026; target December 2030.

**This is an illustrative, independent model.** It is not ABN AMRO's architecture, organization,
roadmap or decision log. It was written as the group-side counterpart of the BUX example, to
show two portfolios with separate owners and decision rights in one unified architecture.

## Request for architecture work

Modelled sponsor: the Group CIO. Purpose: give subsidiaries one view of the shared platforms
they can use, and of when those platforms change.

## Scope

In scope: platforms shared with subsidiaries (identity, savings, clearing, finance, treasury,
security, integration, data, workplace). Out of scope: all other banking systems and business
lines, and the internal design of subsidiaries. The model is deliberately small.

## Public facts used as framing

These are taken from the BUX example, which lists its sources:

- ABN AMRO is a Dutch bank headquartered in Amsterdam and acquired BUX in 2024.
- BUX client assets are held through BUX Custody and ABN AMRO Clearing.
- BUX announced savings accounts and term deposits developed with ABN AMRO.

## Inventions

Everything else is invented: every application, vendor, technology choice, rating, cost band,
unit, body, objective value, programme, date, decision, requirement and risk. In particular, the
mainframe savings ledger, its replacement by a deposit core and the closure of the clearing
file exchange are invented. Nothing here was researched or confirmed.

## Architecture story

The platforms for identity, security, finance and workplace are ready for subsidiaries. Two
older ones are being replaced during the same years in which BUX is onboarded:

1. The **savings ledger** gives way to a deposit core that opens at the end of 2028. BUX plans to
   launch savings on the ledger in 2027 (its `adr-004`), so it would migrate soon after.
2. The **clearing file exchange** closes at the end of 2027. BUX still reads those files, and its
   new reconciliation platform is designed to read them too.

These tensions are planted on purpose. Neither model mentions the other's plan; they become
visible only when the two are linked in **unified-architecture-examples**.

## Modelling notes

- BUX models the group platforms it consumes as boundary elements owned by `org-abn-group`, and
  marks most of them planned, meaning not yet used by BUX. Here they are active.
- No individual people are modelled.

## Open questions for the architecture board

1. Should a subsidiary launch savings on the old ledger in 2027, or wait for the deposit core?
2. Can every clearing consumer leave the file exchange by the end of 2027?

## Verification

```sh
python3 eascapes.py validate abn-amro-group --strict
python3 eascapes.py build abn-amro-group
```
