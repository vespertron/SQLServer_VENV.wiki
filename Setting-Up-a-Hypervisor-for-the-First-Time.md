# Know Your Host
To plan capacity, prevent bottlenecks, and ensure compatibility, here's a checklist of what you need to know about your host machine. You can find these in your system information tool. Press `Win + R` -> type `msinfo32` -> press Enter on a Windows machine.
<br>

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
- Disk Types: SSD, NVMe, HDD, RAID?
- Capacity and Free Space
- Partitioning: OS volume vs data volume
- Performance: IOPS and throughput per disk

# Choose a Hypervisor

# Prepare Your Foundation

# Add the Hypervisor

# Configure Networking