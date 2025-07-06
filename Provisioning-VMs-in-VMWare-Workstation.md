Prerequisites
- Hypervisor (VMWare Workstation)
- ISO (Windows 2022)
- Resource Allocation Plan

---

# Step 1: VM Creation
1. Open the VMWare Workstation hypervisor.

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
> - Start with a **"Golden Image"** that you can clone for a more standardized and efficient flow. (i.e., "Base" VM)
> - **Create your VMs in order of dependency**: *Domain Controllers -> Dev -> Staging -> Prod*. This way you'll be able to test your network configuration as you go.
> - See [Troubleshoot Windows 2022 ISO](https://github.com/vespertron/SQLServer_VENV/wiki/Troubleshoot-Windows-2022-ISO) *WHEN* your ISO download is corrupted or... *something*. Because that is likely to happen.


---

# Step 2: Network Setup

