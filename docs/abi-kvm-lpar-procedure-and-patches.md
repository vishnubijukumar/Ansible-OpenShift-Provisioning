# ABI OpenShift on KVM: procedure and patches

This is the general form of the procedure that created the virt5 cluster as OpenShift 5.0.3 with the Agent-Based Installer. It stops when the cluster is installed and the nodes are Ready. The day-by-day virt5 record stays in [virt5 OpenShift 5.0 ABI status](virt5-ocp5-abi-status.md) and [virt5 OCP 5.0 ABI procedure](virt5-ocp5-abi-procedure.md). The published runbook is [Create an ABI OpenShift cluster on KVM (LPAR)](create-abi-kvm-cluster-on-lpar.md). Where that runbook and this page disagree, this page is the one that matches the install that completed.

The patches below are in the working copy. They are not on GitHub `main` and they are not committed. A plain clone does not install the cluster. This page stays out of `mkdocs.yaml`.

Run Ansible on the KVM host (the LPAR), as the non-root user that is in the `libvirt` group. Do not put passwords, pull secrets, kubeconfigs, or vault contents in this file.

## Values from the virt5 run

| Item | virt5 |
|---|---|
| KVM host | `bwi-z15-l21`, `firstuser@10.29.105.13` |
| Working copy | `/home/firstuser/vishnu/Ansible-OpenShift-Provisioning` |
| Vault password file | `/home/firstuser/vishnu/.vault-pass`, mode 600 |
| Bastion | existing VM `ocpz-virt5-bastion`, `192.168.152.2`, user `firstuser` |
| Install directory on the bastion | `/home/firstuser/ocp5-abi` |
| Cluster name | `ocpz-virt5.byo.cnv-qe.rhood.us` |
| Machine network | `192.168.152.0/24`, gateway `192.168.152.1`, NAT libvirt network `ocpznet5` |
| Guest NIC | `enc1` |
| Release | 5.0.3 s390x, from `http://192.168.152.1:10000/openshift-v4/s390x/clients/ocp/5.0.3/` |
| Proxy bypass | `no_proxy=localhost,127.0.0.1,192.168.152.0/24,10.29.105.13` |

A 503 from the file server means `http_proxy` is still pointed at Squid. Use `curl --noproxy '*'`.

## Do not run

* Playbooks 1, 2, 3, 4, 6, and 7. The bastion, the libvirt network, and the storage pool already exist.
* `master_playbook_for_abi.yaml`. It includes playbook 3, which changes ownership of the live disk directory.
* `destroy_abi_cluster.yaml`. It deletes the bastion as well as the guests.
* `create_abi_cluster.yaml` a second time after the guests exist. `boot_abi_agents` runs `virsh destroy` and `virsh undefine --remove-all-storage` before `virt-install`. That deletes every disk on the guest.
* `virsh` commands aimed at any other cluster on the same LPAR.

## Inventory

`schema_version: 2`. `installation_type: kvm`. `abi.flag: True`. `abi.boot_method: pxe`. No `bootstrap:` key. ABI ignores `rhcos_download_url`. Leave every `env.jumphost` field empty when Ansible runs on the KVM host and the bastion is reachable directly.

`regenerate_private_key: never` and `path_to_key_pair` set to the existing public key. Otherwise `0_setup.yaml` replaces `~/.ssh/ansible-ocpz`.

`ocp_ssh_key_comment` must be set. The virt5 value is `OpenShift key`.

`ocpinst_dir` is an absolute path on the bastion, owned by the bastion user. The bastion user on virt5 is `firstuser`, not `root`.

`ocp_download_url` is the file server directory that contains the unsuffixed s390x tarballs `openshift-client-linux.tar.gz` and `openshift-install-linux.tar.gz`. A channel name such as `stable-5.0` is the wrong URL when that channel is not the release you staged.

`bastion_nodes` lists the bastion. `host_vars/<bastion>.yaml` has `bastion.type: kvm` and `bastion.create: false` when the bastion VM is already running. `env.cluster.networking.interface` is the guest NIC (`enc1` on s390x KVM). Do not set `nameserver2` when the bastion forwards to one address only.

Control-plane and compute names, IPs, and MACs are lists of the same length. The first control-plane IP is the ABI rendezvous address.

Passwords and the pull secret stay in encrypted `group_vars/secrets.yaml`. The keys this inventory uses are `vault_ctl_host_sudo_pass`, `vault_lpar1_pass`, `vault_file_server_pass`, `vault_rh_pass`, `vault_pull_secret`, `vault_bastion_pass`, and `vault_bastion_root_pass`. `vault_pull_secret` may be a mapping or a JSON string. Do not commit `all.yaml`, the host_vars files, or `secrets.yaml`.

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

`ocpz-virt5-confe-0` (`192.168.152.4`) is `rendezvousIP`. There is no `nameserver2`.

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

The pool directory the role creates is `<pool_path>/<metadata_name>`, which is `/var/lib/libvirt/ocpz-virt5`.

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

`create: false` keeps the existing bastion. Playbook 5 still rewrites its DNS and HAProxy.

## Patches

Apply these before `0_setup.yaml`. They are what made the virt5 install succeed on Ansible 2.15.13 as `firstuser`.

### Playbooks

| File | Patch |
|---|---|
| `playbooks/create_abi_cluster.yaml` | The bastion play loads bastion host_vars into `env.bastion` before the agent config is rendered. The KVM-host play loads the same host_vars. Plays on `kvm_host[0]` do not load bastion host_vars, and `boot_abi_agents` needs the bastion address. |
| `playbooks/destroy_abi_cluster.yaml` | The KVM-host play loads bastion host_vars the same way. Do not run this playbook to test the patch. |
| `playbooks/5_setup_bastion.yaml` | `ProxyJump` is added only when `env.jumphost.ip` is non-empty. An empty jumphost must not write `user@`. |

### Inventory SSH and the guest NIC

| File | Patch |
|---|---|
| `roles/set_inventory/tasks/main.yaml` | NAT no longer requires a jumphost. Fail only when some jumphost fields are set and others are empty. Test each field with `\| length`. `select('length')` is not a Jinja test on Ansible 2.15.13, and `length` is a filter in current Jinja2 as well. |
| `roles/set_inventory/templates/hosts.j2` | `ProxyCommand` and the `[jumphost]` group are written only when the jumphost name and IP are non-empty. |
| `roles/prepare_configs/templates/agent-config.yaml.j2` | For KVM, the control-plane and compute interfaces come from `env.cluster.networking.interface`, default `eth0`. LPAR installs still use `device1`. |

### DNS

| File | Patch |
|---|---|
| `roles/setup_bastion_services/templates/dns-named.conf.j2` | The master zone is `base_domain`. `nameserver2` is added to `forwarders` only when it is set. |
| `roles/setup_bastion_services/tasks/dns.yaml` | The NS record is the parent zone. A following task deletes a child-zone NS of the cluster name so it cannot hide the node A records. |

`check_dns` looks up `<bastion-hostname>.<cluster-name>.<base-domain>`. The zone's bastion record is `<bastion-hostname>.<base-domain>`. Add an A record for the longer name as well, or playbook 5 stops before HAProxy. The role does not write that second name.

The zone file must also follow these rules, or `named` does not start:

* API, `api-int`, `apps`, and `*.apps` are A records for the bastion. Node names are A records. Do not leave a CNAME beside an A record. `named` reports `CNAME and other data`.
* No NS record for `<cluster-name>.<base-domain>`. That record hides the node addresses. Restart `named`. `rndc reload` keeps the old NS in memory.
* No bootstrap A record. ABI has no bootstrap guest. HAProxy has no bootstrap server. Ports `6443` and `22623` are the control-plane nodes. Ports `80` and `443` are the workers.

### Installer, agent files, and kubeconfig

The ABI play runs as the connecting user. Tasks that write to root-owned paths use `become`. Config files that `openshift-install` rewrites stay owned by that user. A non-root user cannot `chown` a file, including one they own.

| File | Patch |
|---|---|
| `roles/download_ocp_installer/tasks/main.yaml` | Unpacking `openshift-install` and the client into `/usr/local/bin`, copying them to `/usr/sbin`, and installing the `nmstate` RPM use `become`. That RPM is the RHEL tool on the bastion. It is not the Kubernetes NMState operator. |
| `roles/prepare_configs/tasks/main.yaml` | `agent-config.yaml` and `install-config.yaml` are mode `0644` and are not forced to `owner: root`. |
| `roles/prepare_configs/templates/install-config.yaml.j2` | `sshKey` and `pullSecret` are written with `to_json`. A pull secret stored as a mapping otherwise breaks the YAML. `fips` is the lowercase boolean `true` or `false`. |
| `roles/get_ocp/templates/install-config.yaml.j2` | The same `pullSecret` and `fips` change. Playbook 5 skips `get_ocp` when `abi.flag` is true. |
| `roles/create_agent/tasks/main.yml` | Deleting and copying the PXE files under `/var/www/html` uses `become`. After the copy, the directory is `0755` and each `agent.<arch>-*` file is `0644`. Setting mode `0644` on the directory copy makes the directory non-executable, and the following stat fails with `Permission denied`. `restorecon` runs on the directory. The vmlinuz check uses `become`. |
| `roles/abi_install_complete/tasks/main.yaml` | The kubeconfig copy to `~/.kube/config` does not set `owner` or `group`. |

### Patch diff

This is the working-copy diff against GitHub `main`. Apply it before `0_setup.yaml`.

```diff
diff --git a/playbooks/5_setup_bastion.yaml b/playbooks/5_setup_bastion.yaml
index 9d85228..c408787 100644
--- a/playbooks/5_setup_bastion.yaml
+++ b/playbooks/5_setup_bastion.yaml
@@ -94,7 +94,7 @@
     - "{{ inventory_dir }}/group_vars/secrets.yaml"
   vars:
     is_nat: "{{ env.network_mode | upper == 'NAT' }}"
-    jumphost_proxy: "{{ is_nat | bool | ternary(env.jumphost.user ~ '@' ~ env.jumphost.ip, '') }}"
+    jumphost_proxy: "{{ ((is_nat | bool) and (env.jumphost.ip | default('', true) | string | trim | length > 0)) | ternary(env.jumphost.user ~ '@' ~ env.jumphost.ip, '') }}"
     # bastion.* comes from the bastion host_vars loaded via bastion_nodes
     ssh_target:
       - "{{ _bastion_hv.bastion['networking']['ip'] }}"
diff --git a/playbooks/create_abi_cluster.yaml b/playbooks/create_abi_cluster.yaml
index 1c13ed6..c9c6b08 100644
--- a/playbooks/create_abi_cluster.yaml
+++ b/playbooks/create_abi_cluster.yaml
@@ -8,6 +8,11 @@
     - "{{ inventory_dir }}/group_vars/secrets.yaml"
     - "{{ inventory_dir }}/group_vars/zvm.yaml"
     - "{{ inventory_dir }}/group_vars/disconnected.yaml"
+  pre_tasks:
+    # agent-config.yaml.j2 reads env.bastion.networking.*. The bastion host_vars
+    # file defines bastion.*, which this shim copies into env.bastion.
+    - name: Merge bastion host_vars into env.bastion for backward compatibility
+      ansible.builtin.include_tasks: ../roles/bastion_dispatch/tasks/set_bastion_env_compat.yaml
   roles:
     - common  # Common Variable the will be used by all the inwalked roles.
     - role: offline_artifacts
@@ -45,6 +50,19 @@
   vars_files:
     - "{{ inventory_dir }}/group_vars/all.yaml"
     - "{{ inventory_dir }}/group_vars/secrets.yaml"
+  pre_tasks:
+    # This play runs on the KVM host, so the bastion host_vars are not loaded
+    # automatically. boot_abi_agents fetches the agent image from the bastion.
+    - name: Load bastion host_vars into _bastion_hv
+      ansible.builtin.include_vars:
+        file: "{{ inventory_dir }}/host_vars/{{ bastion_nodes[0] }}.yaml"
+        name: _bastion_hv
+      when: bastion_nodes is defined and bastion_nodes | length > 0
+
+    - name: Set env.bastion from bastion host_vars
+      ansible.builtin.set_fact:
+        env: "{{ env | combine({'bastion': _bastion_hv.bastion}, recursive=True) }}"
+      when: bastion_nodes is defined and bastion_nodes | length > 0
   tasks:
     - name: Support for KVM ABI
       when: installation_type | lower == 'kvm'
diff --git a/playbooks/destroy_abi_cluster.yaml b/playbooks/destroy_abi_cluster.yaml
index 7cdd5b1..0cd4359 100644
--- a/playbooks/destroy_abi_cluster.yaml
+++ b/playbooks/destroy_abi_cluster.yaml
@@ -24,6 +24,18 @@
   become: false
   vars_files:
     - "{{ inventory_dir }}/group_vars/all.yaml"
+    - "{{ inventory_dir }}/group_vars/secrets.yaml"
+  pre_tasks:
+    - name: Load bastion host_vars into _bastion_hv
+      ansible.builtin.include_vars:
+        file: "{{ inventory_dir }}/host_vars/{{ bastion_nodes[0] }}.yaml"
+        name: _bastion_hv
+      when: bastion_nodes is defined and bastion_nodes | length > 0
+
+    - name: Set env.bastion from bastion host_vars
+      ansible.builtin.set_fact:
+        env: "{{ env | combine({'bastion': _bastion_hv.bastion}, recursive=True) }}"
+      when: bastion_nodes is defined and bastion_nodes | length > 0
   roles:
     - delete_nodes
     - destroy_bastion
diff --git a/roles/abi_install_complete/tasks/main.yaml b/roles/abi_install_complete/tasks/main.yaml
index c06940e..71b4541 100644
--- a/roles/abi_install_complete/tasks/main.yaml
+++ b/roles/abi_install_complete/tasks/main.yaml
@@ -53,8 +53,6 @@
   ansible.builtin.copy:
     src: "{{ ocpinst_dir }}/auth/kubeconfig"
     dest: ~/.kube/config
-    owner: "{{ ansible_user_id }}"
-    group: "{{ ansible_user_gid }}"
     mode: '0600'
     remote_src: true
 
diff --git a/roles/create_agent/tasks/main.yml b/roles/create_agent/tasks/main.yml
index 3bcf79e..16c29f5 100644
--- a/roles/create_agent/tasks/main.yml
+++ b/roles/create_agent/tasks/main.yml
@@ -28,6 +28,7 @@
   ansible.builtin.file:
     path: "/var/www/html/{{ item }}"
     state: absent
+  become: true
   loop:
     - "agent.{{ ansible_architecture }}-rootfs.img"
     - "agent.{{ ansible_architecture }}-vmlinuz"
@@ -39,28 +40,63 @@
   ansible.builtin.copy:
     src: "{{ ocpinst_dir }}/boot-artifacts/"
     dest: /var/www/html/
-    mode: '645'
     remote_src: true
     force: true
+  become: true
   when: abi.boot_method | lower == "pxe"
 
+- name: Find published agent boot files
+  ansible.builtin.find:
+    paths: /var/www/html
+    patterns: "agent.{{ ansible_architecture }}-*"
+    file_type: file
+    recurse: false
+  register: agent_boot_files
+  become: true
+  when: abi.boot_method | lower == "pxe"
+
+- name: Make published agent boot files readable
+  ansible.builtin.file:
+    path: "{{ item.path }}"
+    mode: "0644"
+  loop: "{{ agent_boot_files.files | default([]) }}"
+  become: true
+  when: abi.boot_method | lower == "pxe"
+
+- name: Keep the web root traversable
+  ansible.builtin.file:
+    path: /var/www/html
+    state: directory
+    mode: "0755"
+  become: true
+  when: abi.boot_method | lower in ["pxe", "iso"]
+
 - name: Check if vmlinuz exists in /var/www/html
   ansible.builtin.stat:
     path: "/var/www/html/agent.{{ ansible_architecture }}-vmlinuz"
   register: vmlinuz_www
+  become: true
 
 - name: Create kernel.img as copy of vmlinuz for backward compatibility
   ansible.builtin.copy:
     src: "/var/www/html/agent.{{ ansible_architecture }}-vmlinuz"
     dest: /var/www/html/agent.{{ ansible_architecture }}-kernel.img
-    mode: '644'
+    mode: '0644'
     remote_src: true
+  become: true
   when: abi.boot_method | lower == "pxe" and vmlinuz_www.stat.exists
 
 - name: Copy ISO image to the server
   ansible.builtin.copy:
     src: "{{ ocpinst_dir }}/"
     dest: /var/www/html/
-    mode: '645'
     remote_src: true
+  become: true
   when: abi.boot_method | lower == "iso"
+
+- name: Restore SELinux labels on published agent files
+  ansible.builtin.command: restorecon -Rv /var/www/html
+  become: true
+  register: agent_restorecon
+  changed_when: agent_restorecon.stdout | length > 0
+  when: abi.boot_method | lower in ["pxe", "iso"]
diff --git a/roles/download_ocp_installer/tasks/main.yaml b/roles/download_ocp_installer/tasks/main.yaml
index d027f67..4781338 100644
--- a/roles/download_ocp_installer/tasks/main.yaml
+++ b/roles/download_ocp_installer/tasks/main.yaml
@@ -24,11 +24,13 @@
   when: install_config_vars.fips
 
 # Section: Extract OpenShift Installer (fips=false)
+# The ABI play runs as the bastion user. /usr/local/bin is root-owned.
 - name: Extract OpenShift Installer (fips=false)
   ansible.builtin.unarchive:
     src: /tmp/openshift-install.tar.gz
     dest: /usr/local/bin
     remote_src: true
+  become: true
   when: not install_config_vars.fips
 
 # Section: Extract OpenShift Installer (fips=true)
@@ -37,6 +39,7 @@
     src: /tmp/openshift-install-fips.tar.gz
     dest: /usr/local/bin
     remote_src: true
+  become: true
   when: install_config_vars.fips
 
 # Section: Download OpenShift Client
@@ -54,6 +57,7 @@
     src: /tmp/openshift-client.tar.gz
     dest: /usr/local/bin
     remote_src: true
+  become: true
 
 # Section: Sync binaries to /usr/sbin to prevent PATH shadowing from older UPI/bastion installs
 - name: Sync openshift-install, oc, and kubectl binaries to /usr/sbin
@@ -63,6 +67,7 @@
     mode: '0755'
     remote_src: true
     force: true
+  become: true
   loop:
     - openshift-install
     - oc
@@ -75,6 +80,7 @@
     mode: '0755'
     remote_src: true
     force: true
+  become: true
   when: install_config_vars.fips
 
 # Section: Verify and display installed openshift-install version
@@ -93,3 +99,4 @@
     name: nmstate
     state: latest
     skip_broken: true
+  become: true
diff --git a/roles/get_ocp/templates/install-config.yaml.j2 b/roles/get_ocp/templates/install-config.yaml.j2
index 3eb39c8..12e4e07 100644
--- a/roles/get_ocp/templates/install-config.yaml.j2
+++ b/roles/get_ocp/templates/install-config.yaml.j2
@@ -38,8 +38,9 @@ networking:
   - {{ install_config_vars.service_network }}
 platform:
   none: {}
-fips: {{ install_config_vars.fips }}
-pullSecret: '{{ env.redhat.pull_secret if not disconnected.enabled else disconnected.registry.pull_secret }}'
+fips: {{ install_config_vars.fips | bool | ternary('true', 'false') }}
+{% set _pull = env.redhat.pull_secret if not disconnected.enabled else disconnected.registry.pull_secret %}
+pullSecret: {{ ((_pull | to_json) if (_pull is mapping) else (_pull | string)) | to_json }}
 {% if disconnected.enabled %}
 {{ 'imageContentSources: ' }}
 {{ '- mirrors:'}}
diff --git a/roles/prepare_configs/tasks/main.yaml b/roles/prepare_configs/tasks/main.yaml
index 7f7cd24..f53610f 100644
--- a/roles/prepare_configs/tasks/main.yaml
+++ b/roles/prepare_configs/tasks/main.yaml
@@ -14,9 +14,7 @@
   ansible.builtin.template:
     src: agent-config.yaml.j2
     dest: "{{ item }}"
-    owner: root
-    group: root
-    mode: "0755"
+    mode: "0644"
     backup: true
   loop:
     - "{{ ocpinst_dir }}/agent-config.yaml"
@@ -43,9 +41,7 @@
   ansible.builtin.template:
     src: install-config.yaml.j2
     dest: "{{ item }}"
-    owner: root
-    group: root
-    mode: "0755"
+    mode: "0644"
     backup: true
   loop:
     - "{{ ocpinst_dir }}/install-config.yaml"
diff --git a/roles/prepare_configs/templates/agent-config.yaml.j2 b/roles/prepare_configs/templates/agent-config.yaml.j2
index 2a28bb4..0b65f96 100644
--- a/roles/prepare_configs/templates/agent-config.yaml.j2
+++ b/roles/prepare_configs/templates/agent-config.yaml.j2
@@ -25,7 +25,7 @@ hosts:
 {% if installation_type | lower == 'lpar' %}
 {%-   set _ctrl_iface = control_node_vars.networking.device1 -%}
 {% else %}
-{%-   set _ctrl_iface = 'eth0' -%}
+{%-   set _ctrl_iface = env.cluster.networking.interface | default('eth0', true) -%}
 {% endif %}
     interfaces:
       - name: "{{ _ctrl_iface }}"
@@ -73,7 +73,7 @@ hosts:
 {% if installation_type | lower == 'lpar' %}
 {%-   set _comp_iface = compute_node_vars.networking.device1 -%}
 {% else %}
-{%-   set _comp_iface = 'eth0' -%}
+{%-   set _comp_iface = env.cluster.networking.interface | default('eth0', true) -%}
 {% endif %}
     interfaces:
       - name: "{{ _comp_iface }}"
diff --git a/roles/prepare_configs/templates/install-config.yaml.j2 b/roles/prepare_configs/templates/install-config.yaml.j2
index 76fa53c..07982ea 100644
--- a/roles/prepare_configs/templates/install-config.yaml.j2
+++ b/roles/prepare_configs/templates/install-config.yaml.j2
@@ -22,7 +22,7 @@ compute:
   replicas: {{ compute_replicas }}
 metadata:
   name: {{ env.cluster.networking.metadata_name }}
-fips: {{ install_config_vars.fips }}
+fips: {{ install_config_vars.fips | bool | ternary('true', 'false') }}
 networking:
   clusterNetwork:
   - cidr: {{ install_config_vars.cluster_network.cidr }}
@@ -39,9 +39,9 @@ platform:
 {% else %}
   none: {}
 {% endif %}
-sshKey: >
-  {{ ssh_key.stdout }}
-pullSecret: '{{ env.redhat.pull_secret if not disconnected.enabled else disconnected.registry.pull_secret }}'
+{% set _pull = env.redhat.pull_secret if not disconnected.enabled else disconnected.registry.pull_secret %}
+sshKey: {{ ssh_key.stdout | trim | to_json }}
+pullSecret: {{ ((_pull | to_json) if (_pull is mapping) else (_pull | string)) | to_json }}
 {% if disconnected.enabled %}
 {{ 'imageContentSources: ' }}
 {{ '- mirrors:'}}
diff --git a/roles/set_inventory/tasks/main.yaml b/roles/set_inventory/tasks/main.yaml
index 612829b..4259285 100644
--- a/roles/set_inventory/tasks/main.yaml
+++ b/roles/set_inventory/tasks/main.yaml
@@ -16,13 +16,21 @@
     echo "${ansible_config%/*}/"
   register: find_project
 
-- name: Fail if network_mode is NAT and jumphost vars are undefined.
+- name: Fail if network_mode is NAT and jumphost is only partly set
   tags: set_inventory
+  vars:
+    _jh_name: "{{ env.jumphost.name | default('', true) | string | trim }}"
+    _jh_ip: "{{ env.jumphost.ip | default('', true) | string | trim }}"
+    _jh_user: "{{ env.jumphost.user | default('', true) | string | trim }}"
+    _jh_pass: "{{ env.jumphost.pass | default('', true) | string | trim }}"
+    _jh_key: "{{ env.jumphost.path_to_keypair | default('', true) | string | trim }}"
   ansible.builtin.fail:
-    msg: "Error jumphost vars undefined: when env.network_mode is NAT, you must set all env.jumphost variables."
+    msg: "Error jumphost vars incomplete: when env.network_mode is NAT and a jumphost is used, set name, ip, user, pass, and path_to_keypair. Leave all of them empty when Ansible runs on the KVM host."
   when:
-    - (env.network_mode | upper == 'NAT')
-    - (env.jumphost.name is none or env.jumphost.ip is none or env.jumphost.user is none or env.jumphost.pass is none or env.jumphost.path_to_keypair is none)
+    - env.network_mode | default('') | upper == 'NAT'
+    - env.jumphost is defined
+    - (_jh_name | length > 0) or (_jh_ip | length > 0) or (_jh_user | length > 0) or (_jh_pass | length > 0) or (_jh_key | length > 0)
+    - not ((_jh_name | length > 0) and (_jh_ip | length > 0) and (_jh_user | length > 0) and (_jh_pass | length > 0) and (_jh_key | length > 0))
 
 - name: Initialize day-2 inventory host list
   tags: set_inventory
diff --git a/roles/set_inventory/templates/hosts.j2 b/roles/set_inventory/templates/hosts.j2
index a926e7d..fc4b4ad 100644
--- a/roles/set_inventory/templates/hosts.j2
+++ b/roles/set_inventory/templates/hosts.j2
@@ -34,14 +34,14 @@
 [bastion]
 {% for _bn in bastion_nodes | default([]) %}
 {%   set _bv = lookup('file', inventory_dir + '/host_vars/' + _bn + '.yaml') | from_yaml %}
-{%   if ( env.network_mode | upper == 'NAT' ) and ( env.jumphost.name is not none ) and ( env.jumphost.ip is not none ) %}
+{%   if ( env.network_mode | upper == 'NAT' ) and ( env.jumphost.name | default('', true) | string | trim | length > 0 ) and ( env.jumphost.ip | default('', true) | string | trim | length > 0 ) %}
 {{ _bv.bastion.networking.hostname }} ansible_host={{ _bv.bastion.networking.ip }} ansible_user={{ _bv.bastion.access.user }} ansible_become_password='{{ _bv.bastion.access.pass }}' ansible_ssh_common_args='-o StrictHostKeyChecking=no -o ProxyCommand="ssh -i {{ ssh_private_key_path }} -o StrictHostKeyChecking=no -W %h:%p {{ env.jumphost.user }}@{{ env.jumphost.ip }}"'
 {%   else %}
 {{ _bv.bastion.networking.hostname }} ansible_host={{ _bv.bastion.networking.ip }} ansible_user={{ _bv.bastion.access.user }} ansible_become_password='{{ _bv.bastion.access.pass }}'
 {%   endif %}
 {% endfor %}
 
-{% if ( env.network_mode | upper == 'NAT' ) and ( env.jumphost.name is not none ) and ( env.jumphost.ip is not none ) and ( env.jumphost.user is not none ) and ( env.jumphost.pass is not none ) -%}
+{% if ( env.network_mode | upper == 'NAT' ) and ( env.jumphost.name | default('', true) | string | trim | length > 0 ) and ( env.jumphost.ip | default('', true) | string | trim | length > 0 ) and ( env.jumphost.user | default('', true) | string | trim | length > 0 ) and ( env.jumphost.pass | default('', true) | string | trim | length > 0 ) -%}
 {{ '[jumphost]' }}
 {{ env.jumphost.name }} ansible_host={{ env.jumphost.ip }} ansible_user={{ env.jumphost.user }} ansible_become_password='{{ '{{' }} env.jumphost.pass {{ '}}' }}'
 {% endif -%}
diff --git a/roles/setup_bastion_services/tasks/dns.yaml b/roles/setup_bastion_services/tasks/dns.yaml
index 9e4439d..d0efc5b 100644
--- a/roles/setup_bastion_services/tasks/dns.yaml
+++ b/roles/setup_bastion_services/tasks/dns.yaml
@@ -163,11 +163,17 @@
     - name: Refresh name server record in DNS forwarding file
       ansible.builtin.lineinfile:
         path: /var/named/{{ env.cluster.networking.metadata_name }}.db
-        regexp: '^{{ _zone | regex_escape }}\.\s+IN\s+NS\s'
+        regexp: '^{{ env.cluster.networking.base_domain | regex_escape }}\.\s+IN\s+NS\s'
         insertafter: ";Name Server / Bastion Information"
-        line: "{{ _zone }}. IN NS {{ env.bastion.networking.hostname }}.{{ env.bastion.networking.base_domain }}."
+        line: "{{ env.cluster.networking.base_domain }}. IN NS {{ env.bastion.networking.hostname }}.{{ env.bastion.networking.base_domain }}."
         state: present
 
+    - name: Remove child-zone NS that would hide the cluster records
+      ansible.builtin.lineinfile:
+        path: /var/named/{{ env.cluster.networking.metadata_name }}.db
+        regexp: '^{{ _zone | regex_escape }}\.\s+IN\s+NS\s'
+        state: absent
+
     - name: Refresh bastion A record in DNS forwarding file
       ansible.builtin.lineinfile:
         path: /var/named/{{ env.cluster.networking.metadata_name }}.db
diff --git a/roles/setup_bastion_services/templates/dns-named.conf.j2 b/roles/setup_bastion_services/templates/dns-named.conf.j2
index eb48d89..8173c6b 100644
--- a/roles/setup_bastion_services/templates/dns-named.conf.j2
+++ b/roles/setup_bastion_services/templates/dns-named.conf.j2
@@ -18,7 +18,12 @@ options {
 	secroots-file	"/var/named/data/named.secroots";
 	recursing-file	"/var/named/data/named.recursing";
 	allow-query     { any; };
-	forwarders { {{ env.bastion.networking.nameserver2}}; {{ env.cluster.networking.forwarder }}; };
+	forwarders {
+{% if env.bastion.networking.nameserver2 is defined and env.bastion.networking.nameserver2 %}
+		{{ env.bastion.networking.nameserver2 }};
+{% endif %}
+		{{ env.cluster.networking.forwarder }};
+	};
 
 	/*
 	 - If you are building an AUTHORITATIVE DNS server, do NOT enable recursion.
@@ -60,7 +65,7 @@ include "/etc/named.rfc1912.zones";
 include "/etc/named.root.key";
 
 //forward zone
-zone "{{ env.cluster.networking.metadata_name }}.{{ env.cluster.networking.base_domain }}" IN {
+zone "{{ env.cluster.networking.base_domain }}" IN {
      type master;
      file "/var/named/{{ env.cluster.networking.metadata_name }}.db";
      allow-update { any; };
```

## Create the cluster

From the working copy, pass the vault password file on every playbook.

### 1. Stage the release

Publish `openshift-client-linux.tar.gz` and `openshift-install-linux.tar.gz` at `ocp_download_url`. Both must return HTTP 200 when fetched with the proxy bypassed.

### 2. Build the inventory

```bash
ansible-playbook playbooks/0_setup.yaml --vault-password-file <vault-password-file>
```

`inventories/default/hosts` must list the KVM host and the bastion, with no `ProxyCommand` and no `[jumphost]` group. An ignored sudo failure for `openssh`, `expect`, and `sshuttle` is acceptable when those packages are already installed and the controller sudo password in the vault is rejected. Do not generate a new SSH key.

These messages are expected and are not failures: collection warnings that some collections do not support Ansible 2.15.13, and `Could not match supplied host pattern, ignoring: jumphost`.

### 3. Prepare the bastion

```bash
ansible-playbook playbooks/5_setup_bastion.yaml --vault-password-file <vault-password-file>
```

Continue only when the recap is `failed=0`. From the KVM host, `dig` the API name and one node name at the bastion. The API name is the bastion address. The bootstrap name is empty. `get_ocp` is skipped. HAProxy has no bootstrap server. This playbook does not destroy guests.

### 4. Build the agent, without touching guests

```bash
ansible-playbook playbooks/create_abi_cluster.yaml --limit bastion \
  --vault-password-file <vault-password-file>
```

`Boot ABI Agents` is skipped because of `--limit bastion`. That is the point of this step. Confirm `openshift-install` is the staged version and architecture. Grep `agent-config-backup.yaml` on the bastion for the guest NIC, prefix `24`, the rendezvous IP, and every node address. The installer deletes `agent-config.yaml` after it reads it. Do not copy `install-config.yaml` or its backup. They contain the pull secret.

On the bastion, the agent files on port 8080 must return HTTP 200: the kernel image, initrd, rootfs, and `generic.ins`.

### 5. Create the guests

```bash
ansible-playbook playbooks/create_abi_cluster.yaml --vault-password-file <vault-password-file>
virsh list --all
```

This destroys and recreates every control-plane and compute guest in the inventory. `virsh list --all` must show those guests and the existing bastion running. Other clusters on the LPAR stay up. An ignored `ip route add` with `Operation not permitted` is expected when the KVM host already owns the machine network. Do not run this playbook again.

### 6. Wait for the install

```bash
ansible-playbook playbooks/monitor_create_abi_cluster.yaml --vault-password-file <vault-password-file>
```

This runs `openshift-install agent wait-for install-complete`. Retry lines are the wait. On virt5, `abi.install_timeout` was 14400 and the installer logged `Install complete!`. If the play hits the timeout while the install is still moving, raise `abi.install_timeout` and run only this playbook again.

On the bastion:

```bash
export KUBECONFIG=<ocpinst_dir>/auth/kubeconfig
oc get clusterversion
oc get nodes
oc get co
```

Expect the staged version, every node `Ready`, and every cluster operator Available. The copy to `~/.kube/config` can fail on `chown`. `<ocpinst_dir>/auth/kubeconfig` is the file that matters. Do not run the monitor play again once the version is Available.

### 7. Copy kubeconfig to the KVM host

```bash
ansible-playbook playbooks/download_kubeconfig.yaml --vault-password-file <vault-password-file> \
  -e kubeconfig_dest_dir=<directory-on-the-kvm-host>
```

The kubeadmin password is `<ocpinst_dir>/auth/kubeadmin-password` on the bastion. Do not copy it into a doc.

The cluster is created when `oc get clusterversion` shows the staged release and `oc get nodes` shows every node `Ready`.
