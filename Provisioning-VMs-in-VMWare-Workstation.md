Prerequisites
- Hypervisor (VMWare Workstation)
- ISO (Windows 2022)
- Resource Allocation Plan

---

# Step 1: VM Creation
1. Open the VMWare Workstation hypervisor.
2. On the Home tab, click "Create a New Virtual Machine".
3. What type of configuration do you want? **Typical (recommended)** *-- Click Next >*
4. Guest Operating System Installation: **I will install the operating system later** (You can try to browse to the ISO here, but in my experience that's more likely to fail with a Windows error down the road than adding it in later steps.) *-- Click Next >*
5. Guest Operating System: **Microsoft Windows**, Version: **Windows Server 2022** *-- Click Next >*
6. Virtual Machine Name: **example: "Base," "AD-DomainController," "SQL-Dev"**, Location: **example: C:\VM-Lab\VMs\Base** *-- Click Next >*
7. Configure the OS and memory by right-clicking on the VM name in the My Computer menu on the left and navigating to Settings. Use your Resource Allocation Plan to set the Memory, Number of Processors, and Number of Cores Per Processor. In CD/DVD set the connection to Use ISO image file if you haven't already.
8. While in Settings, preempt some Windows errors by going to CD/DVD (SATA), click Advanced, and switch from SATA to IDE. Then go to the Options tab at the top of Virtual Machine Settings, go to Advanced, and switch the Firmware type from UEFI to BIOS.

---
> 💡 **Pro Tips**
> - Store your VM files in a logical folder structure such as
> ````
> C:\VM-Lab
> |   ├── ISOs/                      
> │   ├── VMs/                      
> │   |   ├── Base/                 
> │   |   ├── AD-DomainController/
> |   |   └── etc.
> ````
> - **Start with a "Golden Image"** that you can clone for a more standardized and efficient flow. (i.e., "Base" VM)
> - **Create your VMs in order of dependency**: *Domain Controllers -> Dev -> Staging -> Prod*. This way you'll be able to test your network configuration as you go.
> - See [Troubleshoot Windows 2022 ISO](https://github.com/vespertron/SQLServer_VENV/wiki/Troubleshoot-Windows-2022-ISO) **when** your ISO download is corrupted or... *something*.

---

## Power On the Machine
- Select the operating system you want to install: **Windows Server 2022 Datacenter Evaluation (Desktop Experience)**
- What do you want to install? **Custom**
- Customize Settings (create password)
- Do you want to allow your PC to be discoverable by other PCs and devices on this network? **Yes**
- You should see Server Manager where you'll proceed with the network configuration below.


# Step 2: Network Setup
### 1. Rename the computer
If you're following your resource allocation plan, then you may have already given your VM the name you want it to have in the initial creation, but if not you can change that here:
- Server Manager > Local Server > Click the computer name > Change.
- Reboot when prompted.

### 2. Set a static IP (recommended)
With Dynamic Host Configuration Protocol (DHCP), you can boot your Domain Controller and the IP address has changed. Your SQL client can't connect. Your backups fail. Your remote desktop bookmark goes to the wrong machine. Suddenly, you're debugging phantom errors that are actually just DHCP reassignments. DHCP is really only acceptable for your golden image (since you'll be configuring each clone's IPs separately) Dev/Test VMs with no dependencies. For everything else, a static IP is either strongly recommended or absolutely needed.
- Navigate to Server Manager > Local Server > Ethernet() hyperlink "IPv4 address assigned by DHCP, IPv6 enabled" (takes you to Network Connections) > Click the Ethernet0 Network > Properties > highlight "Internet Protocol Version 4 (TCP/IPv4)" > Click Properties > click the radial for "Use the following IP address" and fill in your IP address, subnet mask, and default gateway. Then use the radial for Use the following DNS server addresses and enter those. Click "Ok" and close the properties wizard.

### Connect to the internet
Switching from DHCP to Static IP may disconnect you from the internet, which will prevent you from installing updates, etc...
NAT (or maybe Bridged)
<br>
PowerShell / CMD > ipconfig, ping 8.8.8.8, ping google.com

### 3. install updates
- start menu > check for updates > Install now > Restart when prompted

### 4. turn off IE enhanced security configuration (for admins)
- Server Manager > Local Server > IE Enhanced Security Configuration > Set to Off (for Administrator only).

### 5. add features you want on every VM (for Golden Image)
<br>

| Feature | Purpose |
|--|--|
| .NET Framework 3.5 | Needed for legacy apps or services like SQL Server Agent|
| .NET Framework 4.x | Required for modern apps, PowerShell, and some admin tools |
| PowerShell ISE | Helpful scripting interface for sysadmins |
| RSAT: Group Policy Management Tools | Useful if you want to configure policies on non-DC VMs |
| Telnet Client | Lightweight tool for testing ports and service availability |
| Windows Server Backup | Built-in tool for file-level or system state backups |
| Failover Clustering (Optional) | If you plan on clustering VMs (e.g. SQL) later |
| Remote Server Administration Tools (RSAT) | Admin tools for DNS, DHCP, AD (choose selectively) |
| SNMP Service (Optional) | For monitoring tools like PRTG or Zabbix |
| Windows Defender Features | Baseline protection for malware |
|WoW64 Support (Optional) | 32-bit app support if you’ll run older software |
| IIS Management Console (Optional) | Install separately from IIS core if needed for troubleshooting web apps without running a web server |

### 6. clean and shut down to create template

# Step 3: Clone and Customize Each VM

