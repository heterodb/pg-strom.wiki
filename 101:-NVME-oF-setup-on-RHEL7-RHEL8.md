# Summary

This note introduces the steps to configure NVME-oF (NVME over Fabric) drives on RHEL7/RHEL8 using inbox drivers and `nvme_strom` for SSD-to-GPU Direct SQL over the RoCE (RDMA over Converged Ethernet).

# Prerequisites

We assume a simple system landscape below. Here are two nodes; one is **NVME-oF target** (storage server in generic), and the other is **NVME-oF initiator** (storage client in generic). They are connected over the dedicated fast RoCE network (`192.168.80.0/24`) without any network gateway in L3. They are also connected to the operation network (`192.168.77.0/24`) used for daily operations by applications / users.

NVME-oF target installs 4x NVME-SSD drives that are connected to the same PCIe root complex of the network card of the RoCE network. NVME-oF initiator also installs GPU device that is connected to the same PCIe root complex of the network.

![System Diagram](images/101_nvmeof_system_overview.png)


# Setup NVME-oF Target (Storage Server)




# Setup NVME-oF Client (DB/GPU Server)

