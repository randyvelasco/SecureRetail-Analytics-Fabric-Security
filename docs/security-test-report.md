# SecureRetail Analytics — Security Test Report

**Project:** Microsoft Fabric RLS/OLS portfolio project  
**Workspace:** `SecureRetail Analytics`  
**Semantic model:** `sm_secure_retail`  
**Last updated:** 5 December 2026

## Objective

Validate regional row-level security (RLS), sensitive-column object-level security (OLS), and tested direct-source access restrictions for five consumer accounts.

## Configuration under test

- Semantic-model roles: `Retail Dynamic RLS`, `Executive Access`.
- Semantic-model RLS: lowercased `USERPRINCIPALNAME()` is matched against the user-to-region mapping and applied through `gold_dim_region[RegionKey]`.
- Retail role OLS: `Email`, `Phone`, and `Cost` = None.
- Executive role OLS: `Email`, `Phone`, and `Cost` = Read.
- Regional scopes: `analyst1` = keys 1–3; `regionmanager1` = keys 1–3 (Luzon); `regionmanager2` = keys 4–6 (Visayas); `regionmanager3` = keys 7–9 (Mindanao); `exec1` = keys 1–9.
- Direct Lake semantic-model connection: workspace identity authentication; Entra ID SSO for DirectQuery and Direct Lake is disabled.
- The workspace identity and `randy1` (Admin) remain members of the Lakehouse OneLake `DefaultReader` role.
- `DefaultReader` data scope was narrowed by removing `silver_user_access`. The retained scope is the five Gold tables (`gold_fact_sales`, `gold_dim_date`, `gold_dim_product`, `gold_dim_customer`, `gold_dim_region`) plus `silver_user_region`, which is required by the dynamic RLS expression. The report stopped returning data when `silver_user_region` was deselected; restoring it restored report behavior.
- Consumer accounts were removed from the Lakehouse `DefaultReader` role. The tested consumers can still use the report through the semantic model but are restricted from direct Lakehouse access in the tests recorded below.

## Results

### Semantic-model/report tests

| Account | Expected RLS scope | Observed RLS result | OLS result | Outcome |
|---|---|---|---|---|
| `analyst1` | RegionKeys 1–3 | Assigned regions 1, 2, and 3 are visible; the report screenshot showing Angeles, Cainta, and Manila is consistent with this mapping | Visuals that depend on restricted `Email`, `Phone`, or `Cost` columns display errors because the account cannot read those columns | Pass for reported tests |
| `regionmanager1` | RegionKeys 1–3 (Luzon) | Intended Luzon scope observed | Visuals that depend on restricted `Email`, `Phone`, or `Cost` columns display errors because the account cannot read those columns | Pass for reported tests |
| `regionmanager2` | RegionKeys 4–6 (Visayas) | Intended Visayas scope observed | Retail-role protected columns are inaccessible | Pass for reported tests |
| `regionmanager3` | RegionKeys 7–9 (Mindanao) | Intended Mindanao scope observed | Retail-role protected columns are inaccessible | Pass for reported tests |
| `exec1` | RegionKeys 1–9 | All nine regions visible | Protected columns are readable; corresponding report visuals render | Pass for reported tests |

**Interpreting the visual errors:** The errors in the Analyst and Luzon Manager report screenshots are intentional negative-test evidence for OLS where the affected visuals use columns restricted to the Retail Dynamic RLS role. They should not be described as general report failures. The Executive report provides the contrasting positive test: the Executive Access role has Read permission for the protected columns, allowing those visuals to render.

**RLS clarification:** The Analyst's mapping in `silver_user_region` contains RegionKeys 1, 2, and 3. Therefore, a report view showing data from those three regions is expected and is not evidence of an RLS leak. The Analyst's scope is not RegionKey 2 alone.

**Post-change validation (31 October 2026):** After removing `silver_user_access` from `DefaultReader`, the report continued to load. The user re-tested `analyst1`, `exec1`, and all three regional managers; their expected RLS/OLS behavior remained intact.

### Direct-source access tests

| Test path | Accounts tested | Observed result | Outcome |
|---|---|---|---|
| Direct Lakehouse tables/files | All five consumer accounts listed below | Direct access remained restricted after `silver_user_access` was removed from `DefaultReader` | Pass for tested access attempts |
| SQL analytics endpoint | `analyst1`, `regionmanager1`, `regionmanager2`, `regionmanager3`, `exec1` | Access was restricted for all five accounts | Pass for tested access attempts |
| Semantic-model/report access after source restrictions | All five consumer accounts | Reports continued to load with the expected role-specific behavior | Pass |

**Summary:** All five consumer-account scenarios passed the reported semantic-model/report checks. Direct Lakehouse and SQL analytics endpoint access were also reported as restricted for all five consumer accounts.

## Workspace identity authorized users

At the last review, the workspace identity's **Authorized users** list showed `randy1` with **Can edit members** and the five consumer entries (`Analyst`, `Exec1`, `RM_Luzon`, `RM_Visayas`, `RM Mindanao`) with **Can use identity**. No removal control was visible in the interface. This list has not been changed as part of the tests recorded here.

## Evidence

The screenshots in [`docs/evidence/`](evidence/) provide supporting visual evidence for the tested scenarios:

- **Analyst:** report view showing the assigned RegionKeys 1–3, OLS-related visual errors for visuals that use restricted columns, and denied direct Lakehouse access.
- **Regional managers:** Luzon report view showing OLS-related visual errors, plus the documented denied direct Lakehouse access evidence.
- **Executive:** report view showing all nine regions and protected-column visuals, OLS permission screenshots, and denied direct Lakehouse access.

The report visual errors are interpreted as OLS enforcement only for visuals whose fields depend on the restricted columns. They do not, by themselves, establish RLS behavior; RLS scope is documented separately from the `silver_user_region` mapping and report data.

## Important caveats

This report documents observed test results; it is not a complete end-to-end security certification.

- The workspace identity remains in `DefaultReader` to support semantic-model source access. Its current table scope is narrower than before: the five Gold tables plus `silver_user_region`; `silver_user_access` was removed and the report plus all five role-specific report scenarios were re-tested successfully.
- Semantic-model OLS and RLS are distinct from OneLake/Lakehouse permissions. The results above describe the specific accounts and access attempts tested; they do not prove every possible API, export, connection, or alternate access path is secure.
- The workspace identity authorized-user list still contains the five consumer entries with **Can use identity**. No removal control was found, and no change to that list is claimed.
- No fresh live test was run as part of this documentation update; results are based on the user's reported tests and the existing repository evidence.

## Recommended follow-up

1. Keep the current working permissions stable unless making a deliberate, reversible change.
2. Continue reviewing any remaining Silver tables for model dependencies, then test removal individually. Preserve `silver_user_region`, which is required for dynamic RLS.
3. If the workspace identity authorized-user list must be narrowed, confirm the supported management method before changing permissions.
4. Re-test SQL analytics endpoint restrictions after the latest `silver_user_access` scope change; the previous all-five-account SQL endpoint test predates this change.
5. Re-run positive and negative tests after permission, role, connection, or model changes.
6. Store only sanitized evidence in GitHub; never commit credentials, tokens, API keys, personal data, or tenant secrets.
