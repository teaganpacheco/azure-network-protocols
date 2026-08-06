# Azure Networking Lab 01: Student Lab Guide

## Build Two Virtual Machines and Observe Network Traffic

**Estimated time:** 90-120 minutes  
**Skill level:** Beginner

This lab deploys one Windows virtual machine and one Ubuntu Linux virtual machine in the same Azure virtual network and subnet. You will connect to the Windows VM with Remote Desktop, install Wireshark, generate several forms of network traffic, and observe how an Azure Network Security Group permits or denies traffic.

> [!CAUTION]
> Keep both virtual machines only until all modules are complete. Delete the entire resource group during cleanup.

## Learning Objectives

By completing this lab, you will be able to:

- Create and organize Azure resources in a resource group.
- Place Windows and Linux VMs in the same virtual network and subnet.
- Distinguish public IP addresses from private IP addresses.
- Capture and filter ICMP, SSH, DHCP, DNS, and RDP traffic.
- Use an NSG rule to deny and restore ICMP communication.
- Explain why SSH content is encrypted and why RDP generates continuous traffic.
- Delete the complete lab environment.

## Prerequisites

- Azure account with an active subscription.
- Permission to create VMs, public IP addresses, VNets, subnets, NICs, and NSGs.
- Modern web browser and access to the Azure portal.
- An RDP client. On macOS, use Microsoft Windows App.
- Azure quota for two small VMs in one region.
- A secure place to retain the disposable lab credentials.

## Recommended Naming Standard

| Setting | Recommended value |
|---|---|
| Resource group | `cc-azure-lab-01-rg` |
| Windows VM | `windows-vm` |
| Ubuntu VM | `linux-vm` |
| Virtual network | `cc-lab-vnet` |
| Subnet | `lab-subnet` |
| Administrator username | `labuser` |
| Region | Use the same available region for every resource |

## Wireshark Filter Reference

| Protocol | Display filter | What it reveals |
|---|---|---|
| ICMP | `icmp` | Ping requests and replies |
| SSH | `ssh || tcp.port == 22` | Encrypted SSH session traffic |
| DHCP | `dhcp` | Address lease-renewal traffic |
| DNS | `dns` | Name-resolution queries and responses |
| RDP | `tcp.port == 3389 || udp.port == 3389` | Remote Desktop session traffic |

---

# Module 1 - Create the Azure Lab Environment

## Task 1: Create the Resource Group

1. Open the [Azure portal](https://portal.azure.com/) and sign in.
2. Search for **Resource groups**.
3. Select **Create**.
4. Enter the following settings:

   | Field | Value |
   |---|---|
   | Subscription | Select the subscription assigned to you |
   | Resource group | `cc-azure-lab-01-rg` |
   | Region | Choose an available region and reuse it throughout the lab |

5. Select **Review + create**.
6. Select **Create**.
7. Wait for the portal notification confirming deployment.

> [!NOTE]
> A resource group is a logical container. Placing every lab resource in one resource group makes cleanup safer and faster.

## Task 2: Create the Windows VM and Virtual Network

1. Search for **Virtual machines**.
2. Select **Create** > **Azure virtual machine**.
3. On the **Basics** tab, enter:

   | Field | Recommended setting |
   |---|---|
   | Resource group | `cc-azure-lab-01-rg` |
   | Virtual machine name | `windows-vm` |
   | Region | Same region as the resource group |
   | Availability options | No infrastructure redundancy required |
   | Security type | Portal default unless the instructor specifies otherwise |
   | Image | Windows 11 Pro if available; otherwise supported Windows Server with Desktop Experience |
   | Size | Small general-purpose size; approximately 2 vCPU and 4 GB RAM recommended |
   | Username | `labuser` |
   | Password | Strong, unique, disposable lab password |
   | Public inbound ports | Allow selected ports |
   | Select inbound ports | RDP (3389) |

4. Open the **Networking** tab.
5. Configure:

   | Networking field | Recommended setting |
   |---|---|
   | Virtual network | Create new: `cc-lab-vnet` |
   | Address space | Portal suggestion or `10.0.0.0/16` |
   | Subnet | Create or rename to `lab-subnet` |
   | Subnet range | Portal suggestion or `10.0.0.0/24` |
   | Public IP | Create a new public IP |
   | NIC network security group | Basic |
   | Public inbound ports | RDP (3389) |

6. Restrict the RDP source to **My IP** when the portal offers that option.
7. On the **Management** tab, enable auto-shutdown for later the same day when available.
8. Select **Review + create**.
9. Resolve validation errors, select **Create**, and wait for deployment to finish.

> [!IMPORTANT]
> Auto-shutdown is only a safety control. It does not replace deleting the resource group.

## Task 3: Create the Ubuntu VM in the Same Network

1. Return to **Virtual machines**.
2. Select **Create** > **Azure virtual machine**.
3. Enter:

   | Field | Recommended setting |
   |---|---|
   | Resource group | `cc-azure-lab-01-rg` |
   | Virtual machine name | `linux-vm` |
   | Region | Exactly the same region as `windows-vm` |
   | Image | Ubuntu Server LTS, x64 Gen2 |
   | Size | Small available general-purpose size |
   | Authentication type | Password |
   | Username | `labuser` |
   | Password | Strong disposable lab password |
   | Public inbound ports | None |

4. Open **Networking**.
5. Select the existing network resources:

   | Networking field | Required setting |
   |---|---|
   | Virtual network | `cc-lab-vnet` - do not create another VNet |
   | Subnet | `lab-subnet` - use the same subnet as Windows |
   | Public IP | None preferred |
   | NIC network security group | Basic or portal-created NSG |

6. Select **Review + create** and then **Create**.
7. Wait for deployment to complete.

## Task 4: Verify Network Placement

1. Open `windows-vm` and record its public and private IP addresses.
2. Open `linux-vm` and record its private IP address.
3. Open the networking page for each VM.
4. Confirm both NICs are attached to `cc-lab-vnet` and `lab-subnet`.

### Verification Checkpoint

- [ ] Both VMs are in `cc-azure-lab-01-rg`.
- [ ] Both VMs are running in the same Azure region.
- [ ] Both NICs are attached to `cc-lab-vnet` / `lab-subnet`.
- [ ] `windows-vm` has a public IP and allows approved RDP access.
- [ ] `linux-vm` has a recorded private IP address.

---

# Module 2 - Connect to Windows and Install Wireshark

## Task 1: Download the RDP Connection Information

1. Open `windows-vm` in the Azure portal.
2. Select **Connect** > **RDP**.
3. Confirm the VM is running and TCP 3389 is reachable.
4. Download the RDP file or copy the VM's public IP address.

## Task 2: Start the Remote Desktop Session

- **Windows:** Open the `.rdp` file with Remote Desktop Connection.
- **macOS:** Open Windows App, add a PC using the public IP, and connect.
- **Linux:** Use an approved RDP client such as Remmina.

1. Sign in with `labuser` and the Windows VM password.
2. Accept the certificate warning only after confirming the destination matches your lab VM.
3. Complete the temporary VM's first-login prompts.

## Task 3: Install Wireshark

1. Open a browser inside `windows-vm`.
2. Navigate to the [official Wireshark download page](https://www.wireshark.org/download.html).
3. Download the current Windows x64 installer.
4. Run the installer and accept the default Wireshark components.
5. Install **Npcap** when prompted.
6. Open Wireshark as an administrator.
7. Select the active interface, usually **Ethernet** in Azure.

> [!NOTE]
> Wireshark may automatically exclude TCP 3389 when it detects that capture is occurring through RDP. Leave that protection enabled until the RDP module.

### Verification Checkpoint

- [ ] The RDP session is stable.
- [ ] Wireshark and Npcap are installed.
- [ ] The active Ethernet interface shows changing packet counts.
- [ ] A packet capture can be started and stopped.

---

# Module 3 - Observe ICMP Traffic

## Task 1: Capture a Private-Network Ping

1. Start a capture on the active Ethernet interface.
2. Apply the display filter:

   ```wireshark
   icmp
   ```

3. Open PowerShell.
4. Replace the placeholder and ping the Ubuntu VM:

   ```powershell
   ping <LINUX_PRIVATE_IP>
   ```

5. Observe alternating Echo requests and Echo replies.
6. Expand **Internet Control Message Protocol** in the packet details pane.
7. Identify the ICMP type, sequence number, source IP, and destination IP.

**Expected result:** PowerShell receives replies, and Wireshark shows request/reply pairs between private IP addresses.

## Task 2: Capture an Internet-Bound Ping

1. Keep the `icmp` filter applied.
2. Run:

   ```powershell
   ping www.google.com
   ```

3. Observe the public destination address.

> [!NOTE]
> Some public services do not answer ICMP consistently. Outbound Echo requests still demonstrate ICMP activity. You may also try `ping 8.8.8.8`.

### Verification Checkpoint

- [ ] Captured private ICMP requests and replies.
- [ ] Identified source and destination private IPs.
- [ ] Generated ICMP traffic to a public hostname or address.

---

# Module 4 - Control ICMP with a Network Security Group

Azure NSGs contain a default `AllowVNetInBound` rule at priority `65000`. A custom rule with a smaller priority number is evaluated first.

## Task 1: Start a Continuous Ping

1. In PowerShell on `windows-vm`, run:

   ```powershell
   ping -t <LINUX_PRIVATE_IP>
   ```

2. Keep Wireshark running with the `icmp` filter.
3. Confirm requests and replies appear before changing the NSG.

## Task 2: Create the Inbound Deny Rule

1. Return to the Azure portal on your local computer.
2. Open `linux-vm`.
3. Open **Networking** or **Network settings**.
4. Open the NSG associated with the Linux VM NIC.
5. Add an inbound security rule with:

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

6. Save the rule.
7. Wait several seconds for propagation.

## Task 3: Observe the Denied Traffic

1. Return to the RDP session.
2. Observe `Request timed out` messages in PowerShell.
3. Observe that Echo requests continue leaving Windows while Echo replies stop.

> [!IMPORTANT]
> A timeout does not prove the remote VM is powered off. It proves only that the expected response did not return. Here, the NSG intentionally discards inbound ICMP.

## Task 4: Restore ICMP Traffic

1. Delete `Deny-ICMP-Inbound`, or change its action to **Allow**.
2. Wait for the change to propagate.
3. Confirm replies resume without restarting either VM.
4. Stop the continuous ping:

   ```text
   Ctrl+C
   ```

### Verification Checkpoint

- [ ] Continuous ping worked before the deny rule.
- [ ] The custom rule priority was lower than 65000.
- [ ] Requests continued while replies stopped.
- [ ] Removing the rule restored replies.
- [ ] The temporary deny rule no longer exists.

---

# Module 5 - Observe SSH Traffic

## Task 1: Prepare the Capture

1. Start a new capture.
2. Apply:

   ```wireshark
   ssh || tcp.port == 22
   ```

## Task 2: Open the SSH Session

1. Open PowerShell.
2. Connect to Ubuntu:

   ```powershell
   ssh labuser@<LINUX_PRIVATE_IP>
   ```

3. Accept the host-key prompt only after confirming the IP belongs to `linux-vm`.
4. Enter the Linux password. It will not appear as you type.
5. Run:

   ```bash
   whoami
   pwd
   hostname
   ip addr
   uname -a
   ```

6. Observe port 22 activity in Wireshark.
7. Exit:

   ```bash
   exit
   ```

> [!NOTE]
> Wireshark shows addresses, ports, timing, packet size, the SSH handshake, and encrypted application data. It does not display commands or passwords in plaintext because SSH encrypts the payload.

### Verification Checkpoint

- [ ] Connected through the Linux private IP.
- [ ] Observed SSH or TCP 22 packets.
- [ ] Ran commands successfully in Ubuntu.
- [ ] Explained why command text is unreadable.
- [ ] Exited cleanly.

---

# Module 6 - Observe DHCP Traffic

## Task 1: Prepare an Elevated Shell

1. Open PowerShell or Windows Terminal as administrator.
2. Start a fresh capture.
3. Apply:

   ```wireshark
   dhcp
   ```

## Task 2: Renew the Lease

1. Run:

   ```powershell
   ipconfig /renew
   ```

2. Look for a DHCP Request, DHCP ACK, or other renewal messages.
3. Confirm the assigned address:

   ```powershell
   ipconfig /all
   ```

> [!CAUTION]
> Do not run `ipconfig /release` inside the RDP session. Releasing the active adapter may interrupt the remote connection.

Azure assigns the private address to the network interface and presents it to the guest through DHCP. Renewal normally retains the same address because the Azure NIC configuration has not changed.

### Verification Checkpoint

- [ ] Ran `ipconfig /renew` from an elevated shell.
- [ ] Observed or documented the DHCP renewal attempt.
- [ ] Verified a valid private IP remained assigned.
- [ ] Did not run `ipconfig /release`.

---

# Module 7 - Observe DNS Traffic

## Task 1: Prepare the Capture

1. Start a new capture.
2. Apply:

   ```wireshark
   dns
   ```

## Task 2: Query Domain Names

Run:

```powershell
nslookup google.com
nslookup disney.com
```

In Wireshark:

1. Select a DNS response.
2. Expand **Domain Name System**.
3. Locate the query name, query type, response code, and returned IPv4 or IPv6 addresses.

> [!NOTE]
> DNS answers can differ by time, region, resolver, and content-delivery network. Students do not need identical IP addresses; they need to locate matching questions and answers.

### Verification Checkpoint

- [ ] Captured a query and response for `google.com`.
- [ ] Captured a query and response for `disney.com`.
- [ ] Located the queried name and a returned address.
- [ ] Explained why different students may receive different answers.

---

# Module 8 - Observe RDP Traffic

> [!CAUTION]
> Capturing the same RDP traffic used to display Wireshark may generate many packets and make the session sluggish. Keep the capture brief.

## Task 1: Check for an Automatic RDP Exclusion

1. Stop the current capture.
2. Open **Capture Options**.
3. Inspect the capture filter on Ethernet.
4. If it contains `not tcp port 3389`, temporarily clear it.
5. Start a new capture.
6. Apply:

   ```wireshark
   tcp.port == 3389 || udp.port == 3389
   ```

## Task 2: Generate and Observe RDP Activity

1. Remain idle for several seconds and observe the packet rate.
2. Move windows, type text, and open the Start menu.
3. Compare packet density while idle and active.
4. Stop the capture after approximately 10-15 seconds.
5. Restore the protective RDP capture exclusion if it originally existed.

RDP continuously exchanges screen updates, input, acknowledgments, keepalives, and virtual-channel data. It is not limited to one request and one response.

### Verification Checkpoint

- [ ] Temporarily removed the RDP exclusion if present.
- [ ] Observed TCP or UDP 3389 traffic.
- [ ] Compared activity while interacting and idle.
- [ ] Stopped the high-volume capture promptly.
- [ ] Restored the protective filter when appropriate.

---

# Lab Cleanup - Delete All Azure Resources

> [!WARNING]
> Stopping or deallocating VMs does not remove all disks, public IP addresses, or associated costs. Delete the resource group.

1. Save required screenshots and notes without exposing credentials or sensitive identifiers.
2. Exit SSH and stop all captures.
3. Sign out of or close Remote Desktop.
4. Open **Resource groups** in the Azure portal.
5. Select `cc-azure-lab-01-rg`.
6. Verify it contains both VMs, disks, NICs, public IPs, NSGs, and the VNet.
7. Select **Delete resource group**.
8. Type the resource group name when prompted.
9. Confirm deletion.
10. Refresh until the resource group no longer appears.

### Final Verification

- [ ] The RDP session is closed.
- [ ] `cc-azure-lab-01-rg` no longer appears.
- [ ] `windows-vm` and `linux-vm` no longer appear.
- [ ] No lab disks, NICs, public IPs, NSGs, or VNet remain.

## Continue Learning

- Complete the [Student Knowledge Check](knowledge-check.md).
- Review the [Troubleshooting Guide](troubleshooting.md).
- Add sanitized screenshots using the [Evidence Collection Guide](../evidence/README.md).
