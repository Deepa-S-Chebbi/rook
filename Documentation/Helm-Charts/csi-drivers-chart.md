---
title: Ceph-CSI Driver Helm Chart
---

To configure the Ceph-CSI drivers, Rook requires the installation of the [Ceph-CSI Driver chart](https://github.com/ceph/ceph-csi-operator/blob/main/docs/helm-charts/drivers-chart.md). This chart configures the CSI drivers to provision and mount volumes to make available the Ceph storage to your applications.

CSI deployment is admin-managed through the ceph-csi-operator. For manifest-based examples and
setting details, see [CSI Configuration](../Storage-Configuration/Ceph-CSI/csi-configuration.md).

## Prerequisites

* The `rook-ceph` chart must be installed before the Ceph-CSI drivers chart, to install the required Ceph-CSI operator and CRDs.

## Installing

The Ceph-CSI drivers Helm chart installs the resources needed for [ceph-csi](https://github.com/ceph/ceph-csi) to run under the ceph-csi-operator.

The `helm install` command deploys the drivers in the default configuration from the chart. For more configuration options, see the [Ceph-CSI Drivers Configuration](https://github.com/ceph/ceph-csi-operator/blob/main/docs/helm-charts/drivers-chart.md#configuration).

Ceph-CSI publishes the drivers chart from the `ceph-csi-operator` Helm repository.

```console
helm repo add ceph-csi-operator https://ceph.github.io/ceph-csi-operator
helm install ceph-csi-drivers --namespace rook-ceph ceph-csi-operator/ceph-csi-drivers
```

## Common settings examples

Create a values file (for example `csi-driver-values.yaml`) and install/upgrade with:

```console
helm upgrade --install ceph-csi-drivers --namespace rook-ceph \
  ceph-csi-operator/ceph-csi-drivers -f csi-driver-values.yaml
```

### Enable CSI-Addons sidecar

```yaml
operatorConfig:
  driverSpecDefaults:
    deployCsiAddons: true
drivers:
  rbd:
    deployCsiAddons: true
```

See: [CSI-Addons sidecar](../Storage-Configuration/Ceph-CSI/csi-configuration.md#csi-addons-sidecar)

### Increase controller plugin replicas

```yaml
operatorConfig:
  driverSpecDefaults:
    controllerPlugin:
      replicas: 2
      deploymentStrategy:
        type: Recreate
```

See: [Controller replicas and strategy](../Storage-Configuration/Ceph-CSI/csi-configuration.md#controller-replicas-and-strategy)

### Set CephFS client type to FUSE

```yaml
drivers:
  cephfs:
    cephFsClientType: fuse
```

See: [CephFS client type (kernel vs FUSE)](../Storage-Configuration/Ceph-CSI/csi-configuration.md#cephfs-client-type-kernel-vs-fuse)

### Set custom RBD driver/provisioner name prefix

```yaml
drivers:
  rbd:
    name: my-prefix.rbd.csi.ceph.com
```

See: [Driver name / provisioner prefix](../Storage-Configuration/Ceph-CSI/csi-configuration.md#driver-name--provisioner-prefix)

### Enable NFS CSI driver

```yaml
drivers:
  nfs:
    enabled: true
    name: rook-ceph.nfs.csi.ceph.com
```

See: [Enable NFS CSI driver](../Storage-Configuration/Ceph-CSI/csi-configuration.md#enable-nfs-csi-driver)

### Tune kubelet path and SELinux host mount

```yaml
operatorConfig:
  driverSpecDefaults:
    nodePlugin:
      kubeletDirPath: /var/lib/kubelet
      enableSeLinuxHostMount: true
```

See: [Node plugin kubelet path and SELinux host mount](../Storage-Configuration/Ceph-CSI/csi-configuration.md#node-plugin-kubelet-path-and-selinux-host-mount)

### Override CSI images from Rook chart

These image settings are configured via the `rook-ceph` chart and rendered into the ImageSet
ConfigMap used by CSI drivers:

```yaml
csi:
  cephcsi:
    repository: quay.io/cephcsi/cephcsi
    tag: v3.16.2
  provisioner:
    repository: registry.k8s.io/sig-storage/csi-provisioner
    tag: v6.1.1
```

See: [Custom container images](../Storage-Configuration/Ceph-CSI/csi-configuration.md#custom-container-images)
