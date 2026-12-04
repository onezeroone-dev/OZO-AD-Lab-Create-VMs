# OZO AD Lab Create VMs: onboarding plan (variant 1)

Author: Pshelly, 2026-12-04. Status: draft, awaiting the human's review.

## Context

`ozo-ad-lab-create-vms.ps1` (v1.1.0, GPL-2.0, published to the PowerShell Gallery) is step 4 of the OZO AD Lab family:

1. OZO-AD-Lab-Implement-Customization-Prerequisites
2. OZO-AD-Lab-Customize-ISOs (produces the ISOs this script attaches)
3. OZO-AD-Lab-Implement-Installation-Prerequisites (creates the switch this script uses)
4. **this repo** (creates the two VMs)
5. OZO-AD-Lab-Install-VMs (empty placeholder so far)

It's published: keep the parameters, defaults, VM names and skip-if-exists behaviour. The VM names are also relied on by `~/Git/Orchestrator/claude/labs/ozo-ad-lab.md` and every project that tests in the lab.

## (a) Read and understand

Order:

1. `../README.md`, `../CHANGELOG.md`.
2. The script (first read done 2026-12-04).
3. Write-up Part III: https://onezeroone.dev/active-directory-lab-part-iii-create-the-virtual-machines/
4. `~/Git/Orchestrator/claude/labs/ozo-ad-lab.md` for the VMs as built.
5. OZO module: `Get-OZOUserInteractive`, `Test-OZOLocalAdministrator`, `Test-OZOPath`; OZOLogger's `Write` overloads.
6. Hyper-V references for `Set-VMKeyProtector`, `Enable-VMTPM` and dynamic memory.

Questions to answer:

- Should Hyper-V Administrators be able to run it unelevated (see STATUS open questions)?
- Are the VM sizes deliberate, and should they become parameters (with today's values as defaults)?
- How should the next step (Install-VMs) find these VMs: by name, or should this script output VM objects (opt-in)?
- Which editions are supported?

Optional, read-only: compare the real VMs with the script's settings (`Get-VM`, `Get-VMMemory`, `Get-VMFirmware`) without starting them.

## (b) Initial code review (Pshelly)

Scope: the script, its help and `PSScriptInfo`. Checks:

- `Invoke-ScriptAnalyzer -Path . -Recurse` (baseline 2026-12-04: 4 Information, nothing at Warning or Error).
- `[CmdletBinding(SupportsShouldProcess)]`, `ConfirmImpact`: the script creates VMs and, on failure, deletes a VM and a VHDX.
- Rollback safety: the `Remove-Item` on the VHDX path must only ever delete a file this run created (today it deletes whatever is at `<VHDXDir>\<VMName>.vhdx`, which a pre-existing unrelated VHDX of that name would lose). Confirm whether `New-VM -NewVHDPath` refuses an existing file first, which would make this safe.
- Feature check, admin check, name comparison, `Write` call arity.
- Dead code (Linux branch, `osList`).
- Output objects and exit code (opt-in).
- A test seam that keeps behaviour for Gallery users.

Early findings to confirm (details in `../KNOWLEDGE.md`):

- **Must fix (likely):** Hyper-V check tests presence, not `State` (line 105).
- **Should fix:** dead Hyper-V Administrators path behind `#Requires -RunAsAdministrator`; possible one-argument `Write` call; bare-name group membership check; no `ShouldProcess`; no output or exit code; `Get-VM` noise in `Catch`.
- **Consider:** VM sizes as parameters; README note on the local key protector; remove leftover Linux code; `Set-StrictMode`.

Output: one report grouped **must fix / should fix / consider**, each with `path:line`, why, and the fix as code. No code changes until the human approves.

## (c) Comments and documentation pass (Commela)

- House comment style; "Creates a the Hyper-V virtual machines" typo; "OS is not a supported"; no `.SYNOPSIS`.
- Comment-based help says the ISO defaults are `AD-Lab-Client.iso`/`AD-Lab-Server.iso`, but the code and README use `OZO-AD-Lab-*.iso`.
- README prerequisites say "create two Hyper-V virtual switches", stale since 1.1.0 (one NAT switch); the error message on line 107 links to `active-directory-lab-prerequisites`, which may not exist.
- README credits section (the consultant and Pshelly, from `agents-documentation/README.md`).

## (d) Tests

**CRITICAL: there is no automated test suite.** Per the global testing standard this is a critical missing element.

Proposed Pester 5/6 suite in `tests/`:

- `tests/Unit/` runs on any workstation with no Hyper-V changes:
  - Mock `Get-VM`, `New-VM`, `Set-VM`, `Set-VMMemory`, `Set-VMFirmware`, `Set-VMKeyProtector`, `Enable-VMTPM`, `Add-VMDvdDrive`, `Get-VMDvdDrive`, `Enable-VMIntegrationService`, `Remove-VM`, `Get-VMSwitch`, `Get-WindowsOptionalFeature`, `Test-Path`, `Remove-Item`, and the OZO and OZOLogger functions.
  - Cases: both VMs created with the exact expected settings (assert parameters with `Should -Invoke -ParameterFilter`); a VM already exists (skipped, other still created); ISO missing; switch missing; VHDX folder not writable; Hyper-V disabled; failure at each configuration step triggers removal of the VM and only the VHDX it created; removal itself fails.
- `tests/Live/` (opt-in, tagged `Live`): create VMs with test-only names and a test-only VHDX folder on a Hyper-V host, check settings, and remove them. Never use the real lab VM names. Ask the human before running it on `ZA-XPS-8940`.
- Command to document once it exists: `Invoke-Pester -Path .\tests\Unit -Output Detailed`.

## Teammates

- **Linny:** VM sizing for a DC with AD DS, DNS and DHCP (512 MiB dynamic minimum), checkpoint policy for a domain controller, the local key protector's effect on moving or restoring VMs, and the DHCP cold-start race documented in the lab notes (its fix belongs in OZO-AD-Lab, but VM start order may help).
- **Contesta:** once M4's suite is meant to be complete.
