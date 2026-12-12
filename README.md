# Lab 05 — Governance and Security Hardening in Azure

**RBAC · Azure Policy · Cost Management · NIST CSF 2.0**

In six phases I locked down an Azure environment: one resource group as the boundary, a least-privilege user through RBAC, a policy that blocks expensive VM sizes even for the Owner, and a budget that alerts before costs run away. Each control was tested and mapped to the NIST Cybersecurity Framework 2.0.

## 🎥 Video walkthrough (18 min)

[![Watch the Lab 05 walkthrough](https://cdn.loom.com/sessions/thumbnails/c907ce7148b940b985d2d7a943be2d5d-with-play.gif)](https://www.loom.com/share/c907ce7148b940b985d2d7a943be2d5d)

▶️ [Watch on Loom](https://www.loom.com/share/c907ce7148b940b985d2d7a943be2d5d)

## Architecture

![Lab 05 architecture diagram](Lab05-architecture.png)

Read it left to right: **who** (Cloud Admin, Microsoft Entra ID, Junior Developer) → **what controls them** (RBAC and Azure Policy inside the resource-group boundary) → **what the tests proved**.

## What I built

| Phase | What I did | NIST CSF |
| --- | --- | --- |
| 1. Boundary | Created resource group `rg-lab05-gov` in East US to keep the blast radius small | Govern |
| 2. Identity | Created a Junior Developer in Microsoft Entra ID and assigned the **Reader** role on the resource group only | Identify, Protect |
| 3. Access test | Signed in as the Junior Developer and tried to create a storage account | Protect |
| 4. Guardrail | Assigned Azure Policy *Allowed virtual machine size SKUs* as `Restrict-VM-Sizes`, allowing only Standard_B1s and Standard_B1ms | Protect |
| 5. Policy test | As the Owner, tried a Standard_D2s_v3 VM, then a Standard_B1s | Protect |
| 6. Cost | Set a $50 monthly budget with 80% actual and 100% forecasted email alerts | Detect, Respond |

## Results

| Test | Who tried | Result |
| --- | --- | --- |
| Create a storage account | Junior Developer (Reader) | ❌ Blocked — `AuthorizationFailed` |
| Create a Standard_D2s_v3 VM | Owner | ❌ Blocked — `RequestDisallowedByPolicy` |
| Create a Standard_B1s VM | Owner | ✅ Validation passed |
| $50 budget alerts | — | ✅ 80% actual and 100% forecasted configured |

## Key takeaway

Every Azure request is **authenticated** by Entra ID → **authorized** by RBAC → checked for **compliance** by Azure Policy → watched by a **budget**.

## Skills demonstrated

Microsoft Entra ID · IAM · RBAC · Least Privilege · Zero Trust · Azure Policy · Guardrails · Azure Cost Management · FinOps · NIST CSF 2.0 · Access Validation Testing

