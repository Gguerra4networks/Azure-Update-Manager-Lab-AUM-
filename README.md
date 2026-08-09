# Azure Update Manager Lab

A hands-on Azure lab that builds an automated patch management and compliance reporting pipeline using modular Terraform, Azure Update Manager, and PowerShell.

## What this is

A domain controller and two member servers get deployed from scratch, enrolled into patch assessment automatically through Azure Policy, put on a weekly patch schedule, and validated with a script that exports a compliance report. This mirrors a real problem every environment has: knowing which servers are missing which patches, and proving it, instead of just hoping.

## Quick facts

| | |
|---|---|
| VMs | DC01 (Domain Controller), WS01, WS02 (Member Servers), Windows Server 2022 |
| Domain | aumlab.local |
| IaC tool | Terraform, 4 modules (networking, keyvault, compute, update-manager) |
| Deploy time | 15-20 minutes, DC promotion is the longest step |
| Cost | About $0.17/hour, roughly $4/day. Always run `terraform destroy` when done |
| Standalone | Yes, does not depend on any other lab in the series |

## Architecture

![Architecture diagram: networking, key vault, compute, and update manager modules for the AUM lab](architecture_diagram.png)

Azure Policy auto-enrolls every VM in the resource group into periodic patch assessment. A Maintenance Configuration defines the weekly schedule and which patch classifications are included (Critical, Security, UpdateRollup). Three Maintenance Assignments link that schedule to each VM. A validation script queries compliance state per VM and exports a JSON report.

```
Resource Group (rg-aumlab)
├── Networking: VNet, subnet, NSG (RDP locked to one IP)
├── Key Vault: stores the VM admin password, RBAC-authorized
├── Compute: DC01 (promoted to AD DS), WS01 + WS02 (domain-joined)
└── Update Manager: Policy assignment, weekly maintenance config, 3 VM assignments
```

![Azure Update Manager machines dashboard showing all three VMs assessed and patch status](Screenshots/azure_aum_machince_dashboard_Screenshot%202026-08-09%20154824.png)

All three VMs enrolled, assessed, and linked to the weekly maintenance schedule.

## What's in this repo

- `aum-lab-terraform/` – full modular Terraform config
- `scripts/validate-lab.ps1` – triggers/reads patch assessment and exports a compliance report
- `Lab3_AUM_SOP_Plain_English.docx` / `.pdf` – full step-by-step SOP, written so anyone can follow it, includes a drift recovery addendum from a real incident (below)
- `aum-compliance-report.json` – sample output from the validation script

## Real-world incident: recovering from deleted infrastructure

Mid-lab, the three VMs got deleted outside of Terraform (cost-saving cleanup gone slightly too far). Terraform state still tracked them, so the next `terraform plan` caught the drift immediately. Full recovery:

- Pulled the VM admin password back out of Key Vault instead of relying on memory
- Re-ran `terraform plan` / `terraform apply`, which cleanly recreated the 3 VMs, 3 VM extensions, and 3 maintenance assignments with nothing else touched
- Verified success at the Active Directory level directly (`Get-ADDomain`, `Get-ADComputer`), not just by trusting Terraform's exit code
- Hit a real network issue: RDP was blocked at the network level even though every Azure-side setting (NSG, firewall, `fDenyTSConnections`, listening port) checked out. Fixed by switching to Azure Bastion (Developer SKU, free tier) instead of fighting the network
- Found and fixed an actual bug in `validate-lab.ps1`: the script called a PowerShell cmdlet that doesn't exist in the Az module. Swapped it for the correct one (`Invoke-AzVMPatchAssessment`)

Full writeup with every command used is in the SOP's addendum section.

## Skills demonstrated

- Modular Terraform design (networking / keyvault / compute / update-manager split by concern)
- Azure Policy for auto-enrollment at scale
- Active Directory Domain Services promotion and domain join via CustomScriptExtension, with explicit `depends_on` ordering to avoid the "join a domain that doesn't exist yet" race condition
- Key Vault with RBAC authorization model
- Terraform state drift detection and recovery
- PowerShell scripting against the Az module, including debugging a broken cmdlet call
- Azure Bastion as a secure RDP alternative

## Getting started

Full step-by-step instructions, written in plain English with every command in its own block, are in `Lab3_AUM_SOP_Plain_English.pdf`. Requirements: Terraform 1.5+, Azure CLI, PowerShell 7, an Azure subscription.

![PowerShell 7 and Az module installation confirmation](Screenshots/AZ_POWERSHELL_MODULE_INSTALL_Screenshot%202026-08-05%20203252.png)

---

Part of a sequential Azure home lab series. See also: [NTFS File Server Lab](#) | [Azure RBAC Lab](#)
