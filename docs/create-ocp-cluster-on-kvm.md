# Create an OpenShift Cluster with KVM Nodes (Step-by-Step Guide)

This guide is a practical, end-to-end walkthrough for building an OpenShift Container Platform (OCP)
cluster whose nodes are KVM guests on IBM zSystems / LinuxONE, using the Ansible-OpenShift-Provisioning
(AOP) playbooks (User-Provisioned Infrastructure method).

It condenses the reference pages into one ordered runbook and adds recommended practices for each phase.
For the full description of every variable, use the reference pages linked in each step:

* [Prerequisites](prerequisites.md)
* [Step 1: Get Info](get-info.md)
* [Step 2: Set Variables (group_vars)](set-variables-group-vars.md)
* [Step 3: Set Variables (host_vars)](set-variables-host-vars.md)
* [Step 4: Run the Playbooks](run-the-playbooks.md)
* [Troubleshooting](troubleshooting.md)

## Architecture at a glance

```
Ansible controller (your laptop / jump server)
        |  SSH
        v
File server (FTP/HTTP) ----> serves RHEL ISO + generated kickstart/parm files
        |
        v
LPAR(s) running RHEL = KVM host(s)  (1 to 3)
   |-- bastion VM            DNS, HAProxy, HTTPD, OCP installer, ignition files
   |-- bootstrap VM          temporary, destroyed after bootstrapping
   |-- 3 x control VMs
   `-- N x compute VMs
```

| Component | Role |
|---|---|
| Ansible controller | Machine that runs the playbooks (macOS or Linux). |
| File server | Hands the RHEL ISO and config files to the LPAR(s) and the bastion at first boot. FTP is mandatory if the playbooks create the KVM host, because the HMC does not support HTTP. |
| KVM host | RHEL installed natively on an LPAR, running libvirt. 1 host, or 3 for a highly available layout. |
| Bastion | VM that provides DNS, the HAProxy load balancer, the HTTP server for ignition files and the OCP install tooling. |
| Cluster nodes | Bootstrap (temporary), control plane and compute VMs. |

## Playbook flow

| # | Playbook | Needed when |
|---|---|---|
| 0 | `0_setup.yaml` | Always. Prepares the controller and generates the inventory `hosts` file. |
| 1 | `1_create_lpar.yaml` | Only if Ansible creates the LPAR on a DPM-enabled system. |
| 2 | `2_create_kvm_host.yaml` | Only if Ansible installs RHEL on the new LPAR. |
| 3 | `3_setup_kvm_host.yaml` | Always. Turns the RHEL host into a libvirt hypervisor. |
| 4 | `4_create_bastion.yaml` | Always (unless `bastion.create: false` for an existing bastion). |
| 5 | `5_setup_bastion.yaml` | Always. DNS, HAProxy, installer, ignition files. |
| 6 | `6_create_nodes.yaml` | Always. Bootstrap, control and compute VMs. |
| 7 | `7_ocp_verification.yaml` | Always. Approves CSRs, waits for the install to finish. |

`playbooks/site.yaml` imports all of them, but running them one at a time is recommended (see
[Run the playbooks](#step-6-run-the-playbooks-one-at-a-time)).

---

## Step 1: Check the prerequisites

Details: [Prerequisites](prerequisites.md).

Collect and confirm the following **before** touching any file:

- [ ] Red Hat account, OCP entitlement or trial, and your pull secret from the
      [Hybrid Cloud Console](https://console.redhat.com/openshift/install/ibmz/user-provisioned).
- [ ] HMC access. DPM mode is required only if Ansible creates the LPAR (playbook 1) and installs RHEL on it (playbook 2).
- [ ] Minimum footprint for a small cluster: 6 IFLs (SMT2 enabled), 85 GB RAM, an FCP storage group with about 1 TB, and 8 IPv4 addresses.
- [ ] A file server reachable from the LPAR(s) with FTP or HTTP, a sudo/SSH user, the RHEL for s390x DVD ISO mounted, and a config directory.
- [ ] An Ansible controller on macOS or Linux with network access to the LPAR(s), Python 3 and Ansible.
- [ ] A free IP, hostname and (if `use_dhcp` is used) MAC address for **every** VM: bastion, bootstrap, 3 control nodes, and each compute node.
- [ ] DNS decision: the bastion hosts DNS (`bastion.options.dns: true`, recommended) or you provide DNS records yourself.

> **Tip:** Build one table up front with columns `VM name | hostname | IPv4 | IPv6 | MAC | KVM host`. Every later
> variable is read from it, and typos in IPs or hostnames are the most common cause of failed runs.

---

## Step 2: Prepare the Ansible controller

Details: [Step 1: Get Info](get-info.md).

```bash
git clone https://github.com/IBM/Ansible-OpenShift-Provisioning.git
cd Ansible-OpenShift-Provisioning
python3 -m venv .venv && source .venv/bin/activate   # recommended: keep Ansible isolated
pip install ansible
```

Notes:

* `ansible.cfg` points to the private key `~/.ssh/ansible-ocpz` and to the inventory
  `inventories/default/`. Playbook 0 creates the key (or reuses one you configure) and copies it to the file server.
* `0_setup.yaml` installs the required Galaxy collections and controller packages for you (roles `install_galaxy`, `install_packages`).
  The collections it needs are also listed in [Prerequisites](prerequisites.md).
* Use a key **without a passphrase** for Ansible. The project documentation recommends this.

**Best practice:** work in a Git branch or a copy of the repository for each cluster. To build a second
cluster, copy `inventories/default` to a new inventory directory and point `inventory` in `ansible.cfg` at it,
so the first cluster's variables stay intact.

---

## Step 3: Create the inventory files

Only `*.template` files, `.gitignore`, `disconnected.yaml` and `zvm.yaml` are tracked. Your real
`all.yaml`, `secrets.yaml` and `host_vars/*.yaml` are git-ignored on purpose. Keep it that way.

```bash
cd inventories/default
cp group_vars/all.yaml.template      group_vars/all.yaml
cp group_vars/secrets.yaml.template  group_vars/secrets.yaml
cp host_vars/lpar.yaml.template      host_vars/<kvm-host-hostname>.yaml
cp host_vars/bastion-kvm-example.yaml.template host_vars/<bastion-name>.yaml
```

Create one `host_vars/<kvm-host-hostname>.yaml` per KVM host (up to three). The file name must equal
`env.z.lpar1.hostname` (or `lpar2` / `lpar3`).

### 3.1 Put every secret in the vault

`all.yaml` and the host_vars files reference secrets as `"{{ vault_* }}"`. Fill in
`group_vars/secrets.yaml`, then encrypt it:

```bash
ansible-vault encrypt inventories/default/group_vars/secrets.yaml
```

From now on, add `--ask-vault-pass` to each `ansible-playbook` command. Use `ansible-vault edit` to change values later.

> **Warning:** Never put passwords or the pull secret in plain text in a file you commit. Keep `secrets.yaml` encrypted and
> do not push `all.yaml` to a shared repository if it holds the pull secret.

### 3.2 Edit `group_vars/all.yaml`

Fields marked `#X` in the template are mandatory. For a KVM installation the important sections are below.
Full reference: [group_vars](set-variables-group-vars.md).

| Section | Variables to set | Practical advice |
|---|---|---|
| 1 Controller | `installation_type: kvm`, `controller_sudo_pass`, `timeout_node_creation` | The template sets `timeout_node_creation: 960`. Keep it or raise it on slow storage. The role defaults are shorter (360 s control/compute). |
| 2 LPAR(s) | `env.z.high_availability`, `env.z.lpar1..3.{create,hostname,ip,user,pass}` | Set `create: True` only if playbooks 1 and 2 should build the LPAR and install RHEL. Use `False` for an existing RHEL host. Use a non-root user with sudo. Set `high_availability: True` only with three KVM hosts. |
| 3 File server | `env.file_server.{ip,port,user,pass,protocol,iso_mount_dir,iso_os_variant,cfgs_dir}` | `iso_mount_dir` and `cfgs_dir` are relative to the FTP/HTTP root, with no leading or trailing slash. Check available variants with `osinfo-query os -f short-id` on the KVM host. |
| 4 Red Hat | `env.redhat.{username,password,pull_secret}` or activation key and organization | Wrap `pull_secret` in **single quotes**. |
| 5 Bastion | `bastion_nodes:` list | Each entry is the file name (without `.yaml`) of a bastion host_vars file. |
| 6 Networking | `env.cluster.networking.{metadata_name,base_domain,subnetmask,gateway,nameserver1,forwarder,interface}` | Set `nameserver1` to the **bastion IP** when the bastion provides DNS. `metadata_name` + `base_domain` form every FQDN (for example `api.<metadata_name>.<base_domain>`). |
| 7-9 Nodes | `env.cluster.nodes.{bootstrap,control,compute}` | The template defaults to 120 GB disk, 16384 MB RAM and 4 vCPU per node. Control nodes: 3 entries. `vm_name`, `ip`, `ipv6`, `mac`, `hostname` are lists, one item per node, in the same order. |
| 11 Misc | `env.network_mode`, `env.use_ipv6`, `env.use_dhcp`, `env.vnet_name` | See "Choose the network mode" below. |
| 12 OCP / RHCOS | `ocp_download_url`, `rhcos_download_url` (optional) | Pin an explicit OCP version for reproducible builds. Without them the role defaults (latest, s390x) are used. |

> **Tip:** For control and compute nodes, the n-th entry of `vm_name`, `ip`, `ipv6`, `mac` and `hostname` all describe the same node.
> A single missing or extra list item shifts every following node.

### 3.3 Choose the network mode

| | macvtap (default) | NAT |
|---|---|---|
| Setting | `env.network_mode:` left empty | `env.network_mode: NAT` |
| Cluster reachable from outside | Directly, nodes sit on the host's network | Not directly, needs a jumphost or tunnel |
| Extra settings | `env.vnet_name` (bridge name created on the KVM host) | `env.z.ip_forward: 1`, `env.jumphost.{name,ip,user,pass,path_to_keypair}` when installing remotely, `env.vnet_name` = the NAT network (usually `default`) |
| Day-2 compute node playbooks | Supported | Not supported (only `macvtap` is supported for them) |

**Recommendation:** use macvtap unless your network team cannot give you routable addresses for the VMs.
With NAT, make sure the NAT network's DHCP range does not overlap the fixed IPs of the OCP nodes, and note that
`expect` (and `sshuttle` on the controller) are required for the tunnel; see [Prerequisites](prerequisites.md#jumphost-for-nat-network).

Use `use_dhcp: False` (the default, static IPs) unless you operate a DHCP service that reserves addresses by MAC.
If you set `use_dhcp: True`, every node needs a `mac`.
Set `use_ipv6: False` if you do not have IPv6 values to supply.

### 3.4 Edit the KVM host file (`host_vars/<kvm-host>.yaml`)

Reference: [host_vars](set-variables-host-vars.md). The template marks KVM-only items with `[KVM]` and DPM-only
items with `[DPM]`.

Always required for a KVM host:

* `networking.*`: hostname, IPv4, subnet mask, gateway, `nameserver1`, `device1`
* `storage.pool_path`: absolute path where the qcow2 disks are created (for example `/var/lib/libvirt/images`).
  Put it on the large storage volume.
* `lpar.networking.subnet_cidr`, `lpar.networking.nic.card1.port` and `lpar.networking.nic.card1.dev_num`
  (for a KVM host, only the first device number, in unquoted hex such as `0x1100`)

Required only if Ansible creates the LPAR and/or installs RHEL on it (`create: True`): `cpc_name`, `hmc.*`, `lpar.*`,
IFL and memory (`[DPM]`), NIC names and adapters, and `storage_group_1` (WWPNs **without** the `0x` prefix for a
KVM host, one `rd.zfcp=` line is generated per WWPN).

If the KVM host already runs RHEL, you can skip the HMC, LPAR and storage group parts.

### 3.5 Edit the bastion file (`host_vars/<bastion-name>.yaml`)

* `bastion.type: kvm`
* `bastion.hypervisor_host`: **must match a hostname** in the generated `[kvm_host]` group (the `env.z.lparN.hostname` value)
* `bastion.vm_name`, `bastion.networking.*` (IP, hostname, `base_domain`, subnet mask, gateway, `nameserver1`, `interface`)
* `bastion.access.{user,pass,root_pass}`, using the vault variables
* `bastion.options.dns: true` and `bastion.options.loadbalancer.on_bastion: true` for a self-contained cluster

Defaults in the template: 80 GB disk, 4096 MB RAM, 4 vCPU. To reuse an existing bastion, set `bastion.create: false`.

Then list it in `all.yaml`:

```yaml
bastion_nodes:
  - <bastion-name>
```

> **Note:** HAProxy binds ports 6443, 22623, 443 and 80 on `*`, so a bastion serves **one** cluster at a time.

---

## Step 4: Validate before running anything

Catch mistakes while they are cheap.

```bash
# Ansible's own syntax check of each playbook (does not read your variable files)
ansible-playbook playbooks/0_setup.yaml --syntax-check
for p in 3_setup_kvm_host 4_create_bastion 5_setup_bastion 6_create_nodes 7_ocp_verification; do
  ansible-playbook playbooks/$p.yaml --syntax-check
done
```

Checklist:

* [ ] Every IP and hostname is unique and inside the right subnet.
* [ ] Number of entries in `vm_name`, `ip`, `ipv6`, `mac`, `hostname` is identical for each node group.
* [ ] `host_vars` file names match the KVM host hostnames and the `bastion_nodes` entries exactly.
* [ ] `pull_secret` is in single quotes and is valid JSON.
* [ ] `secrets.yaml` is encrypted and you know its vault password.
* [ ] The file server serves the ISO directory and the config directory, and the user can write to the config directory.
* [ ] Forward and reverse DNS for the **bastion** exist if it is not hosting DNS itself.

---

## Step 5: Understand what each playbook changes

| Playbook | What it does | Typical result |
|---|---|---|
| `0_setup` | Validates the host_vars file names, installs controller packages and collections, creates/loads the SSH key, copies it to the file server, **generates `inventories/default/hosts`**. | `hosts` file filled with `[file_server]`, `[kvm_host]`, `[bastion]` groups. |
| `1_create_lpar` | Creates DPM partitions through the HMC API. | LPARs in "Stopped" state. |
| `2_create_kvm_host` | Writes kickstart/parm/ins files to the file server, boots the LPAR and installs RHEL. | LPARs "Active", RHEL running. |
| `3_setup_kvm_host` | Registers RHEL, installs packages, enables libvirt and Cockpit, extends the logical volume, creates the macvtap (or NAT) network. | Hypervisor ready. Cockpit at `https://<kvm-ip>:9090`. |
| `4_create_bastion` | Builds the bastion VM from the RHEL ISO with a kickstart. | Bastion running and reachable over SSH. |
| `5_setup_bastion` | Installs packages, generates the OCP SSH key, configures firewall, DNS and HAProxy, downloads the OCP client/installer and RHCOS rootfs, creates `install-config`, manifests and ignition files in `ocpinst_dir` (default `~/ocpinst`). | Bastion ready to serve the cluster. |
| `6_create_nodes` | Creates the bootstrap and control VMs, waits for the bootstrap, destroys the bootstrap, creates the compute VMs. | Control plane up, workers booting. |
| `7_ocp_verification` | Approves CSRs, waits for all nodes `Ready` and all cluster operators available, waits for install completion. | Console URL and `kubeadmin` credentials printed. |

---

## Step 6: Run the playbooks one at a time

Run them in order and confirm the expected state after each one before moving on. Add `--ask-vault-pass`
if `secrets.yaml` is encrypted. Run from the repository root.

```bash
ansible-playbook playbooks/0_setup.yaml --ask-vault-pass
```
Check: `inventories/default/hosts` now lists your KVM host(s), the file server and the bastion.

```bash
# Only if Ansible creates the LPAR(s) / KVM host(s)
ansible-playbook playbooks/1_create_lpar.yaml     --ask-vault-pass
ansible-playbook playbooks/2_create_kvm_host.yaml --ask-vault-pass
```
Check: watch the LPAR operating system messages in the HMC while RHEL installs.

```bash
ansible-playbook playbooks/3_setup_kvm_host.yaml --ask-vault-pass
```
Check on the KVM host: `systemctl is-active libvirtd` and `virsh net-list --all` show the libvirt service and
network active. If you are using a pre-existing LPAR, review `roles/configure_storage/tasks/main.yaml` first, because
storage layouts vary and that role extends the logical volume. With `lpar.storage_group_2.auto_config: True` it is not idempotent, so do not re-run it.

```bash
ansible-playbook playbooks/4_create_bastion.yaml --ask-vault-pass
```
Check: `ssh <bastion.access.user>@<bastion-ip>` works. Watch the VM boot in Cockpit's Virtual Machines tab.

```bash
ansible-playbook playbooks/5_setup_bastion.yaml --ask-vault-pass
```
Check on the bastion (DNS is the stickiest part of this playbook):

```bash
dig +short api.<metadata_name>.<base_domain>
dig +short api-int.<metadata_name>.<base_domain>
dig +short test.apps.<metadata_name>.<base_domain>
dig +short -x <control-node-ip>
ls ~/ocpinst          # or your ocpinst_dir
```

```bash
ansible-playbook playbooks/6_create_nodes.yaml --ask-vault-pass
```
Check: `virsh list --all` on each KVM host. To watch bootstrapping, SSH from the bastion (as root) to the bootstrap node as
`core` and run `journalctl -b -f -u release-image.service -u bootkube.service`. Many errors are normal until the control plane forms.
You are waiting for `bootkube.service complete`.

```bash
ansible-playbook playbooks/7_ocp_verification.yaml --ask-vault-pass
```
This can take a long time and its tasks repeat on purpose. Nodes need time to join, and more rounds of CSR approval may
be needed on large or resource-constrained clusters.

**Why not `site.yaml`?** It chains everything, which is convenient for repeatable builds in a tested environment.
For a first cluster, individual runs let you verify and fix each layer, and re-run only the step that failed.

---

## Step 7: Verify and access the cluster

On success, playbook 7 prints the console URL, the user `kubeadmin` and its password.

```bash
ssh <bastion-user>@<bastion-ip>
export KUBECONFIG=<ocpinst_dir>/auth/kubeconfig    # default: /root/ocpinst/auth/kubeconfig
oc whoami            # expected: system:admin
oc get nodes         # all Ready
oc get co            # all Available=True, Degraded=False
oc get clusterversion
```

* **Console:** `https://console-openshift-console.apps.<metadata_name>.<base_domain>`.
  The console host name must resolve from your workstation. Playbook 7 adds an entry to the controller's `/etc/hosts`
  for this, which is what `controller_sudo_pass` is used for.
* **NAT users:** open a tunnel from the controller, for example
  `sshuttle -r <bastion-user>@<bastion-ip> 192.168.122.0/15 --dns` (the playbook prints the exact command).
* To copy the kubeconfig and kubeadmin password to your controller, use the
  [`download_kubeconfig`](download-kubeconfig-playbook.md) playbook.

---

## Recommended practices (summary)

**Planning**
* Fill in the planning table (Step 1) completely before editing YAML.
* Use the default sizing (4 vCPU / 16 GB / 120 GB) as a floor. Increase compute node size for real workloads.
* Use three KVM hosts and `high_availability: True` when you need to survive the loss of one LPAR. The bootstrap is then placed on the last KVM host and the bastion on the first.

**Configuration hygiene**
* Encrypt `secrets.yaml` with `ansible-vault`. Never commit populated `all.yaml`, `secrets.yaml` or host_vars files.
* Pin `ocp_download_url` (and `rhcos_download_url`) to the OCP version you tested.
* Use a non-root sudo user for the KVM host and a dedicated key without a passphrase for Ansible.
* Keep a copy of the whole `inventories/<name>` directory with the cluster it built.

**Execution**
* Run playbooks individually, verify, then continue. Re-run `0_setup.yaml` whenever you change hosts, hostnames or IPs, because it regenerates the `hosts` file.
* Use `-v`, `-vv` or `-vvv` and `--tags` when troubleshooting (see [Troubleshooting](troubleshooting.md)). Each role has a matching tag.
* Open Cockpit on each KVM host (`https://<kvm-ip>:9090`) to watch VMs while nodes are created.
* Do not interrupt `6_create_nodes` or `7_ocp_verification` early. They are slow by design.

**Time-sensitive details**
* The ignition files expire after **24 hours**. If a cluster install was delayed for more than a day, use `playbooks/reinstall_cluster.yaml`,
  which refreshes the ignition files, rebuilds the nodes and re-verifies.
* After the cluster is up, the bootstrap VM is destroyed automatically. Do not recreate it.

---

## Common problems

| Symptom | Likely cause | What to do |
|---|---|---|
| `0_setup` fails on a missing host_vars file | File name does not match `env.z.lparN.hostname` | Rename the file to `<hostname>.yaml`. |
| Playbooks fail immediately with schema errors | `all.yaml` is not schema v2 | Keep `schema_version: 2`. For an older `all.yaml`, run `migration/migrate_to_v2.yaml` (see [Prerequisites](prerequisites.md)). |
| Bastion VM does not boot or install | Wrong kickstart or network value in the bastion host_vars | Fix `bastion.*`, check Cockpit, re-run playbook 4. |
| DNS checks fail in playbook 5 | `nameserver1` not pointing at the bastion, wrong subnet, or outside DNS blocked | Check `env.cluster.networking.*` and the bastion `forwarder`. Test with `dig` from the bastion. |
| Node creation times out | Slow storage or `timeout_node_creation` too low | Raise `timeout_node_creation`, re-run playbook 6. |
| Bootstrap never completes | DNS or HAProxy wrong, ignition not reachable over HTTP | Check `journalctl` on the bootstrap, `curl` the ignition URL from a node network, check bastion firewall and HAProxy. |
| Nodes stay `NotReady` or CSRs pending | Resource shortage or late registration | Wait, then re-run `7_ocp_verification.yaml` (it can be re-run with tags). Check `oc get csr`. |
| Cluster must be rebuilt | Failed or expired install | `delete_cluster_nodes.yaml` removes the nodes only. It keeps the bastion, networks, storage pools and DNS/HAProxy config. Then use `reinstall_cluster.yaml`, or re-run playbooks 6 and 7. |

If a problem persists, collect `.openshift_install.log` from the install directory on the bastion and the output of the failing run with `-vvv`.

---

## Next steps

* Add compute nodes later: [Day-2 compute-node workflow](run-the-playbooks.md#day-2-compute-node-workflow) (macvtap only).
* Remove or rebuild nodes: `delete_cluster_nodes.yaml`, `reinstall_cluster.yaml` (see [Run the Playbooks](run-the-playbooks.md)).
* Restricted network: [Disconnected installation](run-the-playbooks-for-disconnected.md).
* Day-2 operators: [Install OpenShift Virtualization](run-the-playbooks.md#install-openshift-virtualization-playbooksoperatorsinstall_ocp_virtyaml) requires bare-metal LPAR nodes, so it does not apply to a KVM-guest cluster.
