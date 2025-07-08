# High-Level Goal
1. Assign a **static IP** so that the machine has predictable networking (important for domain controller, SQL server, etc.)
2. Still be able to **connect to the internet** to download updates, install software, etc.

## First: Check Your Virtual Network Setup
In **VMWare Workstation**, you probably want the Base VM to use a **NAT** connection:
- **NAT** shares your host's internet connection with the VM.
- It's the easiest way to give a VM internet access while still allowing static IP config.

### Check this in VMWare:
1. Power off you VM.
2. Go to **VM > Settings > Network Adapter**.
3. Make sure it's connected and set to:
`Connected`
`Connect at power on`
**Network connection: [NAT]**

## Next: Set a Static IP That Works with NAT
NAT creates a **private network** on your host. Typically, the subnet is something like:
- **Gateway (VMnet8 interface)**: 192.168.100.1
- **DHCP Range**: 192.168.100.128 to 192.168.100.254
- You can confirm this by going to:
  - On Windows host: Start > “Virtual Network Editor” > Select VMnet8 > Check subnet and gateway.

### Use a static IP outside the DHCP range:
For example:
- **IP Address**: 192.168.100.10
- **Subnet Mask**: 255.255.255.0
- **Default Gateway**: 192.168.100.1
- **DNS Servers**: Use external, e.g. 8.8.8.8 and 1.1.1.1

