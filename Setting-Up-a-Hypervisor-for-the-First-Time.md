Before you start spinning up VMs, it’s essential to audit your host machine. This guide helps you assess **capacity, compatibility, and best practices** before installing Hyper-V or any virtualization platform.

# Know Your Host
To plan capacity, prevent bottlenecks, and ensure compatibility, here's a checklist of what you need to know about your host machine. You can find these in your system information tool. 

*To get started:* 
1. Download this [vm_planning_template.xlsx](https://github.com/vespertron/SQLServer_VENV/blob/main/docs/vm_planning_template.xlsx) for line-by-line PowerShell commands and to store your answers.
2. On a Windows machine go to the Start menu, search "**Windows PowerShell**," *right-click* on Windows PowerShell, and select "**Run as administrator**".
<br>

## What You Need to Know

### 1. Processor (CPU)
VMs need virtual CPUs (vCPUs), and you need to know how many physical cores you have to avoid overcommitting.
- **Vendor & Model** (e.g., Intel Xeon Gold 6226, AMD EPYC)
- **Core Count** (physical and logical)
- **Virtualization Support**: Must support **Intel VT-x / AMD-V** (usually enabled in BIOS)
- **Hyperthreading**: Enabled?
<br>

### 2. Memory (RAM)
You’ll reserve ~4–8 GB for the host OS, and allocate the rest to VMs. Dynamic Memory can help but needs planning.
- **Total Installed RAM**
- **ECC (Error-Correcting) RAM**? (Preferred for reliability)
- **Available RAM after host OS reservation**
<br>

### 3. Storage
Storage type impacts VM speed. Use fast storage (SSD/NVMe) for VM OS/data, and slower disks for ISOs/backups.
- **Disk Types:** SSD, NVMe, HDD, RAID?
- **Capacity and Free Space**
- **Partitioning:** OS volume vs data volume
- **Performance:** IOPS and throughput per disk
<br>

### 4. Network Interface Cards (NICs)
Ideally, you separate management traffic from VM traffic. You also need NICs for Hyper-V Replica or backup.
- **Number of NICs** (and speeds — e.g., 1GbE, 10GbE)
- **Which NICs** will you dedicate to virtual switches?
- **Teaming support** (NIC bonding/failover)
<br>

### 5. BIOS/UEFI Settings
Without these settings, Hyper-V may not install or run efficiently.
- Virtualization extensions **enabled**
- Secure Boot (optional)
- Power profile set to **High Performance**
<br>

### 6. Operating System
Your Windows Server license dictates how many VMs you can run with Windows OS without extra licensing costs.
- **Version:** Windows Server 2019 / 2022 recommended
- **Edition:** Standard or Datacenter (affects VM licensing)
- **Activation Status:** Must be properly licensed
<br>

### 7. Available Updates
Hyper-V may require recent OS features or security patches to run reliably.
- Is the host OS **fully patched**?
- Are **firmware and drivers** up to date?
<br>

### Optional but Smart to Know:
| Item | Why |
|---|---|
| **Host machine name** | Naming conventions help in larger environments |
| **Physical location** / rack / power supply | For documentation and disaster recovery |
| **Backup method** | So you can restore the host or export configs if needed |

#### Notes:
- **Virtualization Enabled (Yes/No)**: ⚠️ If virtualization extensions aren’t enabled in BIOS, Hyper-V won’t work at all. If you query `systeminfo` in PowerShell and you don't see, `Virtualization Enabled in Firmware: Yes` but instead see something like, `Hyper-V Requirements: A hypervisor has been detected...`, then Virtualization *is* enabled. 👍
<br>

- **ECC Memory (Yes/No)**: **Error-Correcting Code memory** (ECC) is special RAM that can detect and correct single-bit memory errors automatically. It's used in servers, hypervisors in production, financial, medical, scientific systems, basically anywhere that **reliability is critical**. Believe it or not, cosmic rays / background radiation, electrical interference, overheading, static discharges / power surges, defective RAM, and overclocking can silently switch a 1 to a 0. This tiny change can corrupt a running application, crash the OS, mangle a database entry, and cause a VM to behave unpredictably. If you query `Get-CimInstance Win32_PhysicalMemory` and your `DataWidth` = `TotalWidth`, then ECC is *not* enabled. 👎 While cheaper and more common for home labs, testing, and light virtualization, this **not ideal for enterprise-grade hosting**. In ECC RAM, `TotalWidth` is usually **72 bits** (64 data + 8 ECC).
<br>

- 🛑 **DON'T SHARE** your **OS LICENSE KEY**. For most purposes, you can just indicate **Yes/No for "Licensed"** or **"Activation Status: Activated / Evaluation / Expired"**. You *might* need the actual key in a bare-metal rebuild without key management, or in the case of managing multiple servers with unique licenses. Only track your keys in **secure, encrypted locations**. Don't put it in a Git-based repo.
<br>

- **Hyper-V Role Installed**: `Get-WindowsOptionalFeature -FeatureName Microsoft-Hyper-V-All -Online` this command does nothing if you're running **Windows Home**, which doesn't support the full Hyper-V feature set, the **"Optional Features" subsystem** isn't active on your version, or if the feature simply isn't present which is the case on many consumer builds. To see the status of Hyper-V features on your machine, you can use `Get-WindowsOptionalFeature -Online | Where-Object FeatureName -like '*Hyper-V*'`. Again, it might do nothing which pretty much tells you what you need to know. In your [vm_planning.xlsx](https://github.com/vespertron/SQLServer_VENV/blob/main/docs/vm_planning_template.xlsx) doc, the answer will be *No*. 👎
<br>

- **Update Status**: `Get-WindowsUpdateLog` dumps recent update details in your terminal. **Successful updates** look like, `Installation Success: Windows successfully installed the following update`. **Failures** look like, `Installation Failure: Windows failed to install the following update`. If no obvious signs of update failure, pending reboots, or errors in system logs, then it's up to date with security patches, and Hyper-V or any virtualization component isn't failing because of missing updates. 👍
<br>

[PowerShell Shortcuts](https://github.com/vespertron/SQLServer_VENV/blob/main/docs/get_sys_info.psm1)

# Choose a Hypervisor
Once you know your host is capable, your next step is choosing a hypervisor. Hyper-V is built into Windows Pro/Enterprise, but others like VMware Workstation or VirtualBox may suit different use cases. We’ll be using Hyper-V in this series.

# Prepare Your Foundation

# Add the Hypervisor

# Configure Networking