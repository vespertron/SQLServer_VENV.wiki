I built this environment from scratch to sharpen my infrastructure skills and deepen my understanding of how virtualization supports **modern data platforms**. As someone with a background in **data analytics** and **database administration**, I wanted hands-on experience planning virtual environments — from **auditing host capacity** to **configuring Hyper-V** and **planning workload separation**. This project reflects my commitment to bridging data and infrastructure, and to being the kind of technologist who can partner seamlessly with IT, DevOps, and engineering teams.

## Here’s what I audited using PowerShell:

- 🖥 **Processor (CPU)** → Model, physical cores, logical threads
- 🧠 **Memory (RAM)** → Capacity, ECC support
- 💾 **Storage** → Disk type (SSD/HDD/NVMe), capacity
- 🌐 **Network (NIC)** → Adapter count, speed
- 🛡 **Firmware & Security** → Virtualization support, Secure Boot
- 🧱 **Operating System** → Version, edition, power plan, license status
- 🛠 **Hyper-V Role + Updates** → Installed or not, and update health


## Surprising Takeaways

- ECC memory ≠ default — most laptops don’t support it
- Hyper-V isn't active just because virtualization is enabled
- Windows Update logs are… an adventure 😅
- Wi-Fi ≠ ideal for virtualization labs (600 Mbps ≠ server-grade)

## I also built a system inventory template to document it all:
- Resource categories
- Audit commands
- Interpretation logic
- Room for notes & change tracking

This becomes your foundation for VM planning, host capacity management, and repeatable deployment.

***

## Next steps in my virtual lab
- Enable Hyper-V
- Plan resource allocation for DB, File Share, Web API, AD
- Separate workloads across VMs for performance and security
- Document everything

##### There's a kicker, though
My imaginary business case is that there is a parent company providing centralized services to at least two subsidiary companies. Keeping companies, interests and workflow environments discrete roughly means creating a separate `Dev`, `Staging`, and `Prod` VM for **SQL Server, Web/API, File Sharing, and Active Directory** *for each company*.

##### Feasibility Check
Even a stripped-down model with **1 DB + 1 Web/App + 1 Shared AD** per environment, that uses approximately **27–36 GB RAM, 18–24 vCPUs**. That's uncomfortably close to or over my host's limits. 😬

***

**LSS** - If you're planning virtualization, start with the host. It'll help you evaluate the feasibility of your project and define your strategy.
<br>
<br>

If you'd like a copy of the **VM Planning template** I made, [you can find it here](https://github.com/vespertron/SQLServer_VENV/blob/main/docs/vm_planning_template.xlsx).
<br>
If you prefer a simple **PowerShell cheat sheet**, [here you go](https://github.com/vespertron/SQLServer_VENV/blob/main/docs/get_sys_info.psm1).
<br>
If you'd like the **Short-Story-Long** 😱 you can find that monstrosity [here](https://github.com/vespertron/SQLServer_VENV/wiki/Setting-Up-a-Hypervisor-for-the-First-Time).

#virtualization #hyperv #sysadmin #homelab #techblog #powershell #infrastructure #windows #vm #dataplatform #homelabjourney