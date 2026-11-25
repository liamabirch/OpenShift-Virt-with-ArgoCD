# How I stood up the virtual machines

I wanted Git to be the source of truth for a set of Red Hat Enterprise Linux virtual machines, and I wanted OpenShift GitOps to be the thing that creates them. This is a guide to follow what I did on my dev servers.

The steps through the first sync are the same either way. After the virtual machines are running, I did the networking two ways. The first is the pod network I started with. The second is a Layer 2 network I added when I wanted an address I could see inside the guest. Pick the one you want. You only follow one of those sections.

My cluster is `sno.dragon.internal`, OpenShift 4.22. GitLab is `git01.dragon.internal`. I sign in there with my IdM account. The YAML further down uses the project name `vm-lab` so you can paste it. On my dev servers the OpenShift project is `dragon-team1` and the GitLab project is `dragon/dragon-team1-vm`. Use your own names. I have written mine down at the end.

## Why the name is dragon

If you are confused about why I keep using `dragon`, it is only the name of my dev system. `dragon.internal` is the domain on my dev servers, and `dragon` is the GitLab group on that system. I use it so I can see which environment I am in. Anywhere you see `dragon`, `dragon.internal`, or `dragon-team1`, substitute the name of your own environment.

## What I ended up with

- A private GitLab group and a project in that group for one tenant.
- `vm1` and `vm2`, created from that project.
- `vm3` added later, by a commit and a sync.
- A choice of network once those guests are running. I first left them on the pod network. The other way gives each guest its own address on a Layer 2 network.

## Before you start

This is what I already had running. Check the same things on your cluster before you create a virtual machine.

- OpenShift 4.22, with OpenShift Virtualization installed and the `HyperConverged` instance available.
- A storage class that can do `ReadWriteOnce` block volumes. I used LVM Storage. Write the storage class name down. You will need it in the disk manifest.
- OpenShift GitOps. The operator creates Argo CD in the `openshift-gitops` project.
- A Git server the cluster can reach. My repository is private, so Argo CD needs a deploy token with `read_repository`.
- A pull secret that can pull `registry.redhat.io/rhel9/rhel-guest-image`. The pull secret from the install is enough. I set `pullMethod: node` so the node uses it.

```bash
oc get hyperconverged -n openshift-cnv
oc get storageclass
oc get pods -n openshift-gitops
oc get csv -n openshift-gitops
```

I was on OpenShift Virtualization 4.22.16 and OpenShift GitOps 1.22.4. My storage class is `lvms-vg1`.

My cluster is one node, so I set `evictionStrategy: None`. It cannot live-migrate a virtual machine. If you have more than one node, you can use `LiveMigrate`.

## 1. Create the GitLab group and project

I treat one tenant as four objects. I create a private GitLab group, a project inside it, an OpenShift project, and an Argo CD application that reads only that Git project and writes only that OpenShift project. The next tenant is those four objects again. I do not hand tenant users someone else's deploy token, and I do not give Argo CD a token that can read every project on the Git server.

I sign in to GitLab with my IdM account. If your GitLab is tied to your own directory, use that.

### The group

1. I go to **Groups → Create group → Create group**.
2. I set **Group name** to the tenant, for example `team1`. GitLab fills the URL from the name.
3. I set **Visibility level** to **Private**.
4. I click **Create group**.

If I want a platform group over the top, I create `dragon` first and then `team1` as a subgroup. The project URL is then `https://git.example.com/dragon/team1/vm`. I can see every tenant from `dragon`, and the members of `team1` stay in `team1`.

On my dev servers the group is `dragon`, and the project sits directly in it: `dragon/dragon-team1-vm`.

### The project

1. I open the group and click **New project → Create blank project**.
2. I set **Project name** to `vm`.
3. I set **Visibility level** to **Private**.
4. I leave **Initialize repository with a README** on, so `main` exists.
5. I click **Create project**.

I copy the HTTPS URL from the **Code** button. That is the URL I give Argo CD. The project is private, so Argo CD uses the deploy token from the next step.

### Pushing to main

GitLab protects `main` on a new project. Under **Settings → Repository → Protected branches**, I set **Allowed to push and merge** on `main` to **Maintainers**.

I leave the tenant users as Developers on the group. They use **Create new branch and commit**, open a merge request, and I merge it. Argo CD only cares that the files land on `main`. I add those users under the group **Manage → Members**. I do not make them members of the whole GitLab instance.

### The token Argo CD uses

Argo CD does not log in as me.

1. In the project I go to **Settings → Repository → Deploy tokens**.
2. **Name:** `argocd`.
3. I tick **read_repository** and leave everything else off.
4. I click **Create deploy token**.
5. I copy the username and the token straight away. GitLab shows the token once. The username looks like `gitlab+deploy-token-2`.

I create a new token for every project. If I revoke team1's token, team2 keeps working.

### How I map a tenant

| | Tenant team1 | Tenant team2 |
|---|---|---|
| GitLab group | `dragon/team1` | `dragon/team2` |
| GitLab project | `vm` | `vm` |
| Deploy token | one `read_repository` token | a different token |
| OpenShift project | `team1` | `team2` |
| Argo CD project | `team1` | `team2` |
| Argo CD application | `team1-vms` | `team2-vms` |

The label `argocd.argoproj.io/managed-by=openshift-gitops` is what lets my GitOps instance create objects in the OpenShift project. The `AppProject` is what stops that application from reading the wrong Git URL or writing into the wrong project. I apply one of these per tenant, in `openshift-gitops`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: team1
  namespace: openshift-gitops
spec:
  sourceRepos:
    - https://git.example.com/dragon/team1/vm.git
  destinations:
    - namespace: team1
      server: https://kubernetes.default.svc
  clusterResourceWhitelist: []
  namespaceResourceWhitelist:
    - group: "*"
      kind: "*"
```

I leave `clusterResourceWhitelist` empty so this application cannot create cluster-scoped objects. The namespace whitelist lets it create the virtual machines, disks, and policies in `team1`. When I create the application later, I set its project to `team1`.

The break-glass Secret lives in that OpenShift project. The network policy for the path you choose lives there too. `team2` gets its own project, its own Secret, and its own policy.

## 2. Add the virtual machine files

One directory is one virtual machine. The file that lists them is named `kustomization.yaml`. That is the name Argo CD builds as Kustomize.

```text
overlay/
├── kustomization.yaml
├── import-source.yaml
├── vm1/
│   ├── kustomization.yaml
│   ├── vm.yaml
│   └── disk.yaml
└── vm2/
    ├── kustomization.yaml
    ├── vm.yaml
    └── disk.yaml
```

`import-source.yaml` is the RHEL 9.8 image. I keep it next to the virtual machine directories so both disks copy the same image and I only define it once.

**`overlay/import-source.yaml`**

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: VolumeImportSource
metadata:
  name: rhel9-8-guest
  namespace: vm-lab
spec:
  source:
    registry:
      url: docker://registry.redhat.io/rhel9/rhel-guest-image:9.8
      pullMethod: node
```

**`overlay/kustomization.yaml`**

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: vm-lab

resources:
  - import-source.yaml
  - vm1/
  - vm2/
```

**`overlay/vm1/kustomization.yaml`**

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - vm.yaml
  - disk.yaml
```

**`overlay/vm1/disk.yaml`**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: vm1-disk
  namespace: vm-lab
spec:
  dataSourceRef:
    apiGroup: cdi.kubevirt.io
    kind: VolumeImportSource
    name: rhel9-8-guest
  accessModes:
    - ReadWriteOnce
  storageClassName: REPLACE_WITH_YOUR_STORAGE_CLASS
  volumeMode: Block
  resources:
    requests:
      storage: 30Gi
```

**`overlay/vm1/vm.yaml`**

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: vm1
  namespace: vm-lab
  labels:
    app: vm1
spec:
  running: true
  template:
    metadata:
      labels:
        kubevirt.io/domain: vm1
    spec:
      evictionStrategy: None
      domain:
        cpu:
          cores: 1
          sockets: 2
          threads: 1
        memory:
          guest: 2048M
        resources:
          requests:
            memory: 2Gi
        devices:
          disks:
            - name: rootdisk
              disk:
                bus: virtio
            - name: cloudinitdisk
              disk:
                bus: virtio
          interfaces:
            - name: default
              masquerade: {}
          rng: {}
        features:
          smm:
            enabled: true
        firmware:
          bootloader:
            efi: {}
      networks:
        - name: default
          pod: {}
      volumes:
        - name: rootdisk
          persistentVolumeClaim:
            claimName: vm1-disk
        - name: cloudinitdisk
          cloudInitNoCloud:
            userData: |-
              #cloud-config
              hostname: vm1
              fqdn: vm1.example.com
              prefer_fqdn_over_hostname: true
              manage_etc_hosts: true
              ssh_pwauth: true
```

I copy `overlay/vm1/` to `overlay/vm2/` and change every `vm1` to `vm2`. I also give `vm2` a guest memory of `4096M` and a memory request of `4Gi`. The request has to be at least as big as the guest memory or the virtual machine will not start.

The claim name in `vm.yaml` matches the persistent volume claim. `vm2` uses `vm2-disk`.

I commit that to `main`.

On my dev servers the directory is `overlay`, the namespace in the files is `dragon-team1`, and the storage class is `lvms-vg1`. The image tag `registry.redhat.io/rhel9/rhel-guest-image:9.8` is RHEL 9.8, build `1780398294`. I checked that tag on the cluster before I pinned it. My cluster's golden image was a different build, so I wanted this one called out explicitly.

## 3. Create the OpenShift project and the login secret

GitOps will only manage a project that is labeled for that Argo CD instance. I create the project and add the label before the first sync.

The samples use `vm-lab`. When I add another tenant I use that tenant's name, such as `team2`, in the namespace, in the `AppProject` destination, and in the Kustomize `namespace` field.

In the OpenShift console I switch to the **Administrator** perspective, go to **Administration → Namespaces → Create Namespace**, and name it `vm-lab`. I open the namespace YAML and add:

```yaml
argocd.argoproj.io/managed-by: openshift-gitops
```

I keep the guest password in a Secret. I do not put it in Git.

**Workloads → Secrets → Create → Key/value secret**

- **Secret name:** `breakglass`
- **Key:** `cloud-user`
- **Value:** a password I choose

The RHEL 9.8 image already runs the QEMU guest agent. After boot, the agent sets the `cloud-user` password from this Secret. When I want to rotate it, I edit the Secret. The Git commit stays the same, and every virtual machine that references `breakglass` picks up the new password.

I add this patch to `overlay/kustomization.yaml` before the first sync. Any directory I add to that file later gets the same login.

```yaml
patches:
  - target:
      kind: VirtualMachine
      group: kubevirt.io
    patch: |-
      - op: add
        path: /spec/template/spec/accessCredentials
        value:
          - userPassword:
              source:
                secret:
                  secretName: breakglass
              propagationMethod:
                qemuGuestAgent:
                  users:
                    - cloud-user
```

`ssh_pwauth: true` in the cloud-init is what makes that password work over SSH as well as on the console. A public SSH key under `ssh_authorized_keys` is fine to commit. The password is not.

## 4. Connect the repository

I use the deploy token from the GitLab project. Argo CD stores it against that one URL.

From the OpenShift console I open the application launcher and choose **Cluster Argo CD**. I sign in as `admin`. The password is the `admin` key of the `openshift-gitops-cluster` Secret in `openshift-gitops`.

1. **Settings → Repositories → Connect Repo → VIA HTTPS**.
2. **Project:** the tenant project, for example `team1`. I only use `default` when I have not created an `AppProject` yet.
3. **Repository URL:** the HTTPS URL from the GitLab **Code** button. Mine looks like `https://git01.dragon.internal/dragon/dragon-team1-vm.git`. Yours will include your group, for example `https://git.example.com/dragon/team1/vm.git`.
4. **Username** and **Password:** the deploy-token username and the token.
5. I turn on **Skip server verification** when the Git certificate is not signed by a CA my cluster trusts. My certificate is self-signed. I still need to renew it, because the browser warning is a separate problem.
6. I leave LFS, insecure HTTP, and the SSH key fields empty.
7. I click **Connect**. The tile says **Successful**.

Skip server verification is what I use while the Git certificate is self-signed. The lasting fix is for the cluster to trust the Git server CA.

## 5. Create the application

In Argo CD I click **Applications → New App**.

| Field | What I enter |
|---|---|
| Application Name | `team1-vms` |
| Project | `team1` |
| Sync Policy | Manual |
| Repository URL | the same HTTPS URL |
| Revision | `main` |
| Path | `overlay` |
| Cluster URL | `https://kubernetes.default.svc` |
| Namespace | `vm-lab` |

I leave sync on manual. The application stays **OutOfSync** until I sync it.

I click **Create** and open the application. The tree should list `vm1`, `vm2`, both disks, and `rhel9-8-guest`.

Then I click **Sync**. I leave **Prune**, **Dry run**, and **Force** off. The first sync imports about 30 GiB for each disk. On my hard drives that is the slow part. I let that import finish before I move on. When it finishes, the application is **Healthy** and **Synced**.

In the OpenShift console, **Virtualization → VirtualMachines** shows `vm1` and `vm2` as **Running**. I sign in as `cloud-user` with the break-glass password, from the console or over SSH.

On my dev servers the application is named `dragon-team1-vms` and the namespace is `dragon-team1`.

## 6. Add another virtual machine

When I add `vm3`, I copy `overlay/vm1/` to `overlay/vm3/` and rename the virtual machine and the disk to `vm3` and `vm3-disk`. I change the host name in cloud-init as well.

Argo CD builds the list in `overlay/kustomization.yaml`, so I add the new directory there:

```yaml
resources:
  - import-source.yaml
  - vm1/
  - vm2/
  - vm3/
```

I commit, refresh, and sync. Then `vm3` shows up.

If I want more CPU, memory, or disk on `vm3` only, I edit `overlay/vm3/vm.yaml` or `overlay/vm3/disk.yaml`. I leave the shared files alone. CPU and memory apply on the next sync, and the guest restarts to pick them up. A larger size grows the disk when the storage class allows it. A new image does not rewrite a disk I have already imported. For a different image I use a new disk name, or I delete that virtual machine and its claim and sync again.

## Choose a network

Everything above is the same for both ways. The virtual machines in Git already use masquerade on the pod network, which is the binding OpenShift Virtualization 4.22 uses for that network.

I then had a choice about how the guests reach each other.

- Follow [Stay on the pod network](#7-stay-on-the-pod-network) if you want the way I did it first. The guests talk through the virt-launcher addresses. That is the original path, and it is a complete setup on its own.
- Follow [Use a Layer 2 network instead](#8-use-a-layer-2-network-instead) if you want each guest to have an address you can see inside the operating system. That is the other way I did it. It is also a complete setup. You do not need to work through the pod-network section first.

## 7. Stay on the pod network

This is the path I followed first. The files from section 2 are already this network. There is nothing else to change in `vm.yaml`.

Every virtual machine uses masquerade on the pod network:

```yaml
interfaces:
  - name: default
    masquerade: {}
networks:
  - name: default
    pod: {}
```

That is the binding OpenShift Virtualization 4.22 uses for the default pod network. I logged into a guest and `ip addr` showed `10.0.2.2`, gateway `10.0.2.1`, on every single one of them. They are not sharing that address. Each guest has its own private link, and `10.0.2.1` is the virt-launcher pod sitting in front of it.

The address on the pod network is on the virt-launcher pod. I find it under **Workloads → Pods** in the `vm-lab` project. The pod is named `virt-launcher-vm1-…`, and the **IP address** column is what the other guests use. That address is on the pod, not on the virtual machine page.

On my cluster the pod network is `10.128.0.0/14`. This one node owns `10.128.0.0/23`, which is why my virt-launcher addresses are `10.128.0.x`. The service network is `172.30.0.0/16`. The node itself is `192.168.1.238/24`. I read the first two from:

```bash
oc get network cluster -o yaml
```

The host subnet is the node address from `oc get nodes -o wide`.

From inside `vm1` I connect to `vm2` at `vm2`'s virt-launcher address. On my cluster that was `10.128.0.102`. The packet leaves `vm1` with source `10.0.2.2`. The `vm1` launcher rewrites the source to its own pod address. The `vm2` launcher rewrites the destination back to `10.0.2.2` and hands it to that guest. If I aim a packet at another guest's `10.0.2.2`, it never leaves the sender, because that address is the local NIC.

### How I lock this path down

I leave service mesh out of this path. A mesh is what I would add if an application on the virtual machines needed mutual TLS between its own services. It does not isolate the virt-launcher pods.

On this path I rely on the GitLab group, the OpenShift project, the Argo CD project, one network policy, and `firewalld` in the guest.

This policy lets pods in `vm-lab` reach the virtual machines on the pod network:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: vm-podnet
  namespace: vm-lab
spec:
  podSelector:
    matchLabels:
      kubevirt.io: virt-launcher
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector: {}
```

I apply that in `vm-lab`. In the guest I allow SSH from my dev servers with `firewalld` and leave the other ports closed. I grant console access with a role in `vm-lab`. I do not hand out cluster-admin for that.

If this is the way you want the guests to talk, you can stop here. The next section is the other way.

## 8. Use a Layer 2 network instead

This is the alternative. I followed it when I wanted each guest to have an address of its own, one I could see with `ip addr` inside the operating system. The address on this network is the one I use between guests.

I leave masquerade on the first NIC. That NIC is how the guest sits on the cluster. The Layer 2 network is a second NIC. The pod network does not hand the guest a layer 2 address, so I do not change the first NIC to `l2bridge`. `l2bridge` needs a primary user-defined network in an empty project, and this project already has virtual machines.

The **Create UserDefinedNetwork** button in the console only creates a primary network. For a secondary network on a project that already has virtual machines, I use **Import YAML**.

1. I set the project to `vm-lab`.
2. I click **+ → Import YAML**.
3. I create this. The subnet has to stay clear of the host network, the pod network, and the service network. `192.168.200.0/24` is clear of mine.

```yaml
apiVersion: k8s.ovn.org/v1
kind: UserDefinedNetwork
metadata:
  name: team-l2
  namespace: vm-lab
spec:
  topology: Layer2
  layer2:
    role: Secondary
    subnets:
      - 192.168.200.0/24
    ipam:
      lifecycle: Persistent
```

4. I check **Networking → UserDefinedNetworks**. `team-l2` should be listed. OVN also creates a network attachment with the same name, and that is what the virtual machine form offers me.

I add the NIC to `vm1` first.

1. **Virtualization → VirtualMachines**, then `vm1`.
2. **Configuration → Network interfaces**.
3. I leave **default** as **masquerade**.
4. **Add network interface**.
5. **Name** `team-l2`, **Model** `virtio`, **Network** `team-l2`, **Type** `bridge`.
6. **Save**.
7. I restart `vm1`. My node cannot live-migrate, so the new NIC stays missing until the guest restarts.

After the restart the second interface has an address in `192.168.200.0/24`. I do the same for the other guests and ping that address from another guest. That traffic stays on `team-l2`.

I put the same interface in `vm.yaml` and sync, so the next sync keeps the NIC. Argo CD removes a NIC that is not in Git.

```yaml
interfaces:
  - name: default
    masquerade: {}
  - name: team-l2
    bridge: {}
networks:
  - name: default
    pod: {}
  - name: team-l2
    multus:
      networkName: team-l2
```

### How I lock this path down

The same GitLab group, OpenShift project, and Argo CD project still isolate the tenant. A service mesh still does not see the `team-l2` NIC, so I left it out here as well.

The first NIC is still on the pod network, so I apply this policy for it. It lets pods in `vm-lab` reach the virtual machines on that NIC:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: vm-podnet
  namespace: vm-lab
spec:
  podSelector:
    matchLabels:
      kubevirt.io: virt-launcher
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector: {}
```

Ordinary network policy ignores `team-l2`. For that NIC I use a `MultiNetworkPolicy`, and for virtual machines the rule has to name addresses. This one lets guests on `192.168.200.0/24` reach each other:

```yaml
apiVersion: k8s.cni.cncf.io/v1beta1
kind: MultiNetworkPolicy
metadata:
  name: team-l2
  namespace: vm-lab
  annotations:
    k8s.v1.cni.cncf.io/policy-for: vm-lab/team-l2
spec:
  podSelector:
    matchLabels:
      kubevirt.io: virt-launcher
  policyTypes:
    - Ingress
  ingress:
    - from:
        - ipBlock:
            cidr: 192.168.200.0/24
```

I apply both in `vm-lab`. In the guest I allow SSH from my dev servers with `firewalld` and leave the other ports closed. I grant console access with a role in `vm-lab`. I do not hand out cluster-admin for that. Guests reach each other on the `192.168.200.0/24` address, which is the address this path is for.

## Troubleshooting

If a step does not come out the way the earlier sections describe, this is what I check.

| What I saw | What it was |
|---|---|
| Sync failed on `kustomize.config.k8s.io/v1beta1` | I had named the file `kustomize.yaml`. Argo CD only builds the directory when it is `kustomization.yaml`. |
| Repository **Failed**, authentication required | The project was private and I had not saved the deploy token on the Argo CD repository. |
| Web IDE: **You're not allowed to push to this branch** | `main` was protected. I allowed Maintainers to push. Developers use a branch and a merge request. |
| The Argo CD project refused the repo or the namespace | The `AppProject` URL or destination namespace did not match. The GitLab URL has to be exact, including the group. |
| `namespaces "vm-lab" not found`, or forbidden on `virtualmachines` | I synced before the project existed and before it had the `argocd.argoproj.io/managed-by=openshift-gitops` label. |
| Application **Synced**, and the new directory was ignored | I had not added the directory under `resources` in `overlay/kustomization.yaml`. |
| Every guest showed `10.0.2.2` on the pod-network path | Masquerade was doing what it does. The address I needed was on the virt-launcher pod. |
| An `l2bridge` change on the first NIC would have left the guest with no address | I had no primary user-defined network, and the project already had pods. On the Layer 2 path I kept `masquerade` on the first NIC and added `team-l2` as a second NIC. |
| The new Layer 2 NIC was missing inside the guest | I had saved it and not restarted. My single node cannot live-migrate the NIC into place. |

## What I used on my dev servers

| Item | What I had |
|---|---|
| Cluster | `sno.dragon.internal`, OpenShift 4.22, single node |
| Virtualization | 4.22.16 |
| GitOps | 1.22.4, application `dragon-team1-vms`, path `overlay` |
| GitLab | group `dragon`, private project `dragon-team1-vm`, IdM login, deploy token `argocd` with `read_repository` |
| Git URL | `https://git01.dragon.internal/dragon/dragon-team1-vm.git` |
| OpenShift project | `dragon-team1` |
| Storage class | `lvms-vg1` |
| Guest image | `registry.redhat.io/rhel9/rhel-guest-image:9.8` |
| Layer 2 network, on that path only | `team-l2`, `192.168.200.0/24` |
| Pod network | `10.128.0.0/14` |
| Service network | `172.30.0.0/16` |
| Host network | `192.168.1.0/24` |
