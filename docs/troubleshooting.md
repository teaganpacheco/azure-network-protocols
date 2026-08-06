# Troubleshooting Guide

Use symptoms and observable evidence to isolate the problem. Avoid deleting and recreating resources until configuration, addressing, routing, and security rules have been checked.

| Symptom | What to check |
|---|---|
| Windows desktop image is unavailable | Choose an available supported Windows desktop image. If unavailable, use supported Windows Server with Desktop Experience. The networking exercises remain the same. |
| VM size is unavailable | Choose another small general-purpose size or use a region where the subscription has quota. Keep both VMs in the same region. |
| RDP cannot connect | Confirm `windows-vm` is running, has a public IP, and its NSG permits TCP 3389 from your current public IP. Re-download the RDP file after a public IP change. |
| Ping to Linux fails before the deny rule | Verify the private IP, running state, identical VNet/subnet, and effective NSG rules. Confirm the temporary deny rule does not already exist. |
| Ping still works after the deny rule | Confirm the rule is inbound on the NSG associated with `linux-vm`, uses ICMP/ICMPv4, has action **Deny**, and has a priority smaller than 65000. |
| SSH is refused or times out | Verify the private IP, username, running state, same VNet, and effective TCP 22 rules. A password prompt means network connectivity is working. |
| Wireshark shows no ICMP, SSH, or DNS packets | Confirm the capture is active on Ethernet. Clear the display filter to verify that packets are being collected. Make sure a display filter was entered in the display-filter field rather than in Capture Options. |
| No DHCP packets appear | Confirm Ethernet capture is running, clear and reapply `dhcp`, open an elevated shell, and repeat `ipconfig /renew`. The exchange may be brief. |
| No RDP packets appear | Open Capture Options and temporarily remove an automatic `not tcp port 3389` capture filter. Apply `tcp.port == 3389 || udp.port == 3389` as the display filter. |
| RDP becomes slow during capture | Stop the capture immediately and restore the RDP exclusion. Keep RDP captures brief. |
| Resource group deletion fails | Open the deletion error, remove any resource lock, confirm delete permission, and retry. Identify the specific resource blocking removal. |

## Diagnostic Commands

### Windows Addressing

```powershell
ipconfig /all
route print
arp -a
```

### Windows Connectivity

```powershell
ping <LINUX_PRIVATE_IP>
Test-NetConnection <LINUX_PRIVATE_IP> -Port 22
```

### SSH with Diagnostic Output

```powershell
ssh -v labuser@<LINUX_PRIVATE_IP>
```

### Ubuntu Addressing and SSH Service

```bash
ip addr
ip route
hostname
sudo systemctl status ssh
```

## Effective NSG Review

When an NSG rule does not behave as expected:

1. Identify whether an NSG is attached to the NIC, subnet, or both.
2. Open the Linux VM's **Effective security rules**.
3. Confirm the custom rule direction is **Inbound**.
4. Confirm the protocol is ICMP or ICMPv4.
5. Confirm the source includes the Windows VM's private network.
6. Confirm **Deny** is selected.
7. Confirm its priority is smaller than the rule it must override.
8. Allow several seconds for propagation.

## Wireshark Capture Checklist

- Is the capture running?
- Is the correct Ethernet interface selected?
- Are packets visible with the display filter cleared?
- Is the expression a display filter rather than a capture filter?
- Is an automatic RDP exclusion suppressing port 3389?
- Was the traffic generated after the capture began?
