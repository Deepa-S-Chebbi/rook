---
title: CSI Configuration
---

Starting with Rook v1.20, CSI drivers are managed by the
[ceph-csi-operator](https://github.com/ceph/ceph-csi-operator). This means CSI tuning is done
through CSI operator resources (`OperatorConfig`, `Driver`, and `ImageSet` ConfigMap), not by
editing legacy CSI keys in `rook-ceph-operator-config`.

This page focuses on admin-managed CSI settings and gives examples for:

- manifest-based workflow (`kubectl apply` / edit CRs)
- Helm workflow (`ceph-csi-drivers` chart values)

## OperatorConfig vs Driver

Many settings can be set on either resource. Use them as follows:

* **`OperatorConfig`** (`ceph-csi-operator-config`) — one per operator namespace. Set
    `spec.driverSpecDefaults` for defaults that apply to **all** CSI drivers (RBD, CephFS, NFS, and
    others), such as shared images, log level, controller replica count, or node plugin kubelet path.
* **`Driver`** — one CR per driver type (for example `rook-ceph.rbd.csi.ceph.com`). Use `spec` on
    a `Driver` to **override** those defaults for a single driver, or to set options that only apply
    to that driver (for example `deployCsiAddons` on RBD only, or `cephFsClientType` on CephFS).

Per the [ceph-csi-operator design](https://github.com/ceph/ceph-csi-operator/blob/main/docs/design/operator.md),
`OperatorConfig` holds operator-wide defaults; each `Driver` CR manages one driver instance and
allows per-driver customization. Driver `spec` fields take precedence over matching
`driverSpecDefaults` on `OperatorConfig`.

## Where to update settings

- **Manifest**: CSI resources in `deploy/examples/operator.yaml` (the section after the operator
    ConfigMap), plus `deploy/examples/csi-operator.yaml`.
- **Helm**: `ceph-csi-drivers` values (`operatorConfig.*`, `drivers.*`) and image overrides.

## CSI-Addons sidecar

Previously: `CSI_ENABLE_CSIADDONS` in `rook-ceph-operator-config`.
Now set `deployCsiAddons` on `OperatorConfig` or `Driver`.

```yaml
# OperatorConfig (manifest)
apiVersion: csi.ceph.io/v1
kind: OperatorConfig
metadata:
  name: ceph-csi-operator-config
  namespace: rook-ceph
spec:
  driverSpecDefaults:
    deployCsiAddons: true
```

```yaml
# ceph-csi-drivers Helm values
operatorConfig:
  driverSpecDefaults:
    deployCsiAddons: true
drivers:
  rbd:
    deployCsiAddons: true
```

## Custom container images

Previously: `CSI_*_IMAGE` keys in `rook-ceph-operator-config`.
Now use the `ImageSet` ConfigMap referenced by `OperatorConfig`.

```yaml
# ImageSet ConfigMap (manifest)
apiVersion: v1
kind: ConfigMap
metadata:
  name: rook-csi-operator-image-set-configmap
  namespace: rook-ceph
data:
  plugin: "quay.io/cephcsi/cephcsi:v3.16.2"
  provisioner: "registry.k8s.io/sig-storage/csi-provisioner:v6.1.1"
  attacher: "registry.k8s.io/sig-storage/csi-attacher:v4.11.0"
  resizer: "registry.k8s.io/sig-storage/csi-resizer:v2.1.0"
  snapshotter: "registry.k8s.io/sig-storage/csi-snapshotter:v8.5.0"
  registrar: "registry.k8s.io/sig-storage/csi-node-driver-registrar:v2.16.0"
  addons: "quay.io/csiaddons/k8s-sidecar:v0.14.0"
```

```yaml
# rook-ceph Helm values (renders ImageSet)
csi:
  cephcsi:
    repository: quay.io/cephcsi/cephcsi
    tag: v3.16.2
  provisioner:
    repository: registry.k8s.io/sig-storage/csi-provisioner
    tag: v6.1.1
```

Also see [Custom Images](custom-images.md).

## Controller replicas and strategy

Previously: `CSI_PROVISIONER_REPLICAS` in `rook-ceph-operator-config`.
Now use `controllerPlugin.replicas` and `controllerPlugin.deploymentStrategy`.

```yaml
# OperatorConfig (manifest)
spec:
  driverSpecDefaults:
    controllerPlugin:
      replicas: 2
      deploymentStrategy:
        type: Recreate
```

```yaml
# ceph-csi-drivers Helm values
operatorConfig:
  driverSpecDefaults:
    controllerPlugin:
      replicas: 2
      deploymentStrategy:
        type: Recreate
```

## CephFS client type (kernel vs FUSE)

Previously: `CSI_FORCE_CEPHFS_KERNEL_CLIENT` in `rook-ceph-operator-config`.
Now use `cephFsClientType` on `OperatorConfig` or the CephFS `Driver`.

```yaml
# Driver-specific override (manifest)
apiVersion: csi.ceph.io/v1
kind: Driver
metadata:
  name: rook-ceph.cephfs.csi.ceph.com
  namespace: rook-ceph
spec:
  cephFsClientType: fuse
```

```yaml
# ceph-csi-drivers Helm values
drivers:
  cephfs:
    cephFsClientType: fuse
```

## Driver name / provisioner prefix

Previously: `CSI_DRIVER_NAME_PREFIX` in `rook-ceph-operator-config`.
Now the `Driver` CR `metadata.name` is the provisioner name used in StorageClasses and
VolumeSnapshotClasses.

```yaml
apiVersion: csi.ceph.io/v1
kind: Driver
metadata:
  name: my-prefix.rbd.csi.ceph.com
  namespace: rook-ceph
spec:
  controllerPlugin: {}
  nodePlugin:
    updateStrategy:
      type: RollingUpdate
```

```yaml
# ceph-csi-drivers Helm values
drivers:
  rbd:
    name: my-prefix.rbd.csi.ceph.com
```

## Enable NFS CSI driver

Previously: NFS CSI deployment was reconciled by the Rook operator.
Now create the NFS `Driver` CR (or set `drivers.nfs.enabled` in Helm).

```console
kubectl apply -f deploy/examples/csi/nfs/driver.yaml
```

```yaml
# ceph-csi-drivers Helm values
drivers:
  nfs:
    enabled: true
    name: rook-ceph.nfs.csi.ceph.com
```

## Node plugin kubelet path and SELinux host mount

Previously: `CSI_KUBELET_DIR_PATH` and `CSI_PLUGIN_ENABLE_SELINUX_HOST_MOUNT` in
`rook-ceph-operator-config`.
Now use `nodePlugin.kubeletDirPath` and `nodePlugin.enableSeLinuxHostMount`.

```yaml
# OperatorConfig (manifest)
spec:
  driverSpecDefaults:
    nodePlugin:
      kubeletDirPath: /var/lib/kubelet
      enableSeLinuxHostMount: true
```

```yaml
# ceph-csi-drivers Helm values
operatorConfig:
  driverSpecDefaults:
    nodePlugin:
      kubeletDirPath: /var/lib/kubelet
      enableSeLinuxHostMount: true
```

## What stays outside this page

Some CSI-related behavior is still driven by Rook-managed cluster state (for example parts of
`CephCluster.spec.csi`, `CephConnection`, and `ClientProfile`). Use this page for direct
ceph-csi-operator tuning of driver deployment/runtime behavior.

## All settings reference

For the complete list of ceph-csi-operator chart settings, see:
[Ceph-CSI Drivers chart configuration](https://github.com/ceph/ceph-csi-operator/blob/main/docs/helm-charts/drivers-chart.md#configuration).
