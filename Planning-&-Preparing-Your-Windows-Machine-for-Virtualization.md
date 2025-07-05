## Overview
1) [Audit](https://github.com/vespertron/SQLServer_VENV/wiki/Planning-&-Preparing-Your-Windows-Machine-for-Virtualization#audit-your-machine-for-resource-allocation-planning)
2) [Plan](https://github.com/vespertron/SQLServer_VENV/wiki/Planning-&-Preparing-Your-Windows-Machine-for-Virtualization#-plan-your-virtual-environment)
3) [Install](https://github.com/vespertron/SQLServer_VENV/wiki/Planning-&-Preparing-Your-Windows-Machine-for-Virtualization#install)

---

## 📎 Shortcuts

- [Download the Planning Template](https://github.com/vespertron/SQLServer_VENV/blob/main/docs/resource_allocation_audit_TEMPLATE.xlsx)
- [PowerShell Audit Script (.psm1)](https://github.com/vespertron/SQLServer_VENV/blob/main/docs/get_sys_info.psm1)

---

# Audit Your Machine for Resource Allocation Planning

Before you spin up any virtual machines, it's essential to understand your host system's capabilities. This guide walks you through auditing your machine to determine whether it's ready to handle virtualization — and how to plan your capacity, prevent bottlenecks, and avoid common pitfalls.

> ✅ If you're hands-on and ready to go, download the [resource_allocation_template.xlsx](https://github.com/vespertron/SQLServer_VENV/blob/main/virtualization/docs/resource_allocation_audit_TEMPLATE.xlsx) for line-by-line PowerShell commands and a place to store your results.

---

## 🔧 Getting Started

1. On a Windows machine, go to the Start menu and search for **Windows PowerShell**.
2. Right-click and select **Run as administrator**.

---

## 🧠 Audit Categories

### 1. Processor (CPU)

Virtual machines use **virtual CPUs (vCPUs)**, which are mapped to your host’s physical and logical cores.

- **Vendor & Model** (e.g., Intel Core i5, AMD Ryzen)
- **Core Count**: Physical and Logical
- **Virtualization Support**: Intel VT-x / AMD-V
- **Hyperthreading**: Enabled?

> ⚠️ If virtualization isn’t enabled in BIOS/UEFI, your hypervisor may not function.

---

### 2. Memory (RAM)

You’ll need to reserve 4–8 GB for the host OS and allocate the rest across your VMs.

- **Total Installed RAM**
- **ECC (Error-Correcting) RAM?** (Preferred for reliability)
- **Available RAM After Host Reservation**

---

### 3. Storage

Disk type and speed greatly influence VM performance.

- **Type**: SSD, NVMe, HDD, RAID
- **Capacity & Free Space**
- **Partitioning Strategy**: OS vs Data volumes
- **Performance Metrics**: IOPS, throughput

---

### 4. Network Interface Cards (NICs)

VMs require dependable networking, especially for multi-tier or hybrid deployments.

- **NIC Count** and **Speeds** (e.g., 1 Gbps)
- **NIC Usage**: Which will support virtual switches?
- **Teaming Support**: For redundancy or load balancing

> 💡 Avoid relying on Wi-Fi for VM networking.

---

### 5. BIOS/UEFI Settings

Certain firmware-level settings must be enabled for any hypervisor (e.g., VMware, Hyper-V, Proxmox).

- **Virtualization Extensions**: Must be enabled
- **Secure Boot**: Optional
- **Power Profile**: Set to **High Performance**

---

### 6. Operating System

Your OS edition determines VM licensing and hypervisor compatibility.

- **Version**: e.g., Windows Server 2022
- **Edition**: Standard vs Datacenter
- **Activation Status**: Activated / Evaluation / Expired

> 🔐 NEVER store license keys in repositories.

---

### 7. Updates and Firmware

Hypervisors often depend on up-to-date firmware and OS patches.

- Is the host OS fully patched?
- Are firmware and drivers current?

> 🛠 Run `Get-WindowsUpdateLog` to check update history.

---

## ✅ Optional but Smart to Know

| Item                 | Why It Matters                                             |
|----------------------|-------------------------------------------------------------|
| **Host Machine Name** | Useful for documentation and repeatability                |
| **Physical Location** | Important for DR, cabling, and inventory                  |
| **Backup Method**     | Enables recovery and host rebuilds                        |

---

## 📉 Reference Notes & Pro Tips

- **Virtualization Enabled**: Run `systeminfo` and look for `A hypervisor has been detected`
- **ECC Memory Check**: Run `Get-CimInstance Win32_PhysicalMemory` → If `DataWidth = TotalWidth`, ECC is NOT enabled
- **License Handling**: Track securely offline; never share or upload
- **Hyper-V Installation Check**: Use `Get-WindowsOptionalFeature -Online | Where-Object FeatureName -like '*Hyper-V*'`

---

# 🧱 Plan Your Virtual Environment

Design your VM layout based on audit results.

## Memory Allocation Logic
See this [cheat sheet](https://github.com/vespertron/SQLServer_VENV/wiki/Memory-Allocation-Logic-Cheat-Sheet-for-Virtual-Machines) for help filling in your Resource Allocation Plan.

### Example VM Allocation Table

| **VM Name**         | **Purpose**                | **Environment** | **vCPUs** | **RAM (GB)** | **Storage (GB)** | **Org** |
|---------------------|-----------------------------|-----------------|-----------|--------------|------------------|---------|
| AD-DomainController | Centralized Identity Service| Shared          | 2         | 4            | 40               | All     |
| FileShare           | Network file storage        | Shared          | 1         | 2            | 100              | All     |
| SQL-Dev             | SQL Server (Dev)            | Dev             | 4         | 12           | 150              | All     |
| WebApp-Dev          | Web/API services (Dev)      | Dev             | 2         | 4            | 40               | All     |
| SQL-Staging         | SQL Server (Staging)        | Staging         | 4         | 12           | 150              | All     |
| WebApp-Staging      | Web/API services (Staging)  | Staging         | 2         | 4            | 40               | All     |
| SQL-Prod            | SQL Server (Prod)           | Prod            | 4         | 12           | 150              | All     |
| WebApp-Prod         | Web/API services (Prod)     | Prod            | 2         | 4            | 40               | All     |
| **Total**           |                             |                 | **21**    | **54**       | **710**          |         |

---

# Install
## 🔄 Choose a Hypervisor

Hypervisors you might consider:

- **Hyper-V**: Built into Windows Pro/Enterprise
- **VMware Workstation / Fusion / ESXi**: Powerful and scalable, popular in enterprise
- **Proxmox or VirtualBox**: Great for open-source or test environments

### Selection Tips

- **Match with your OS**: Some require specific host support
- **Consider automation**: PowerShell works natively with Hyper-V, PowerCLI needed for VMware
- **Think ahead**: Will you scale or migrate to the cloud?

---

## 🧱 Add the Hypervisor

Once ready:

1. Install your hypervisor (e.g., VMware Workstation, ESXi, Hyper-V)
2. Configure virtual switches and networks

---

## 📀 Install OS via ISO

An **ISO file** is a disk image used to install operating systems on VMs.

| Use Case         | Why ISO Is Used                              |
|------------------|-----------------------------------------------|
| OS Installations | Clean, reliable way to install OS             |
| Boot Tools       | Run rescue or diagnostic environments         |
| Software Bundles | Package all files into a portable format      |

> 🧩 Official ISO for Windows: [WindowsServer2022_Eval.iso](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022)

---

## 📂 Structure Your Project
Set up storage folders for ISO images and VMs.
```
C:\VM-Lab\
├── ISOs\
│   └── WindowsServer2022_Eval.iso
├── VMs\
│   ├── AD-DomainController\
│   ├── SQL-Dev\
│   ├── SQL-Staging\
│   └── ...
├── Shared\
│   └── Hotfixes, SQL Installer, SSMS, etc.
├── Scripts\
│   └── ClusterSetup.ps1, SQLProvision.ps1, etc.
```

---

## 🏁 Conclusion

Auditing your host system is the critical first step toward building a secure, scalable virtual environment. With this groundwork in place, you can:

- Choose the right hypervisor
- Confidently plan VM configurations
- Avoid oversubscription and performance issues
- Prepare for future expansion or cloud migration

---

> 🧠 This is part of a larger series where I simulate a full on-prem business architecture — parent company and subsidiaries — on a local virtualization host. Next up: provisioning VMs, creating DBs, and eventually migrating to Azure Data Factory.<br><br>
> **Next Article: [Provisioning VMs](https://github.com/vespertron/SQLServer_VENV/wiki/Provisioning-VMs)**

---