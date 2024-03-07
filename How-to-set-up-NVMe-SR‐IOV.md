Device: Samsung PM1735

## Check the SR-IOV support

Look for SRIOV related capability:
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

Check the name of the SSD device.

```shell
$ sudo lsblk
...
nvme0n1 259:1 0 2.9T 0 disk
```

List namespace in the device.

```shell
$ sudo nvme list-ns --all /dev/nvme0n1
```

Check NVMe Namespace Sharing (NMIC bit) is supported.

```shell
$ sudo nvme id-ns -f /dev/nvme0 -n1 | grep nmic
nmic    : 0x1
```

### Configure Namespace

(TBD) Do we need it? We only need one shared namespace for now.

### Configure VF (Secondary controller)

Allocate resources to the secondary controllers. The commands below are examples.

- Allocate 2 VQs for secondary controller 1

```shell
$ sudo nvme virt-mgmt /dev/nvme1n1 -c 1 -r 0 -n 2
```

- Allocate 2 VIs for secondary controller 1.

```shell
$ sudo nvme virt-mgmt /dev/nvme1n1 -c 1 -r 1 -n 2
```

- Enable secondary controller 1.

```shell
$ sudo nvme virt-mgmt /dev/nvme1n1 -c -a 9
```

Look at the figure below to see what VQ and VI mean.

<img width="956" alt="image" src="https://github.com/yulistic/nvme-sriov/assets/3157832/c43d5e8c-42f7-4685-ba42-dd1ed5069b78">

(Reference: https://nvmexpress.org/wp-content/uploads/NVMe_1.3_Webcast_June_28_2017.pdf)


References:
- https://stackoverflow.com/questions/65350988/how-to-setup-sr-iov-with-samsung-pm1733-1735-nvme-ssd
- https://www.h3platform.com/blog-detail/24?sort=latest&page=1
- https://github.com/linux-nvme/nvme-cli/issues/1126


