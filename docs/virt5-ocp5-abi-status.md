# virt5 OpenShift 5.0 ABI: what is done and what is left

Status as of 1 Dec 2026. Related pages:

* [Recreation facts](virt5-recreation-facts.md)
* [Install procedure](virt5-ocp5-abi-procedure.md)
* [General procedure and patches](abi-kvm-lpar-procedure-and-patches.md)

The working copy and inventory are on the LPAR. `0_setup.yaml`, `5_setup_bastion.yaml`, the full `create_abi_cluster.yaml`, and `monitor_create_abi_cluster.yaml` have been run. The cluster is OpenShift 5.0.3. All six nodes are Ready. Kubeconfig still needs to be copied to the LPAR.

## OpenShift Data Foundation

The 4.20 cluster, checked read-only with `oc` and `/home/firstuser/laxmi/virt5_kubeconfig`, had this layout. That Ceph data was removed when the blank virt5 disks were created on 1 Dec 2026. The 5.0 install is in section 5 below. The NMState operator is in section 6. The `nmstate` package on the bastion is only the RHEL tool.

| Item | Value |
|---|---|
| Operator | `odf-operator.v4.20.23-rhodf` in `openshift-storage`, Succeeded |
| StorageCluster | `ocs-storagecluster`, phase Ready, version 4.20.23, created 20 Apr 2026 |
| Ceph | `ocs-storagecluster-cephcluster`, Ready, `HEALTH_OK`, 3 mons, data dir `/var/lib/rook` |
| Local Storage | `local-storage-operator.v4.20.0-202611041431`, `LocalVolume` `local-block-ocs` |
| Devices | `/dev/vdb` on each worker, 100 GiB, storage class `local-block-ocs` |
| Device set | `ocs-deviceset`, count 3, 100Gi, replica 1 |

| Worker | Libvirt volume | PV | Path |
|---|---|---|---|
| `ocpz-virt5-comqy-0` | `vdisk-compute-0` | `local-pv-d220b4` | `/mnt/local-storage/local-block-ocs/vdb` |
| `ocpz-virt5-commu-1` | `vdisk-compute-1` | `local-pv-f580e19` | `/mnt/local-storage/local-block-ocs/vdb` |
| `ocpz-virt5-comkx-2` | `vdisk-compute-2` | `local-pv-d8d32519` | `/mnt/local-storage/local-block-ocs/vdb` |

Storage classes from this cluster: `ocs-storagecluster-ceph-rbd` (default is `ocs-storagecluster-ceph-rbd-virtualization`), `ocs-storagecluster-ceph-rbd-wffc`, `ocs-storagecluster-cephfs`, `ocs-storagecluster-ceph-rgw`, and `local-block-ocs`. OpenShift Virtualization `kubevirt-hyperconverged-operator.v4.20.21` has 70 Gi RBD PVCs in `openshift-cnv` for the hostpath pools on the three workers.

The ABI playbooks do not install ODF and do not add `vdb`. `virsh undefine --remove-all-storage` deletes `vdb` with the worker. The Ceph data on those three disks does not survive the reinstall.

That loss is accepted. OpenShift Data Foundation 5.0.0, the Kubernetes NMState operator, and OpenShift Virtualization were installed from the console on 1 Dec 2026. The NMState operand is not created yet. The Virtualization install is rolling the worker MachineConfig pool, and Ceph is `HEALTH_WARN` while a worker is cordoned. The `nmstate` package on the bastion is only the RHEL tool.

## Done

1. Read the repository's ABI and KVM flow. Wrote [Create an ABI OpenShift cluster on KVM (LPAR)](create-abi-kvm-cluster-on-lpar.md).
2. Read virt5 from `firstuser@10.29.105.13` without changing the LPAR or the cluster. Wrote [virt5 recreation facts](virt5-recreation-facts.md). The running cluster is OpenShift 4.20.18 UPI: 3 control-plane guests, 3 workers, bastion `192.168.152.2`, NAT network `ocpznet5`.
3. Wrote [virt5 OCP 5.0 ABI procedure](virt5-ocp5-abi-procedure.md). Same names, IPs, and MACs. The six guest OS disks are replaced. The bastion VM stays.
4. `playbooks/create_abi_cluster.yaml` and `playbooks/destroy_abi_cluster.yaml` load the bastion host_vars before they use `env.bastion`. The agent config takes the KVM NIC from `env.cluster.networking.interface`. An empty jumphost is allowed, and playbook 5 does not add `ProxyJump` unless a jumphost IP is set. GitHub `main` does not have these changes. They are in the LPAR working copy and are not committed.
5. On the LPAR, downloaded OpenShift 5.0.3 s390x into `/home/firstuser/vishnu/ocp-5.0.3`. `sha256sum -c` was OK. `release.txt` says `Name: 5.0.3`, `OS/Arch: linux/s390x`.
6. Published those files to `/var/www/html/openshift-v4/s390x/clients/ocp/5.0.3/`. Direct requests to `http://192.168.152.1:10000/openshift-v4/s390x/clients/ocp/5.0.3/` return HTTP 200 for `openshift-client-linux.tar.gz` and `openshift-install-linux.tar.gz`. A 503 from that URL means `http_proxy` is still pointed at Squid. Bypass it with `curl --noproxy '*'`.
7. Copied this workspace to `/home/firstuser/vishnu/Ansible-OpenShift-Provisioning`. Wrote `group_vars/all.yaml`, `host_vars/bwi-z15-l21.yaml`, and `host_vars/ocpz-virt5-bastion.yaml` (`bastion.create: false`). Encrypted `group_vars/secrets.yaml` from the existing virt5 inventory at `/opt/ocp-clusters/ocpz-virt5/install/Ansible-Openshift-Provisioning/inventories/default/group_vars/all.yaml`. The vault password file is `/home/firstuser/vishnu/.vault-pass` (mode 600). `regenerate_private_key` is `never`, so the existing `~/.ssh/ansible-ocpz` key is kept. Syntax-check passed for `0_setup.yaml`, `5_setup_bastion.yaml`, `create_abi_cluster.yaml`, and `monitor_create_abi_cluster.yaml`.
8. Ran `0_setup.yaml` on 30 Nov 2026. The first run failed in `set_inventory` because `select('length')` is not a Jinja test on Ansible 2.15.13. `length` is a filter (`| length`) in current Jinja2 as well. The task was changed to test each jumphost field with `| length`, and the second run skipped that task because every jumphost field is empty. Recap: `ok=44`, `changed=11`, `failed=0`, `skipped=22`, `ignored=1`. It wrote `inventories/default/hosts`:

    ```text
    [localhost]
    127.0.0.1

    [file_server]
    192.168.152.1

    [kvm_host]
    bwi-z15-l21 ansible_host=10.29.105.13

    [bastion]
    ocpz-virt5-bastion ansible_host=192.168.152.2 ansible_user=firstuser
    ```

    There is no `ProxyCommand` and no `[jumphost]` group. The play kept `/home/firstuser/.ssh/ansible-ocpz` and added that public key for `firstuser` at `192.168.152.1`. Galaxy collections `ibm.ibm_zhmc`, `community.general`, `community.crypto`, `ansible.posix`, and `community.libvirt` were upgraded. The package task for `openssh`, `expect`, and `sshuttle` was ignored: sudo rejected `vault_ctl_host_sudo_pass`. Those three packages are already installed, and `firstuser` is in the `libvirt` group, so that failure does not block playbook 5.
9. Started `5_setup_bastion.yaml`. The jumphost plays were skipped. The Ansible public key was added for `firstuser` on the bastion `192.168.152.2`. Bastion packages were updated, the bastion was already registered with Red Hat, and its `resolv.conf` was rewritten. The play then failed in `ssh_ocp_key_gen` because `env.ocp_ssh_key_comment` was missing. Recap: localhost `failed=0`; `ocpz-virt5-bastion` `ok=12`, `changed=4`, `failed=1`. DNS was not rewritten. `dig` still returned API `192.168.152.2`, `ocpz-virt5-confe-0` `192.168.152.4`, and bootstrap `192.168.152.3`. `ocp_ssh_key_comment: OpenShift key` was added to `all.yaml`, matching the old inventory.
10. Re-ran `5_setup_bastion.yaml`. `ssh_ocp_key_gen` kept the existing bastion key. The play then failed while templating `named.conf` because `env.bastion.networking.nameserver2` is not set. The old inventory does not have it, and the live `named.conf` forwards only to `192.168.152.1`. Recap: `ocpz-virt5-bastion` `ok=24`, `changed=6`, `failed=1`. `dig` was unchanged, so the zone file was not replaced. The template now omits `nameserver2` when it is empty, and the master zone stays `byo.cnv-qe.rhood.us`, which is the zone name already in the live `named.conf`. The zone file remains `/var/named/ocpz-virt5.db`.
11. Re-ran `5_setup_bastion.yaml` again. `named.conf` was written and the zone file was updated, then `named` failed to start. Recap: `ocpz-virt5-bastion` `ok=39`, `changed=17`, `failed=1`. The zone had both the old CNAME records and the new A records, plus a child NS record that hid the node names, and the bootstrap A record was still present. Those were removed and `named` was restarted. DNS now answers API `192.168.152.2`, `ocpz-virt5-confe-0` `192.168.152.4`, `ocpz-virt5-comqy-0` `192.168.152.7`, and `apps` `192.168.152.2`. The bootstrap name returns nothing. HAProxy was not reached, so it still has the old bootstrap backup servers. Port 8080 is listening. The 5.0.3 client and installer still return HTTP 200. virt5, virt3, virt4, and ocp419 guests were still running.
12. Re-ran `5_setup_bastion.yaml`. `named` restarted cleanly. Recap: `ocpz-virt5-bastion` `ok=43`, `changed=18`, `failed=1`. `check_dns` looked up `ocpz-virt5-bastion.ocpz-virt5.byo.cnv-qe.rhood.us` and got no answer. The zone already had `ocpz-virt5-bastion.byo.cnv-qe.rhood.us`. An A record for the name the check uses was added, and `named` was restarted. That name, the real bastion name, the API, `ocpz-virt5-confe-0`, and `test.apps` all return `192.168.152.2` or `192.168.152.4`. The bootstrap name returns nothing. HAProxy still has not run.
13. Re-ran `5_setup_bastion.yaml` on 30 Nov 2026. Recap: `127.0.0.1` `ok=11` `changed=4` `failed=0`; `bwi-z15-l21` skipped; `ocpz-virt5-bastion` `ok=65` `changed=26` `failed=0` `skipped=108`. `check_dns` passed for the bastion, API, apps, `api-int`, the three control-plane names, and the three workers. External lookups of `www.google.com`, `www.ibm.com`, and `www.redhat.com` succeeded. `get_ocp` was skipped because `abi.flag` is true. HAProxy was rewritten and restarted. `/etc/haproxy/haproxy.cfg` has no bootstrap server. API and machine-config backends are the three control-plane names on `6443` and `22623`. Ports `80` and `443` are the three workers. `haproxy`, `named`, and `httpd` are active. `8080`, `6443`, and `22623` are listening. `dig` from the LPAR: API `192.168.152.2`, `ocpz-virt5-confe-0` `192.168.152.4`, bootstrap empty. Collection warnings for Ansible 2.15.13 and the unmatched `jumphost` pattern are expected.
14. Ran `create_abi_cluster.yaml --limit bastion`. Recap: `ocpz-virt5-bastion` `ok=9`, `changed=1`, `failed=1`, `skipped=24`. The 5.0.3 installer tarball downloaded from `http://192.168.152.1:10000/openshift-v4/s390x/clients/ocp/5.0.3/`. Extract into `/usr/local/bin` failed: the play runs as `firstuser`, and that directory is owned by root (`Permission denied` on `openshift-install` and `README.md`). `agent-config.yaml` was not written. Guests were not touched. The installer and client extract, the copy into `/usr/sbin`, and the `nmstate` install now use `become`. Agent and install config files stay owned by the bastion user so `openshift-install` can rewrite them. Publishing the boot files into `/var/www/html` uses `become`, then `restorecon`. The bastion still has the old `/usr/sbin/openshift-install` from April 2026; the next run replaces it.
15. Re-ran `create_abi_cluster.yaml --limit bastion`. Recap: `ocpz-virt5-bastion` `ok=23`, `changed=9`, `failed=1`, `skipped=26`. `openshift-install` is 5.0.3, s390x, release `sha256:6ad6f16993d97a26626595453d169375c8269ca6b112da808f7a91f9141b294c`. `agent-config.yaml` has `enc1`, prefix `24`, rendezvous `192.168.152.4`, and addresses `.4` through `.9`. `openshift-install agent create pxe-files` failed: `install-config.yaml` line 28 is invalid YAML. The pull secret is a mapping, and the template wrapped its single-quoted text in another single-quoted string. The template now writes `sshKey` and `pullSecret` with `to_json`, and writes `fips` as `true` or `false`. Guests were not touched. PXE files were not published.
16. Re-ran `create_abi_cluster.yaml --limit bastion`. Recap: `ocpz-virt5-bastion` `ok=25`, `changed=8`, `failed=1`, `skipped=30`. `openshift-install agent create pxe-files` succeeded. The published images are `agent.s390x-vmlinuz` (11076069 bytes), `agent.s390x-initrd.img` (77576100 bytes), and `agent.s390x-rootfs.img` (594193920 bytes). The copy into `/var/www/html` set that directory to mode `0644`, so it could not be entered. The following stat of `agent.s390x-vmlinuz` failed with `Permission denied`. `agent-config.yaml` is removed once the installer has read it. `agent-config-backup.yaml` still has `enc1`, prefix `24`, rendezvous `192.168.152.4`, and addresses `.4` through `.9`. Guests were not touched. The role now sets `/var/www/html` back to `0755` and the `agent.s390x-*` files to `0644` after the copy.
17. Re-ran `create_abi_cluster.yaml --limit bastion` on 30 Nov 2026. Recap: `ocpz-virt5-bastion` `ok=38`, `changed=12`, `failed=0`, `skipped=46`. `Boot ABI Agents` was skipped because of `--limit bastion`, so no guest was changed. `agent-config-backup.yaml` has `enc1`, prefix `24`, rendezvous `192.168.152.4`, and addresses `.4` through `.9`. `agent.s390x-kernel.img` and `agent.s390x-rootfs.img` on port 8080 return HTTP 200. z/VM, LPAR boot, and tessia tasks were skipped.
18. Ran the full `create_abi_cluster.yaml` on 30 Nov 2026. Recap: `bwi-z15-l21` `ok=9`, `changed=3`, `failed=0`, `skipped=3`, `ignored=1`; `ocpz-virt5-bastion` `ok=38`, `changed=11`, `failed=0`, `skipped=46`. The ignored task is `ip route add 192.168.152.2 via 192.168.152.1`: `RTNETLINK answers: Operation not permitted`. The LPAR already owns `192.168.152.0/24`, so that route is not required. The three control-plane and three compute guests were destroyed and created again. `virsh list --all` shows `ocpz-virt5-confe-0`, `ocpz-virt5-conoo-1`, `ocpz-virt5-conte-2`, `ocpz-virt5-comqy-0`, `ocpz-virt5-commu-1`, and `ocpz-virt5-comkx-2` running, plus `ocpz-virt5-bastion`. virt3, virt4, ocp419, and `test-console-virsh` are still running. z/VM and LPAR boot tasks were skipped.
19. Ran `monitor_create_abi_cluster.yaml` on 30 Nov 2026. The installer logged `Install complete!` at 05:48. Recap: `ocpz-virt5-bastion` `ok=3`, `changed=2`, `failed=1`, `skipped=2`. `oc get clusterversion` reports 5.0.3 Available. All six nodes are Ready on `v1.36.6`. Every cluster operator is Available and not degraded. The play then failed copying kubeconfig to `~/.kube/config` because `chown` is not permitted for `firstuser`. The file is already there, owned by `firstuser`. The copy task no longer sets owner or group. Do not run `create_abi_cluster.yaml` again.
20. Rewrote [virt5 OCP 5.0 ABI procedure](virt5-ocp5-abi-procedure.md) as the creation guide for this cluster. The guide lists the playbook, role, DNS, and doc changes that are in the working copy and not on GitHub `main`. It stays out of `mkdocs.yaml`.

`ocp_download_url` for the inventory:

```text
http://192.168.152.1:10000/openshift-v4/s390x/clients/ocp/5.0.3/
```

## Still to do

Run as `firstuser` on `bwi-z15-l21`. Keep `no_proxy` set for `192.168.152.0/24` and `10.29.105.13`.

Skip playbooks 1, 2, 3, and 4, and skip `master_playbook_for_abi.yaml`. `0_setup.yaml` is already done.

### 1. Bastion DNS and HAProxy

Done on 30 Nov 2026. Recap `failed=0`. API is `192.168.152.2`, `ocpz-virt5-confe-0` is `192.168.152.4`, and the bootstrap name is empty. HAProxy has no bootstrap server.

### 2. Build the agent, then replace the guests

Done on 30 Nov 2026. Recap `failed=0`, `ignored=1` on the KVM host. The ignored task is the host route to the bastion. The six new virt5 guests are running. virt3, virt4, and ocp419 stayed up. Do not run `create_abi_cluster.yaml` again. That playbook deletes the new guests.

### 3. Wait, then copy kubeconfig

The install is complete. Cluster version is 5.0.3. All six nodes are Ready. The monitor play failed only on `chown` of `~/.kube/config`; that file is already present on the bastion. Do not run the monitor play again.

On the bastion, `KUBECONFIG=/home/firstuser/ocp5-abi/auth/kubeconfig`. Copy it to the LPAR:

```bash
ansible-playbook playbooks/download_kubeconfig.yaml --vault-password-file /home/firstuser/vishnu/.vault-pass \
  -e kubeconfig_dest_dir=/home/firstuser/vishnu
```

OpenShift Virtualization and OpenShift Data Foundation are a later install, after the six nodes are Ready. This cutover does not install them and does not keep the existing Ceph disks.

### 4. Add the three 100 GB worker disks

Checked on 1 Dec 2026. `/var/lib/libvirt` has 720 GB free (3.5 TB, 80% used). Pool `ocpz-virt5-vdisk` is running and has 851.92 GiB available. Each worker lists only `vda`.

`vdisk-compute-0`, `vdisk-compute-1`, and `vdisk-compute-2` were still in the pool: raw, 100 GiB, fully allocated, owned by root, dated 30 Nov 2026 05:10. The first bytes are `bluestore block device`, so these are the old OSD disks. Creating them again failed with "exists already". Attaching them with `--subdriver qcow2` failed with `Image is not in qcow2 format`. Nothing was attached. The new cluster cannot use that Ceph data.

Checked every guest on 1 Dec 2026 before the delete. The virt5 files were not attached to any domain. virt3 and virt4 have volumes with the same names, at `/var/lib/libvirt/ocpz-virt3/` and `/var/lib/libvirt/ocpz-virt4/`, on their own workers. ocp419 and `test-console-virsh` do not use these names. The delete used `--pool ocpz-virt5-vdisk` only. virt3 `ocpz-virt3-comnb-0` and virt4 `ocpz-virt4-comtl-0` still have their own `vdb` after the virt5 change.

Done on 1 Dec 2026. The old volumes were deleted, blank 100 GiB raw volumes were created, and each attach reported `Disk attached successfully`.

| Worker | `vdb` |
|---|---|
| `ocpz-virt5-comqy-0` | `/var/lib/libvirt/ocpz-virt5/vdisk-compute-0` |
| `ocpz-virt5-commu-1` | `/var/lib/libvirt/ocpz-virt5/vdisk-compute-1` |
| `ocpz-virt5-comkx-2` | `/var/lib/libvirt/ocpz-virt5/vdisk-compute-2` |

An internal note for another cluster uses raw 300 GB files, guest names `kvm-abi-cluster-compute-*`, and IBM WWN device paths. That note is not the virt5 layout. Do not reuse that note's WWNs.

### 5. Install Local Storage, then OpenShift Data Foundation

Done on 1 Dec 2026 from the console. Checked from the bastion with `KUBECONFIG=/home/firstuser/ocp5-abi/auth/kubeconfig`.

| Item | Value |
|---|---|
| Local Storage | `local-storage-operator.v5.0.0-202611250233`, Succeeded. `LocalVolumeDiscovery` `auto-discover-devices` has a result on each worker. |
| ODF | `odf-operator.v5.0.0-rhodf` and the 5.0.0-rhodf CSVs in `openshift-storage`, Succeeded. Channel `stable-5.0`. |
| StorageCluster | `ocs-storagecluster`, phase Ready, version 5.0.0, created 1 Dec 2026 06:43 UTC. Available, not degraded, not progressing. |
| Ceph | `ocs-storagecluster-cephcluster`, Ready, `HEALTH_OK`, 3 mons, data dir `/var/lib/rook`. OSDs 0, 1, and 2 are Running. |
| Device set | count 3, replica 1, storage class `odf-lvs`. Three 100Gi PVs are Bound: `local-pv-12ea445e`, `local-pv-75b115e`, `local-pv-b5819531`. |
| Default storage class | `ocs-storagecluster-ceph-rbd`. Also `ocs-storagecluster-cephfs`, `ocs-storagecluster-ceph-rgw`, `odf-lvs`, and `openshift-storage.noobaa.io`. |

The console created storage class `odf-lvs`. `LocalVolume` `local-block-ocs` was not created. `noobaa-core-1` was `1/2` Running when checked, about 5 minutes old, while `noobaa-core-0` was `2/2`. No other storage pod was failing. OpenShift Virtualization is not installed. Do not run `create_abi_cluster.yaml`.

### 6. Kubernetes NMState operator

Installed from the console on 1 Dec 2026. Checked from the bastion.

| Item | Value |
|---|---|
| Subscription | `kubernetes-nmstate-operator` in `openshift-nmstate`, channel `stable`, state `AtLatestKnown` |
| CSV | `kubernetes-nmstate-operator.5.0.0-202611250233`, Succeeded |
| Operator pod | `nmstate-operator-78c7c8ff8d-m2c64`, `1/1` Running, on `ocpz-virt5-confe-0` |

OLM copied that CSV into every namespace because the operator supports `AllNamespaces`. There is one subscription. No `NMState` custom resource exists, and there is no `nmstate-handler` daemonset. The node handlers are not running yet. Create an `NMState` instance named `nmstate` to start them.

### 7. OpenShift Virtualization and the ODF warning

OpenShift Virtualization `kubevirt-hyperconverged-operator.v5.0.0` was installed from the console. Its CSV was `Failed` with `InstallCheckFailed` / `install timeout` while worker pods could not be scheduled. `HyperConverged` `kubevirt-hyperconverged` exists in `openshift-cnv`.

The install added MachineConfig `99-openshift-machineconfig-worker-psi-karg` at 07:12 UTC. The worker pool is `Updating` to `rendered-worker-82361332478f4659d85a8416e63d7e55`. At the first check, 1 of 3 workers was updated. `ocpz-virt5-comkx-2` had rebooted at 07:15 UTC and was `Ready` again, with OSD 0 and mon b Running. `ocpz-virt5-commu-1` was `Ready,SchedulingDisabled`, and OSD 2 was terminating. Ceph was `HEALTH_WARN`. `StorageCluster` phase was `Progressing`. Replica 1 means the data on the cordoned worker is unavailable until that OSD is back. Leave the cordon in place and let the Machine Config Operator finish the worker rollout.

Checked again at about 07:32 UTC. The rollout was still moving: worker pool `UPDATING=True`, `DEGRADED=False`, 2 of 3 updated. OSD 2 on `ocpz-virt5-commu-1` was `Init:CrashLoopBackOff` with `No valid bdev label found`.

Checked again at about 07:39 UTC. The rollout is stuck. Worker pool is still 2 of 3, `UPDATING=True`, `DEGRADED=False`. `ocpz-virt5-comqy-0` is cordoned, state `Working`, and has not rebooted. The Machine Config drain has been failing for more than 10 minutes and now waits 5 minutes between retries. It cannot evict `rook-ceph-osd-1` because the OSD pod disruption budget allows 0 disruptions. `rook-ceph-mon-pdb` also allows 0. OSD 2 is still `Init:CrashLoopBackOff` (7 restarts). Mon a is Pending. The Virtualization CSV is `Succeeded`. `HyperConverged` is `Progressing=True` and `Available=False`.

The OSD 2 failure is a device-name swap on `ocpz-virt5-commu-1` after its reboot. Libvirt still has the 120 GB OS disk as target `vda` (`devno` `0x0000`) and the 100 GB volume as target `vdb` (`devno` `0x0003`). Inside the guest, `/dev/vda` is CCW `0.0.0003`, 100 GB, `TYPE=ceph_bluestore`, and `/dev/vdb` is CCW `0.0.0000`, 120 GB, the OS disk with `/boot` and `/sysroot`. The PV `local-pv-12ea445e` path is `/mnt/local-storage/odf-lvs/vdb`, and that symlink points at `/dev/vdb`, so OSD 2 is activating the OS disk and finds no BlueStore label. The same libvirt addresses on `ocpz-virt5-comkx-2` still appear as OS on `vda` and Ceph on `vdb`.

On 1 Dec 2026 the symlink on `ocpz-virt5-commu-1` was changed: `/mnt/local-storage/odf-lvs/vdb` now resolves to `/dev/vda`. `chrony-wait.service` is a failed unit on that node and is not the storage fault. The OSD pod on that node was recreated. At 09:16 UTC `rook-ceph-osd-2` was `2/2` Running on `ocpz-virt5-commu-1`.

The drain then continued. `ocpz-virt5-comqy-0` rebooted and at 09:16 UTC had been up for under a minute. Its disk names came back correctly: `/dev/vda` is the 120 GB OS disk and `/dev/vdb` is 100 GB `ceph_bluestore`. The symlink `/mnt/local-storage/odf-lvs/vdb` already points at `/dev/vdb`.

Checked at about 09:27 UTC. All six nodes are `Ready`. The worker pool is `UPDATED=True`, `UPDATING=False`, `DEGRADED=False`, on `rendered-worker-82361332478f4659d85a8416e63d7e55`. All three OSDs are `2/2` Running. Three mons are Running. Ceph is `HEALTH_OK`. `StorageCluster` is `Ready`.

OpenShift Virtualization CSV is `Succeeded`. `HyperConverged` is `Degraded=False`, `Available=False`, `Progressing=True`. `KubeVirt` phase is `Deploying`. `virt-handler` is `2/3` ready. `virt-handler-zjbh8` has been Pending since the install. It requests 325Mi and is pinned to `ocpz-virt5-comkx-2`, where memory requests are already 30028Mi (99%). The scheduler reports `Insufficient memory`. That is why Virtualization stays unavailable.

`ocpz-virt5-comqy-0` had the headroom: 14222Mi requested, 47%. `ocpz-virt5-commu-1` was also at 99%. The RBD CSI controller pod on `ocpz-virt5-comkx-2` was deleted. Its replacement `openshift-storage.rbd.csi.ceph.com-ctrlplugin-c88d54bb-7zjkj` is `9/9` Running.

Checked after that. All three `virt-handler` pods are `1/1` Running, including `virt-handler-zjbh8` on `ocpz-virt5-comkx-2`. `KubeVirt` phase is `Deployed`. `HyperConverged` is `Available=True`, `Progressing=False`, `Degraded=False`. Ceph remains `HEALTH_OK`. Do not run `create_abi_cluster.yaml`.

Rechecked memory requests on 2 Dec 2026 from the bastion with `oc describe nodes` and `oc adm top nodes`. All three workers have the same allocatable memory, 30752172Ki. Before the move, requests were `ocpz-virt5-comkx-2` 29546Mi (98%), `ocpz-virt5-commu-1` 29949Mi (99%), and `ocpz-virt5-comqy-0` 15069Mi (50%). `ocpz-virt5-comqy-0` was lighter because the two MDS, two managers, two Prometheus, and two CephFS controllers had stayed on the other workers after the MachineConfig reboot.

One MDS, one Prometheus, one CephFS controller, and one manager were deleted. The replacements are `Running` on `ocpz-virt5-comqy-0`: MDS `rook-ceph-mds-ocs-storagecluster-cephfilesystem-a-7f55dbbdvvpl9`, `prometheus-k8s-0`, `openshift-storage.cephfs.csi.ceph.com-ctrlplugin-7dbd96cc55blm4`, and `rook-ceph-mgr-a-5979459d89-ntdw9`. OSDs, monitors, and the NooBaa database were not moved. No worker was rebooted.

After the move, requests are `ocpz-virt5-comkx-2` 23302Mi (77%), `ocpz-virt5-commu-1` 26232Mi (87%), and `ocpz-virt5-comqy-0` 25030Mi (83%). Actual use is 12506Mi (41%), 9007Mi (29%), and 8085Mi (26%). Ceph is `HEALTH_OK` and the StorageCluster is `Ready`. All six nodes are `Ready`.

### 8. General procedure

Wrote [ABI OpenShift on KVM: procedure and patches](abi-kvm-lpar-procedure-and-patches.md). It is the virt5 install as a general procedure and it stops when the cluster is created. The page includes the virt5 `all.yaml` and both host_vars files, with vault references only, and the working-copy diff against `main`. It stays out of `mkdocs.yaml`. The patches are not on IBM `main`. On 3 Dec 2026 they were committed to branch `fix/abi-kvm-lpar` on `vishnubijukumar/Ansible-OpenShift-Provisioning`. Inventory files and `secrets.yaml` were not committed.
