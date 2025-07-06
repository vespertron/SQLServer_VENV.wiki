---
>##### [Prerequisites](https://github.com/vespertron/SQLServer_VENV/wiki/Planning-&-Preparing-Your-Windows-Machine-for-Virtualization)
>   ✅ [Hypervisor](https://github.com/vespertron/SQLServer_VENV/wiki/Planning-&-Preparing-Your-Windows-Machine-for-Virtualization#-choose-a-hypervisor)<br>
>   ✅ [ISO](https://github.com/vespertron/SQLServer_VENV/wiki/Planning-&-Preparing-Your-Windows-Machine-for-Virtualization#-install-os-via-iso)<br>
>   ✅ [Resource Allocation Plan](https://github.com/vespertron/SQLServer_VENV/blob/main/virtualization/docs/resource_allocation_audit_TEMPLATE.xlsx)

---

# Provisioning

## Create VMs
> ###### 💡 Pro Tip
> There is a logical order to creating the VMs in your allocation plan. The logic is driven by dependencies and opportunities to clone the VMs that have already been created. Generally speaking you'll want to create them from Dev -> Staging -> Prod and from AD-DomainController -> FileShare -> SQL -> WebApp. AD and FileShare are Core Infrastructure and don't need Dev/Staging/Prod versions. SQL and WebApp do go through development cycles and so they need a separate instance each.

1. Use the resource allocation plan you created in [step 1]. Create `C:\VM-Lab` to save my VMs and `C:\VM-ISOs` for the ISO that will probably be in your `C:\VM-ISOs` folder.

2. Create First VM
- Open **VMWare Workstation Pro**
- Click **Create a New Virtual Machine**
- In the "Welcome to the New VM Wizard" wizard, select **Typical (recommended)**
- In "Guest Operating System Installation", select **Installer disc image file (iso)** and connect to the ISO you've previously downloaded.
- Select an operating system. *I used Microsoft Windows version Windows Server 2025.*
- Name the VM whatever you have in your resource allocation plan, such as *"SQL-Dev"*.
- Set Maximum disk size to your plan's storage (GB), and select "Store virtual disk as a single file".

Power on this virtual machine.

3. Configure

Choose the Right Virtual Network Type

Create Virtual Switches (Hyper-V)

Assign NICs to Each VM

Static IP or DHCP?

Test the Network

Best Practices
- Create one NIC per network role (e.g., one for external access, one for internal DB traffic)
- Use naming conventions for switches and NICs (e.g., vSwitch-Prod, SQL-NIC)
- Consider VLANs if you’re simulating enterprise environments with isolation
- Document each VM’s IP, hostname, and MAC address

- **Memory** (e.g., 4096 MB for 4 GB)
- **Processors** → set Number of processors: 1, Number of cores per processor: 2 (for 2 cores)
- **Hard Disk** → adjust to match your plan (40–150 GB)
- **CD/DVD** → make sure your ISO is mounted
- **Network Adapter** → switch to Host-only or Custom: VMnet2 to isolate from internet
<br>
💡 Tip: You can also clone this VM later to create the others quickly.

## Create Remaining VMs
- Repeat "Create New VM" or **clone the first VM**:
- Right-click → **Manage** → **Clone**
- Choose **“Create a full clone”**
- Name it `SQL-Dev`, `WebApp-Dev`, etc.)
- Repeat until you have 2–3 VMs ready.

## Connect All VMs to the Same Virtual Network
Use VMware's **Virtual Network Editor**:
In Workstation Pro: `Edit` → `Virtual Network Editor` → Run as Admin

Choose or create a **Host-only (VMnet1)** or **Custom (VMnet2)** network
Make sure **DHCP is off** if you want to assign static IPs
All VMs should use the **same network** (e.g., all on VMnet2)
In each VM's settings:
Network Adapter → **Custom** → choose `VMnet2`
### ✅ Step 4: Set Up Shared Storage (FreeNAS or StarWind)

| Tool | Works Best For | Setup Notes |
|-- | -- | --|
| FreeNAS | NFS or iSCSI | Unix-based, GUI setup |
| StarWind | iSCSI (Windows) | Lightweight, easy for Windows labs |


You install one of these in a **separate VM**, then expose a storage target to your Windows cluster VMs.

### ✅ Step 5: Mount the ISO in Each VM and Begin Windows Server Install

In each VM:
- Power on
- If ISO is mounted, it should boot into Windows Server setup
- Set admin password, install with Desktop Experience

### ✅ Optional: Set up vCenter (for Nested ESXi Labs)
Skip this *unless* you're trying to simulate *actual ESXi clusters*. It’s heavyweight and requires:
- At least 16 GB RAM
- Two ESXi VMs

# VMware-Based High-Availability Lab Setup

## Basic Cluster Architecture (VMware Workstation or vSphere)

```
              +-------------------------------------------+
              |          vSphere / Cluster Manager        |
              |  (vCenter or Manual with Workstation Pro) |
              +-------------------+-----------------------+
                                  |
                 +----------------+----------------+
                 |                                 |
     +------------------------+      +------------------------+
     |  ESXi Host (Nested VM) |      |  ESXi Host (Nested VM) |
     |  or Workstation Host   |      |  or Workstation Host   |
     +----------+-------------+      +----------+-------------+
                |                                |
                |                                |
     +----------v-------------+      +-----------v------------+
     |   Shared Storage (NFS) | <--> |   Shared Storage (iSCSI)|
     +------------------------+      +------------------------+

                   |
           +-------v-------+
           | Virtual Machines |
           | (HA-configured)  |
           +------------------+
```

## HA Cluster Setup Checklist (VMware Lab)

### Prerequisites
- Two or more VMware Workstation VMs or ESXi nodes
- All hosts joined to the same virtual network or VLAN
- Shared storage (via NFS, iSCSI, or simulated using FreeNAS or StarWind)
- Windows Server ISOs for guest VMs
- Optional: vCenter Server Appliance (VCSA) for easier HA simulation

### Recommended VM Creation Order
1. **AD-DomainController** (create domain, DNS)
2. **FileShare** (shared storage, tools)
3. **SQL-Dev** → **WebApp-Dev**
4. **SQL-Staging** → **WebApp-Staging**
5. **SQL-Prod** → **WebApp-Prod**

## PowerShell Automation Tasks (Windows Failover Cluster in VMs)

### 1. Install Windows Features
```powershell
Install-WindowsFeature -Name Failover-Clustering, RSAT-Clustering -IncludeManagementTools
```

### 2. Connect iSCSI (if applicable)
```powershell
Set-Service -Name MSiSCSI -StartupType Automatic
Start-Service MSiSCSI
New-IscsiTargetPortal -TargetPortalAddress "10.0.0.100"
$target = Get-IscsiTarget | Where-Object {$_.NodeAddress -like "*iqn*"}
Connect-IscsiTarget -NodeAddress $target.NodeAddress -IsPersistent $true
```

### 3. Create and Configure Cluster
```powershell
Test-Cluster -Node "Node01","Node02"
New-Cluster -Name "HACluster01" -Node "Node01","Node02" -StaticAddress "10.0.0.200" -NoStorage
Get-ClusterAvailableDisk | Add-ClusterDisk
$csvDisk = Get-ClusterResource | Where-Object {$_.ResourceType -eq "Physical Disk"}
Add-ClusterSharedVolume -Name $csvDisk.Name
```

### 4. Add VMs to Cluster
```powershell
$vmNames = @("AD-DomainController", "SQL-Dev", "SQL-Staging", "SQL-Prod", "WebApp-Dev", "WebApp-Staging", "WebApp-Prod", "FileShare")
foreach ($vm in $vmNames) {
    Add-ClusterVirtualMachineRole -VirtualMachine $vm
}
```

### 5. Apply Anti-Affinity Rules
```powershell
$group1 = Get-ClusterGroup -Name "SQL-Prod"
$group2 = Get-ClusterGroup -Name "SQL-Staging"
New-ClusterAffinityRule -Name "Separate-SQL-Stages" -RuleType AntiAffinity
Add-ClusterGroupToAffinityRule -Name "Separate-SQL-Stages" -ClusterGroup $group1
Add-ClusterGroupToAffinityRule -Name "Separate-SQL-Stages" -ClusterGroup $group2
```

## Side-Channel Mitigations in VMware

VMware offers the option to **enable or disable side-channel mitigations** (e.g. Spectre, Meltdown, L1TF).

### What They Do:
- Protect against CPU-level data leakage
- Enforce stricter isolation between VMs
- Add overhead (especially for I/O or SQL-heavy workloads)

### In Your Lab:
- It's safe to **disable mitigations** to boost performance
- You can disable it per VM:
  - Edit `.vmx` file in `C:\VM-Lab\VMs\<VM-Name>\`
  - Add:
    ```
    ucodeReqMask = 0
    specCtrl.enable = "FALSE"
    ```
- Or uncheck “Enable Side Channel Mitigations” in VM settings (GUI)

### Risks (for labs):
- Minimal, unless you're sharing your host with untrusted users or running internet-facing services

## Summary

Build your cluster VMs first, then set up Windows Failover Clustering inside the guest VMs. Use shared virtual disks, simulate iSCSI/NFS storage, and experiment with HA roles. Side channel mitigations can be safely disabled to improve performance in an isolated environment.


## Notes
- Make sure your VMs and their VHDX files are on shared storage.
- You can create these VMs manually in WMWare Workstation, or automate with New-VM.
- Replace hostnames, IPs, and IQNs with your actual configuration.
- The cluster must be created after iSCSI disks are visible but before adding them to CSV.
- Side-Channel Mitigations probably aren't needed for an isolated home lab, but it's important to know what risks come with turning it off. A side channel attack gathers leakage from physical software systems, observing timing of an operation, power consumption, cache behavior, electromagnetic waves and branch predictions to infer sensitive data such as password keys. Spectre, Meltdown, L1TF and ZombieLoad are all known real-world examples of side--channel attackers. Side channel mitigations helps secure your VMs, but it also reduces performance. If you choose to turn it off, you can do that by navigating to your VM files `C:\VM-Lab\VMs`

---

> 🧠 This is part of a larger series where I simulate a full on-prem business architecture — parent company and subsidiaries — on a local virtualization host. Next up: creating DBs, then eventually migrating to Azure Data Factory.<br><br>
> **Previous Article: [Provisioning VMs](https://github.com/vespertron/SQLServer_VENV/wiki/Provisioning-VMs)**<br>
> **Coming Soon: Building Databases**
---