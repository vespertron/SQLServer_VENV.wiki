# Know Your Host: Planning Your Virtualization Environment

Before you spin up any virtual machines, it's essential to understand your host system's capabilities. This guide walks you through auditing your machine to determine whether it's ready to handle virtualization — and how to plan your capacity, prevent bottlenecks, and avoid common pitfalls.

> ✅ If you're hands-on and ready to go, download the [resource_allocation_template.xlsx](https://github.com/vespertron/SQLServer_VENV/blob/main/virtualization/docs/resource_allocation_audit_TEMPLATE.xlsx) for line-by-line PowerShell commands and a place to store your results.

## 🔧 Getting Started

1. On a Windows machine, go to the Start menu and search for "**Windows PowerShell**".
2. *Right-click* on it, then select "**Run as administrator**".

---

## 🧠 What You Need to Know

### 1. Processor (CPU)
Virtual machines use **virtual CPUs (vCPUs)**, which are mapped to your host’s physical and logical cores.

- **Vendor & Model** (e.g., Intel Core i5, AMD Ryzen)
- **Core Count**: Physical and Logical
- **Virtualization Support**: Look for **Intel VT-x / AMD-V**
- **Hyperthreading**: Is it enabled?

> ⚠️ If virtualization isn’t enabled in BIOS/UEFI, Hyper-V won’t work at all.

---

### 2. Memory (RAM)
You’ll need to reserve 4–8 GB for the host OS, with the remainder allocated across your VMs.

- **Total Installed RAM**
- **ECC (Error-Correcting) RAM**? (Preferred for reliability)
- **Available RAM after host OS reservation**

---

### 3. Storage
Storage type and speed greatly impact VM responsiveness.

- **Disk Type**: SSD, NVMe, HDD, RAID?
- **Capacity and Free Space**
- **Partitioning Strategy**: OS vs data volumes
- **Performance Metrics**: IOPS and throughput

---

### 4. Network Interface Cards (NICs)
VMs require solid network configuration — especially for multi-tier apps or hybrid/cloud scenarios.

- **NIC Count** and **Link Speeds** (e.g., 600 Mbps, 1 Gbps)
- **NIC Usage**: Which will serve as virtual switches?
- **Teaming Support**: For redundancy or load balancing

> 💡 Wi-Fi may not deliver consistent or server-grade performance for VM labs.

---

### 5. BIOS/UEFI Settings
Some BIOS settings must be enabled before any hypervisor (e.g., VMware, Hyper-V, Proxmox) can run virtual machines.

- **Virtualization Extensions**: Enabled
- **Secure Boot**: Optional, but check compatibility
- **Power Plan**: Set to **High Performance**

---

### 6. Operating System

Your Windows edition and license determine how many Windows-based VMs you can run without extra licenses.

- **Version**: e.g., Windows Server 2022 or Windows 11 Pro
- **Edition**: Standard vs Datacenter
- **Activation Status**: Activated / Evaluation / Expired

> 🔐 **DON'T STORE LICENSE KEYS IN REPOS.** Only store them securely if absolutely necessary.

---

### 7. Available Updates

Virtualization features may depend on up-to-date OS patches or firmware.

- Is the OS fully patched?
- Are firmware and drivers up to date?

> 🛠 Use `Get-WindowsUpdateLog` to check recent updates and errors.

---

### ✅ Optional But Smart to Know

| Item                            | Why It Matters                                               |
|---------------------------------|---------------------------------------------------------------|
| **Host Machine Name**           | Use naming conventions for larger or repeatable environments |
| **Physical Location**           | For documentation, cabling, and disaster recovery planning   |
| **Backup Method**               | Plan how to back up and restore your host or configurations  |

---

## 📝 Reference Notes & Pro Tips
- **Understanding the Costs**
  In a home lab environment you should be able to do most if not all of this for free, but enterprise-grade systems may require additional licensing.

- **Virtualization Enabled (Yes/No)**  
  Run `systeminfo`. If you see `A hypervisor has been detected`, then virtualization *is* enabled.

- **ECC Memory (Yes/No)**  
  ECC memory can detect and fix **single-bit memory errors**, preventing silent corruption.  
  Check using:  
  `Get-CimInstance Win32_PhysicalMemory`  
  If `DataWidth = TotalWidth`, ECC is **not** enabled.

- **License Keys**  
  For most uses, just mark “Licensed: Yes” or “Activation: Active”.  
  Only store the actual product key in **encrypted, offline storage**.

- **Hyper-V Role Installed**  
  Run:  
  `Get-WindowsOptionalFeature -FeatureName Microsoft-Hyper-V-All -Online`  
  On Windows Home, this may do nothing.  
  Instead, try:  
  `Get-WindowsOptionalFeature -Online | Where-Object FeatureName -like '*Hyper-V*'`  
  If that also returns nothing — Hyper-V is not available on your edition.

- **Update Status**  
  Run:  
  `Get-WindowsUpdateLog`  
  Look for:  
  - ✅ `Installation Success: ...`  
  - ❌ `Installation Failure: ...`  
  If no errors, your OS is likely up-to-date for Hyper-V use.

---

## 📎 Shortcuts

- [Download the Planning Template](https://github.com/vespertron/SQLServer_VENV/blob/main/docs/resource_allocation_audit_TEMPLATE.xlsx)  
- [PowerShell Audit Script (.psm1)](https://github.com/vespertron/SQLServer_VENV/blob/main/docs/get_sys_info.psm1)

---

## ➕ Next Steps

### Choose a Hypervisor  
If you’re on Windows Pro or Enterprise, **Hyper-V** is built-in and efficient.  
Other options: **VirtualBox**, **VMware Workstation**, or **Proxmox** for more advanced use.

### Prepare Your Foundation  
Use the data you gathered to assess feasibility. Decide what kind of workload your host can realistically support.

### Add the Hypervisor  
Once your system is validated, install the your chosen hypervisor (e.g., VMware Workstation or ESXi), and configure networking and virtual storage accordingly.

### Configure Networking  
Design internal, external, and private switches based on VM needs (e.g., AD, SQL, Web App separation).

---

> 🧠 This is part of a larger series where I simulate a full on-prem business architecture — parent company and subsidiaries — on a local virtualization host. Next up: provisioning VMs, creating DBs, and eventually migrating to Azure Data Factory.

---

