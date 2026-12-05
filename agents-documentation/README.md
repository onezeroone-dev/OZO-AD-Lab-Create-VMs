# Agent documentation: OZO AD Lab Create VMs

A single interactive PowerShell script, `ozo-ad-lab-create-vms.ps1`, published to the PowerShell Gallery. It creates the two Hyper-V Generation 2 VMs for the OZO AD Lab, `OZO AD Lab Windows AD Domain Controller` and `OZO AD Lab Windows Client`, attached to the `OZO AD Lab NAT` switch, with Secure Boot, a virtual TPM, dynamic memory, checkpoints disabled, and the customised ISO as first boot device. Existing VMs are skipped. It automates Part III ("Create the Virtual Machines") of the One Zero One AD Lab write-up.

These files carry project state between sessions. They're written for an
agent, but they're readable by the operator. They're maintained by the
`handoff` skill.

## Reading order for a new session

1. [STATUS.md](STATUS.md): where things stand and what to do next. Start here.
2. [PLAN.md](PLAN.md): goals and milestones, done and pending.
3. [KNOWLEDGE.md](KNOWLEDGE.md): facts, commands, pitfalls and expertise.
4. [DECISIONS.md](DECISIONS.md): why things are the way they are.
5. [SOURCES.md](SOURCES.md): research references.
6. [LOG.md](LOG.md): session history, if you need more context.

Approved plans are kept in [plans/](plans/), named
`<project>-<subject>-plan-<variant>.md`.

## Other project docs

- [../README.md](../README.md): user-facing description, parameters and examples.
- [../CHANGELOG.md](../CHANGELOG.md): release history (current version 1.1.0).
- [../ozo-ad-lab-create-vms.ps1](../ozo-ad-lab-create-vms.ps1): the script, with comment-based help and `PSScriptInfo`.
- Sibling repos (all in `~/Git/Orchestrator/`): OZO-AD-Lab-Customize-ISOs (produces the ISOs), OZO-AD-Lab-Implement-Installation-Prerequisites (creates the switch), OZO-AD-Lab-Install-VMs (next step, empty so far), OZO-AD-Lab, OZO-AD-Lab-Implement-Customization-Prerequisites.
- Lab notes shared across projects: `~/Git/Orchestrator/claude/labs/ozo-ad-lab.md` (the VMs this script creates, as they exist on the host `ZA-XPS-8940`).

## Contributors

Agents who have worked on this project, with their role. Each handoff adds
anyone new. Commela builds the credits in the repo's root README from this
list, so keep it accurate and don't remove past contributors.

- Claude (consultant): onboarding setup and coordination
- Pshelly: PowerShell expert; onboarding plan; code review and merge design (2026-12-05)
- Linny: compared the script with the live AD VMs (2026-12-05)
- Dinny: boot-order and operator-experience review (2026-12-05)
- Commela: documentation and comment review (2026-12-05)
- Lawra: licensing and deprecation review (2026-12-05)
- Contesta: confirmed there are no tests (2026-12-05)
