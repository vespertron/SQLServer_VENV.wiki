## Basic Hyper-V HA Cluster Architecture Diagram

```
              +-------------------------------------------+
              |          Failover Cluster Manager         |
              |    (Windows Server Failover Clustering)   |
              +-------------------+-----------------------+
                                  |
                 +----------------+----------------+
                 |                                 |
     +-----------------------+       +-----------------------+
     |  Hyper-V Host Node 1  |       |  Hyper-V Host Node 2  |
     |  (Windows Server)     |       |  (Windows Server)     |
     |  - Hyper-V Role       |       |  - Hyper-V Role       |
     +----------+------------+       +----------+------------+
                |                               |
                |                               |
     +----------v------------+       +----------v------------+
     |   Shared Storage (CSV) | <---->   Shared Storage (CSV)|
     |   - iSCSI / SMB 3.0    |       |   - iSCSI / SMB 3.0   |
     +------------------------+       +------------------------+

                   |
           +-------v-------+
           |   Virtual Machines   |
           | (Highly Available)   |
           +----------------------+
```

## Hyper-V HA Cluster Setup Checklist (Windows Server)
### Prerequisites
- Windows Server Datacenter Edition (or Standard with limited clustering)
- All nodes have Hyper-V and Failover Clustering features enabled
- Nodes are domain-joined to the same Active Directory domain
- All nodes have two NICs (one for management, one for cluster traffic)
- Shared storage (iSCSI or SMB 3.0 file share) for Cluster Shared Volumes (CSV)

## Step-by-Step Setup
### 1. Prepare the Servers
- Install Windows Server on each host (e.g., Node1, Node2).
- Configure IP settings: Static IPs for management and cluster networks.
- Install Hyper-V and Failover Clustering roles:
```
powershell

Install-WindowsFeature -Name Hyper-V, Failover-Clustering -IncludeManagementTools
```
### 2. Configure Shared Storage
- Set up iSCSI Target on a third server or NAS.
- Use iSCSI Initiator to connect each Hyper-V host to the target.
- Format the shared disk as NTFS and take it offline (will be managed by the cluster later).

### 3. Validate the Cluster
- Open Failover Cluster Manager.
- Run "Validate Configuration..." wizard.
- Includes network, storage, and system tests.
- Fix any issues before proceeding.

### 4. Create the Cluster
- Still in Failover Cluster Manager, choose "Create Cluster..."
- Select the nodes (e.g., Node1 and Node2).
- Assign a cluster name and IP.
-Enable storage for use as Cluster Shared Volume (CSV).

### 5. Add Roles / Virtual Machines
- Use Failover Cluster Manager to create or add High Availability Roles.
- Add existing or new VMs to the cluster.
- Ensure VMs are stored on shared CSV storage.

### 6. Test Failover
- Right-click a VM → Move → Live Migration to test.
- Simulate node failure by shutting down one host and verifying VMs restart elsewhere.

## Optional Enhancements
- Add a third node for quorum reliability.
- Configure dynamic quorum and witness disk or file share witness.
- Set up SCVMM (System Center Virtual Machine Manager) for advanced cluster orchestration.

# Automation Coverage
1. Install required Windows features (Hyper-V + Failover Clustering)
2. Enable and configure iSCSI initiator
3. Create the cluster
4. Add shared storage (CSV)
5. Add existing VMs to the cluster (assuming their VHDs are on shared storage)
6. Set anti-affinity rules (optional but recommended)

# PowerShell Script for Hyper-V HA Setup
```
powershell

# ---------------------------------------------
# PowerShell: Setup Hyper-V Failover Cluster
# ---------------------------------------------

# 1. Install Hyper-V and Failover Clustering features
Install-WindowsFeature -Name Hyper-V, Failover-Clustering -IncludeManagementTools -Restart

# 2. Set iSCSI service to start automatically
Set-Service -Name MSiSCSI -StartupType Automatic
Start-Service MSiSCSI

# OPTIONAL: Connect to iSCSI Target
# (Replace with your iSCSI target IP and IQN)
$iscsitarget = "10.0.0.100"
New-IscsiTargetPortal -TargetPortalAddress $iscsitarget
$target = Get-IscsiTarget | Where-Object {$_.NodeAddress -like "*iqn*"}

# Connect to the target
Connect-IscsiTarget -NodeAddress $target.NodeAddress -IsPersistent $true -IsMultipathEnabled $true

# 3. Validate Configuration
Test-Cluster -Node "HVHost01","HVHost02" -Include "Storage", "System Configuration", "Inventory", "Network", "Hyper-V Configuration"

# 4. Create the Failover Cluster
New-Cluster -Name "HACluster01" -Node "HVHost01","HVHost02" -StaticAddress "10.0.0.200" -NoStorage

# 5. Add CSV to the Cluster (must be offline and unformatted beforehand)
Get-ClusterAvailableDisk | Add-ClusterDisk
$csvDisk = Get-ClusterResource | Where-Object {$_.ResourceType -eq "Physical Disk"}
Add-ClusterSharedVolume -Name $csvDisk.Name

# 6. Add VMs to cluster as highly available roles (Assumes VMs already exist on shared storage)
$vmNames = @("AD-DomainController", "SQL-Dev", "SQL-Staging", "SQL-Prod", "WebApp-Dev", "WebApp-Staging", "WebApp-Prod", "FileShare")

foreach ($vm in $vmNames) {
    Add-ClusterVirtualMachineRole -VirtualMachine $vm
}

# 7. Set AntiAffinity rules (e.g., SQL-Prod and SQL-Staging should not run on same host)
$group1 = Get-ClusterGroup -Name "SQL-Prod"
$group2 = Get-ClusterGroup -Name "SQL-Staging"

New-ClusterAffinityRule -Name "Keep-SQLApart" -RuleType AntiAffinity
Add-ClusterGroupToAffinityRule -Name "Keep-SQLApart" -ClusterGroup $group1
Add-ClusterGroupToAffinityRule -Name "Keep-SQLApart" -ClusterGroup $group2
```

## 📌 Notes
- Make sure your VMs and their VHDX files are on shared storage.
- You can create these VMs manually in Hyper-V Manager, or automate with New-VM.
- Replace hostnames, IPs, and IQNs with your actual configuration.
- The cluster must be created after iSCSI disks are visible but before adding them to CSV.
- Side-Channel Mitigations probably aren't needed for an isolated home lab.