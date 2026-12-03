# Create an ABI OpenShift Cluster on KVM (LPAR)

This runbook builds an OpenShift Container Platform cluster with the Agent-Based Installer (ABI).
The LPAR runs RHEL and libvirt. The bastion and every OpenShift node are KVM guests on that LPAR.

ABI does not create a bootstrap virtual machine. `openshift-install agent` builds a boot image that
already contains the install configuration, and each guest installs from that image.

This is the KVM path (`installation_type: kvm`). It is a different procedure from booting the agent
directly on bare-metal LPARs (`installation_type: lpar`), which is described in
[ABI LPAR configuration](abi-lpar-configuration.md).

Related reference pages:

* [Prerequisites](prerequisites.md)
* [Set variables (group_vars)](set-variables-group-vars.md)
* [Set variables (host_vars)](set-variables-host-vars.md)
* [Run the playbooks (Agent-Based Installer)](run-the-playbooks-for-abi.md)
* [Troubleshooting](troubleshooting.md)

## Architecture

```
Ansible controller (macOS or Linux)
        |  SSH
        v
File server (FTP or HTTP) ---- RHEL ISO and kickstart for the LPAR and the bastion
        |
        v
One LPAR running RHEL  =  KVM host (libvirt)
   |-- bastion VM          DNS, HAProxy, httpd on port 8080, openshift-install
   |-- control-plane VMs   booted from the ABI image served by the bastion
   `-- compute VMs         same image; omit these for SNO and compact
```

| Piece | What it is in this procedure |
|---|---|
| Ansible controller | The machine that runs the playbooks. |
| File server | Serves the RHEL DVD ISO. FTP is required when playbooks 1 and 2 create the LPAR, because the HMC does not fetch over HTTP. |
| KVM host | RHEL installed on the LPAR, with libvirt. ABI creates every guest on the first KVM host (`env.z.lpar1`). |
| Bastion | KVM guest. DNS, the load balancer, and the HTTP server that hands the agent image to the guests. |
| OpenShift nodes | KVM guests. There is no bootstrap guest. |

The agent image is published on the bastion at `http://<bastion-ip>:8080/`. The KVM host downloads it from there and `virt-install`s each guest.

### Cluster shapes this path supports

All of these place every guest on the first KVM host.

| Shape | Control-plane guests | Compute guests | Notes |
|---|---|---|---|
| Single node (SNO) | 1, with `vcpu: 8` | none | Remove the compute node lists. |
| Compact | 3 | none | Workers are scheduled on the control plane. Ingress is pointed at the control-plane guests. |
| Standard | 3 | 2 or more | Control plane plus dedicated workers. |

`env.z.high_availability` spreads UPI virtual machines across three KVM hosts. The ABI boot role does not use it. Leave it `False` for this procedure and define only `env.z.lpar1`.

## Playbooks, in order

| # | Playbook | When |
|---|---|---|
| 0 | `0_setup.yaml` | Always. Installs collections, creates the SSH key, writes `inventories/default/hosts`. |
| 1 | `1_create_lpar.yaml` | Only when Ansible creates the LPAR on a DPM-enabled CPC (`env.z.lpar1.create: True`). |
| 2 | `2_create_kvm_host.yaml` | Only when Ansible installs RHEL on that new LPAR. |
| 3 | `3_setup_kvm_host.yaml` | Always. Subscription, libvirt, Cockpit, and the `<metadata_name>-vdisk` storage pool. |
| 4 | `4_create_bastion.yaml` | Always, unless `bastion.create: false` for a bastion that already exists. |
| 5 | `5_setup_bastion.yaml` | Always. Packages, firewall, DNS, HAProxy, httpd. With `abi.flag: True` this playbook skips the UPI `get_ocp` role. |
| — | `disconnected_mirror_artifacts.yaml` | Only when `disconnected.enabled` is true. |
| — | `create_abi_cluster.yaml` | Always. Downloads `openshift-install`, writes `install-config.yaml` and `agent-config.yaml`, builds the agent image, boots the guests. |
| — | `monitor_create_abi_cluster.yaml` | Always. Waits until `openshift-install agent wait-for install-complete` finishes. |

`playbooks/master_playbook_for_abi.yaml` runs 0, 3, 4, 5, the disconnected mirror play when enabled, `create_abi_cluster.yaml`, and the monitor play. It does not run playbooks 1 and 2. Run those yourself first when Ansible must create the LPAR.

Do not run `6_create_nodes.yaml` or `7_ocp_verification.yaml`. Those belong to the UPI flow in [Create an OpenShift cluster with KVM nodes](create-ocp-cluster-on-kvm.md).

---

## Step 1: Check the prerequisites

Details: [Prerequisites](prerequisites.md).

- [ ] Red Hat account, an OpenShift entitlement (or trial) for s390x, and a pull secret.
- [ ] One LPAR that already runs RHEL, or HMC access on a DPM-enabled CPC so playbooks 1 and 2 can create it and install RHEL.
- [ ] Capacity for the guests you will define. A small three-node compact cluster needs on the order of 6 IFLs (SMT2), 85 GB of RAM, about 1 TB of disk for the guest images, and one IPv4 address per guest plus the bastion, the API, and the ingress wildcard (the last two are the bastion address).
- [ ] A file server the LPAR can reach, with the RHEL for s390x DVD ISO mounted and a writable config directory. Use FTP if playbook 2 installs RHEL.
- [ ] An Ansible controller on macOS or Linux that can SSH to the file server, the LPAR, and (after it exists) the bastion.
- [ ] A free IPv4 address, hostname, and MAC address for the bastion and for every OpenShift guest.
- [ ] A decision that the bastion will serve DNS (`bastion.options.dns: true`). The generated agent config points every guest at the bastion for DNS.

Build this table before editing YAML. Typos in addresses are the usual reason a later play fails.

| Role | VM name | Hostname | IPv4 | MAC | Lives on |
|---|---|---|---|---|---|
| KVM host | — | | | — | the LPAR |
| Bastion | | | | | KVM host |
| Control 1 (rendezvous) | | | | | KVM host |
| Control 2 | | | | | KVM host |
| Control 3 | | | | | KVM host |
| Compute (optional) | | | | | KVM host |

The first control-plane address becomes `rendezvousIP` in `agent-config.yaml`.

---

## Step 2: Prepare the Ansible controller

```bash
git clone https://github.com/IBM/Ansible-OpenShift-Provisioning.git
cd Ansible-OpenShift-Provisioning
python3 -m venv .venv && source .venv/bin/activate
pip install ansible
```

`ansible.cfg` uses the inventory `inventories/default/` and the private key `~/.ssh/ansible-ocpz`. Playbook 0 creates that key when it is missing and copies it to the file server. Use a key without a passphrase.

Playbook 0 also installs the Galaxy collections (`ibm.ibm_zhmc`, `community.general`, `community.crypto`, `ansible.posix`, `community.libvirt`).

---

## Step 3: Create the inventory files

Real inventory files are git-ignored. Copy the templates and edit the copies.

```bash
cd inventories/default
cp group_vars/all.yaml.template           group_vars/all.yaml
cp group_vars/secrets.yaml.template       group_vars/secrets.yaml
cp host_vars/lpar.yaml.template           host_vars/<kvm-host-hostname>.yaml
cp host_vars/bastion-kvm-example.yaml.template host_vars/<bastion-hostname>.yaml
```

`<kvm-host-hostname>` must equal `env.z.lpar1.hostname`. `<bastion-hostname>` must equal `bastion.networking.hostname` and the matching `bastion_nodes` entry. Ansible loads `host_vars/<inventory-hostname>.yaml`, and the generated inventory names the bastion after `bastion.networking.hostname`.

### 3.1 Secrets

Fill `group_vars/secrets.yaml`, then encrypt it:

```bash
ansible-vault encrypt inventories/default/group_vars/secrets.yaml
```

Add `--ask-vault-pass` to every `ansible-playbook` command after that. The values below that look like `"{{ vault_* }}"` are read from this file. Put the pull secret in `all.yaml` in single quotes, or reference a vault variable the same way. Do not commit `all.yaml`, `secrets.yaml`, or the filled-in host_vars files.

### 3.2 `group_vars/all.yaml`

Keep `schema_version: 2`. Fields marked `#X` in the template are required. Full field list: [group_vars](set-variables-group-vars.md).

Set these for ABI on one LPAR:

```yaml
installation_type: kvm

bastion_nodes:
  - <bastion-hostname>

env:
  z:
    high_availability: False
    lpar1:
      create: False          # True only when playbooks 1 and 2 create the LPAR and install RHEL
      hostname: <kvm-host-hostname>
      ip: <kvm-host-ip>
      user: <sudo-user>
      pass: "{{ vault_lpar1_pass }}"
    # Leave lpar2 and lpar3 with create: False and their hostname keys commented out.

  file_server:
    ip: <file-server-ip>
    port: ''
    user: <user>
    pass: "{{ vault_file_server_pass }}"
    protocol: ftp            # ftp or http; ftp when playbook 2 installs RHEL
    iso_mount_dir: <relative-path-to-mounted-rhel-dvd>
    iso_os_variant: rhel9-unknown
    cfgs_dir: <relative-path-for-kickstart-files>

  redhat:
    username: <redhat-login>
    password: "{{ vault_rh_pass }}"
    rhel_activation_key: <activation-key>
    rhel_organization: <org-id>
    manage_subscription: True
    pull_secret: '<pull-secret-json>'

  cluster:
    networking:
      metadata_name: <cluster-name>       # short name, for example prod
      base_domain: <base-domain>           # for example example.com
      subnetmask: <dotted-mask>            # for example 255.255.255.0
      gateway: <gateway-ip>
      nameserver1: <bastion-ip>            # the bastion, when it serves DNS
      forwarder: <upstream-dns-ip>
      interface: eth0                      # guest NIC name; enc1 on s390x KVM
    nodes:
      control:
        disk_size: 120
        ram: 16384
        vcpu: 4                            # 8 for SNO
        vcpu_model_option: "--cpu host"
        vm_name:  [<control-vm-names>]
        ip:       [<control-ips>]
        mac:      [<control-macs>]
        hostname: [<control-short-names>]
      compute:                             # omit the lists for SNO and compact; see below
        disk_size: 120
        ram: 16384
        vcpu: 4
        vcpu_model_option: "--cpu host"
        vm_name:  [<compute-vm-names>]
        ip:       [<compute-ips>]
        mac:      [<compute-macs>]
        hostname: [<compute-short-names>]

  vnet_name: macvtap
  network_mode:                  # empty means macvtap
  use_ipv6: False
  use_dhcp: False

# Pin the release. The URL must end with / and contain the s390x client and installer tarballs.
ocp_download_url: https://mirror.openshift.com/pub/openshift-v4/s390x/clients/ocp/<version>/

abi:
  flag: True
  boot_method: pxe              # pxe or iso; iso is supported on KVM only
  install_timeout: 7200
  install_poll_delay: 30

install_config:
  machine_network: <cidr-that-contains-every-guest-ip>   # for example 10.1.2.0/24
```

Rules that are specific to this install:

* **Remove the whole bootstrap block** (section 7 in the template), including the `bootstrap:` key. ABI has no bootstrap guest. A leftover `bootstrap:` key is still "defined", and DNS and HAProxy then try to render a null hostname.
* **`abi.flag: True`** is what makes playbook 5 skip the UPI installer download and what selects the ABI destroy path.
* **`boot_method: pxe`** builds kernel, initrd, and rootfs and attaches each guest disk to the libvirt pool `<metadata_name>-vdisk` that playbook 3 creates. **`iso`** builds one ISO, copies it to `/var/lib/libvirt/images/` on the KVM host, and creates the disk in the default pool.
* **`install_config.machine_network`** must be the CIDR of the network the guests sit on. The agent config uses its prefix length (the number after `/`) as the guest prefix. The role default `192.168.122.0/24` is the libvirt NAT network, so replace it for macvtap.
* **`env.cluster.networking.interface`**. The agent config and the PXE kernel command line both use this name. On s390x KVM the guest NIC is `enc1`. On other KVM guests it is often `eth0`. The bastion kickstart uses `bastion.networking.interface` separately.
* **`nameserver1`** is the bastion IP when `bastion.options.dns` is true. The agent config also sets each guest's resolver to the bastion IP.
* **`use_dhcp: False`**. The agent config always writes a static address. Fill `ip` and `mac` for every guest. A MAC can be generated with `printf '52:54:00:%02x:%02x:%02x\n' $((RANDOM%256)) $((RANDOM%256)) $((RANDOM%256))`.
* **`use_ipv6: False`** unless you are supplying IPv6 for every node. The agent config written for KVM is IPv4.
* **Lists stay aligned.** The n-th entry of `vm_name`, `ip`, `mac`, and `hostname` is the same guest. `vm_name` is the libvirt name. `hostname` is the short DNS name. The guest FQDN is `<hostname>.<metadata_name>.<base_domain>`.
* **SNO:** one control-plane entry, `vcpu: 8`, and no compute entries. Delete the `compute:` key, or leave it with empty lists (`vm_name: []`, `ip: []`, `mac: []`, `hostname: []`).
* **Compact:** three control-plane entries and no compute entries, same as SNO for the compute key. HAProxy then sends ports 80 and 443 to the control-plane guests.
* **`rhcos_download_url`** is ignored. ABI takes the RHCOS image from the release selected by `ocp_download_url`.
* **`ocpinst_dir`** defaults to `~/ocpinst` on the bastion. If the bastion user is not root, set an absolute path such as `/home/<user>/ocpinst`. `create_abi_cluster.yaml` deletes this directory and recreates it.
* **One cluster per bastion.** HAProxy binds 6443, 22623, 443, and 80 on `*`.

`iso_mount_dir` and `cfgs_dir` are relative to the FTP or HTTP root, with no leading or trailing slash. On the KVM host, `osinfo-query os -f short-id | grep rhel9` lists values that can replace `iso_os_variant`.

### 3.3 Network mode

| | macvtap (use this) | NAT |
|---|---|---|
| `env.network_mode` | empty | `NAT` |
| `env.vnet_name` | `macvtap` (the bridge playbook 3 creates) | the libvirt NAT network, usually `default` |
| Reachability | Guests are on the LPAR's network | Guests are behind the KVM host; use the jumphost settings in [group_vars](set-variables-group-vars.md) |

Use macvtap when the network team can give a routable address to each guest.

### 3.4 KVM host file

`host_vars/<kvm-host-hostname>.yaml`, copied from `lpar.yaml.template`. Reference: [host_vars](set-variables-host-vars.md).

Always set:

* `networking.hostname`, `ip`, `subnetmask`, `gateway`, `nameserver1`, `device1` (the LPAR's own interface, for example `enc1100`)
* `storage.pool_path` — absolute directory for the qcow2 files, on the large volume (for example `/var/lib/libvirt/images`)

When the LPAR and RHEL are already in place (`create: False`), the HMC, partition, and storage-group sections can stay unset.

When `create: True`, also fill `cpc_name`, `hmc.*`, the DPM IFL and memory values, the NIC, and `storage_group_1`. WWPNs are written without a `0x` prefix. The CPC must be in DPM mode.

### 3.5 Bastion file

`host_vars/<bastion-hostname>.yaml`:

```yaml
ansible_become_password: "{{ vault_bastion_pass }}"
ansible_password: "{{ vault_bastion_pass }}"

bastion:
  type: kvm
  create: true
  hypervisor_host: <kvm-host-hostname>    # must equal env.z.lpar1.hostname
  vm_name: <bastion-vm-name>
  resources:
    disk_size: 80
    ram: 4096
    swap: 4096
    vcpu: 4
    vcpu_model_option: "--cpu host"
  networking:
    ip: <bastion-ip>
    hostname: <bastion-hostname>
    base_domain: <same-base-domain>
    subnetmask: <dotted-mask>
    gateway: <gateway-ip>
    nameserver1: <bastion-ip>
    forwarder: <upstream-dns-ip>
    interface: eth0
  access:
    user: root
    pass: "{{ vault_bastion_pass }}"
    root_pass: "{{ vault_bastion_root_pass }}"
  options:
    dns: true
    loadbalancer:
      on_bastion: true
```

`hypervisor_host` is compared to the KVM host's inventory hostname. A mismatch makes playbook 4 skip the bastion.

To reuse a bastion that already exists, set `bastion.create: false`. It still needs DNS, HAProxy, and httpd from playbook 5, and it must be reachable at `bastion.networking.ip`.

---

## Step 4: Validate before running

```bash
ansible-playbook playbooks/0_setup.yaml --syntax-check
ansible-playbook playbooks/3_setup_kvm_host.yaml --syntax-check
ansible-playbook playbooks/4_create_bastion.yaml --syntax-check
ansible-playbook playbooks/5_setup_bastion.yaml --syntax-check
ansible-playbook playbooks/create_abi_cluster.yaml --syntax-check
ansible-playbook playbooks/monitor_create_abi_cluster.yaml --syntax-check
```

* [ ] `schema_version: 2` and there is no `bootstrap:` key under `env.cluster.nodes`.
* [ ] `installation_type: kvm` and `abi.flag: True`.
* [ ] `abi.boot_method` is `pxe` or `iso`.
* [ ] `install_config.machine_network` contains every guest address, and `nameserver1` is the bastion.
* [ ] Control (and compute, if any) lists are the same length. Every guest has an `ip` and a `mac`.
* [ ] `host_vars/<kvm-host-hostname>.yaml` exists. `host_vars/<bastion-hostname>.yaml` exists and is listed in `bastion_nodes`.
* [ ] `bastion.hypervisor_host` equals `env.z.lpar1.hostname`.
* [ ] `storage.pool_path` is set on the KVM host.
* [ ] `pull_secret` is single-quoted JSON. `secrets.yaml` is encrypted.
* [ ] The file server is serving the ISO directory and the config directory.
* [ ] SNO uses one control node at 8 vCPU and has no compute entries. Compact uses three control nodes and no compute entries.

---

## Step 5: Run the playbooks one at a time

Run from the repository root. Add `--ask-vault-pass` when `secrets.yaml` is encrypted. Confirm the check after each playbook before starting the next one. Re-run `0_setup.yaml` after any hostname or address change, because it rewrites `inventories/default/hosts`.

```bash
ansible-playbook playbooks/0_setup.yaml --ask-vault-pass
```

Check: `inventories/default/hosts` contains `[file_server]`, `[kvm_host]`, and `[bastion]`.

When Ansible creates the LPAR and installs RHEL (`create: True`):

```bash
ansible-playbook playbooks/1_create_lpar.yaml --ask-vault-pass
ansible-playbook playbooks/2_create_kvm_host.yaml --ask-vault-pass
```

Check: the LPAR goes Active in the HMC and RHEL finishes installing. Watch the operating-system messages on the HMC while it installs.

```bash
ansible-playbook playbooks/3_setup_kvm_host.yaml --ask-vault-pass
```

Check, on the KVM host:

```bash
systemctl is-active libvirtd
virsh net-list --all
virsh pool-list --all          # a pool named <metadata_name>-vdisk is active
```

Cockpit is at `https://<kvm-host-ip>:9090`. On a pre-existing LPAR, read `roles/configure_storage/tasks/main.yaml` first. That role extends the logical volume to match a default kickstart layout, and `lpar.storage_group_2.auto_config: True` is not safe to run twice.

```bash
ansible-playbook playbooks/4_create_bastion.yaml --ask-vault-pass
```

Check: `ssh <bastion-user>@<bastion-ip>` works. The VM console is in Cockpit under Virtual Machines. A wrong kickstart device name or address leaves the guest at the installer. Fix `bastion.networking` and run this playbook again.

```bash
ansible-playbook playbooks/5_setup_bastion.yaml --ask-vault-pass
```

Check, on the bastion:

```bash
dig +short api.<metadata_name>.<base_domain>
dig +short api-int.<metadata_name>.<base_domain>
dig +short test.apps.<metadata_name>.<base_domain>
dig +short -x <control-node-ip>
ss -lnt | grep 8080
```

`api`, `api-int`, and `*.apps` resolve to the bastion. Each node name resolves to the address in `all.yaml`. httpd is listening on port 8080. With `abi.flag: True` this playbook does not download `openshift-install`; the next playbook does.

For a disconnected install, set `disconnected.yaml` and run `playbooks/disconnected_mirror_artifacts.yaml` before the next step. See [Disconnected installation](run-the-playbooks-for-disconnected.md).

```bash
ansible-playbook playbooks/create_abi_cluster.yaml --ask-vault-pass
```

This playbook, on the bastion:

1. Loads the bastion host_vars into `env.bastion`.
2. Deletes `ocpinst_dir` and writes `install-config.yaml` and `agent-config.yaml`.
3. Downloads `openshift-install` from `ocp_download_url`.
4. Runs `openshift-install agent create pxe-files` or `agent create image`.
5. Copies the boot files into `/var/www/html/` so they are served on port 8080.

Then, on the first KVM host, it loads the same bastion address and `virt-install`s every control-plane guest and every compute guest. An existing guest with the same `vm_name` is destroyed and undefined first, including its disk.

Check, on the bastion:

```bash
ls <ocpinst_dir>/agent-config.yaml <ocpinst_dir>/install-config.yaml
# pxe:
ls /var/www/html/agent.*-kernel.img /var/www/html/agent.*-initrd.img /var/www/html/agent.*-rootfs.img
# iso:
ls /var/www/html/agent.*.iso
```

Check, on the KVM host: `virsh list --all` shows the bastion and each OpenShift guest. In Cockpit, the guests are running. The first control-plane guest is the rendezvous node.

```bash
ansible-playbook playbooks/monitor_create_abi_cluster.yaml --ask-vault-pass
```

This runs `openshift-install agent wait-for install-complete` in `ocpinst_dir` and polls every `abi.install_poll_delay` seconds, for at most `abi.install_timeout` seconds (default 7200). On a slow LPAR, raise `abi.install_timeout` and run this playbook again. The installer keeps its own state in `ocpinst_dir`; re-running the monitor play does not rebuild the guests.

On success the playbook prints the console URL and the path of the kubeadmin password.

To run the connected sequence in one shot after the LPAR already has RHEL and libvirt is not yet configured:

```bash
ansible-playbook playbooks/master_playbook_for_abi.yaml --ask-vault-pass
```

For a first cluster, the one-playbook-at-a-time sequence above is the one to use. A failure then leaves the earlier layers in place.

---

## Step 6: Use the cluster

On the bastion:

```bash
export KUBECONFIG=<ocpinst_dir>/auth/kubeconfig
oc whoami
oc get nodes
oc get co
oc get clusterversion
```

`oc whoami` prints `system:admin`. Every node is `Ready`. Every cluster operator is `Available=True`.

* Console: `https://console-openshift-console.apps.<metadata_name>.<base_domain>`
* User: `kubeadmin`
* Password file on the bastion: `<ocpinst_dir>/auth/kubeadmin-password`
* API: `https://api.<metadata_name>.<base_domain>:6443`

Copy the kubeconfig and the password to the controller:

```bash
ansible-playbook playbooks/download_kubeconfig.yaml --ask-vault-pass
```

Files land in `/tmp` unless you set `kubeconfig_dest_dir`. See [Download kubeconfig](download-kubeconfig-playbook.md).

The console name has to resolve on the workstation you browse from. With macvtap, that name is served by the bastion DNS, so point the workstation at the bastion or add the console and API names to the workstation hosts file.

---

## Remove the cluster

```bash
ansible-playbook playbooks/destroy_abi_cluster.yaml --ask-vault-pass
```

On the first KVM host this destroys the OpenShift guests and the bastion guest, and removes their disks. With `abi.flag: True` the bootstrap delete task is skipped. Re-creating the cluster means running playbooks 4, 5, `create_abi_cluster.yaml`, and the monitor play again.

`create_abi_cluster.yaml` itself also destroys any guest whose `vm_name` matches the inventory before it creates that guest again. Running it a second time rebuilds the agent image and the OpenShift guests. It leaves the bastion in place.

---

## Common problems

| What you see | Cause | What to do |
|---|---|---|
| `0_setup` cannot find a host_vars file | The file name is not `<env.z.lpar1.hostname>.yaml` | Rename the file. |
| Playbook 4 does nothing for the bastion | `bastion.hypervisor_host` is not the KVM host inventory name | Set it to `env.z.lpar1.hostname`. |
| DNS or HAProxy fails in playbook 5 | The `bootstrap:` key is still present, or `nameserver1` is not the bastion | Delete the bootstrap block. Set `nameserver1` to the bastion IP. Test with `dig` on the bastion. |
| `agent-config.yaml` has the wrong prefix or the guests come up on 192.168.122.0/24 | `install_config.machine_network` was left at the default | Set it to the real guest CIDR and rerun `create_abi_cluster.yaml`. |
| Guests have no network during PXE boot | `env.cluster.networking.interface` is not the guest NIC name | Set it to the name the guest uses (`enc1` on s390x KVM). The agent config and the PXE `ip=` line both use that value. |
| KVM host cannot fetch the agent image | Bastion firewall or httpd | On the bastion, `curl -I http://127.0.0.1:8080/agent.s390x-kernel.img` (PXE) or the ISO URL. Port 8080 is opened by playbook 5. |
| `create_abi_cluster` fails while resolving `env.bastion` | `bastion_nodes[0]` does not match a host_vars file name | The file must be `host_vars/<bastion_nodes entry>.yaml`. |
| Monitor play times out | Install is still running | Raise `abi.install_timeout` and rerun `monitor_create_abi_cluster.yaml`. Read `<ocpinst_dir>/.openshift_install.log` on the bastion. |
| A guest VM is missing its disk after a rerun | `boot_abi_agents` undefines an existing guest with `--remove-all-storage` | Expected on a rerun of `create_abi_cluster.yaml`. Do not rerun it against a cluster you want to keep. |

Add `-vvv` to the failing `ansible-playbook` command when the task name alone is not enough. The agent build log is `<ocpinst_dir>/.openshift_install.log` on the bastion.
