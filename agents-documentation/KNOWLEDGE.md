# Knowledge

Labels: **Verified** (observed or tested, with evidence) · **Inferred**
(reasoned, not tested) · **Hypothesis** (to be tested)

## Environment and commands

- **No automated test suite exists.** No `tests/` folder and no Pester file. **Verified** (2026-12-04, repo listing).
- Lint: `Invoke-ScriptAnalyzer -Path .\ozo-ad-lab-create-vms.ps1`. On 2026-12-04: 4 Information-level `PSAvoidTrailingWhitespace`, nothing at Warning or Error. **Verified** (PSScriptAnalyzer 1.25.0, PowerShell 7.6.10). Weak evidence: class method bodies get little analysis. **Inferred**.
- The script parses without errors. **Verified** (2026-12-04, PowerShell parser).
- Local tooling: Pester 6.2.0, PSScriptAnalyzer 1.25.0, OZO 1.7.0, OZOLogger 1.1.0. **Verified** (2026-12-04).
- The live lab VMs on `ZA-XPS-8940` carry the names this script creates. Running the script there skips them ("VM already exists"), but don't run it against the live lab for testing. **Inferred** from `ValidateVM`.

## Architecture and key facts

- Version 1.1.0 (`PSScriptInfo` and CHANGELOG agree). `#Requires -Modules @{ModuleName="OZO";ModuleVersion="1.7.0"},OZOLogger -RunAsAdministrator`; no `#Requires -Version`; plain `Param()` without `[CmdletBinding()]`. **Verified**.
- Parameters: `-ClientISOPath`, `-ServerISOPath` (default `%USERPROFILE%\Downloads\OZO-AD-Lab-{Client,Server}.iso`), `-HyperVSwitch` (default `OZO AD Lab NAT`), `-VHDXDir` (default `%ProgramData%\Microsoft\Windows\Virtual Hard Disks`). **Verified**.
- VM definitions (line 62-63): DC 1 vCPU, 2 GiB startup and maximum memory; client 2 vCPU, 4 GiB; both 128 GiB dynamic VHDX, Generation 2, dynamic memory minimum 512 MiB with 5% buffer, `AutomaticStartAction Nothing`, `AutomaticStopAction Shutdown`, `CheckpointType Disabled`, Secure Boot with the `MicrosoftWindows` template, a new local key protector and vTPM, DVD first in boot order, all integration services on. **Verified** (reading).
- On any configuration failure the script removes the VM and its VHDX (lines 192-209). **Verified** (reading).
- Validation: interactive session, admin or Hyper-V Administrators, switch exists, VHDX folder writable (`Test-OZOPath -Writable`), Hyper-V feature present. Results only go to OZOLogger; nothing is output and the exit code is always 0. **Verified**.

## Pitfalls and fixes

- **Hyper-V check:** `[Boolean](Get-WindowsOptionalFeature -Online -FeatureName "Microsoft-Hyper-V")` (line 105) is true for a disabled feature too; check `.State -eq 'Enabled'`. **Inferred** (high confidence); same pattern in the prerequisite scripts.
- **Dead path:** `#Requires -RunAsAdministrator` (line 1) means a non-admin never reaches the Hyper-V Administrators check (lines 86-91). That branch also calls `$this.ozoLogger.Write(...)` with one argument where every other call passes a level; whether OZOLogger 1.1.0 has a one-argument overload is unknown. **Verified** (dead path, by reading) / **Hypothesis** (overload).
- `Test-OZOHyperVAdministrator` (line 215) compares bare member names with `[Environment]::UserName`, so a local user and a domain user with the same name are indistinguishable. It's also a script function with the module's `OZO` noun prefix, which could clash with a future OZO module function. **Inferred**.
- `Set-VMKeyProtector -NewLocalKeyProtector` ties each VM's vTPM to this host's local guardian; the VMs won't start on another host without exporting that guardian. **Inferred** (documented Hyper-V behaviour); worth a README note.
- Dead code left from 1.1.0: `osList` and the `"Linux"` Secure Boot template branch. **Verified** (reading; CHANGELOG 1.1.0 removed the Linux VM).
- `Get-VM -VMName` in the `Catch` (line 196) lacks `-ErrorAction SilentlyContinue`, so it writes an error when the VM was never created. **Verified** (reading).
- **Hidden OZOFiles dependency:** the script calls `Test-OZOPath`, but its `#Requires` names only OZO; it works only because OZOFiles autoloads. **Verified** (Pshelly, found during the OZO-Lab-Create-VMs merge; moved here 2026-12-05). The repo is frozen (OZO-Lab-Create-VMs D12), so this is recorded, not fixed.

## Developed expertise

- None yet beyond the observations above.

## Hypotheses to test

- With the DC's dynamic memory minimum at 512 MiB, AD DS, DNS and DHCP may be squeezed under memory pressure. **Hypothesis**: ask Linny; check the DC's assigned memory in the running lab.
