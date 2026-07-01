# Azure Controls to OSCAL — Scope

**Goal:** express the six Azure controls repositories' NIST SP 800-171 coverage as
machine-readable OSCAL, so the Tier 3 claim (controls enforced and evidenced in
the platform) is demonstrable rather than prose. The output is a validated OSCAL
**component definition** that each controls repo references from its
"Control Framework Alignment" section.

This builds on existing foundations rather than reinventing: the NIST OSCAL models
and catalogs (`usnistgov/OSCAL`, `FATHOM5CORP/oscal`) and the CMMC to 800-171
mappings (`capetron/cmmc-nist-mapping`). It sits at Tier 3 of the maturity ladder
and is the bridge into Tier 4 (Gemara, automated assessment).

---

## Canonical decisions, and why

Every open choice is resolved to the orthodox, conventional option. The rationale
is recorded here so it travels with the artifact.

| Decision | Canonical choice | Why this is the orthodox choice |
|---|---|---|
| OSCAL model | **Component definition** | The only OSCAL model whose stated purpose is "a component implements these controls." Catalogs define controls, profiles select baselines, SSPs describe deployed systems; none of those is the component-to-control mapping we need. |
| Control catalog | **NIST SP 800-171 Revision 2** | The revision CMMC Level 2 assesses against today. Aligning evidence to the active assessment baseline is the canonical choice for the purpose, and it keeps the OSCAL consistent with the README and LAB template, which lead with Rev 2. Building to Rev 3 would run ahead of the assessment regime. |
| Serialization source | **NIST first-party where it exists; for Rev 2, the de-facto community catalog `FATHOM5CORP/oscal` (branch `main`, path confirmed) as the pinned interim** | NIST is the authoritative publisher, so first-party provenance is the default. NIST has not released first-party OSCAL for Rev 2 (its official OSCAL catalog is Rev 3), so the widely-referenced community serialization is the conventional interim. Migration trigger: move to the NIST-official Rev 3 catalog when CMMC adopts Rev 3. |
| control-id tokens | **Exactly as defined in the source catalog** | The catalog is the single source of truth for identifiers. Never invent or reformat ids; pin `source` and copy its tokens verbatim. |
| Baseline expression | **A CMMC Level 2 profile that imports the catalog** | A profile is OSCAL's canonical way to express a baseline or control selection. Component implementations reference the baseline they satisfy rather than the raw catalog. |
| Stub control sets | **Microsoft's official 800-171 R2 Azure Policy regulatory compliance initiative (and the Defender for Cloud compliance dashboard)** | The authoritative, vendor-published mapping of Azure resources to 800-171 controls. Canonical over hand-picked control families, and it removes any manufactured precision from the per-service coverage. |
| Repository home | **A single `azure-controls-oscal` repo holding one component definition** | A component definition is meant to be a standalone, reusable artifact referenced by many systems. One source of truth and one CI gate is the conventional layout; per-repo copies multiply drift. |
| OSCAL version | **1.0.4, matching the Rev 2 catalog and baseline profile** | The convention when extending existing content is to stay in its version band for clean resolution. The Rev 2 catalog is OSCAL 1.0.0 and the FATHOM5 baseline profile is 1.0.4, so the authored artifacts use 1.0.4. Preferred over absolute-latest 1.1.x, which would risk cross-version resolution friction against a 1.0.0 catalog. |
| Validator | **NIST `oscal-cli`, run in CI** | The first-party reference validator. An automated conformance check on every push is the conventional GRC-as-code gate, and is itself a Tier 3 to Tier 4 signal. |

---

## Why the component-definition model

OSCAL has several models. For completeness, why component definition is the fit:

- **Catalog** — the control definitions themselves (NIST SP 800-171). We consume a
  catalog, we do not author one.
- **Profile** — a selection or baseline of controls from a catalog. CMMC Level 2 is
  expressed as a profile over 800-171 Rev 2 (see the baseline decision above).
- **Component definition** — describes a component (Microsoft Entra ID, Microsoft
  Sentinel) and the controls it implements, with implementation statements. **This
  is the model for mapping the six repos.** It is the machine-readable form of the
  LAB template's alignment table.
- **System Security Plan (SSP)** — describes a specific deployed system. A later
  step can generate an SSP that imports the CMMC L2 profile and assembles these
  components.

---

## The six components (draft mapping, validate against the canonical source)

Primary 800-171 families per component, draft v0.1. Per the stub-control decision,
the full control set for each component is taken from Microsoft's official 800-171
R2 regulatory compliance initiative, not hand-authored.

| Component | Repo | Primary 800-171 families |
|---|---|---|
| Microsoft Entra ID (RBAC + PIM) | Role-Based-Access-with-Microsoft-Entra- | 3.1 Access Control, 3.5 Identification & Authentication |
| Microsoft Sentinel | Microsoft-Sentinel | 3.3 Audit & Accountability, 3.6 Incident Response, 3.14 System & Information Integrity |
| Microsoft Defender for Cloud | Defender_For_Cloud | 3.11 Risk Assessment, 3.12 Security Assessment, 3.14 System & Information Integrity |
| Microsoft Purview | Data-Governance-...-Microsoft-Purview | 3.1 Access Control, 3.8 Media Protection, 3.13 System & Comms Protection |
| Azure Key Vault | Key-Vault-AlwaysEncrypted | 3.13 System & Comms Protection (3.13.10/.11), 3.5 Identification & Authentication |
| Azure Firewall | Azure-Firewall-Install | 3.13 System & Comms Protection (3.13.1 boundary), 3.1.3 control of CUI flow |

---

## Repository layout

A single `azure-controls-oscal` repo holding one component definition plus a CMMC
L2 profile and the CI gate. Each of the six controls repos links to it from the LAB
template's alignment section ("Machine-readable mapping: see azure-controls-oscal").

```
azure-controls-oscal/
  README.md
  profiles/
    cmmc-l2-800-171-rev2-profile.json          <- CMMC L2 baseline over the catalog
  component-definitions/
    azure-controls-component-definition.json   <- the seed in this scope
  .github/workflows/
    oscal-validate.yml                          <- NIST oscal-cli CI gate
```

---

## Build sequence

1. **Done.** Seed authored: Entra ID and Sentinel fully mapped; Defender, Purview,
   Key Vault, Firewall stubbed with their primary families.
2. **Done.** Source catalog pinned to the FATHOM5 Rev 2 catalog (branch `main`);
   all 13 `control-id` tokens verified present in that catalog; placeholder uuids
   replaced with real uuid4. Schema validation runs in CI (step 5).
3. **Done.** CMMC L2 profile authored as `include-all` over the catalog (CMMC L2 =
   all 110 Rev 2 controls); every component `source` points at the profile.
4. **Done (extracted, not authored).** The four stubs were expanded from Microsoft's
   official NIST SP 800-171 R2 Azure Policy regulatory compliance initiative
   (`Azure/azure-policy`) by intersecting each service's built-in policy folder with
   the initiative and unioning the control `groupNames`. Result: Defender for Cloud
   24 controls, Key Vault 13, Azure Firewall 7. **Purview: 0** - the initiative
   contains no Purview policies, so the component asserts no policy-based mapping and
   documents that on itself. Entra ID and Sentinel remain capability-mapped per the
   LAB template (identity and SIEM controls are not single-service Azure Policy
   folders); each component now carries a `mapping-source` prop recording its
   provenance. Every control-id was verified present in the catalog.
5. The CI gate (added in this scope) runs `oscal-cli` validation on every push.
   Confirm the pinned `OSCAL_CLI_VERSION` against the current release.
6. **Later (Tier 4):** generate an SSP that imports the CMMC L2 profile and
   assembles these components; explore Gemara schemas and `tnicholson/nist-mcp-server`
   to automate assessment against the same OSCAL content.

---

## Integrity notes

- Control selections are **draft v0.1**; the canonical full sets come from
  Microsoft's published 800-171 R2 initiative. Do not present as assessed coverage
  until validated.
- All `uuid` values are real uuid4; regenerate only if forking into a distinct repo
  identity.
- The `source` catalog URL is the pinned community Rev 2 serialization, path
  confirmed against `FATHOM5CORP/oscal` (branch `main`).
- This describes control *implementation intent* by component, not an assessment
  result. An OSCAL assessment-results or POA&M model would carry actual findings.
