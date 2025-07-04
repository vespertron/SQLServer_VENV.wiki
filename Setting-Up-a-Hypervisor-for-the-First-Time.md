# Know Your Host
To plan capacity, prevent bottlenecks, and ensure compatibility, here's a checklist of what you need to know about your host machine. You can find these in your system information tool. 

*To get started:* 
1. Download this [vm_planning_template.xlsx](https://github.com/vespertron/SQLServer_VENV/blob/main/docs/vm_planning_template.xlsx) to store your answers.
2. On a Windows machine go to the Start menu, search "**Windows PowerShell**," *right-click* on Windows PowerShell, and select "**Run as administrator**".
<br>

## What You Need to Know

### 1. Processor (CPU)
VMs need virtual CPUs (vCPUs), and you need to know how many physical cores you have to avoid overcommitting.
<br>
*In **PowerShell**, type,* `Get-CimInstance -ClassName Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors`.
- **Vendor & Model** (e.g., Intel Xeon Gold 6226, AMD EPYC)
- **Core Count** (physical and logical)
- **Virtualization Support**: Must support **Intel VT-x / AMD-V** (usually enabled in BIOS)
- **Hyperthreading**: Enabled?
<br>

##### Note:
If you query `systeminfo` in PowerShell and you don't see,`Virtualization Enabled in Firmware: Yes` but instead see something like, `Hyper-V Requirements: A hypervisor has been detected...`, then Virtualization *is* enabled. 👍

### 2. Memory (RAM)
You’ll reserve ~4–8 GB for the host OS, and allocate the rest to VMs. Dynamic Memory can help but needs planning.
- **Total Installed RAM**
- **ECC (Error-Correcting) RAM**? (Preferred for reliability)
- **Available RAM after host OS reservation**
<br>

### 3. Storage
Storage type impacts VM speed. Use fast storage (SSD/NVMe) for VM OS/data, and slower disks for ISOs/backups.
- Disk Types: SSD, NVMe, HDD, RAID?
- Capacity and Free Space
- Partitioning: OS volume vs data volume
- Performance: IOPS and throughput per disk

[PowerShell Shortcuts](https://github.com/vespertron/SQLServer_VENV/blob/main/docs/get_sys_info.psm1)

# Choose a Hypervisor

# Prepare Your Foundation

# Add the Hypervisor

# Configure Networking