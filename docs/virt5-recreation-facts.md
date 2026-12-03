# virt5 recreation facts

The rebuild procedure for OpenShift 5.0 with the Agent-Based Installer is
[virt5 OCP 5.0 ABI procedure](virt5-ocp5-abi-procedure.md).

Collected read-only from `firstuser@10.29.105.13` on 30 Nov 2026. Nothing on the LPAR or the cluster was changed.

The running cluster is a **UPI** install (`abi.flag: False` in the saved inventory), not an ABI install. It has a bootstrap DNS name, a bootstrap DHCP reservation, and a leftover bootstrap disk. The bootstrap VM is not defined. An ABI recreation of the same cluster uses the same addresses and sizes below, with `abi.flag: True` and no bootstrap guest.

Passwords, the pull secret, kubeconfig, and SSH private keys were **not** copied into this file. They are already on the LPAR in the inventory and kubeconfig paths listed at the end.

## LPAR (KVM host)

| Item | Value |
|---|---|
| Hostname | `bwi-z15-l21` |
| SSH | `firstuser@10.29.105.13` (user is in the `wheel`, `kvm`, and `libvirt` groups) |
| OS | RHEL 9.5 (Plow), kernel `5.14.0-503.11.1.el9_5.s390x`, arch s390x |
| Machine | IBM z15, type 8561, hypervisor PR/SM |
| CPUs | 44 online |
| Memory | 491 GiB total, about 19 GiB available while virt3, virt4, virt5, and ocp419 are all running |
| External NIC | `bond0` (`enc600` + `enc900`, active-backup), `10.29.105.13/24`, default gateway `10.29.105.254` |
| Host DNS | `127.0.0.1` |
| Guest disk pool | libvirt pool `ocpz-virt5-vdisk`, path `/var/lib/libvirt/ocpz-virt5` |
| Pool filesystem | `/var/lib/libvirt` is 3.5 TB, **99% full, about 40 GB free** |

`env.z.lpar1.create` is `False`. This LPAR already exists; playbooks 1 and 2 are not part of a recreation.

The same LPAR also runs **ocpz-virt3**, **ocpz-virt4**, **ocp419**, and `test-console-virsh`. A recreation has to limit itself to virt5 guests, the `ocpznet5` network, and the `ocpz-virt5-vdisk` pool.

The host_vars file on the LPAR says subnet mask `255.255.0.0`, gateway `10.29.105.255`, and nameserver `10.11.5.19`. The running interface is `/24` via `10.29.105.254`. Those host_vars fields are unused while `create` is false. `device1: bond0` and `storage.pool_path: /var/lib/libvirt` match the host. The role creates the pool directory as `<pool_path>/<metadata_name>`, which is `/var/lib/libvirt/ocpz-virt5`.

There is not enough free RAM or free disk to build a second copy of virt5 while the current guests are still running.

## Network

Libvirt network `ocpznet5` is NAT, bridge address `192.168.152.1/24`, gateway `192.168.152.1`. DHCP range `192.168.152.128`–`192.168.152.254`, plus the static host reservations in the table below. `ip_forward` is 1.

| Inventory field | Value |
|---|---|
| `env.network_mode` | `NAT` |
| `env.vnet_name` | `ocpznet5` |
| `env.use_dhcp` | `True` |
| `env.use_ipv6` | `False` |
| `env.z.ip_forward` | `1` |
| `install_config.machine_network` | `192.168.152.0/24` |
| `env.cluster.networking.subnetmask` | `255.255.255.0` |
| `env.cluster.networking.gateway` | `192.168.152.1` |
| `env.cluster.networking.nameserver1` | `192.168.152.2` (the bastion) |
| `env.cluster.networking.forwarder` | `192.168.152.1` |
| `env.cluster.networking.interface` | `enc1` |
| Jumphost | name `bwi-z15-l21`, IP `10.29.105.13`, user `firstuser`, public key `/home/firstuser/id_rsa.pub` |

Inside every virt5 guest the cluster NIC is `enc1`, not `eth0`. The ABI `agent-config` template in this repo writes `eth0` for KVM. A recreation that keeps this network has to use `enc1` in both the kernel `ip=` argument and the agent config.

`ocpz-virt5-confe-0` also has a second NIC on the libvirt `default` network, MAC `52:54:00:f1:5f:bb`, address `192.168.122.212/24`. That NIC is not in the inventory. The node playbooks will not recreate it.

## Cluster identity

| Item | Value |
|---|---|
| `metadata_name` | `ocpz-virt5` |
| `base_domain` | `byo.cnv-qe.rhood.us` |
| API | `https://api.ocpz-virt5.byo.cnv-qe.rhood.us:6443` → `192.168.152.2` |
| Apps | `*.apps.ocpz-virt5.byo.cnv-qe.rhood.us` → `192.168.152.2` |
| Node FQDN | `<vm-name>.ocpz-virt5.byo.cnv-qe.rhood.us` |
| Version | OpenShift **4.20.18**, channel `stable-4.20`, installed 14 Apr 2026 |
| Kubernetes | v1.33.9 |
| Nodes | 6 Ready (3 control plane, 3 worker), age 229 days at collection time |
| CNI | OVNKubernetes, cluster network `10.128.0.0/14` host prefix 23, service network `172.30.0.0/16` |
| FIPS | `install_config.fips: False`. No cluster proxy is set. |
| Platform | `None` (UPI) |
| Cluster ID | `27fb5f93-5ce7-4fb2-ba25-ed47a600b965` |
| RHCOS on the nodes | 9.6.20260401-0, kernel `5.14.0-570.104.1.el9_6.s390x` |
| Installer URL in inventory | `http://192.168.152.1:10000/openshift-v4/multi/clients/ocp/latest-4.20/s390x/` |
| RHCOS pin in inventory | 4.20.11 (`rhcos-4.20.11-s390x-live-kernel.s390x`, initramfs, and rootfs) |
| `rhcos_os_variant` | `rhel9.7` |

`latest-4.20` is a moving directory on the file server. The cluster that is up is 4.20.18. Pin `ocp_download_url` to the 4.20.18 s390x client directory if the recreation must match this cluster rather than whatever `latest-4.20` points at on the day of the run.

## File server

The file server is this LPAR, reached on the NAT bridge.

| Item | Value |
|---|---|
| `env.file_server.ip` | `192.168.152.1` |
| `env.file_server.port` | `10000` |
| `env.file_server.user` | `firstuser` |
| `env.file_server.protocol` | `http` |
| `env.file_server.iso_mount_dir` | `bastioniso/rhel` |
| `env.file_server.iso_os_variant` | `rhel9` |
| `env.file_server.cfgs_dir` | `cfgs` |
| ISO mount | `/var/www/html/bastioniso/rhel` on `/dev/loop0` |
| Kickstart URL | `http://192.168.152.1:10000/bastioniso/rhel` (HTTP 200) |
| Client URL | `http://192.168.152.1:10000/openshift-v4/multi/clients/ocp/latest-4.20/s390x/` (HTTP 200) |

`192.168.152.1` is an address on the `ocpznet5` bridge. From outside the LPAR, SSH to the host is `10.29.105.13`. Apache is also listening on port 80.

## Bastion

| Item | Value |
|---|---|
| VM name | `ocpz-virt5-bastion` |
| Hostname | `ocpz-virt5-bastion` |
| FQDN | `ocpz-virt5-bastion.byo.cnv-qe.rhood.us` |
| IP / MAC | `192.168.152.2` / `02:00:00:72:1b:b3` |
| vCPU / RAM / disk | 4 / 4096 MB / 50 GiB (`ocpz-virt5-bastion.qcow2`, 6.4 GiB allocated) |
| NIC | virtio on `ocpznet5`, guest interface `enc1` |
| OS | RHEL 9.3, kernel `5.14.0-362.8.1.el9_3.s390x` |
| User | `firstuser` (`root_access: false` in the inventory) |
| DNS | on the bastion (`options.dns: true`). Zone `byo.cnv-qe.rhood.us`, NS is the bastion. Forwarder in inventory: `192.168.152.1` |
| Load balancer | on the bastion. Ports 22, 53, 80, 443, 6443, 8080, and 22623 answered on `192.168.152.2` |
| Autostart | enabled |

DNS was read with a zone transfer from `192.168.152.2`. `api`, `api-int`, `apps`, and `*.apps` are CNAMEs to the bastion. Each node has an A record. Reverse zone `152.168.192.in-addr.arpa` has PTRs for `.2` through `.9`.

The saved inventory is the pre-v2 shape (`env.bastion` inside `all.yaml`, no `schema_version`, no `bastion_nodes`). This repository expects schema v2: a `host_vars/ocpz-virt5-bastion.yaml` with `bastion.type: kvm`, `bastion.hypervisor_host: bwi-z15-l21`, and `bastion_nodes: [ocpz-virt5-bastion]`. Because the bastion user is `firstuser`, set `ocpinst_dir` to an absolute path such as `/home/firstuser/ocpinst`.

## OpenShift nodes

Control plane: 4 vCPU, 16384 MB, 160 GiB disk, `vcpu_model_option: "--cpu host"`.

| Role | VM name / hostname | IP | MAC |
|---|---|---|---|
| control | `ocpz-virt5-confe-0` | `192.168.152.4` | `02:00:00:2b:91:d6` |
| control | `ocpz-virt5-conoo-1` | `192.168.152.5` | `02:00:00:25:37:b0` |
| control | `ocpz-virt5-conte-2` | `192.168.152.6` | `02:00:00:ed:69:a2` |

Workers: 16 vCPU, 32768 MB, 120 GiB OS disk.

| Role | VM name / hostname | IP | MAC |
|---|---|---|---|
| worker | `ocpz-virt5-comqy-0` | `192.168.152.7` | `02:00:00:07:70:65` |
| worker | `ocpz-virt5-commu-1` | `192.168.152.8` | `02:00:00:82:26:fd` |
| worker | `ocpz-virt5-comkx-2` | `192.168.152.9` | `02:00:00:48:fe:6c` |

Each worker also has a second disk, `vdb`, 100 GiB, volumes `vdisk-compute-0`, `vdisk-compute-1`, and `vdisk-compute-2` in the same pool. Those volumes are not in `all.yaml`. The stock node roles create only `vda`.

Guest NIC on the cluster network is `enc1` on `ocpznet5`. All six VMs are set to autostart. All six nodes were `Ready`.

## Bootstrap leftover (UPI only)

| Item | Value |
|---|---|
| VM | not defined |
| Disk still in the pool | `ocpz-virt5-bootstrap.qcow2`, capacity 120 GiB, 9.6 GiB allocated |
| DNS | `ocpz-virt5-bootstrap.ocpz-virt5.byo.cnv-qe.rhood.us` → `192.168.152.3` |
| DHCP reservation | MAC `02:00:00:db:87:53` → `192.168.152.3` |
| HAProxy | bootstrap is still a `backup` server on 6443 and 22623 in `/opt/ocp-clusters/ocpz-virt5/haproxy/99-openshift-ocpz-virt5.cfg` |

Inventory values, if you keep the UPI bootstrap section: disk 120, RAM 16384, vCPU 4, hostname `ocpz-virt5-bootstrap`.

For an ABI recreation, omit the bootstrap guest. The ABI guide is [Create an ABI OpenShift cluster on KVM (LPAR)](create-abi-kvm-cluster-on-lpar.md). Two values in that guide do **not** match this cluster and must follow this file instead: `env.network_mode` is `NAT` (not macvtap), and the guest interface is `enc1` (not `eth0`).

## Subscription identity

`env.redhat.username` in the on-LPAR inventory is `moahmed2@redhat.com`. `manage_subscription` is `True`. The password and the pull secret stay in that file; copy them into `secrets.yaml` and encrypt it. Do not commit them.

## Where the source files are

On `bwi-z15-l21`, all under paths that were only read:

* Inventory used for the install: `/opt/ocp-clusters/ocpz-virt5/install/Ansible-Openshift-Provisioning/inventories/default/group_vars/all.yaml`
* KVM host vars: `.../host_vars/bwi-z15-l21.yaml`
* A second copy of the inventory (same host vars; `all.yaml` differs only by `path_to_key_pair` and `hosts_with_host_vars` on the install copy): `/opt/ocp-clusters/ocpz-virt5/AUTOMATIONS/Ansible-Openshift-Provisioning/inventories/default/`
* Bastion kickstart: `/home/firstuser/cfgs/ocpz-virt5-bastion/bastion-ks.cfg`
* Libvirt network definition: `/opt/ocp-clusters/ocpz-virt5/network.xml`
* Kubeconfig used to read cluster version and nodes: `/home/firstuser/laxmi/virt5_kubeconfig` (another copy is `/home/firstuser/harshi/kubeconfig-virt5`)

`path_to_key_pair` in the install inventory is `/root/.ssh/ansible-ocpz.pub`. The account `firstuser` has its own key at `~/.ssh/ansible-ocpz`.
