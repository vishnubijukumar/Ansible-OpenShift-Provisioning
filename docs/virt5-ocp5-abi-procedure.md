# Create the virt5 OpenShift 5.0 cluster with ABI

This is the procedure that created the virt5 cluster on `bwi-z15-l21` as OpenShift 5.0.3 with the Agent-Based Installer. The day-by-day record is [virt5 OpenShift 5.0 ABI status](virt5-ocp5-abi-status.md). Measured facts from the old cluster are in [virt5 recreation facts](virt5-recreation-facts.md). The generic flow is [Create an ABI OpenShift cluster on KVM (LPAR)](create-abi-kvm-cluster-on-lpar.md). The procedure and the patches from this install, written without the virt5-only run log, are in [ABI OpenShift on KVM: procedure and patches](abi-kvm-lpar-procedure-and-patches.md). Where the published guide and this cluster disagree, follow this page.

Run every command on the LPAR as `firstuser`, from `/home/firstuser/vishnu/Ansible-OpenShift-Provisioning`. Keep `no_proxy` set for `localhost,127.0.0.1,192.168.152.0/24,10.29.105.13`. A 503 from `192.168.152.1` means Squid is still in the way. Use `curl --noproxy '*'`.

## What the 30 Nov 2026 run produced

* Cluster version 5.0.3, release image `sha256:6ad6f16993d97a26626595453d169375c8269ca6b112da808f7a91f9141b294c`, node Kubernetes `v1.36.6`.
* Six Ready nodes: `ocpz-virt5-confe-0`, `ocpz-virt5-conoo-1`, `ocpz-virt5-conte-2`, `ocpz-virt5-comqy-0`, `ocpz-virt5-commu-1`, `ocpz-virt5-comkx-2`.
* Every cluster operator Available and not degraded.
* Console: `https://console-openshift-console.apps.ocpz-virt5.byo.cnv-qe.rhood.us`.
* Kubeconfig on the bastion: `/home/firstuser/ocp5-abi/auth/kubeconfig`. The kubeadmin password is the file next to it. Do not copy either file into this document.
* virt3, virt4, and ocp419 were left running.

These messages are expected and are not failures:

* Collection warnings that `community.general`, `community.crypto`, and `ansible.posix` do not support Ansible 2.15.13.
* `Could not match supplied host pattern, ignoring: jumphost`.
* `0_setup.yaml` ignoring the controller package install. `vault_ctl_host_sudo_pass` is rejected, and `openssh`, `expect`, and `sshuttle` are already installed.
* `ip route add 192.168.152.2 via 192.168.152.1` ignored with `Operation not permitted`. The LPAR already owns `192.168.152.0/24`.

## What is reused

The new cluster keeps the virt5 identity. The six OpenShift guests are created again with the same names, addresses, and MACs. Their previous disks are not kept. There is no in-place upgrade from 4.20.

| Keep | Replace |
|---|---|
| LPAR `bwi-z15-l21` (`firstuser@10.29.105.13`) | The six RHCOS guests. The full `create_abi_cluster.yaml` destroys each one, deletes its disks, and creates a new guest with the same name. |
| Libvirt network `ocpznet5` (`192.168.152.0/24`, gateway `192.168.152.1`) | OpenShift, from 4.20.18 UPI to 5.0.3 ABI. |
| Every IP and MAC below | The UPI bootstrap guest. ABI has none. The old bootstrap disk is left unused. |
| Name `ocpz-virt5.byo.cnv-qe.rhood.us` | The three 100 GB worker data disks. ABI does not attach them, and `virsh undefine --remove-all-storage` deletes them. |
| Bastion VM `ocpz-virt5-bastion` (`192.168.152.2`). Do not reinstall it. | — |
| File server `http://192.168.152.1:10000/` | — |
| Storage pool at `/var/lib/libvirt/ocpz-virt5` | — |

`confe-0` has a second NIC on libvirt `default` (`192.168.122.212`). It is not in the inventory. The new guest has one NIC.

OpenShift Virtualization and OpenShift Data Foundation are installed after the six nodes are Ready. They are not part of this procedure. Rebuilding Ceph the same way needs new 100 GB disks.

## Do not run

* Playbooks 1, 2, 3, 4, 6, and 7.
* `master_playbook_for_abi.yaml`. It includes playbook 3, which changes ownership of the live disk directory and sits next to virt3, virt4, and ocp419.
* `destroy_abi_cluster.yaml`. It also deletes the bastion.
* `create_abi_cluster.yaml` a second time after the guests exist. That playbook deletes the new guests. To watch the install, run only `monitor_create_abi_cluster.yaml`.
* Any `virsh` command aimed at virt3, virt4, or ocp419.

## Working copy

Ansible runs on the LPAR. The directory `/home/firstuser/vishnu` exists only there. `ocpinst_dir` is on the bastion: `/home/firstuser/ocp5-abi`.

Vault password file: `/home/firstuser/vishnu/.vault-pass`, mode 600. Pass `--vault-password-file /home/firstuser/vishnu/.vault-pass` on every playbook below.

`regenerate_private_key: never` and `path_to_key_pair: /home/firstuser/.ssh/ansible-ocpz.pub` keep the existing key. `0_setup.yaml` would otherwise replace `~/.ssh/ansible-ocpz`.

## Changes made for this cluster

These changes are in the LPAR working copy and in this workspace. They are not on GitHub `main`, and they are not committed. A plain clone does not install this cluster.

### Playbooks

| File | Change |
|---|---|
| `playbooks/create_abi_cluster.yaml` | The bastion play loads bastion host_vars into `env.bastion` before the agent config is rendered. The KVM-host play loads the same host_vars, because that play does not load them by itself and `boot_abi_agents` needs the bastion address. |
| `playbooks/destroy_abi_cluster.yaml` | The KVM-host play loads bastion host_vars the same way. This playbook was not run. |
| `playbooks/5_setup_bastion.yaml` | `ProxyJump` is added only when `env.jumphost.ip` is non-empty. An empty jumphost no longer writes `user@`. |

### Inventory SSH and the guest NIC

| File | Change |
|---|---|
| `roles/set_inventory/tasks/main.yaml` | NAT no longer requires a jumphost. The task fails only when some jumphost fields are set and others are empty. Each field is tested with `\| length`. `select('length')` is not a Jinja test on Ansible 2.15.13. |
| `roles/set_inventory/templates/hosts.j2` | `ProxyCommand` and the `[jumphost]` group are written only when the jumphost name and IP are non-empty. |
| `roles/prepare_configs/templates/agent-config.yaml.j2` | KVM control-plane and compute interfaces come from `env.cluster.networking.interface`, default `eth0`. This cluster sets `enc1`. LPAR installs still use `device1`. |

### DNS

| File | Change |
|---|---|
| `roles/setup_bastion_services/templates/dns-named.conf.j2` | The master zone is `base_domain` (`byo.cnv-qe.rhood.us`), matching the zone already on the bastion. `nameserver2` is added to `forwarders` only when it is set. |
| `roles/setup_bastion_services/tasks/dns.yaml` | The NS record is the parent zone, not `ocpz-virt5.byo.cnv-qe.rhood.us`. A following task deletes that child-zone NS so it cannot hide the node A records. |

One edit is on the bastion only. `check_dns` looks up `ocpz-virt5-bastion.ocpz-virt5.byo.cnv-qe.rhood.us`. The zone's bastion record is `ocpz-virt5-bastion.byo.cnv-qe.rhood.us`. An A record for the longer name, pointing at `192.168.152.2`, was added to `/var/named/ocpz-virt5.db`. The role does not write that second name.

### Installer, agent files, and kubeconfig

The ABI play runs as `firstuser`. These tasks write to root-owned paths, so they use sudo. Config files that `openshift-install` must rewrite stay owned by `firstuser`.

| File | Change |
|---|---|
| `roles/download_ocp_installer/tasks/main.yaml` | Unpacking `openshift-install` and the client into `/usr/local/bin`, copying them to `/usr/sbin`, and installing `nmstate` use `become`. |
| `roles/prepare_configs/tasks/main.yaml` | `agent-config.yaml` and `install-config.yaml` are mode `0644` and are not forced to `owner: root`. |
| `roles/prepare_configs/templates/install-config.yaml.j2` | `sshKey` and `pullSecret` are written with `to_json`. A pull secret that is a mapping no longer breaks YAML. `fips` is `true` or `false`. |
| `roles/get_ocp/templates/install-config.yaml.j2` | The same `pullSecret` and `fips` change. Playbook 5 skips `get_ocp` when `abi.flag` is true. |
| `roles/create_agent/tasks/main.yml` | Deleting and copying the PXE files under `/var/www/html` uses `become`. After the copy, `/var/www/html` is set back to `0755` and each `agent.<arch>-*` file is set to `0644`. `restorecon` runs on that directory. The vmlinuz check also uses `become`. |
| `roles/abi_install_complete/tasks/main.yaml` | The kubeconfig copy no longer sets `owner` or `group`. `chown` is not permitted for `firstuser`, and the file is already owned by that user. |

### Docs

| File | Change |
|---|---|
| `docs/create-abi-kvm-cluster-on-lpar.md` | Generic ABI-on-KVM runbook. Linked from `mkdocs.yaml` and from `docs/run-the-playbooks-for-abi.md`. |
| `docs/virt5-recreation-facts.md` | Read-only survey of the old virt5 cluster. Not in `mkdocs.yaml`. |
| `docs/virt5-ocp5-abi-status.md` | What finished and what is left for this cutover. Not in `mkdocs.yaml`. |
| `docs/virt5-ocp5-abi-procedure.md` | This page. Not in `mkdocs.yaml`. |
| `mkdocs.yaml` | Adds the generic KVM and ABI-on-KVM guides only. |

## Inventory

`installation_type: kvm`. `abi.flag: True`. `abi.boot_method: pxe`. No `bootstrap:` key. Leave every `env.jumphost` field empty. Ansible is on the LPAR, and the bastion is reachable at `192.168.152.2` without a proxy jump. `ocp_ssh_key_comment` must be set (`OpenShift key`). ABI ignores `rhcos_download_url`. Do not copy `abi.ocp_installer_version`, `abi.ocp_installer_base_url`, or `abi.architecture`.

`ocp_download_url` is the file server, not the public mirror. The bastion has no proxy. `stable-5.0` was not 5.0.3 when this cluster was built, so the URL is the numbered directory. Both `openshift-client-linux.tar.gz` and `openshift-install-linux.tar.gz` must return HTTP 200 from that URL. The unsuffixed tarballs are s390x.

### `group_vars/all.yaml`

```yaml
schema_version: 2
installation_type: kvm
controller_sudo_pass: "{{ vault_ctl_host_sudo_pass }}"
regenerate_private_key: never
path_to_key_pair: /home/firstuser/.ssh/ansible-ocpz.pub

bastion_nodes:
  - ocpz-virt5-bastion

ocpinst_dir: /home/firstuser/ocp5-abi
ocp_download_url: http://192.168.152.1:10000/openshift-v4/s390x/clients/ocp/5.0.3/

abi:
  flag: True
  boot_method: pxe
  install_timeout: 14400
  install_poll_delay: 30

install_config:
  fips: false
  machine_network: 192.168.152.0/24

env:
  z:
    high_availability: False
    ip_forward: 1
    lpar1:
      create: False
      hostname: bwi-z15-l21
      ip: 10.29.105.13
      user: firstuser
      pass: "{{ vault_lpar1_pass }}"
    lpar2:
      create: False
    lpar3:
      create: False
  file_server:
    ip: 192.168.152.1
    port: "10000"
    user: firstuser
    pass: "{{ vault_file_server_pass }}"
    protocol: http
    iso_mount_dir: bastioniso/rhel
    iso_os_variant: rhel9
    cfgs_dir: cfgs
  redhat:
    username: moahmed2@redhat.com
    password: "{{ vault_rh_pass }}"
    manage_subscription: True
    pull_secret: "{{ vault_pull_secret }}"
  cluster:
    networking:
      metadata_name: ocpz-virt5
      base_domain: byo.cnv-qe.rhood.us
      subnetmask: 255.255.255.0
      gateway: 192.168.152.1
      nameserver1: 192.168.152.2
      forwarder: 192.168.152.1
      interface: enc1
    nodes:
      control:
        disk_size: 160
        ram: 16384
        vcpu: 4
        vcpu_model_option: "--cpu host"
        vm_name:  [ocpz-virt5-confe-0, ocpz-virt5-conoo-1, ocpz-virt5-conte-2]
        ip:       [192.168.152.4, 192.168.152.5, 192.168.152.6]
        mac:      ["02:00:00:2b:91:d6", "02:00:00:25:37:b0", "02:00:00:ed:69:a2"]
        hostname: [ocpz-virt5-confe-0, ocpz-virt5-conoo-1, ocpz-virt5-conte-2]
      compute:
        disk_size: 120
        ram: 32768
        vcpu: 16
        vcpu_model_option: "--cpu host"
        vm_name:  [ocpz-virt5-comqy-0, ocpz-virt5-commu-1, ocpz-virt5-comkx-2]
        ip:       [192.168.152.7, 192.168.152.8, 192.168.152.9]
        mac:      ["02:00:00:07:70:65", "02:00:00:82:26:fd", "02:00:00:48:fe:6c"]
        hostname: [ocpz-virt5-comqy-0, ocpz-virt5-commu-1, ocpz-virt5-comkx-2]
  vnet_name: ocpznet5
  network_mode: NAT
  use_ipv6: False
  use_dhcp: False
  setup_openvpn: False
  language: en_US.UTF-8
  timezone: America/New_York
  keyboard: us
  ansible_key_name: ansible-ocpz
  ocp_ssh_key_comment: OpenShift key
  root_access: false
  jumphost:
    name:
    ip:
    user:
    pass:
    path_to_keypair:
```

`confe-0` (`192.168.152.4`) is `rendezvousIP`. There is no `nameserver2`. Setting one makes `named` load two zones with the same name.

Copy the vault values from the old virt5 inventory into `secrets.yaml` and encrypt that file. Do not commit `all.yaml` or `secrets.yaml`. The old inventory path on this LPAR is `/opt/ocp-clusters/ocpz-virt5/install/Ansible-Openshift-Provisioning/inventories/default/group_vars/all.yaml`. The pull secret in that file is nested YAML. Store `vault_pull_secret` as that mapping, or as a JSON string. The install-config template accepts either.

### `host_vars/bwi-z15-l21.yaml`

```yaml
networking:
  hostname: bwi-z15-l21
  ip: 10.29.105.13
  subnetmask: 255.255.255.0
  gateway: 10.29.105.254
  nameserver1: 127.0.0.1
  device1: bond0
storage:
  pool_path: /var/lib/libvirt
```

The running route is `10.29.105.13/24` via `10.29.105.254`. The old host_vars file used a different mask and gateway.

### `host_vars/ocpz-virt5-bastion.yaml`

```yaml
ansible_become_password: "{{ vault_bastion_pass }}"
ansible_password: "{{ vault_bastion_pass }}"

bastion:
  type: kvm
  create: false
  hypervisor_host: bwi-z15-l21
  vm_name: ocpz-virt5-bastion
  resources:
    disk_size: 50
    ram: 4096
    swap: 4096
    vcpu: 4
    vcpu_model_option: "--cpu host"
  networking:
    ip: 192.168.152.2
    mac: "02:00:00:72:1b:b3"
    hostname: ocpz-virt5-bastion
    base_domain: byo.cnv-qe.rhood.us
    subnetmask: 255.255.255.0
    gateway: 192.168.152.1
    nameserver1: 192.168.152.2
    forwarder: 192.168.152.1
    interface: enc1
  access:
    user: firstuser
    pass: "{{ vault_bastion_pass }}"
    root_pass: "{{ vault_bastion_root_pass }}"
  options:
    dns: true
    loadbalancer:
      on_bastion: true
```

`create: false` keeps the existing bastion. Playbook 5 still rewrites its DNS and HAProxy. That rewrite is virt5 only. virt3 and virt4 have their own bastions.

## DNS on this bastion

The live zone is the parent `byo.cnv-qe.rhood.us`, file `/var/named/ocpz-virt5.db`. It is not a child zone named `ocpz-virt5.byo.cnv-qe.rhood.us`. Forwarders are only `192.168.152.1`.

Playbook 5 must leave the zone like this:

* Node names are A records for `.4` through `.9`. API, `api-int`, `apps`, and `*.apps` are A records for `192.168.152.2`.
* No CNAME beside those A records. `named` refuses to start with `CNAME and other data`.
* No NS record for `ocpz-virt5.byo.cnv-qe.rhood.us`. That record hides the node addresses. A full `named` restart is required after removing it. `rndc reload` is not enough.
* No bootstrap A record.
* `check_dns` looks up `ocpz-virt5-bastion.ocpz-virt5.byo.cnv-qe.rhood.us`. The real bastion name is `ocpz-virt5-bastion.byo.cnv-qe.rhood.us`. Both names need an A record for `192.168.152.2`, or the play stops before HAProxy.
* HAProxy has no bootstrap server. Ports `6443` and `22623` list the three control-plane names. Ports `80` and `443` list the three workers.

## Create the cluster

### 1. Stage OpenShift 5.0.3

Publish the s390x client and installer where the bastion can fetch them:

```text
http://192.168.152.1:10000/openshift-v4/s390x/clients/ocp/5.0.3/
```

Confirm both tarballs:

```bash
curl --noproxy '*' -sI http://192.168.152.1:10000/openshift-v4/s390x/clients/ocp/5.0.3/openshift-client-linux.tar.gz
curl --noproxy '*' -sI http://192.168.152.1:10000/openshift-v4/s390x/clients/ocp/5.0.3/openshift-install-linux.tar.gz
```

Both responses must be HTTP 200.

### 2. Build the inventory

```bash
cd /home/firstuser/vishnu/Ansible-OpenShift-Provisioning
ansible-playbook playbooks/0_setup.yaml --vault-password-file /home/firstuser/vishnu/.vault-pass
```

`inventories/default/hosts` must contain `[kvm_host] bwi-z15-l21` at `10.29.105.13` and `[bastion] ocpz-virt5-bastion` at `192.168.152.2`, with no `ProxyCommand` and no `[jumphost]` group. An ignored sudo failure on the controller packages is acceptable. Do not generate a new `ansible-ocpz` key.

### 3. Prepare the bastion

```bash
ansible-playbook playbooks/5_setup_bastion.yaml --vault-password-file /home/firstuser/vishnu/.vault-pass
dig +short @192.168.152.2 api.ocpz-virt5.byo.cnv-qe.rhood.us
dig +short @192.168.152.2 ocpz-virt5-confe-0.ocpz-virt5.byo.cnv-qe.rhood.us
dig +short @192.168.152.2 ocpz-virt5-bootstrap.ocpz-virt5.byo.cnv-qe.rhood.us
```

Continue only when the recap says `failed=0`, the API name is `192.168.152.2`, the control-plane name is `192.168.152.4`, and the bootstrap name is empty. `get_ocp` is skipped because `abi.flag` is true. HAProxy must not contain a bootstrap server. This playbook does not destroy guests.

### 4. Build the agent, without touching guests

```bash
ansible-playbook playbooks/create_abi_cluster.yaml --limit bastion \
  --vault-password-file /home/firstuser/vishnu/.vault-pass
ssh -i ~/.ssh/ansible-ocpz -o IdentitiesOnly=yes firstuser@192.168.152.2 \
  "grep -n -E 'rendezvousIP|enc1|eth0|prefix-length|ip:' /home/firstuser/ocp5-abi/agent-config-backup.yaml"
```

The installed `openshift-install` version in the play output must be 5.0.3 for s390x. Continue only when the grep shows `enc1`, prefix `24`, rendezvous `192.168.152.4`, and addresses `.4` through `.9`. The installer removes `agent-config.yaml` after it reads it. The backup file is the one to check. Do not send `install-config.yaml`. It contains the pull secret.

`Boot ABI Agents` is skipped by `--limit bastion`. That is correct for this step.

### 5. Replace the six guests

This command destroys the six virt5 guests and the three ODF `vdb` volumes, then creates new guests with the same names. virt3, virt4, and ocp419 stay up.

```bash
ansible-playbook playbooks/create_abi_cluster.yaml --vault-password-file /home/firstuser/vishnu/.vault-pass
virsh list --all
```

`virsh list --all` must show the six virt5 guests and `ocpz-virt5-bastion` running, with virt3, virt4, and ocp419 still running. The ignored route task is expected. Do not run this playbook again.

### 6. Wait for the install

```bash
ansible-playbook playbooks/monitor_create_abi_cluster.yaml --vault-password-file /home/firstuser/vishnu/.vault-pass
```

This runs `openshift-install agent wait-for install-complete` for up to 14400 seconds. The retry lines are the wait, not a failure, until the task stops retrying. On this run the installer logged `Install complete!` after about an hour. If the play hits the timeout while the install is still moving, raise `abi.install_timeout` and run only this playbook again.

Then, on the bastion:

```bash
export KUBECONFIG=/home/firstuser/ocp5-abi/auth/kubeconfig
oc get clusterversion
oc get nodes
oc get co
```

Expect version 5.0.3, six `Ready` nodes, and every cluster operator Available. The copy of kubeconfig to `~/.kube/config` can fail on `chown` when Ansible runs as `firstuser`. The file in `auth/kubeconfig` is the one that matters. Do not run the monitor play again once `oc get clusterversion` shows 5.0.3 Available.

### 7. Copy kubeconfig to the LPAR

```bash
ansible-playbook playbooks/download_kubeconfig.yaml --vault-password-file /home/firstuser/vishnu/.vault-pass \
  -e kubeconfig_dest_dir=/home/firstuser/vishnu
```

## Disks the guest replacement removes

`virsh undefine --remove-all-storage` deletes every volume attached to the guest, not only the OS disk.

| Volume | Attached as | What happens |
|---|---|---|
| `ocpz-virt5-confe-0.qcow2`, `ocpz-virt5-conoo-1.qcow2`, `ocpz-virt5-conte-2.qcow2` | `vda` on the control-plane guests | Replaced by new 160 GB disks. |
| `ocpz-virt5-comqy-0.qcow2`, `ocpz-virt5-commu-1.qcow2`, `ocpz-virt5-comkx-2.qcow2` | `vda` on the workers | Replaced by new 120 GB disks. |
| `vdisk-compute-0`, `vdisk-compute-1`, `vdisk-compute-2` | `vdb` on the three workers | 100 GB raw ODF devices. They were still in the pool after the guest replacement, with the old BlueStore labels. The new cluster cannot use that Ceph data. Delete and recreate them as blank raw volumes before creating a StorageCluster. |
| `ocpz-virt5-bootstrap.qcow2` | not attached | Leftover UPI bootstrap disk. This procedure does not remove it. |

## Add the three ODF disks

Run this on the LPAR as `firstuser`. The volumes that were already in the pool are raw, fully allocated, and still have the old BlueStore header (`bluestore block device`). `vol-create-as --format qcow2` therefore fails with "exists already", and attaching them with `--subdriver qcow2` fails with `Image is not in qcow2 format`. Delete those three volumes and create blank raw 100 GiB volumes, then attach them as `vdb`. Do not format the disks. Do not restart the guests. Do not run `create_abi_cluster.yaml`.

On 1 Dec 2026 `/var/lib/libvirt` had 720 GB free and the pool had 851.92 GiB available. `vol-create-as` with `--allocation 0` creates a sparse raw file. Ceph uses real space later.

An internal note for another cluster creates raw files with `qemu-img` under `/home/libvirt/disks`, 300 GB each, and attaches them to `kvm-abi-cluster-compute-*`. Do not use that here. Those names are not virt5, the create and attach filenames in that note do not match, and three 300 GB disks are larger than the old virt5 device set. The old virt5 volumes are the three 100 GB volumes in `ocpz-virt5-vdisk`. That note's `virsh attach-disk` also omits `--live --config`, so the disk would disappear after a guest restart. Its `devicePaths` WWNs are IBM disks from that other LPAR. After these volumes are attached, discover the virt5 paths. They will not be those WWNs.

```bash
df -h /var/lib/libvirt
virsh pool-info ocpz-virt5-vdisk
virsh domblklist ocpz-virt5-comqy-0
virsh domblklist ocpz-virt5-commu-1
virsh domblklist ocpz-virt5-comkx-2
```

Each worker should list only `vda`. Stop if `vdb` is already there.

virt3 and virt4 have volumes with the same names under `/var/lib/libvirt/ocpz-virt3/` and `/var/lib/libvirt/ocpz-virt4/`. The commands below pass `--pool ocpz-virt5-vdisk`, so they only touch `/var/lib/libvirt/ocpz-virt5/vdisk-compute-0`, `vdisk-compute-1`, and `vdisk-compute-2`. Those three files are not attached to any guest.

```bash
virsh vol-delete vdisk-compute-0 --pool ocpz-virt5-vdisk
virsh vol-delete vdisk-compute-1 --pool ocpz-virt5-vdisk
virsh vol-delete vdisk-compute-2 --pool ocpz-virt5-vdisk

virsh vol-create-as ocpz-virt5-vdisk vdisk-compute-0 100G --format raw --allocation 0
virsh vol-create-as ocpz-virt5-vdisk vdisk-compute-1 100G --format raw --allocation 0
virsh vol-create-as ocpz-virt5-vdisk vdisk-compute-2 100G --format raw --allocation 0

virsh attach-disk ocpz-virt5-comqy-0 \
  "$(virsh vol-path vdisk-compute-0 --pool ocpz-virt5-vdisk)" \
  vdb --targetbus virtio --driver qemu --subdriver raw \
  --cache none --io native --live --config

virsh attach-disk ocpz-virt5-commu-1 \
  "$(virsh vol-path vdisk-compute-1 --pool ocpz-virt5-vdisk)" \
  vdb --targetbus virtio --driver qemu --subdriver raw \
  --cache none --io native --live --config

virsh attach-disk ocpz-virt5-comkx-2 \
  "$(virsh vol-path vdisk-compute-2 --pool ocpz-virt5-vdisk)" \
  vdb --targetbus virtio --driver qemu --subdriver raw \
  --cache none --io native --live --config

virsh domblklist ocpz-virt5-comqy-0
virsh domblklist ocpz-virt5-commu-1
virsh domblklist ocpz-virt5-comkx-2
```

Expect `vda` and `vdb` on each worker. Control-plane guests stay on one disk.

## Local storage after the disks are attached

Install **Local Storage** from OperatorHub in the console. Then, from the bastion with `KUBECONFIG=/home/firstuser/ocp5-abi/auth/kubeconfig`, create the discovery object:

```bash
oc apply -f - <<EOF
kind: LocalVolumeDiscovery
apiVersion: local.storage.openshift.io/v1alpha1
metadata:
  name: auto-discover-devices
  namespace: openshift-local-storage
spec:
  nodeSelector:
    nodeSelectorTerms:
      - matchExpressions:
          - key: node-role.kubernetes.io/worker
            operator: Exists
EOF
oc get localvolumediscoveryresult -n openshift-local-storage
```

Describe each worker result. Use the device whose type is `disk`, state is `Available`, and size is about 100 GiB. That is the new `vdb`. Do not use the OS disk or its partitions. The `LocalVolume` name stays `local-block-ocs`, which is the name this cluster used before. Fill `devicePaths` from that describe output. Do not copy WWNs from another write-up. If every worker shows the same available path `/dev/vdb`, this is the object:

```bash
oc apply -f - <<EOF
kind: LocalVolume
apiVersion: local.storage.openshift.io/v1
metadata:
  name: local-block-ocs
  namespace: openshift-local-storage
spec:
  nodeSelector:
    nodeSelectorTerms:
      - matchExpressions:
          - key: node-role.kubernetes.io/worker
            operator: Exists
  storageClassDevices:
    - storageClassName: local-block-ocs
      volumeMode: Block
      devicePaths:
        - /dev/vdb
EOF
```

Create this only after discovery shows `/dev/vdb` Available on all three workers.

On 1 Dec 2026 the console install did this itself. Local Storage `5.0.0-202611250233` and OpenShift Data Foundation `5.0.0-rhodf` are Succeeded. `StorageCluster` `ocs-storagecluster` is Ready, Ceph is `HEALTH_OK`, and the device set is 3 volumes, replica 1, on storage class `odf-lvs`. The manual `LocalVolume` `local-block-ocs` was not created. Do not apply it on top of that install.
