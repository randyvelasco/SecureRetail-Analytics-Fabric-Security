# SecureRetail Analytics — Microsoft Fabric RLS/OLS

A portfolio project demonstrating dynamic row-level security (RLS) and object-level security (OLS) in a Microsoft Fabric Direct Lake semantic model for a sample retail analytics environment.

> **Security status:** The five documented consumer accounts passed the reported semantic-model/report scenarios. Tested direct Lakehouse and SQL analytics endpoint access was also reported as restricted. This is a record of specific tests, not a complete end-to-end security certification.

## Project goals

- Implement dynamic regional RLS using the signed-in user's identity.
- Restrict sensitive columns with semantic-model OLS.
- Validate analyst, regional manager, and executive access.
- Demonstrate the difference between semantic-model security and direct Lakehouse access permissions.
- Document expected versus observed behavior, visual evidence, and known limitations.
- Keep version-controlled documentation and sanitized project artifacts.

## Architecture

```text
Silver tables
  - silver_sales
  - silver_products
  - silver_customers
  - silver_regions
  - silver_dates
  - silver_user_region
        |
        v
Gold analytical tables
  - gold_fact_sales
  - gold_dim_date
  - gold_dim_product
  - gold_dim_customer
  - gold_dim_region
        |
        v
Microsoft Fabric Direct Lake semantic model
  sm_secure_retail
        |
        +-- Retail Dynamic RLS
        |     USERPRINCIPALNAME() + silver_user_region mapping
        |     OLS: Email, Phone, Cost = None
        |
        +-- Executive Access
              All nine regions
              OLS: Email, Phone, Cost = Read
```

The semantic model uses a workspace identity for its Direct Lake source connection. The workspace identity and `randy1` (Admin) remain in the Lakehouse OneLake `DefaultReader` role. The documented `DefaultReader` scope contains the five Gold tables and `silver_user_region`; `silver_user_access` was removed. The five consumer accounts were removed from the Lakehouse `DefaultReader` role.

## Data model snapshot

| Gold table | Validated row count |
|---|---:|
| `gold_fact_sales` | 20,000 |
| `gold_dim_date` | 731 |
| `gold_dim_product` | 100 |
| `gold_dim_customer` | 1,000 |
| `gold_dim_region` | 9 |

These counts are validation snapshots and may change if sample data is regenerated.

## Semantic-model security

### `Retail Dynamic RLS`

- Uses `USERPRINCIPALNAME()`, normalized to lowercase.
- Matches the signed-in user to the `silver_user_region` mapping.
- Applies the regional filter through `gold_dim_region[RegionKey]`.
- OLS permission for `Email`, `Phone`, and `Cost`: **None**.

### `Executive Access`

- Provides access to all nine configured regions.
- OLS permission for `Email`, `Phone`, and `Cost`: **Read**.

## Regional scope

| RegionKey | Region / area | Intended manager |
|---:|---|---|
| 1 | Luzon — Metro Manila / Manila | `regionmanager1` |
| 2 | Luzon — Rizal / Cainta | `regionmanager1` |
| 3 | Luzon — Pampanga / Angeles | `regionmanager1` |
| 4 | Visayas — Cebu / Cebu City | `regionmanager2` |
| 5 | Visayas — Iloilo / Iloilo City | `regionmanager2` |
| 6 | Visayas — Negros Occidental / Bacolod | `regionmanager2` |
| 7 | Mindanao — Davao del Sur / Davao City | `regionmanager3` |
| 8 | Mindanao — Misamis Oriental / Cagayan de Oro | `regionmanager3` |
| 9 | Mindanao — South Cotabato / General Santos | `regionmanager3` |

The Analyst mapping in `silver_user_region` contains **RegionKeys 1, 2, and 3**. Therefore, seeing Manila, Cainta, and Angeles in the Analyst report is consistent with the configured mapping; the Analyst is not restricted to RegionKey 2 alone.

## Security test summary

| Test account | RLS scope | OLS result | Status |
|---|---|---|---|
| `analyst1` | RegionKeys 1–3 | Protected-column visuals that depend on `Email`, `Phone`, or `Cost` cannot render for this role | PASS — reported test |
| `regionmanager1` | Luzon, keys 1–3 | Protected-column visuals that depend on restricted columns cannot render | PASS — reported test |
| `regionmanager2` | Visayas, keys 4–6 | Retail-role protected columns are inaccessible | PASS — reported test |
| `regionmanager3` | Mindanao, keys 7–9 | Retail-role protected columns are inaccessible | PASS — reported test |
| `exec1` | All nine regions | Protected columns are readable and corresponding visuals render | PASS — reported test |

The visual errors in the Analyst and Luzon Manager screenshots are intentional negative-test evidence for OLS when those visuals use restricted columns. They should not be interpreted as general report failures. The Executive report and OLS permission screenshots provide the contrasting positive test.

### Direct-source access tests

- Direct Lakehouse Tables and Files access was reported restricted for all five consumer accounts.
- SQL analytics endpoint access was reported restricted for all five consumer accounts.
- The reports continued to load through the semantic model with the expected role-specific behavior.

See the [Security Test Report](docs/security-test-report.md) for detailed test notes, evidence interpretation, and caveats.

## Visual evidence

The repository contains sanitized screenshots organized by test audience:

- [Analyst evidence](docs/evidence/analyst/)
- [Regional manager evidence](docs/evidence/regional-managers/)
- [Executive evidence](docs/evidence/executive/)

The screenshots support the reported RLS, OLS, and direct Lakehouse access scenarios. Visual errors are interpreted as OLS enforcement only where the affected visuals depend on restricted columns. RLS scope is documented separately from the `silver_user_region` mapping.

## Known limitations and follow-up work

1. **Scope of testing:** The report records specific accounts and access attempts. It does not certify every API, export, connection, or alternate access path.
2. **Workspace identity authorized users:** At the last review, the workspace identity's Authorized users list showed `randy1` with **Can edit members** and the five consumer entries with **Can use identity**. No removal control was visible; no change to this list is claimed.
3. **OneLake column-level security:** The separate `CLSRole` was deleted. The current documented column restrictions are semantic-model OLS, not an active OneLake CLS configuration.
4. **SQL analytics endpoint retest:** The all-five-account SQL endpoint test predates the latest `silver_user_access` scope change and should be repeated to confirm the current state.
5. **Configuration changes:** Re-run positive and negative tests after changes to roles, permissions, data, connections, or Fabric behavior.
6. **Secrets and data:** Never commit tokens, passwords, API keys, personal customer data, or unredacted tenant secrets.

## Repository structure

```text
.
├── README.md
├── .gitignore
├── docs/
│   ├── security-test-report.md
│   └── evidence/
│       ├── analyst/
│       ├── regional-managers/
│       └── executive/
└── fabric/
    └── README.md
```

Fabric workspace definitions and other project artifacts should be exported and version-controlled separately. The presence of documentation or evidence folders does not, by itself, recreate or back up the live Fabric workspace.

## Reproducibility notes

- Workspace: `SecureRetail Analytics`
- Semantic model: `sm_secure_retail`
- Storage/model approach: Microsoft Fabric Direct Lake over Gold-layer tables
- Report revision date: 5 December 2026
- Evidence basis: user-reported validation and screenshots stored in this repository

This repository documents the tested state. It does not recreate the workspace, model, data, role definitions, or permissions unless the corresponding exported artifacts are also included.

## Disclaimer

This is a learning and portfolio project using a sample retail dataset. Revalidate results after changes to roles, permissions, data, connections, or Fabric behavior.
