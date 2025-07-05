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