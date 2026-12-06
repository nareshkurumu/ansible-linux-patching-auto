# Automated Linux Patching with Ansible

A DevOps portfolio lab by Naresh Kurumu, inspired by enterprise infrastructure operations. This is a demonstration, not a bank's production code or a claim of a completed production deployment.

## Workflow

```mermaid
flowchart TD
 A[Platform and approval checks] --> B[Resource and service checks]
 B --> C[Preview or patch one lab host at a time]
 C --> D[Check reboot requirement]
 D --> E[Reboot only if approved]
 E --> F[Validate service]
 F --> G[Print transaction summary]
```

## Prerequisites
- Disposable RHEL 8/9-compatible lab VM with working repositories, SSH, Python and sudo access.
- Install the package providing `needs-restarting` (typically dnf-utils) on the VM before applying changes.
- Install ansible-core on a compatible controller; replace the documentation-only IP and SSH user in inventory/lab.ini. Never commit credentials or real employer inventory.
- Take and verify a VM snapshot or backup separately; choose a maintenance window and validate recovery. The backup flag is operator attestation, not automatic backup verification.

## Usage

```bash
python -m pip install 'ansible-core>=2.19,<2.20'
ansible-playbook -i inventory/lab.ini playbooks/patch.yml --syntax-check
ansible-playbook -i inventory/lab.ini playbooks/patch.yml --limit lab01 -K
# Only after reviewing the preview and verifying the backup:
ansible-playbook -i inventory/lab.ini playbooks/patch.yml --limit lab01 -K -e '{"apply_patches":true,"backup_verified":true}'
# To additionally authorize a required reboot, add allow_reboot:true to the JSON.
```

Default execution previews the DNF transaction and performs read-only checks. Actual patching requires explicit approval; reboots are separately opt-in. Serial execution and fatal error handling stop further batches on failure. Review the console summary; it is not a formal compliance report. A pending reboot must be handled before treating the maintenance as complete.

## Limitations and next steps
This lab updates all available installed packages, not only security updates. It checks root space and one service; extend it with /boot and /var checks, application-specific health probes, maintenance orchestration, persistent reporting, tested rollback and approval integration before any production use. No automated rollback is provided. GitHub Actions validates syntax only; integration testing on a disposable VM remains required. Do not run on production systems.
