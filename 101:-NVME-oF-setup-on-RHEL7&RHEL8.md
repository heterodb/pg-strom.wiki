# Summary

This note introduces the steps to configure NVME-oF (NVME over Fabric) drives on RHEL7/RHEL8 using inbox drivers and `nvme_strom` for SSD-to-GPU Direct SQL over the RoCE (RDMA over Converged Ethernet).

# Prerequisites

We assume a simple system landscape below. Here are two nodes; one is **NVME-oF target** (storage server in generic), and the other is **NVME-oF initiator** (storage client in generic). They are connected over the dedicated fast RoCE network (`192.168.80.0/24`) without any network gateway in L3. They are also connected to the operation network (`192.168.77.0/24`) used for daily operations by applications / users.

NVME-oF target installs 4x NVME-SSD drives that are connected to the same PCIe root complex of the network card on the RoCE network. We have tested the configuration in this note using **Mellanox ConnectX-5**, so some of the description implicitly assumes Mellanox's device.

NVME-oF initiator also installs GPU device that is connected to the same PCIe root complex of the network. That is a kind of hardware-level optimization for device-to-device RDMA.

![System Diagram](images/101_nvmeof_system_overview.png)


# Setup NVME-oF Target (Storage Server)

## Package installation

Install the `rdma-core` package, and confirm `mlx5_ib` module is successfully loaded.
```
# yum -y install rdma-core
# lsmod | grep mlx5
mlx5_ib               262895  0
     :
```
Enables the configuration to load the `nvmet-rdma` module on system startup time, and reconstruct the initramfs image of the Linux kernel.
```
# echo nvmet-rdma > /etc/modules-load.d/nvmet-rdma.conf
# dracut -f
```

## Network configuration

Here is nothing special. We can assign IP-address and relevant properties by editing `/etc/sysconfig/network-scripts/ifcfg-IFNAME` or using `nmtui` command.
In this example, IP-address is `192.168.80.102/24`, MTU is `9000`.

## Registration of NVME-oF target devices

We can set up NVME-oF target devices using proper filesystem operations on sysfs (`/sys`).

First, you need to create a subsystem that is a unit of devices and network port to be exported via NVME-oF protocol.
In this example, `nvme-iwashi` is name of the subsystem newly created, and allows to accept connections from any host for simplify.
```
# cd /sys/kernel/config/nvmet/subsystems/
# mkdir -p nvme-iwashi
# cd nvme-iwashi/
# echo 1 > attr_allow_any_host
```

Second, make namespaces under the subsystem then associate them with local NVME devices (`/dev/nvme0n1` ... `/dev/nvme3n1` in this case).
```
# cd namespaces/
# mkdir -p 1 2 3 4
# echo -n /dev/nvme0n1 > 1/device_path
# echo -n /dev/nvme1n1 > 2/device_path
# echo -n /dev/nvme2n1 > 3/device_path
# echo -n /dev/nvme3n1 > 4/device_path
# echo 1 > 1/enable
# echo 1 > 2/enable
# echo 1 > 3/enable
# echo 1 > 4/enable
```

Third, make a network port and assign network parameters.
```
# cd /sys/kernel/config/nvmet/ports/
# mkdir -p 1
# echo 192.168.80.102 > 1/addr_traddr
# echo rdma > 1/addr_trtype
# echo 4420 > 1/addr_trsvcid
# echo ipv4 > 1/addr_adrfam
```

Finally, link the network port above and the subsystem by `ln -sf`.
```
# cd subsystems/
# ln -sf ../../../subsystems/nvme-iwashi ./
```

That's all at NVME-oF target.

# Setup NVME-oF Initiator (DB/GPU Server)

## Package installation

That is almost equivalent to the setup at NVME-oF Target, but configures to load `nvme-rdma`, not `nvmet-rdma`.

Install the `nvme_strom` package from the SWDC of HeteroDB. It includes Linux kernel module to intermediate SSD-to-GPU P2P RDMA and patched `nvme-rdma` module.
```
# yum -y install nvme_strom
```
Install the `rdma-core` package, and confirm `mlx5_ib` module is successfully loaded.
```
# yum -y install rdma-core
# lsmod | grep mlx5
mlx5_ib               262895  0
     :
```
Enables the configuration to load the `nvme-rdma` module on system startup time, and reconstruct the initramfs image of the Linux kernel.
```
# echo nvmet-rdma > /etc/modules-load.d/nvmet-rdma.conf
# dracut -f
```

### Confirmation of nvme-rdma module
```
$ modinfo nvme-rdma
filename:       /lib/modules/4.18.0-147.3.1.el8_1.x86_64/kernel/drivers/nvme/host/nvme-rdma.ko.xz
license:        GPL v2
rhelversion:    8.1
srcversion:     646A9574A22B554393107CC
depends:        rdma_cm,ib_core,nvme-core,nvme-fabrics
intree:         Y
name:           nvme_rdma
vermagic:       4.18.0-147.3.1.el8_1.x86_64 SMP mod_unload modversions
sig_id:         PKCS#7
signer:         CentOS Linux kernel signing key
sig_key:        4A:F6:3D:B1:8C:1F:4D:B9:68:D9:55:59:E3:B6:1F:9D:C5:2D:4C:5B
   :                :
```








# Shutdown of NVME-oF drives

