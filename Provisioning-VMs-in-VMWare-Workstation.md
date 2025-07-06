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

# Step 2: Network Setup

