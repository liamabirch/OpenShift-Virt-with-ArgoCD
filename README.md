# How I manage OpenShift virtual machines with GitOps

This is a guide to follow what I did on my dev servers. The clicks and the YAML are in [guide.md](./guide.md).

I run a single-node OpenShift 4.22 cluster, `sno.dragon.internal`. GitLab is `git01.dragon.internal`, and people sign in with IdM for `dragon.internal`. I created a private GitLab project for one tenant, an OpenShift project, a service account that Argo CD syncs as, and an application that reads only that Git project. If you try this, swap in your own Git host, group name, OpenShift project, and storage class. The names from my dev servers are written down at the end of the guide so you can see a working example. Use yours.

## Why the name is dragon

If you are wondering why so many names say `dragon`, that is my dev system. `dragon.internal` is the DNS domain on my dev servers, and `dragon` is the GitLab group I created there. It is how I tell my machines apart. It is not a product name, and it is not a name you need to reuse. Anywhere you see `dragon`, `dragon.internal`, or `dragon-team2`, put the name of your own environment.

## What I set up for one tenant

When I add a tenant, I create the same set of things.

| What I create | Why |
|---|---|
| A GitLab group | That is the tenant. I put the users in that group. A parent group such as `dragon` can hold one subgroup per tenant. |
| A private GitLab project | The virtual machine files live here. Argo CD reads `main` with a deploy token for that project only. |
| An OpenShift project | The virtual machines, disks, and login Secret stay in this project. |
| A service account and a role binding | The service account is who the sync runs as. The binding grants it `edit` in this project. I do not create a token for it, and I do not give that token to a person. |
| An Argo CD project | It allows one Git URL, one namespace, and names that service account. |
| An Argo CD application | It pulls `overlay/` from that Git URL and syncs it into that OpenShift project. |

The next tenant gets the same set again. team1's deploy token cannot read team2's project, and team1's service account cannot change objects in team2.

On my GitLab, `main` is protected. I allow Maintainers to push and merge. Developers in the group push a branch and open a merge request, and I merge it.

## What the virtual machines look like

Each directory under `overlay/` is one virtual machine. `overlay/kustomization.yaml` is the list Argo CD builds, and that file has to be named `kustomization.yaml`. I add every new directory under `resources` in that file.

Each disk is 30 GiB, `ReadWriteOnce`, block, imported from `registry.redhat.io/rhel9/rhel-guest-image:9.8`. The guest password sits in a Secret called `breakglass` in the OpenShift project. I do not commit that password.

## Which network to follow

The GitLab project, the files, and the Argo CD application are the same either way. After the virtual machines are running, I did the networking two ways. Follow one of them. The guide has a section for each, and you can stop at the end of the one you pick.

| Way | What I did | When I would pick it |
|---|---|---|
| [Pod network](./guide.md#8-stay-on-the-pod-network) | The way I did it first. The guest NIC uses masquerade on the cluster pod network. Inside the operating system every guest shows `10.0.2.2`. The address the other guests use is on the virt-launcher pod. | You want the original path, and talking through the virt-launcher addresses is enough. |
| [Layer 2 network](./guide.md#9-use-a-layer-2-network-instead) | The other way. I left that first NIC in place and added a second NIC on `team-l2`, subnet `192.168.200.0/24`. Each guest gets an address I can see with `ip addr`. | You want an address inside the guest, on a network of your own. |

## How I locked it down

I isolated each tenant with the GitLab project, the OpenShift project, the service account, and the Argo CD project. On the pod-network path I add a `NetworkPolicy`. On the Layer 2 path I add a `MultiNetworkPolicy` for `team-l2`, and I keep the pod-network policy because that first NIC is still there. Inside the guest I use `firewalld`. A person's console access is a separate role binding on their group.

I looked at service mesh for this and left it out. A mesh is what I would add later if an application on the guests needed mutual TLS. It does not isolate the virt-launcher pods, and it does not see the Layer 2 NIC.

## Where to read

| In the guide | What I cover |
|---|---|
| [Before you start](./guide.md#before-you-start) | What I had running before I created a virtual machine. |
| [1. GitLab group and project](./guide.md#1-create-the-gitlab-group-and-project) | The group, the private project, protected `main`, and the deploy token. |
| [2. Virtual machine files](./guide.md#2-add-the-virtual-machine-files) | `vm1` and `vm2` under `overlay/`. |
| [3. OpenShift project, service account, and login](./guide.md#3-create-the-openshift-project-the-service-account-and-the-login-secret) | The namespace label, the service account, the `edit` binding, and the `breakglass` Secret. The console steps and the YAML are both there. |
| [4. Argo CD project](./guide.md#4-create-the-argo-cd-project) | Impersonation, once per GitOps instance, and the project that syncs as the service account. |
| [5. Connect the repository](./guide.md#5-connect-the-repository) | How I registered the private project in Argo CD. |
| [6. Create the application](./guide.md#6-create-the-application) | The sync, and the wait for the image import. |
| [7. Add another virtual machine](./guide.md#7-add-another-virtual-machine) | Adding a directory to `kustomization.yaml`. |
| [Choose a network](./guide.md#choose-a-network) | Where the two ways split. |
| [8. Pod network](./guide.md#8-stay-on-the-pod-network) | The way I did it first. Why every guest shows `10.0.2.2`, and the policy for that path. |
| [9. Layer 2 network](./guide.md#9-use-a-layer-2-network-instead) | The other way. `team-l2`, the second NIC, and the policy for that path. |
| [Troubleshooting](./guide.md#troubleshooting) | What I check if a step does not match. |
| [What I used on my dev servers](./guide.md#what-i-used-on-my-dev-servers) | Versions and names from my cluster. |
