This document describes how to set the virtual functions of SR-IOV SSD. The physical function (PF) and virtual functions (VFs) is connected to the same namespace in this example.

## Used device

Samsung PM1735  
It supports SR-IOV and namespace sharing.

## Prerequisite

- `pci=realloc` is added to the kernel parameter.  
(`iommu` does not matter. Both `iommu=off` and `iommu=on` are successful.)

- [nvme-cli](https://github.com/linux-nvme/nvme-cli) is installed in the host machine.

## Useful commands to look up the machine and device states

Check the nvme devices.

```shell
$ sudo nvme list -v
```

Check the name of the SSD device.

```shell
$ sudo lsblk
...
nvme0n1 259:1 0 2.9T 0 disk
```

Check the SR-IOV support and related capability:
```shell
$ lspci -vvv
Capabilities: [1e8 v1] Single Root I/O Virtualization (SR-IOV)
                IOVCap: Migration- 10BitTagReq- Interrupt Message Number: 000
                IOVCtl: Enable- Migration- Interrupt- MSE- ARIHierarchy+ 10BitTagReq-
                IOVSta: Migration-
                Initial VFs: 32, Total VFs: 32, Number of VFs: 0, Function Dependency Link: 00
                VF offset: 1, stride: 1, Device ID: a824
                Supported Page Size: 00000553, System Page Size: 00000001
                Region 0: Memory at 00000000ee818000 (64-bit, non-prefetchable)
                VF Migration: offset: 00000000, BIR: 0
```

List namespace in the device.

```shell
$ sudo nvme list-ns --all /dev/nvme0n1
```

Check NVMe Namespace Sharing (`NMIC` bit) is supported.

```shell
$ sudo nvme id-ns -f /dev/nvme0 -n1 | grep nmic
nmic    : 0x1
```

Check the max VQ and VI resources that can be assigned to a secondary controller.

```shell
$ sudo nvme primary-ctrl-caps /dev/nvme0 | grep vqfrsm
$ sudo nvme primary-ctrl-caps /dev/nvme0 | grep vifrsm
```

## Main setup

### Configure Namespace

(TBD) For now, we use one shared namespace, the default one. If separate namespaces are required, create a new one.

### Configure VF (Secondary controller)

Allocate resources to the secondary controllers. The commands below are
examples. Here, we allocate 2 VQs and 2 VIs to each controller, enable 2
secondary controllers, and attach the controllers to a namespace. Namely, two
controllers share one namespace.

- Allocate 2 VQs for secondary controller 1

```shell
$ sudo nvme virt-mgmt /dev/nvme0n1 -c1 -r0 -n2 -a8
success, Number of Controller Resources Modified (NRM):0x2
```

- Allocate 2 VIs for secondary controller 1.

```shell
$ sudo nvme virt-mgmt /dev/nvme0n1 -c1 -r1 -n2 -a8
success, Number of Controller Resources Modified (NRM):0x2
```

Set the number of VFs to 2.

```shell
$ sudo sh -c "echo 2 > /sys/class/nvme/nvme0/device/sriov_numvfs"
```

Enable secondary controller 1. (You can do the same for controller 2.)

```shell
$ sudo nvme virt-mgmt /dev/nvme0n1 -c 1 -a 9
success, Number of Controller Resources Modified (NRM):0
```

Look at the figure below to see what VQ and VI mean.

<img width="956" alt="image" src="https://github.com/yulistic/nvme-sriov/assets/3157832/c43d5e8c-42f7-4685-ba42-dd1ed5069b78">

(Reference:
https://nvmexpress.org/wp-content/uploads/NVMe_1.3_Webcast_June_28_2017.pdf)


Attach multiple controllers to the namespace. It requires Namespace Sharing
(`nmic` bit) enabled.

```shell
$ sudo nvme attach-ns /dev/nvme0 -n 1 -c 1,2
```

Attach the primary controller if not attached.

```shell
$ sudo nvme attach-ns /dev/nvme0 -n 1 -c 0x41
```

## Test VF and PF can access the same namespace at the same time

We will access VF using SPDK. Set up the SPDK library. If the PCIe address of a
VF is `0000:d8:00.1`:

```shell
$ cd spdk
$ sudo PCI_ALLOWED="0000:d8:00.1" scripts/setup.sh
```

`hello_world` example of SPDK will write a "Hello World!" message to the first
block (lba=0).

```shell
$ cd spdk
$ build/examples/hello_world
...
Initializing NVMe Controllers
Attaching to 0000:d8:00.1
Attached to 0000:d8:00.1
  Namespace ID: 1 size: 3200GB
Initialization complete.
INFO: using host memory buffer for IO
Hello world!
```

Read the first block via PF. (Check the correct device id with `lsblk`.)

```shell
sudo dd if=/dev/nvme0n1 of=test.img bs=4096 count=1
vi test.img
# Check the "Hello World!" message is in there.
```

## Troubleshooting

- I couldn't use VF in the host with `nvme` driver. The driver fails to
  initialize.

```shell
# Dmesg error.
nvme nvme3: Device not ready; aborting initialisation, CSTS=0x2
```

With the following kernel config, I was able to attach `nvme` driver to VFs.

```shell
GRUB_CMDLINE_LINUX_DEFAULT="nosplash intel_iommu=on iommu=pt pci=realloc nvme_core.multipath=N"
```

## References:

- (An example) https://stackoverflow.com/questions/65350988/how-to-setup-sr-iov-with-samsung-pm1733-1735-nvme-ssd
- (Concept & mechanism) https://www.h3platform.com/blog-detail/24?sort=latest&page=1
- (Very helpful information from pathfinders) https://github.com/linux-nvme/nvme-cli/issues/1126
