# Creating VMs
## Installations
- **Hypervisor** - (I used [VMWare Workstation Pro](https://support.broadcom.com/group/ecx/free-downloads))
- **ISO** - 

## Create VMs
Use the resource allocation plan you created in [step 1]. Create `C:\VM-Lab` to save my VMs and `C:\VM-ISOs` for the ISO.

## Recommended VM Creation Order

### 1. AD-DomainController
- Why first? All other servers will:
   - Join the domain you create here
   - Use it for DNS and authentication
- Tasks: Set static IP, install AD DS + DNS, create domain (e.g., corp.lab.local)

### 2. FileShare
- Why next? You might:
   - Use it to simulate shared storage, such as Cluster Shared Volumes
   - Share tools, SQL installers, patch files across the lab
- Tasks: Install File Services, enable sharing, configure access

### 3. SQL-Dev
- Why next? You’ll test your multi-tenant DB logic in dev first.
- Also helps you validate connectivity to AD, DNS, and FileShare.
- Tasks: Install SQL Server, join domain, verify service account logins

### 4. WebApp-Dev
- Why now? This VM depends on SQL-Dev to test full stack
- Helps you test dev environment before scaling to staging/prod

### 5. SQL-Staging
- Why now? You’re moving up the environment tiers after dev is working
- Tasks: Install SQL Server, test failover if clustering

### 6. WebApp-Staging
- Pairs with SQL-Staging for pre-prod testing

### 7. SQL-Prod
- Deliberately late to avoid wasted effort if lower tiers fail
- Consider snapshotting AD and FileShare before this stage

### 8. WebApp-Prod
- Final tier, validates the full-stack production simulation
- Pairs with SQL-Prod to simulate prod traffic, scaling, etc.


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