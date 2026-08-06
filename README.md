# Network Security Groups (NSGs) and Inspecting Network Protocols

A hands-on Microsoft Azure networking lab that demonstrates how cloud resources communicate and how common network protocols appear in Wireshark.

In this project, I deploy a Windows virtual machine and an Ubuntu Linux virtual machine in the same Azure virtual network and subnet. I then generate, capture, filter, and analyze **ICMP, SSH, DHCP, DNS, and RDP traffic**. Finally, I use an Azure **Network Security Group (NSG)** rule to interrupt and restore ICMP communication in real time.

> [!WARNING]
> Azure virtual machines, disks, public IP addresses, and related resources may generate charges. Complete the cleanup section and delete the entire lab resource group when finished.

## Project Objectives

- Create and organize Azure resources in a resource group.
- Deploy Windows and Ubuntu virtual machines in the same virtual network and subnet.
- Distinguish between public and private IP addressing.
- Capture and interpret network traffic with Wireshark.
- Observe ICMP, SSH, DHCP, DNS, and RDP behavior.
- Configure an NSG rule that blocks inbound ICMP traffic.
- Validate the effect of a firewall rule through packet evidence.
- Remove all lab resources to prevent unnecessary Azure charges.

## Technologies and Concepts

| Technology | Purpose in the lab |
|---|---|
| Microsoft Azure | Hosts the resource group, VMs, virtual network, subnet, NICs, public IP, and NSGs |
| Windows VM | Serves as the administrative workstation and Wireshark capture host |
| Ubuntu Linux VM | Serves as the private network destination for ICMP and SSH traffic |
| Wireshark and Npcap | Capture and inspect network packets |
| PowerShell | Generates ICMP, SSH, DHCP, and DNS activity |
| Network Security Groups | Permit or deny traffic based on direction, protocol, priority, source, and destination |
| Remote Desktop Protocol | Provides interactive access to the Windows VM over TCP/UDP 3389 |

## Lab Architecture

```mermaid
flowchart LR
    USER[Student Computer]
    INTERNET[Public Internet / DNS]

    subgraph AZURE[Microsoft Azure]
        RG[Resource Group<br/>cc-azure-lab-01-rg]

        subgraph VNET[Virtual Network<br/>cc-lab-vnet]
            subgraph SUBNET[Subnet<br/>lab-subnet]
                WIN[Windows VM<br/>windows-vm<br/>Wireshark]
                LINUX[Ubuntu VM<br/>linux-vm<br/>Private IP only]
                NSG[Linux VM NSG<br/>Temporary ICMP deny rule]
            end
        end
    end

    USER -->|RDP 3389 through public IP| WIN
    WIN -->|ICMP ping| LINUX
    WIN -->|SSH TCP 22| LINUX
    NSG -. filters inbound traffic .-> LINUX
    WIN -->|DNS queries and public ICMP| INTERNET
```

## Repository Structure

```text
azure-network-protocols/
├── README.md
├── SECURITY.md
├── PUBLISHING.md
├── .gitignore
├── docs/
│   ├── lab-guide.md
│   ├── instructor-workshop-guide.md
│   ├── knowledge-check.md
│   └── troubleshooting.md
├── evidence/
│   └── README.md
├── images/
│   └── README.md
└── resources/
    └── CourseCareers_Azure_Lab_01_How-To_Guide.docx
```

## Lab Modules

1. [Create the Azure lab environment](docs/lab-guide.md#module-1---create-the-azure-lab-environment)
2. [Connect to Windows and install Wireshark](docs/lab-guide.md#module-2---connect-to-windows-and-install-wireshark)
3. [Observe ICMP traffic](docs/lab-guide.md#module-3---observe-icmp-traffic)
4. [Control ICMP with an NSG](docs/lab-guide.md#module-4---control-icmp-with-a-network-security-group)
5. [Observe SSH traffic](docs/lab-guide.md#module-5---observe-ssh-traffic)
6. [Observe DHCP traffic](docs/lab-guide.md#module-6---observe-dhcp-traffic)
7. [Observe DNS traffic](docs/lab-guide.md#module-7---observe-dns-traffic)
8. [Observe RDP traffic](docs/lab-guide.md#module-8---observe-rdp-traffic)
9. [Delete all Azure resources](docs/lab-guide.md#lab-cleanup---delete-all-azure-resources)

## Protocol and Filter Reference

| Protocol | Wireshark display filter | Activity generated |
|---|---|---|
| ICMP | `icmp` | `ping <LINUX_PRIVATE_IP>` |
| SSH | `ssh || tcp.port == 22` | `ssh labuser@<LINUX_PRIVATE_IP>` |
| DHCP | `dhcp` | `ipconfig /renew` |
| DNS | `dns` | `nslookup google.com` |
| RDP | `tcp.port == 3389 || udp.port == 3389` | Interact with the remote Windows desktop |

## Key Demonstration: NSG Traffic Control

The Ubuntu VM is initially reachable from the Windows VM over ICMP because Azure NSGs include a default `AllowVNetInBound` rule at priority `65000`. The lab creates a custom inbound deny rule at priority `100`, which is evaluated first.

| Rule field | Value |
|---|---|
| Source | `VirtualNetwork` |
| Source port ranges | `*` |
| Destination | `Any` |
| Service | `Custom` |
| Destination port ranges | `*` |
| Protocol | `ICMP` or `ICMPv4` |
| Action | `Deny` |
| Priority | `100` |
| Name | `Deny-ICMP-Inbound` |

While this rule is active:

- PowerShell continues generating Echo requests.
- Wireshark shows outbound ICMP requests leaving the Windows VM.
- Echo replies from the Ubuntu VM stop appearing.
- The continuous ping reports `Request timed out`.
- Removing the temporary rule restores replies without restarting either VM.

## Evidence of Completion

The project is designed to include sanitized screenshots showing:

- Both VMs and supporting resources in the resource group.
- Both NICs connected to the same VNet and subnet.
- ICMP Echo requests and replies in Wireshark.
- The priority-100 NSG deny rule.
- ICMP requests continuing while replies are blocked.
- SSH traffic on TCP port 22.
- DHCP lease-renewal traffic.
- DNS queries and answers.
- A brief RDP capture on TCP or UDP port 3389.
- Final verification that the resource group was deleted.

See [Evidence Collection](evidence/README.md) for filenames and sanitization guidance.

## Key Takeaways

- Resources in the same Azure VNet and subnet can communicate through private IP addresses when security rules permit the traffic.
- A lower NSG priority number is evaluated before a higher priority number.
- Packet capture distinguishes traffic generation from successful delivery: requests may leave a host even when a firewall prevents replies.
- SSH encrypts session content, but packet metadata such as addresses, ports, timing, and packet sizes remains visible.
- DHCP renewals normally preserve an Azure VM's private address because the address is associated with the Azure network interface.
- DNS responses may differ by resolver, time, region, and content-delivery network.
- RDP produces ongoing traffic because it maintains an interactive session rather than performing a single request and response.
- Deleting the resource group is the safest way to remove every lab resource and associated cost source.

## Documentation

- [Complete Student Lab Guide](docs/lab-guide.md)
- [Instructor and Haiku Workshop Guide](docs/instructor-workshop-guide.md)
- [Student Knowledge Check](docs/knowledge-check.md)
- [Troubleshooting Guide](docs/troubleshooting.md)
- [Publishing Instructions](PUBLISHING.md)
- [Security and Screenshot Sanitization](SECURITY.md)

## Author

**Teagan Pacheco**  
Cybersecurity and Splunk Professional Services Consultant | Information Technology Instructor

This project was prepared as a CourseCareers instructional lab and portfolio demonstration.
