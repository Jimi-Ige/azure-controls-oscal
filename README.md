# azure-controls-oscal

Machine-readable OSCAL mapping of a governance-first Azure estate to
**NIST SP 800-171 Rev 2** and the **CMMC Level 2** baseline.

This repository is the Tier 3 evidence layer for the Azure controls work: it
expresses, in NIST's own Open Security Controls Assessment Language (OSCAL),
which 800-171 controls each Azure service implements. It turns a prose alignment
table into a validated artifact a tool or an assessor can consume.

## Coverage

| Component | Controls | Mapping source |
|---|---|---|
| Microsoft Defender for Cloud | 24 | Microsoft 800-171 R2 Azure Policy initiative |
| Azure Key Vault | 13 | Microsoft 800-171 R2 Azure Policy initiative |
| Azure Firewall | 7 | Microsoft 800-171 R2 Azure Policy initiative |
| Microsoft Entra ID (RBAC + PIM) | 5 | Capability (identity controls, per lab) |
| Microsoft Sentinel | 4 | Capability (SIEM controls, per lab) |
| Microsoft Purview | 0 | Not mapped: no Purview policy exists in the initiative |

The Defender, Key Vault, and Firewall control sets are extracted from Microsoft's
official NIST SP 800-171 R2 Azure Policy regulatory compliance initiative, not
hand-authored. Purview carries no policy-based mapping because the initiative
contains no Purview policies; that is documented on the component rather than
filled with a guess. Each component records its `mapping-source` as a property.

## Structure

```
azure-controls-oscal/
  README.md
  SCOPE.md                                          design decisions and rationale
  profiles/
    cmmc-l2-800-171-rev2-profile.json               CMMC L2 = all 110 Rev 2 controls (include-all)
  component-definitions/
    azure-controls-component-definition.json        the six components and their controls
  .github/workflows/
    oscal-validate.yml                              NIST oscal-cli conformance gate
```

## How it was built

1. Catalog: the FATHOM5CORP/oscal serialization of NIST SP 800-171 Rev 2 (the
   revision CMMC Level 2 assesses against). Every control-id was verified present.
2. Baseline: a profile that imports the catalog with `include-all`, since CMMC
   Level 2 is the full set of 110 Rev 2 requirements.
3. Component control sets: for Defender for Cloud, Key Vault, and Azure Firewall,
   each service's built-in policies were intersected with Microsoft's 800-171 R2
   regulatory compliance initiative and the mapped control `groupNames` unioned.

See `SCOPE.md` for the full set of decisions and their rationale.

## Validate

```
oscal-cli component-definition validate component-definitions/azure-controls-component-definition.json
oscal-cli profile validate profiles/cmmc-l2-800-171-rev2-profile.json
```

The included GitHub Action runs the component-definition validation on every push.

## Status

Draft v0.1. Structure and control-ids are verified against the catalog; run
`oscal-cli` to confirm schema conformance. The capability-mapped components
(Entra ID, Sentinel) and Purview are open for SME validation. Control-id
descriptions are the verbatim NIST Rev 2 control statements.

## Related

- Source repos: [Defender_For_Cloud](https://github.com/Jimi-Ige/Defender_For_Cloud),
  [Key-Vault-AlwaysEncrypted](https://github.com/Jimi-Ige/Key-Vault-AlwaysEncrypted),
  [Azure-Firewall-Install](https://github.com/Jimi-Ige/Azure-Firewall-Install),
  [Role-Based-Access-with-Microsoft-Entra-](https://github.com/Jimi-Ige/Role-Based-Access-with-Microsoft-Entra-),
  [Microsoft-Sentinel](https://github.com/Jimi-Ige/Microsoft-Sentinel)
- Foundations: [NIST OSCAL](https://github.com/usnistgov/OSCAL),
  [FATHOM5CORP/oscal](https://github.com/FATHOM5CORP/oscal),
  [Azure/azure-policy](https://github.com/Azure/azure-policy)
- [jimiige.com](https://jimiige.com)
