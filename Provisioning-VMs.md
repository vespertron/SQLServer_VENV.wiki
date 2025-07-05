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

## Steps to Create
1. Open **VMWare Workstation Pro**

Creation steps

Configure
- **Memory** (e.g., 4096 MB for 4 GB)
- **Processors** → set Number of processors: 1, Number of cores per processor: 2 (for 2 cores)
- **Hard Disk** → adjust to match your plan (40–150 GB)
- **CD/DVD** → make sure your ISO is mounted
- **Network Adapter** → switch to Host-only or Custom: VMnet2 to isolate from internet
💡 Tip: You can also clone this VM later to create the others quickly.

<html>
<body>
<!--StartFragment--><h3 data-start="1011" data-end="1046">Step 2: Create Additional VMs</h3>
<p data-start="1047" data-end="1096">Repeat "Create New VM" or <strong data-start="1073" data-end="1095">clone the first VM</strong>:</p>
<ul data-start="1097" data-end="1212">
<li data-start="1097" data-end="1135">
<p data-start="1099" data-end="1135">Right-click → <strong data-start="1113" data-end="1123">Manage</strong> → <strong data-start="1126" data-end="1135">Clone</strong></p>
</li>
<li data-start="1136" data-end="1170">
<p data-start="1138" data-end="1170">Choose <strong data-start="1145" data-end="1170">“Create a full clone”</strong></p>
</li>
<li data-start="1171" data-end="1212">
<p data-start="1173" data-end="1212">Name it (<code data-start="1182" data-end="1191">SQL-Dev</code>, <code data-start="1193" data-end="1205">WebApp-Dev</code>, etc.)</p>
</li>
</ul>
<p data-start="1214" data-end="1250">Repeat until you have 2–3 VMs ready.</p>
<hr data-start="1252" data-end="1255">
<h3 data-start="1257" data-end="1314">✅ Step 3: Connect All VMs to the Same Virtual Network</h3>
<p data-start="1315" data-end="1355">Use VMware's <strong data-start="1328" data-end="1354">Virtual Network Editor</strong>:</p>
<ol data-start="1356" data-end="1639">
<li data-start="1356" data-end="1432">
<p data-start="1359" data-end="1432">In Workstation Pro:<br data-start="1378" data-end="1381">
<code data-start="1384" data-end="1390">Edit</code> → <code data-start="1393" data-end="1417">Virtual Network Editor</code> → Run as Admin</p>
</li>
<li data-start="1433" data-end="1639">
<p data-start="1436" data-end="1508">Choose or create a <strong data-start="1455" data-end="1477">Host-only (VMnet1)</strong> or <strong data-start="1481" data-end="1500">Custom (VMnet2)</strong> network</p>
<ul data-start="1512" data-end="1639">
<li data-start="1512" data-end="1572">
<p data-start="1514" data-end="1572">Make sure <strong data-start="1524" data-end="1539">DHCP is off</strong> if you want to assign static IPs</p>
</li>
<li data-start="1576" data-end="1639">
<p data-start="1578" data-end="1639">All VMs should use the <strong data-start="1601" data-end="1617">same network</strong> (e.g., all on VMnet2)</p>
</li>
</ul>
</li>
</ol>
<p data-start="1641" data-end="1663">In each VM's settings:</p>
<ul data-start="1664" data-end="1712">
<li data-start="1664" data-end="1712">
<p data-start="1666" data-end="1712">Network Adapter → <strong data-start="1684" data-end="1694">Custom</strong> → choose <code data-start="1704" data-end="1712">VMnet2</code></p>
</li>
</ul>
<hr data-start="1714" data-end="1717">
<h3 data-start="1719" data-end="1776">✅ Step 4: Set Up Shared Storage (FreeNAS or StarWind)</h3>
<div class="_tableContainer_80l1q_1"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
Tool | Works Best For | Setup Notes
-- | -- | --
FreeNAS | NFS or iSCSI | Unix-based, GUI setup
StarWind | iSCSI (Windows) | Lightweight, easy for Windows labs

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button aria-label="Copy Table" class="hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<p data-start="2078" data-end="2182">You install one of these in a <strong data-start="2108" data-end="2123">separate VM</strong>, then expose a storage target to your Windows cluster VMs.</p>
<p data-start="2184" data-end="2245">Let me know which you'd prefer and I can walk you through it.</p>
<hr data-start="2247" data-end="2250">
<h3 data-start="2252" data-end="2323">✅ Step 5: Mount the ISO in Each VM and Begin Windows Server Install</h3>
<p data-start="2324" data-end="2335">In each VM:</p>
<ul data-start="2336" data-end="2462">
<li data-start="2336" data-end="2346">
<p data-start="2338" data-end="2346">Power on</p>
</li>
<li data-start="2347" data-end="2408">
<p data-start="2349" data-end="2408">If ISO is mounted, it should boot into Windows Server setup</p>
</li>
<li data-start="2409" data-end="2462">
<p data-start="2411" data-end="2462">Set admin password, install with Desktop Experience</p>
</li>
</ul>
<hr data-start="2464" data-end="2467">
<h3 data-start="2469" data-end="2522">✅ Optional: Set up vCenter (for Nested ESXi Labs)</h3>
<p data-start="2523" data-end="2626">Skip this <strong data-start="2533" data-end="2543">unless</strong> you're trying to simulate <strong data-start="2570" data-end="2594">actual ESXi clusters</strong>. It’s heavyweight and requires:</p>
<ul data-start="2627" data-end="2711">
<li data-start="2627" data-end="2647">
<p data-start="2629" data-end="2647">At least 16 GB RAM</p>
</li>
<li data-start="2648" data-end="2662">
<p data-start="2650" data-end="2662">Two ESXi VMs</p>
</li>
<li data-start="2663" data-end="2711">
<p data-start="2665" data-end="2711">The VCSA OVA (can help you get this if needed)</p>
</li>
</ul>
<hr data-start="2713" data-end="2716"><!--EndFragment-->
</body>
</html>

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