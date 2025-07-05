As a data professional stepping deeper into infrastructure and system design, I recently took on the challenge of planning a virtual environment from scratch. What started as a technical exercise turned into an eye-opening dive into the world of hypervisors, resource planning, workload isolation, and tenant-aware architecture. Here's what I learned, and how you can apply the same thinking in your own environments.

***

# Why Virtualization?
Virtualization lets you run multiple virtual machines (VMs) on a single physical server, isolating workloads, optimizing resources, and preparing your stack for scalability or migration to the cloud. It's the foundation of modern infrastructure, whether you're hosting in your own data center or building a hybrid environment. It provides several important benefits:

## 1. Security Isolation
Each service has different vulnerabilities:
- A **public-facing website** is exposed to the internet and more likely to be targeted.
- A **database** often holds sensitive customer or business data.
- A **file-sharing system* might be used internally by employees with shared drives.

#### Why separate?
- If your website gets hacked, you don't want the attacker to also access your database or file server.
- Different access controls are needed (e.g., developers may access the web server, but not the DB)

## 2. Performance Management
Each service has different resource demands:
- **Web servers** are typically CPU-light but may spike with traffic.
- **Databases** are **RAM and disk-intensive** with high IOPS.
- **File-sharing** services need a lot of **storage** and consistent disk throughput.

#### Why separate?
- If they share a machine and the DB hogs memory, the website could crash.
- If someone uploads a huge file, it could slow down DB performance.

## 3. Fault Isolation
If something goes wrong, you want to contain the damage.
- Website bug? Only reboot the web server VM.
- Database upgrade? Don't risk taking down the entire stack.

#### Why separate?
- Isolated systems prevent **single points of failure**.
- Recovery is faster and safer when you know what went down.

## 4. Deployment and Maintenance Flexibility
Each service evolves at its own pace:
- Websites get updated frequently.
- Databases require careful versioning and backups.
- File servers need audit logging and storage tuning.

#### Why separate?
- You can patch, reboot, or scale **one** service without touching the others.
- You can move the website to the cloud later without impacting the DB or file share.

## 5. Access and Ownership Separation
Different teams may manage each component:
- DevOps team handles the website
- DBA manages the database
- IT or sysadmin manages file shares

#### Why separate?
- You don't want to give a web developer admin access to a file server or database.
- Role-based access is easier and safer when systems are separated.


## In Summary

| **Component** | **Risks** | **Needs** | **Separation Benefit** |
|---|---|---|---|
| Website | public-facing, vulnerable | Frequent updates | Contain attacks and updates |
| Database | sensitive, critical | high RAM/IO, backups | Protect data and tune performance |
| File Server | internal, large storage | user access, auditing | prevent congestion, enable quotas |

For my case, I was designing a centralized services infrastructure for a parent company that supports multiple subsidiary businesses. Each had needs around HR, IT, legal, reporting, and database systems, and each needed to be isolated from the others to maintain competitive secrecy.

***

# Getting Started with Virtualization
## Hypervisors
### What on Earth is that?
Imagine you have one big house, that’s your physical computer (called a "host"). Instead of letting just one family live there, you divide it into separate apartments. Each apartment has its own bedroom, kitchen, and bathroom. Now, multiple families can live in the same building without interfering with each other.

A hypervisor is like the property manager who builds and manages these apartments. It splits your physical computer into multiple virtual machines (VMs), each acting like its own computer, running its own operating system and apps.

**Simply put**, a hypervisor is software that lets one physical computer act like many. It creates and manages virtual machines so you can run multiple "mini-computers" inside one big one, each doing its own thing safely and separately.

**In the real world**, you may have a website, a database, and a file-sharing system.

![Hypervisor](https://upload.wikimedia.org/wikipedia/commons/2/22/OS_vs_Hardware_virtualization.png)

### Choosing the Right Hypervisor
There are many options out there (Hyper-V, VMware, Proxmox, KVM) but the right one depends on your environment.

- Hyper-V makes sense in a Windows-based ecosystem
- VMware offers robust enterprise HA features but comes at a cost
- Proxmox/KVM are great for Linux-native, open-source shops

I was setting up secure SQL servers which I know will eventually be migrated to Azure Data Factory, so I leaned toward Hyper-V based on its tight integration with Windows Server, PowerShell automation, Active Directory and Azure. *However*, I was using Windows 10 **Home** (not *pro*), which is not easily compatible with Hyper-V. Plus, VMWare is what the real-world company reported to use for their enterprise. Therefore, I chose VMWare.
