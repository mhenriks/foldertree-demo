# Combined Demo: Folder Controller + Fine-Grained VM RBAC

## Overview

This demo shows how the Kubernetes Folder controller and the KubeVirt
RBAC Webhook work together to provide scalable, hierarchical RBAC with
fine-grained VM permissions. We model a simple organization with three
teams, two environments, and demonstrate that permissions flow down the
folder hierarchy and are enforced at the VM field level.

**Scenario:** Acme Corp has:

- A **platform team** that needs full VM access everywhere
- An **ops team** that restarts production VMs but should not reconfigure them
- A **dev team** that has full VM access in development only

```
acme-corp
├── production  (ops-team: lifecycle-admin, propagates)
│   ├── prod-web namespace
│   └── prod-api namespace
└── development (dev-team: full-admin)
    └── dev-sandbox namespace

platform-team: full-admin at root (propagates everywhere)
```

---

## Prerequisites

- A Kubernetes cluster (Kind, minikube, or a real cluster)
- KubeVirt installed and running
- cert-manager installed
- `kubectl` configured with cluster-admin access

### Install cert-manager (if not already installed)

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.16.0/cert-manager.yaml
kubectl wait --for=condition=Available deployment/cert-manager-webhook \
  -n cert-manager --timeout=120s
```

### Verify KubeVirt is running

```bash
kubectl get kubevirt -n kubevirt
```

---

## Step 1: Install Both Projects

### Install the KubeVirt RBAC Webhook

```bash
kubectl apply -f https://github.com/mhenriks/kubevirt-rbac-webhook/releases/latest/download/install.yaml
```

### Install the Folder Controller

```bash
kubectl apply -f https://github.com/mhenriks/kubernetes-folder-controller/releases/latest/download/install.yaml
```

### Wait for both to be ready

```bash
kubectl wait --for=condition=Available deployment/controller-manager \
  -n kubevirt-rbac-webhook-system --timeout=120s

kubectl wait --for=condition=Available deployment/folder-controller-manager \
  -n folder-system --timeout=120s
```

### Verify the fine-grained ClusterRoles exist

```bash
kubectl get clusterroles | grep kubevirt.io:vm-
```

Expected output:

```
kubevirt.io:vm-cdrom-user
kubevirt.io:vm-compute-admin
kubevirt.io:vm-devices-admin
kubevirt.io:vm-full-admin
kubevirt.io:vm-lifecycle-admin
kubevirt.io:vm-network-admin
kubevirt.io:vm-storage-admin
```

These ClusterRoles are installed by the webhook. Next we will use
the Folder controller to distribute them across our organization.

---

## Step 2: Create Namespaces and a Test VM

### Create the namespaces

```bash
kubectl create namespace prod-web
kubectl create namespace prod-api
kubectl create namespace dev-sandbox
```

### Create a simple VM in prod-web

This is the VM our ops user will try to manage.

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: web-server
  namespace: prod-web
spec:
  runStrategy: Halted
  template:
    metadata:
      labels:
        app: web-server
    spec:
      domain:
        resources:
          requests:
            memory: 512Mi
        devices:
          disks:
            - name: rootdisk
              disk:
                bus: virtio
          interfaces:
            - name: default
              masquerade: {}
        machine:
          type: q35
      networks:
        - name: default
          pod: {}
      volumes:
        - name: rootdisk
          containerDisk:
            image: quay.io/containerdisks/fedora:latest
EOF
```

### Create a simple VM in dev-sandbox

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: dev-workstation
  namespace: dev-sandbox
spec:
  runStrategy: Halted
  template:
    metadata:
      labels:
        app: dev-workstation
    spec:
      domain:
        resources:
          requests:
            memory: 512Mi
        devices:
          disks:
            - name: rootdisk
              disk:
                bus: virtio
          interfaces:
            - name: default
              masquerade: {}
        machine:
          type: q35
      networks:
        - name: default
          pod: {}
      volumes:
        - name: rootdisk
          containerDisk:
            image: quay.io/containerdisks/fedora:latest
EOF
```

---

## Step 3: Create the Folder

This is the key resource. One YAML defines our entire organizational
permission structure. The Folder controller will automatically create
RoleBindings in each namespace.

Note how we reference the `kubevirt.io:vm-*` ClusterRoles that were
installed by the webhook. The Folder controller distributes them; the
webhook enforces them.

```bash
kubectl apply -f - <<'EOF'
apiVersion: rbac.kubevirt.io/v1alpha1
kind: Folder
metadata:
  name: acme-corp
spec:
  folders:
    # Root folder: platform team gets full VM admin everywhere
    - name: root
      roleBindingTemplates:
        - name: platform-full-admin
          propagate: true
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-full-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: platform-admin
              apiGroup: rbac.authorization.k8s.io

    # Production folder: ops team can restart VMs (lifecycle only)
    - name: production
      parent: root
      roleBindingTemplates:
        - name: ops-lifecycle
          propagate: true
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-lifecycle-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: ops-user
              apiGroup: rbac.authorization.k8s.io

    # Prod-web leaf: namespace assignment
    - name: prod-web
      parent: production
      namespaces:
        - prod-web

    # Prod-api leaf: namespace assignment
    - name: prod-api
      parent: production
      namespaces:
        - prod-api

    # Development folder: dev team gets full VM admin
    - name: development
      parent: root
      namespaces:
        - dev-sandbox
      roleBindingTemplates:
        - name: dev-full-admin
          propagate: false
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-full-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: dev-user
              apiGroup: rbac.authorization.k8s.io
EOF
```

---

## Step 4: Verify the Generated RoleBindings

The Folder controller should have created RoleBindings automatically.
Let's inspect them.

### Check prod-web namespace

```bash
kubectl get rolebindings -n prod-web
```

Expected: two RoleBindings created by the controller:

- `folder-acme-corp-platform-full-admin` → `kubevirt.io:vm-full-admin` for `platform-admin`
  (inherited from root, propagate: true)
- `folder-acme-corp-ops-lifecycle` → `kubevirt.io:vm-lifecycle-admin` for `ops-user`
  (inherited from production, propagate: true)

### Check prod-api namespace

```bash
kubectl get rolebindings -n prod-api
```

Expected: same two RoleBindings (both inherited through the hierarchy).

### Check dev-sandbox namespace

```bash
kubectl get rolebindings -n dev-sandbox
```

Expected: two RoleBindings:

- `folder-acme-corp-platform-full-admin` → `kubevirt.io:vm-full-admin` for `platform-admin`
  (inherited from root)
- `folder-acme-corp-dev-full-admin` → `kubevirt.io:vm-full-admin` for `dev-user`
  (direct, from development folder)

### Inspect a specific RoleBinding

```bash
kubectl get rolebinding folder-acme-corp-ops-lifecycle -n prod-web -o yaml
```

Notice the owner reference pointing back to the Folder resource. If
the Folder is deleted, all generated RoleBindings are cleaned up
automatically.

**Key point:** We defined permissions once in the Folder resource. The
controller created 6 RoleBindings across 3 namespaces. In a real
organization with dozens of teams and hundreds of namespaces, this
eliminates a massive amount of manual RBAC management.

---

## Step 5: Test Fine-Grained Permissions

Now the interesting part. The RoleBindings are in place. Let's see
what each user can and cannot do when they try to modify VMs.

We use `kubectl --as=<user>` to impersonate each user.

### 5a: ops-user starts a VM (ALLOWED)

The ops user has `vm-lifecycle-admin` in production namespaces. Starting
a VM changes `spec.runStrategy`, which is a lifecycle field.

```bash
kubectl --as=ops-user patch vm web-server -n prod-web \
  --type merge -p '{"spec":{"runStrategy":"Always"}}'
```

**Expected: Success.** The webhook sees that `spec.runStrategy` changed,
checks if `ops-user` has `vm-lifecycle-admin` in `prod-web`, finds the
RoleBinding created by the Folder controller, and allows it.

### 5b: ops-user adds a disk (DENIED)

The ops user does NOT have `vm-storage-admin`. Adding a disk is a
storage change.

```bash
kubectl --as=ops-user patch vm web-server -n prod-web \
  --type json -p '[
    {"op":"add","path":"/spec/template/spec/domain/devices/disks/-",
     "value":{"name":"data-disk","disk":{"bus":"virtio"}}},
    {"op":"add","path":"/spec/template/spec/volumes/-",
     "value":{"name":"data-disk","emptyDisk":{"capacity":"1Gi"}}}
  ]'
```

**Expected: Denied.** The webhook detects disk/volume changes, checks
for `vm-storage-admin`, and rejects the request. The error message
tells the user exactly which permission they're missing.

### 5c: ops-user changes memory (DENIED)

The ops user does NOT have `vm-compute-admin`.

```bash
kubectl --as=ops-user patch vm web-server -n prod-web \
  --type json -p '[
    {"op":"replace","path":"/spec/template/spec/domain/resources/requests/memory",
     "value":"1Gi"}
  ]'
```

**Expected: Denied.** Compute changes require `vm-compute-admin`.

### 5d: ops-user tries to modify a dev VM (DENIED)

The ops user has no permissions in dev-sandbox at all. The Folder
controller only placed their RoleBindings in production namespaces.

```bash
kubectl --as=ops-user patch vm dev-workstation -n dev-sandbox \
  --type merge -p '{"spec":{"runStrategy":"Always"}}'
```

**Expected: Denied.** No RoleBinding exists for `ops-user` in
`dev-sandbox`, so standard Kubernetes RBAC denies the request before
the webhook is even involved.

### 5e: dev-user does everything in dev (ALLOWED)

The dev user has `vm-full-admin` in dev-sandbox. They can make any
change.

```bash
# Start the VM
kubectl --as=dev-user patch vm dev-workstation -n dev-sandbox \
  --type merge -p '{"spec":{"runStrategy":"Always"}}'

# Add a disk
kubectl --as=dev-user patch vm dev-workstation -n dev-sandbox \
  --type json -p '[
    {"op":"add","path":"/spec/template/spec/domain/devices/disks/-",
     "value":{"name":"data-disk","disk":{"bus":"virtio"}}},
    {"op":"add","path":"/spec/template/spec/volumes/-",
     "value":{"name":"data-disk","emptyDisk":{"capacity":"1Gi"}}}
  ]'

# Change memory
kubectl --as=dev-user patch vm dev-workstation -n dev-sandbox \
  --type json -p '[
    {"op":"replace","path":"/spec/template/spec/domain/resources/requests/memory",
     "value":"2Gi"}
  ]'
```

**Expected: All succeed.** `vm-full-admin` grants unrestricted access.

### 5f: dev-user cannot touch production (DENIED)

```bash
kubectl --as=dev-user patch vm web-server -n prod-web \
  --type merge -p '{"spec":{"runStrategy":"Always"}}'
```

**Expected: Denied.** No RoleBinding for `dev-user` in `prod-web`.

---

## Step 6: Delegated Administration (Scoped to Your Subtree)

The Folder controller supports delegated administration. A folder admin
can modify their part of the hierarchy — adding permissions they already
hold — but cannot touch other subtrees. This is enforced by the
validating webhook.

First, let's add `prod-admin` as an admin of the production subtree
and give them permission to update the Folder CRD:

```bash
# Re-apply the Folder with prod-admin added to production
# (new line marked with ← NEW)
kubectl apply -f - <<'EOF'
apiVersion: rbac.kubevirt.io/v1alpha1
kind: Folder
metadata:
  name: acme-corp
spec:
  folders:
    - name: root
      roleBindingTemplates:
        - name: platform-full-admin
          propagate: true
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-full-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: platform-admin
              apiGroup: rbac.authorization.k8s.io

    - name: production
      parent: root
      roleBindingTemplates:
        - name: ops-lifecycle
          propagate: true
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-lifecycle-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: ops-user
              apiGroup: rbac.authorization.k8s.io
        - name: prod-admin                              # ← NEW
          propagate: true                                # ← NEW
          roleRef:                                       # ← NEW
            kind: ClusterRole                            # ← NEW
            name: admin                                  # ← NEW
            apiGroup: rbac.authorization.k8s.io          # ← NEW
          subjects:                                      # ← NEW
            - kind: User                                 # ← NEW
              name: prod-admin                           # ← NEW
              apiGroup: rbac.authorization.k8s.io        # ← NEW

    - name: prod-web
      parent: production
      namespaces:
        - prod-web

    - name: prod-api
      parent: production
      namespaces:
        - prod-api

    - name: development
      parent: root
      namespaces:
        - dev-sandbox
      roleBindingTemplates:
        - name: dev-full-admin
          propagate: false
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-full-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: dev-user
              apiGroup: rbac.authorization.k8s.io
EOF

# Allow prod-admin to update the Folder resource itself
# (this is the only manual step — the Folder controller manages
# namespace-level RBAC, but CRD-level access is cluster-scoped)
kubectl create clusterrole folder-editor \
  --verb=get,list,watch,update,patch \
  --resource=folders.rbac.kubevirt.io

kubectl create clusterrolebinding prod-admin-folder \
  --clusterrole=folder-editor \
  --user=prod-admin
```

Verify that `prod-admin` now has admin RoleBindings in production
namespaces (created by the Folder controller):

```bash
kubectl get rolebindings -n prod-web | grep prod-admin
kubectl get rolebindings -n prod-api | grep prod-admin
```

### 6a: prod-admin adds a viewer to their production subtree (ALLOWED)

The prod-admin has `admin` in production namespaces, so they can grant
`view` (a subset of what they have) to someone in their subtree. Here
they add `prod-viewer` to the production folder:

```bash
kubectl --as=prod-admin apply -f - <<'EOF'
apiVersion: rbac.kubevirt.io/v1alpha1
kind: Folder
metadata:
  name: acme-corp
spec:
  folders:
    - name: root
      roleBindingTemplates:
        - name: platform-full-admin
          propagate: true
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-full-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: platform-admin
              apiGroup: rbac.authorization.k8s.io

    - name: production
      parent: root
      roleBindingTemplates:
        - name: ops-lifecycle
          propagate: true
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-lifecycle-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: ops-user
              apiGroup: rbac.authorization.k8s.io
        - name: prod-admin
          propagate: true
          roleRef:
            kind: ClusterRole
            name: admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: prod-admin
              apiGroup: rbac.authorization.k8s.io
        - name: prod-viewer                             # ← NEW
          propagate: true                                # ← NEW
          roleRef:                                       # ← NEW
            kind: ClusterRole                            # ← NEW
            name: view                                   # ← NEW
            apiGroup: rbac.authorization.k8s.io          # ← NEW
          subjects:                                      # ← NEW
            - kind: User                                 # ← NEW
              name: auditor                              # ← NEW
              apiGroup: rbac.authorization.k8s.io        # ← NEW

    - name: prod-web
      parent: production
      namespaces:
        - prod-web

    - name: prod-api
      parent: production
      namespaces:
        - prod-api

    - name: development
      parent: root
      namespaces:
        - dev-sandbox
      roleBindingTemplates:
        - name: dev-full-admin
          propagate: false
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-full-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: dev-user
              apiGroup: rbac.authorization.k8s.io
EOF
```

**Expected: Success.** The prod-admin has `admin` in the production
namespaces, which includes everything in `view`. The webhook confirms
this via SubjectAccessReview and allows the change.

### 6b: prod-admin tries to modify the development subtree (DENIED)

The same prod-admin tries to add a role binding template to the
development folder — where they have no access:

```bash
kubectl --as=prod-admin apply -f - <<'EOF'
apiVersion: rbac.kubevirt.io/v1alpha1
kind: Folder
metadata:
  name: acme-corp
spec:
  folders:
    - name: root
      roleBindingTemplates:
        - name: platform-full-admin
          propagate: true
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-full-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: platform-admin
              apiGroup: rbac.authorization.k8s.io

    - name: production
      parent: root
      roleBindingTemplates:
        - name: ops-lifecycle
          propagate: true
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-lifecycle-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: ops-user
              apiGroup: rbac.authorization.k8s.io
        - name: prod-admin
          propagate: true
          roleRef:
            kind: ClusterRole
            name: admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: prod-admin
              apiGroup: rbac.authorization.k8s.io
        - name: prod-viewer
          propagate: true
          roleRef:
            kind: ClusterRole
            name: view
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: auditor
              apiGroup: rbac.authorization.k8s.io

    - name: prod-web
      parent: production
      namespaces:
        - prod-web

    - name: prod-api
      parent: production
      namespaces:
        - prod-api

    - name: development
      parent: root
      namespaces:
        - dev-sandbox
      roleBindingTemplates:
        - name: dev-full-admin
          propagate: false
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-full-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: dev-user
              apiGroup: rbac.authorization.k8s.io
        - name: sneaky-admin                             # ← NEW (attempting escalation)
          propagate: false                                # ← NEW
          roleRef:                                       # ← NEW
            kind: ClusterRole                            # ← NEW
            name: admin                                  # ← NEW
            apiGroup: rbac.authorization.k8s.io          # ← NEW
          subjects:                                      # ← NEW
            - kind: User                                 # ← NEW
              name: prod-admin                           # ← NEW
              apiGroup: rbac.authorization.k8s.io        # ← NEW
EOF
```

**Expected: Denied.** The prod-admin does not have `admin` in the
`dev-sandbox` namespace, so the webhook rejects this as a privilege
escalation. They cannot use the Folder resource to grant themselves
access to namespaces outside their authority.

### 6c: prod-admin tries to grant permissions they don't have (DENIED)

Even within their own subtree, prod-admin cannot grant permissions
beyond what they possess:

```bash
kubectl --as=prod-admin apply -f - <<'EOF'
apiVersion: rbac.kubevirt.io/v1alpha1
kind: Folder
metadata:
  name: acme-corp
spec:
  folders:
    - name: root
      roleBindingTemplates:
        - name: platform-full-admin
          propagate: true
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-full-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: platform-admin
              apiGroup: rbac.authorization.k8s.io

    - name: production
      parent: root
      roleBindingTemplates:
        - name: ops-lifecycle
          propagate: true
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-lifecycle-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: ops-user
              apiGroup: rbac.authorization.k8s.io
        - name: prod-admin
          propagate: true
          roleRef:
            kind: ClusterRole
            name: admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: prod-admin
              apiGroup: rbac.authorization.k8s.io
        - name: prod-viewer
          propagate: true
          roleRef:
            kind: ClusterRole
            name: view
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: auditor
              apiGroup: rbac.authorization.k8s.io
        - name: prod-cluster-admin                       # ← NEW (attempting escalation)
          propagate: true                                # ← NEW
          roleRef:                                       # ← NEW
            kind: ClusterRole                            # ← NEW
            name: cluster-admin                          # ← NEW
            apiGroup: rbac.authorization.k8s.io          # ← NEW
          subjects:                                      # ← NEW
            - kind: User                                 # ← NEW
              name: prod-admin                           # ← NEW
              apiGroup: rbac.authorization.k8s.io        # ← NEW

    - name: prod-web
      parent: production
      namespaces:
        - prod-web

    - name: prod-api
      parent: production
      namespaces:
        - prod-api

    - name: development
      parent: root
      namespaces:
        - dev-sandbox
      roleBindingTemplates:
        - name: dev-full-admin
          propagate: false
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-full-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: dev-user
              apiGroup: rbac.authorization.k8s.io
EOF
```

**Expected: Denied.** The prod-admin has `admin` but not
`cluster-admin`. You can only grant what you have.

**Key point:** The Folder controller enables safe delegation. Subtree
owners can manage their own permissions without cluster-admin
involvement, and the webhook guarantees they can't exceed their
authority.

---

## Step 7: Modify Permissions (Live)

One of the biggest advantages of the Folder controller is how easy it
is to change the permission structure. Let's say the ops team now also
needs to manage CD-ROMs in production (to mount ISO images for
troubleshooting).

### Add CD-ROM permissions for ops in production

We re-apply the Folder with `ops-cdrom` added to production:

```bash
kubectl apply -f - <<'EOF'
apiVersion: rbac.kubevirt.io/v1alpha1
kind: Folder
metadata:
  name: acme-corp
spec:
  folders:
    - name: root
      roleBindingTemplates:
        - name: platform-full-admin
          propagate: true
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-full-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: platform-admin
              apiGroup: rbac.authorization.k8s.io

    - name: production
      parent: root
      roleBindingTemplates:
        - name: ops-lifecycle
          propagate: true
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-lifecycle-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: ops-user
              apiGroup: rbac.authorization.k8s.io
        - name: prod-admin
          propagate: true
          roleRef:
            kind: ClusterRole
            name: admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: prod-admin
              apiGroup: rbac.authorization.k8s.io
        - name: prod-viewer
          propagate: true
          roleRef:
            kind: ClusterRole
            name: view
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: auditor
              apiGroup: rbac.authorization.k8s.io
        - name: ops-cdrom                                # ← NEW
          propagate: true                                # ← NEW
          roleRef:                                       # ← NEW
            kind: ClusterRole                            # ← NEW
            name: kubevirt.io:vm-cdrom-user              # ← NEW
            apiGroup: rbac.authorization.k8s.io          # ← NEW
          subjects:                                      # ← NEW
            - kind: User                                 # ← NEW
              name: ops-user                             # ← NEW
              apiGroup: rbac.authorization.k8s.io        # ← NEW

    - name: prod-web
      parent: production
      namespaces:
        - prod-web

    - name: prod-api
      parent: production
      namespaces:
        - prod-api

    - name: development
      parent: root
      namespaces:
        - dev-sandbox
      roleBindingTemplates:
        - name: dev-full-admin
          propagate: false
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-full-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: dev-user
              apiGroup: rbac.authorization.k8s.io
EOF
```

### Verify new RoleBindings appeared

```bash
kubectl get rolebindings -n prod-web
kubectl get rolebindings -n prod-api
```

A new `folder-acme-corp-ops-cdrom` RoleBinding should appear in
both production namespaces automatically. No need to touch each
namespace individually.

---

## Step 8: Add a New Namespace (Live)

A new production service is being deployed. We need a `prod-payments`
namespace that automatically inherits all production permissions.

```bash
# Create the namespace
kubectl create namespace prod-payments

# Add a new folder entry under production — just append to the YAML and re-apply
kubectl apply -f - <<'EOF'
apiVersion: rbac.kubevirt.io/v1alpha1
kind: Folder
metadata:
  name: acme-corp
spec:
  folders:
    - name: root
      roleBindingTemplates:
        - name: platform-full-admin
          propagate: true
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-full-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: platform-admin
              apiGroup: rbac.authorization.k8s.io

    - name: production
      parent: root
      roleBindingTemplates:
        - name: ops-lifecycle
          propagate: true
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-lifecycle-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: ops-user
              apiGroup: rbac.authorization.k8s.io
        - name: prod-admin
          propagate: true
          roleRef:
            kind: ClusterRole
            name: admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: prod-admin
              apiGroup: rbac.authorization.k8s.io
        - name: prod-viewer
          propagate: true
          roleRef:
            kind: ClusterRole
            name: view
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: auditor
              apiGroup: rbac.authorization.k8s.io
        - name: ops-cdrom
          propagate: true
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-cdrom-user
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: ops-user
              apiGroup: rbac.authorization.k8s.io

    - name: prod-web
      parent: production
      namespaces:
        - prod-web

    - name: prod-api
      parent: production
      namespaces:
        - prod-api

    - name: prod-payments                                # ← NEW
      parent: production                                 # ← NEW
      namespaces:                                        # ← NEW
        - prod-payments                                  # ← NEW

    - name: development
      parent: root
      namespaces:
        - dev-sandbox
      roleBindingTemplates:
        - name: dev-full-admin
          propagate: false
          roleRef:
            kind: ClusterRole
            name: kubevirt.io:vm-full-admin
            apiGroup: rbac.authorization.k8s.io
          subjects:
            - kind: User
              name: dev-user
              apiGroup: rbac.authorization.k8s.io
EOF
```

### Verify permissions are inherited

```bash
kubectl get rolebindings -n prod-payments
```

Expected: all production-scoped RoleBindings appear automatically —
inherited from root and production folders:

- `folder-acme-corp-platform-full-admin` (from root)
- `folder-acme-corp-ops-lifecycle` (from production)
- `folder-acme-corp-prod-admin` (from production, added in Step 6)
- `folder-acme-corp-prod-viewer` (from production, added in Step 6a)
- `folder-acme-corp-ops-cdrom` (from production, added in Step 7)

To verify the permissions actually work, create a VM in this namespace
and test the same lifecycle patch:

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: payments-server
  namespace: prod-payments
spec:
  runStrategy: Halted
  template:
    metadata:
      labels:
        app: payments-server
    spec:
      domain:
        resources:
          requests:
            memory: 512Mi
        devices:
          disks:
            - name: rootdisk
              disk:
                bus: virtio
          interfaces:
            - name: default
              masquerade: {}
        machine:
          type: q35
      networks:
        - name: default
          pod: {}
      volumes:
        - name: rootdisk
          containerDisk:
            image: quay.io/containerdisks/fedora:latest
EOF

# ops-user can restart VMs here too — permissions inherited automatically
kubectl --as=ops-user patch vm payments-server -n prod-payments \
  --type merge -p '{"spec":{"runStrategy":"Always"}}'
```

**Expected: Success.** The ops-user inherited `vm-lifecycle-admin` in
`prod-payments` without anyone creating a RoleBinding manually.

---

## Summary Table

| User | Namespace | Start/Stop VM | Add Disk | Change Memory | Change Network |
|------|-----------|:---:|:---:|:---:|:---:|
| platform-admin | prod-web | YES | YES | YES | YES |
| platform-admin | dev-sandbox | YES | YES | YES | YES |
| ops-user | prod-web | YES | NO | NO | NO |
| ops-user | prod-api | YES | NO | NO | NO |
| ops-user | dev-sandbox | NO | NO | NO | NO |
| dev-user | dev-sandbox | YES | YES | YES | YES |
| dev-user | prod-web | NO | NO | NO | NO |

---

## Cleanup

```bash
kubectl delete folder acme-corp
kubectl delete vm web-server -n prod-web
kubectl delete vm dev-workstation -n dev-sandbox
kubectl delete vm payments-server -n prod-payments
kubectl delete clusterrolebinding prod-admin-folder
kubectl delete clusterrole folder-editor
kubectl delete namespace prod-web prod-api dev-sandbox prod-payments
```

Deleting the Folder resource automatically removes all generated
RoleBindings (via owner references). The ClusterRole and
ClusterRoleBinding for Folder CRD access need to be cleaned up
separately since they're not managed by the controller.

---

## Key Takeaways

1. **The Folder controller replaces manual RoleBinding management.**
   Define your org structure once; the controller handles the rest.
   Adding a namespace or changing a team's permissions is a one-line
   patch.

2. **The RBAC webhook enforces field-level permissions.** Users can be
   given exactly the VM operations they need — no more, no less.

3. **They compose naturally.** The Folder controller distributes the
   fine-grained ClusterRoles across the organizational hierarchy. The
   webhook enforces them at the VM level. Neither project needs to
   know about the other.

4. **Backwards compatible.** Existing users with standard Kubernetes
   RBAC are unaffected. Fine-grained restrictions only activate when
   you opt in by assigning the specific ClusterRoles.
