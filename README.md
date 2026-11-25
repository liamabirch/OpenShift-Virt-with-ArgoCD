# How I manage OpenShift virtual machines with GitOps

This is a guide to follow what I did on my dev servers. The clicks and the YAML are in [guide.md](./guide.md).

I run a single-node OpenShift 4.22 cluster, `sno.dragon.internal`. GitLab is `git01.dragon.internal`, and people sign in with IdM for `dragon.internal`. I created a private GitLab group, put one project in it for the virtual machines, and pointed OpenShift GitOps at that project. If you try this, swap in your own Git host, group name, OpenShift project, and storage class. The names from my dev servers are written down at the end of the guide so you can see a working example. Use yours.

## Why the name is dragon

If you are wondering why so many names say `dragon`, that is my dev system. `dragon.internal` is the DNS domain on my dev servers, and `dragon` is the GitLab group I created there. It is how I tell my machines apart. It is not a product name, and it is not a name you need to reuse. Anywhere you see `dragon`, `dragon.internal`, or `dragon-team1`, put the name of your own environment.

## What I set up for one tenant

When I add a tenant, I create the same four things.

| What I create | Why |
|---|---|
| A GitLab group | That is the tenant. I put the users in that group. A parent group such as `dragon` can hold one subgroup per tenant. |
| A private GitLab project | The virtual machine files live here. Argo CD reads `main`. |
| An OpenShift project | The virtual machines, disks, and login Secret stay in this project. The network policy for the path you choose stays there too. |
| An Argo CD application | It pulls `overlay/` from that one Git URL and syncs it into that one OpenShift project. |

The next tenant gets the same four things again. I create a new deploy token for each GitLab project, with only `read_repository`. Argo CD uses that token. It does not log in as me, and team1's token cannot read team2's project.

I also create an Argo CD `AppProject` per tenant. The default project will accept any repository and any namespace. I do not want team1's application writing into team2.

On my GitLab, `main` is protected. I allow Maintainers to push and merge. Developers in the group push a branch and open a merge request, and I merge it.

## What the virtual machines look like

Each directory under `overlay/` is one virtual machine. `overlay/kustomization.yaml` is the list Argo CD builds, and that file has to be named `kustomization.yaml`. I add every new directory under `resources` in that file.

Each disk is 30 GiB, `ReadWriteOnce`, block, imported from `registry.redhat.io/rhel9/rhel-guest-image:9.8`. The guest password sits in a Secret called `breakglass` in the OpenShift project. I do not commit that password.

## Which network to follow

The GitLab project, the files, and the Argo CD application are the same either way. After the virtual machines are running, I did the networking two ways. Follow one of them. The guide has a section for each, and you can stop at the end of the one you pick.

| Way | What I did | When I would pick it |
|---|---|---|
| [Pod network](./guide.md#7-stay-on-the-pod-network) | The way I did it first. The guest NIC uses masquerade on the cluster pod network. Inside the operating system every guest shows `10.0.2.2`. The address the other guests use is on the virt-launcher pod. | You want the original path, and talking through the virt-launcher addresses is enough. |
| [Layer 2 network](./guide.md#8-use-a-layer-2-network-instead) | The other way. I left that first NIC in place and added a second NIC on `team-l2`, subnet `192.168.200.0/24`. Each guest gets an address I can see with `ip addr`. | You want an address inside the guest, on a network of your own. |

## How I locked it down

I isolated each tenant with the GitLab group, the OpenShift project, and the Argo CD project. On the pod-network path I add a `NetworkPolicy`. On the Layer 2 path I add a `MultiNetworkPolicy` for `team-l2`, and I keep the pod-network policy because that first NIC is still there. Inside the guest I use `firewalld`.

I looked at service mesh for this and left it out. A mesh is what I would add later if an application on the guests needed mutual TLS. It does not isolate the virt-launcher pods, and it does not see the Layer 2 NIC.

## Where to read

| In the guide | What I cover |
|---|---|
| [Before you start](./guide.md#before-you-start) | What I had running before I created a virtual machine. |
| [1. GitLab group and project](./guide.md#1-create-the-gitlab-group-and-project) | The group, the private project, protected `main`, and the deploy token. |
| [2. Virtual machine files](./guide.md#2-add-the-virtual-machine-files) | `vm1` and `vm2` under `overlay/`. |
| [3. OpenShift project and login](./guide.md#3-create-the-openshift-project-and-the-login-secret) | The GitOps label and the `breakglass` Secret. |
| [4. Connect the repository](./guide.md#4-connect-the-repository) | How I registered the private project in Argo CD. |
| [5. Create the application](./guide.md#5-create-the-application) | The sync, and the wait for the image import. |
| [6. Add another virtual machine](./guide.md#6-add-another-virtual-machine) | Adding a directory to `kustomization.yaml`. |
| [Choose a network](./guide.md#choose-a-network) | Where the two ways split. |
| [7. Pod network](./guide.md#7-stay-on-the-pod-network) | The way I did it first. Why every guest shows `10.0.2.2`, and the policy for that path. |
| [8. Layer 2 network](./guide.md#8-use-a-layer-2-network-instead) | The other way. `team-l2`, the second NIC, and the policy for that path. |
| [Troubleshooting](./guide.md#troubleshooting) | What I check if a step does not match. |
| [What I used on my dev servers](./guide.md#what-i-used-on-my-dev-servers) | Versions and names from my cluster. |
