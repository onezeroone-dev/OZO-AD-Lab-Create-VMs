# Status: resume here

Last handoff: 2026-12-04

Onboarding. The project was read for the first time with agents on 2026-12-04 and an onboarding plan was written ([plans/ozo-ad-lab-create-vms-onboarding-plan-1.md](plans/ozo-ad-lab-create-vms-onboarding-plan-1.md)). No code or project docs were changed. Early observations (unverified) are in [KNOWLEDGE.md](KNOWLEDGE.md): the Hyper-V check probably tests presence rather than state, `#Requires -RunAsAdministrator` makes the script's own Hyper-V Administrators path unreachable, and the README still describes two switches. There is no automated test suite, which is a critical gap. Don't start or modify the lab VMs for this work: they're the live lab described in `~/Git/Orchestrator/claude/labs/ozo-ad-lab.md`.

## Blocker

None.

## Next steps

1. Finish M1: follow section (a) of the onboarding plan. Read the write-up Part III page linked from `../README.md`, and compare the VM settings in the script with the real VMs (`Get-VM -Name "OZO AD Lab*" | Select-Object Name,Generation,ProcessorCount,MemoryStartup,CheckpointType`, read-only, no elevation needed for Hyper-V Administrators).
2. M2: Pshelly's code review, plan section (b).
3. M4: build the Pester suite, plan section (d). Hyper-V cmdlets are all mockable, so the unit suite needs no lab.
4. M3: Commela's pass, plan section (c).

## Done but unverified

- Nothing executable changed. PSScriptAnalyzer baseline in KNOWLEDGE.md was run 2026-12-04.

## Open questions

- Should the script run for Hyper-V Administrators without elevation (as its own check suggests), or only elevated (as `#Requires` enforces)? Making it work unelevated widens who can run it; keeping `#Requires` means the membership check is dead code.
- Are the VM sizes (DC: 1 vCPU, 2 GB max, 512 MB min; client: 2 vCPU, 4 GB max; 128 GB disks) deliberate minimums, and should they be parameters?
- Which editions must it support: 5.1, 7, or both?
