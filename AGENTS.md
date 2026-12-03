# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project

Ansible automation that provisions OpenShift Container Platform on IBM zSystems / LinuxONE (s390x).

- **Hypervisors:** KVM, LPAR (incl. DPM), z/VM
- **Install methods:** UPI, Agent-Based Installer (ABI), Hosted Control Plane (HCP)
- **Docs:** `docs/` (built with MkDocs via `mkdocs.yaml`); published at https://ibm.github.io/Ansible-OpenShift-Provisioning/

## Layout

| Path | Purpose |
|---|---|
| `playbooks/` | Entry points. Numbered `0_`–`7_` playbooks form the UPI flow; `site.yaml` imports them all. ABI/HCP/disconnected/day-2 playbooks are named by function (`create_abi_cluster.yaml`, `hcp.yaml`, `create_compute_node.yaml`, ...). |
| `playbooks/operators/` | Day-2 operator playbooks (OpenShift Virtualization install/uninstall/verify/test VM). |
| `roles/` | One role per task area (~100). Vendored third-party roles are prefixed `robertdebock.`. |
| `inventories/default/` | `hosts`, `group_vars/*.template`, `host_vars/*.template`. Users copy templates to real files (without `.template`); real files hold secrets/site data. |
| `migration/` | `migrate_to_v2.yaml` converts a pre-v2 `all.yaml` to inventory `schema_version: 2`. |
| `collections/` | Vendored Ansible collections (`ansible`, `community`, `ibm`). |
| `docs/` | User documentation. Update when changing variables or playbook behaviour. |

## Conventions and key facts

- `ansible.cfg` sets `inventory=inventories/default/`, `roles_path=roles`, and a private key `~/.ssh/ansible-ocpz`.
- `all.yaml` requires `schema_version: 2`. Bastions are defined by the `bastion_nodes` list plus one `host_vars` file each (`bastion.type: kvm|zvm`); the old `env.bastion` block is removed.
- UPI and ABI share the installation directory `ocpinst_dir` (default `~/ocpinst`) on the bastion.
- DNS and HAProxy are configured by the `setup_bastion_services` role (`bastion_services_mode`: `dns`, `haproxy`, `node_dns`, `node_haproxy`, `all`). The roles `dns`, `dns_update`, `haproxy`, `haproxy_update` are deprecated — do not use them in new code.
- Deprecated: openvpn, RHEL8 support, `KVMhostname*-here.yaml.template` (use `lpar.yaml.template`).
- Never commit real secrets or populated inventory files; only `*.template` files are tracked for site data. Use `secrets.yaml.template` as the model and keep secrets in Ansible Vault/environment, never hardcoded.
- When adding or changing a role, add/update its `README.md` and the relevant `docs/` page and group_vars/host_vars template.
- Update the lab status docs in the same turn as the work. Do not wait to be asked. After a playbook run, an inventory or code change, or a command result for an in-progress cluster, move finished steps into `docs/virt5-ocp5-abi-status.md` (Done versus Still to do), including the recap and anything skipped or ignored. Update `docs/virt5-ocp5-abi-procedure.md` when the procedure itself changed. Do not write passwords, pull secrets, kubeconfigs, or vault contents into docs. If `/home/firstuser/vishnu/Ansible-OpenShift-Provisioning` exists, copy the updated doc files there in that same turn. Leave the virt5 lab pages out of `mkdocs.yaml`.

## Lint and validation

CI (`.github/workflows/ansible_linter.yaml`) runs `ansible-lint` on changed `*.yml`/`*.yaml` files (Python 3.12). Config is in `.ansible-lint`:

- Skipped: `no-changed-when`, `name[casing]`, `var-naming[no-role-prefix]`; `yaml[line-length]` is warn-only.
- Excluded: `.github/`, `docs/`, `mkdocs.yaml`.

Run locally before committing:

```bash
pip install ansible ansible-lint
ansible-lint <changed files>
ansible-playbook --syntax-check playbooks/<name>.yaml
```

## Commits and PRs

- Commits require a DCO sign-off (`git commit -s`); see `.github/dco.yml` and `CONTRIBUTING.md`.
- Releases are automated via semantic-release (`.releaserc.json`, conventionalcommits preset), so use Conventional Commit messages.
- PR titles must match `prefix: message`, where prefix is one of `feat`, `fix`, `chore`, `docs`, `perf`, `test` (enforced by `.github/workflows/pr_metadata_checks.yaml`).
