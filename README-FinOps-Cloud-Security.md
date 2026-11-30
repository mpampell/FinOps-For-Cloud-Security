# FinOps for Cloud Security

A paper and a working playbook on the economics of cloud security: how application growth drives the cost of shared security services, how to compare what you bought with what is actually protected, and how to keep both current.

## What's in this repo

| Folder | File | What it is |
| --- | --- | --- |
| `paper/` | `The_Economics_of_Cloud_Security.docx` | The paper. Explains why security cost behaves differently from other cloud cost, and what FinOps practitioners can do about it. |
| `playbook/` | `FinOps_for_Cloud_Security_Playbook.docx` | The playbook. Step-by-step plays for forecasting demand, reconciling coverage and keeping it current. |
| `templates/` | `T1`, `T2`, `T3` workbooks | The working files the playbook asks you to fill in, each with a completed example. | 
| `supplement-plays/` | `Supplemental-Play-Security-Investment-Renewal`, `Supplemental-Play-Logging-Retention-Migration`, `Supplemental-Play-Financial-Exposure-and-Incidents` workbooks | Three primary related plays are contained in the Playbook, these supplements provide guidance for renewal planning, logging as a significant security-related expense, and details of how cybersecurity incidents are cost-modeled. |
|`internal-use/` | `FinOps-Playbook-Internal-Metadata`, `FinOps-Paper-Internal-Metadata` | These are intended for the FinOps Foundation to place these files in the path of the most relevant readers, and for readers to assign relevance for their organization. |

The playbook is self-contained. You can run it without reading the paper, and read the paper without running the playbook.

## The idea in one minute

Two things go wrong in practice:

- **An application stays within its own budget while the enterprise's security bill grows.** New deployments add assets, identities and events to a shared service, and the cost lands on someone else's invoice or contract tier.
- **A security platform shows unused licenses while required assets are still unprotected.** Looking at utilization alone, or coverage alone, points to the wrong action.

The paper explains the thinking. The playbook turns it into short working sessions.

## Where to start

| If you want to... | Start with |
| --- | --- |
| Understand the thinking behind the approach | The paper |
| Run the approach on one security service | The playbook, starting at **Prep** |
| Record forecasts and reconciliations | The templates |

## Quick start

1. Pick **one** security service and **one** decision it supports (a launch, a renewal or a suspected coverage gap).
2. Open the playbook and run **Prep** to choose a starting play.
3. Copy the template the play calls for. Replace the example values with your own facts.
4. Stop at each step's "Done when" condition, and set a review date.

| Template | Used in | Purpose |
| --- | --- | --- |
| T1 Scope and dependency register | Prep, Plays 1 and 3 | Link applications to the shared security services they depend on, with owners, demand and contract data |
| T2 Demand and cost forecast | Play 1 | Compare expected demand with capacity and find the threshold where cost steps up |
| T3 Coverage and entitlement reconciliation | Play 2 | Put required, protected and licensed counts side by side |

## Handle your data with care

The templates contain **synthetic example values only**. Do not commit real cost, contract, pricing, coverage or security data to this repository, or to a fork or pull request of it. Keep your working copies in your organization's controlled location.

## Status

- **Paper:** December 2026 submission version.
- **Playbook:** Working Playbook 2 (core), draft for peer review.
- All figures, thresholds and time boxes are illustrative. They are not measured results or security standards.
- This material is about the economics of security, not a guide to implementing controls. Security and risk owners keep ownership of protection requirements and risk acceptance.

## Feedback

Please open an issue for corrections, unclear steps or suggestions. Say which step or section you mean and what was unclear. Do not include confidential data.

## Contributor

Monica Pampell, FinOps Professional Certification project.

AI tools assisted with research and drafting. The contributor is responsible for the content. See the acknowledgements in the paper.
