## 🔧 Planning a Virtualization Host: What I Learned from Auditing My Own Machine

I built this environment from scratch to sharpen my infrastructure skills and better understand how virtualization supports modern data platforms. With a background in data analytics and database administration, I wanted hands-on experience planning a virtual lab — from auditing host capacity to configuring Hyper-V and separating workloads.

📌 **The goal?** Build a simulated on-prem environment to eventually migrate to Azure Data Factory.

### 🖥 What I Audited Using PowerShell
- **Processor**: Model, physical cores, logical threads  
- **Memory**: Total RAM, ECC support  
- **Storage**: Disk type (SSD/NVMe), capacity  
- **Networking**: NIC count, speed  
- **Firmware/Security**: Virtualization support, Secure Boot  
- **OS**: Version, edition, power plan, license status  
- **Hyper-V & Updates**: Role installed, patch status  

---

### 😮 Surprising Takeaways
- ECC memory isn’t standard — most laptops don’t support it  
- Hyper-V ≠ “on” just because virtualization is enabled  
- Windows Update logs are… an adventure  
- Wi-Fi ≠ server-grade networking (600 Mbps doesn’t cut it)

---

### 🧰 I Created a System Inventory Template to Document It All:
- ✅ Resource categories  
- ✅ PowerShell audit commands  
- ✅ Interpretation logic  
- ✅ Notes + change tracking  

This lays the groundwork for:
- VM planning  
- Host capacity management  
- Repeatable deployment strategy

---

### 🧱 About That Business Case…

My imaginary scenario: a **parent company** providing centralized services to **two subsidiaries** — with Dev, Staging, and Prod environments for:
- SQL Server  
- Web/API  
- File Sharing  
- Active Directory  

That’s **9–27 virtual machines**… on a personal laptop 😅

---

### 🤔 Can I Pull That Off?

**Short answer:** Not really.  
**Long answer:** Let’s optimize.

#### Option 1: Combine Environments by Tier
- 1 SQL VM per tier (multi-tenant-style)  
- 1 API VM per tier  
- Centralized AD and File Share  
→ ~8 total VMs

#### Option 2: Temporarily Cycle Environments
- Run Dev + 1 Staging + 1 Prod  
- Pause others as needed

#### Option 3: Hybrid with Azure
- Keep Dev local  
- Run Staging/Prod in the cloud  
- Use ADF earlier than planned

---

### ✅ TL;DR: What Can I Realistically Run?

| Scenario                            | Feasible?     |
|-------------------------------------|---------------|
| Full 9-environment separation       | ❌ Nope        |
| Shared-environment model (tiered)  | ✅ Yes         |
| 3–5 active VMs with isolation       | ✅ Yes         |
| 8+ VMs (light workloads only)       | ⚠️ Risky       |
| Full dev cycle + ADF migration      | ✅ Absolutely  |

---

So… I set out to simulate an **on-prem architecture** and ended up planning a **hybrid model with cloud integration**. Sounds like the future found me anyway 😉

---

### 🧩 Want to Try It Yourself?
- [VM Planning Template 📊](https://github.com/vespertron/SQLServer_VENV/blob/main/virtualization/docs/resource_allocation_audit_TEMPLATE.xlsx)
- [PowerShell Audit Cheat Sheet 💻](https://github.com/vespertron/SQLServer_VENV/blob/main/virtualization/docs/get_sys_info.psm1)
- [Full write-up for the nerds 🤓](https://github.com/vespertron/SQLServer_VENV/wiki/Preparing-Your-Windows-Machine-for-Virtualization:-What-to-Check-First)

---

#virtualization #homelab #sysadmin #hyperv #powershell #infrastructure #techblog #vm #azuredatafactory #dataplatform #learninginpublic
