# EDIC LDT Reference Architecture — ArchiMate models (v2.1, 10 December 2026)

This folder holds machine-readable ArchiMate models of the LDT CitiVERSE EDIC Reference Architecture. They are contributed by iLabs Technologies B.V. as a draft for discussion. They do not replace the ReSpec document or the HTML ArchiMate views in this repository.

## Models

| Folder | Model | Elements / relationships / views |
|---|---|---|
| `baseline/` | Baseline LDT solution layer: 27 EDIC building blocks (ABBs), 13 interoperability specifications and 12 solution building blocks (SBBs) | 81 / 150 / 5 |
| `wp6-extension/` | Baseline plus the LDT4SSC WP6 extension for verifiable impact claims (see below) | 101 / 209 / 5 |

Each folder contains:

- `*.archimate` — the master model; open it in [Archi](https://www.archimatetool.com/).
- `*_exchange.xml` — the **solution model** in Open Group ArchiMate Exchange Format 3.1, with ABBs and SBBs.
- `*_definition_exchange.xml` — the **definition model**, with ABBs only.
- The validation reports: `*.tar.xml` (GITB TAR format) and `*.summary.json`, together with `SUMMARY.json` and `DEFINITION_SPLIT.json`.

The five views follow the EIRA LOST structure: Legal, Organisational, Semantic, Technical-application and Technical-infrastructure.

## Validation

Every check passed with **0 errors and 0 warnings** on 10 December 2026:

| Check | Engine | Input | Baseline | WP6 extension |
|---|---|---|---|---|
| ArchiMate 3.1 XSD | Open Group schemas | solution model | valid | valid |
| LDT rules LDT-001…007 | ldt-archimate-mcp | solution model | SUCCESS | SUCCESS |
| LDT Schematron LDT-S01… | ldt-archimate-mcp | solution model | SUCCESS | SUCCESS |
| `solution_completeness_basic.7_0_0` | European Commission ITB EIRA/eGovERA validator | solution model | SUCCESS | SUCCESS |
| `solution_conformance4.7_0_0` (Business Agnostic) | European Commission ITB EIRA/eGovERA validator | solution model | SUCCESS | SUCCESS |
| `definition_completeness4.7_0_0` | European Commission ITB EIRA/eGovERA validator | definition model | SUCCESS | SUCCESS |

The Commission validator was reached at `https://www.itb.ec.europa.eu/eira/api/validation`. Its full reports are in each model folder.

### Modelling conventions you should know about

1. **Definition and solution models are separate.** The `definition_completeness` check expects building blocks only: any SBB in a definition model is reported under eGovERA-008. So each layer is published as an ABB-only definition model and a full solution model. The `.archimate` master holds both.
2. **`dct:type` uses the `egovera:` namespace, which the definition check requires (eGovERA-006).**
   - EDIC authorship stays explicit: every EDIC element has a PURI under `https://ilabs.ai/id/edic-ldt/` and `eira:definitionSource` "LDT CitiVERSE EDIC".
   - Local rule LDT-S01 accepts `egovera:` only together with such a PURI; see `tooling/ldt_rules.sch.diff`.
3. **Three EDIC ABBs specialise EIRA-core parents.** The validator's reference list does not yet contain the eGovERA capabilities or the 2026 EIRA *Trusted Issuers Registry*. The precise concept is kept as `skos:closeMatch`.

| EDIC ABB | Specialises | `skos:closeMatch` |
|---|---|---|
| Local Digital Twin Capability | EIRA *Digital Business Capability* | eGovERA *Digital Twin* |
| Twin Data Management Capability | EIRA *Digital Business Capability* | eGovERA *Data Management* |
| Trusted Issuers Registry (Twin) | EIRA *Trust Service Provisioning* | EIRA *Trusted Issuers Registry* |

These parents will move back to the precise concepts once the validator's reference list includes them.

## WP6 extension: verifiable impact claims

The extension adds 16 catalogue entries. They describe how a CO₂ measurement credential (SD-JWT VC, OpenID4VCI) is ordered, issued, held and presented as an impact claim on the EU LDT Marketplace.

- **ABBs:**
  - Credential Holder Service (Twin)
  - Credential Status List Service (Twin)
  - Issuer Signing Key Custody (Twin)
  - Publisher-to-Agent Delegation (Twin) — proposed
- **Specifications:**
  - EUDI Wallet Architecture and Reference Framework
  - European Business Wallets proposal COM(2025) 838 — draft profile only, the regulation is not adopted
  - DIIP v5 (FIDES)
  - OAuth 2.0 `private_key_jwt` (RFC 7523)
  - credential offer protection
  - ISO 23795-1:2022 and EN ISO 14083:2023
- **SBBs:**
  - iLabs Credential Holder Service
  - iLabs Open-Source Credential Verifier
  - Marketplace impact-claim verification
  - FHC QA Keycloak (order authentication)
  - LDT4SSC CO₂ Token Issuer prototype
  - itb.ilabs.ai conformity suites C1–C3 (EUDI ARF and Business Wallet)

## How to regenerate

The models are generated from `catalogue/*.csv` with [ldt-archimate-mcp](https://gitlab.com/ilabs-technologies/ldt-archimate-mcp) (Apache-2.0). The pipeline is: catalogue → generator → exchange format → XSD → local rules → ITB validators.

```sh
export LDT_ARCHIMATE_MCP=/path/to/ldt-archimate-mcp   # clone, with its setup.sh run
cd "$LDT_ARCHIMATE_MCP"
python3 -I /path/to/tooling/run_layer.py /path/to/catalogue/edic_catalogue_wp6_extension_v2_1.csv \
  wp6_extension_EDIC_LDT_RA_v2_1 "EDIC LDT Reference Architecture - WP6 extension"
python3 -I /path/to/tooling/split_validate.py out/wp6_extension_EDIC_LDT_RA_v2_1/wp6_extension_EDIC_LDT_RA_v2_1_exchange.xml
```

## Status and licence

- **Status:** draft. Solution-building-block licences marked `[CHECK]` in the catalogue are still being confirmed with their owners.
- **Third-party content:** the models reproduce EIRA/eGovERA v7.0.0 elements from the European Commission (Interoperable Europe); those elements remain under the Commission's own terms.
- **Licence:** a licence for the iLabs contributions in this folder will be agreed together with the licence of this repository, which currently has none.
