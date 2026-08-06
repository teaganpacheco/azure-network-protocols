# Instructor and Haiku Workshop Guide

This runbook converts the student lab into a sequence suitable for a self-paced Haiku recording or a live, interactive workshop.

## Instructional Approach

For each chapter:

1. Explain the purpose before navigating the interface.
2. Demonstrate the action slowly.
3. Describe the evidence students should see.
4. Pause at the checkpoint.
5. Ask students to explain the behavior, not merely confirm that a command worked.

## Suggested Chapter Plan

| Chapter | Time | Demonstration focus | Student checkpoint |
|---|---:|---|---|
| 1. Architecture and cost safety | 5-8 min | Draw the traffic path; explain resource groups, public/private IPs, and cleanup | Students identify what must be deleted |
| 2. Create Windows VM and VNet | 12-15 min | Create the resource group, Windows VM, public IP, RDP rule, VNet, and subnet | Windows VM deployment completes |
| 3. Add Ubuntu to the same VNet | 8-10 min | Reuse the resource group, region, VNet, and subnet; record the private IP | Both NICs show the same VNet/subnet |
| 4. RDP and Wireshark | 10-12 min | Connect to Windows; install Wireshark/Npcap; identify Ethernet | Students start a capture |
| 5. ICMP and NSG | 15-20 min | Capture ping; create priority-100 deny rule; remove it and observe recovery | Students see requests without replies, then recovery |
| 6. SSH | 8-10 min | SSH to the private IP; run commands; contrast metadata and encrypted content | Students explain encryption |
| 7. DHCP and DNS | 10-12 min | Renew the lease; run `nslookup`; inspect request/response details | Students identify matching exchanges |
| 8. RDP capture | 5-7 min | Briefly remove the RDP exclusion; compare idle and active packet rates | Students explain continuous traffic |
| 9. Cleanup and recap | 8-10 min | Delete the resource group and verify removal | Empty resource-group search result |

## Recording Cues

### Chapter 1: Architecture

Draw this path before opening Azure:

```text
Student computer -> RDP public IP -> windows-vm -> private VNet -> linux-vm
```

Emphasize that the Ubuntu VM does not require a public IP because administration occurs from the Windows VM over the private VNet.

### Chapter 2: Resource Creation

Pause on the resource group overview and show the complete inventory. Explain that every resource shares one lifecycle and will be removed together.

### Chapter 3: Network Verification

Open both VM networking pages side by side. Point out the identical VNet and subnet names and the difference between the Windows public IP and both VMs' private IPs.

### Chapter 4: Wireshark

Show how to identify the active interface through its moving packet graph. Explain:

- A **capture filter** limits what is collected.
- A **display filter** changes what is shown after capture.

Mention the automatic RDP exclusion before students accidentally remove it.

### Chapter 5: ICMP and NSG

Keep PowerShell and Wireshark visible when saving the NSG rule. Narrate the transition:

1. Requests and replies are visible.
2. The priority-100 deny rule becomes effective.
3. Requests continue leaving Windows.
4. Replies stop returning.
5. Removing the rule restores traffic.

Ask: **Does a ping timeout prove the Linux VM is powered off? Why or why not?**

### Chapter 6: SSH

Type commands slowly while packets update. Compare visible metadata with encrypted content. Ask what an observer can still infer from source/destination addresses, timing, and packet size.

### Chapter 7: DHCP and DNS

Before `ipconfig /renew`, show `ipconfig /all` and identify:

- DHCP Enabled
- IPv4 address
- Lease details
- DNS server

For DNS, expand **Queries** and **Answers** and connect the hostname to the returned IP address.

### Chapter 8: RDP

Keep the capture to 10-15 seconds. First remain idle, then drag a window around. Ask students to compare packet density and explain why visual changes require more data.

### Chapter 9: Cleanup

Treat cleanup as a required learning objective. Keep the workshop open until students verify that the resource group no longer appears.

## Live Workshop Facilitation Notes

- Ask students to share only private IP addresses when troubleshooting. Never request passwords or complete subscription identifiers.
- Use frequent pause points because Azure deployment times vary.
- Maintain a prepared backup environment in case a subscription lacks a desktop image or VM quota.
- Narrate packet direction, addresses, ports, protocol, rule priority, and expected result.
- Keep a visible parking lot for questions that would interrupt the current procedure.
- Pair students who finish early with students who need navigation support, but do not have them share credentials.
- Require cleanup evidence before dismissal.

## Suggested Student Evidence

1. Resource group showing both VMs and network resources.
2. Both NICs showing the same VNet and subnet.
3. ICMP request/reply capture.
4. Priority-100 NSG deny rule.
5. Continuous ping timing out while requests remain visible.
6. SSH traffic on TCP port 22.
7. DHCP renewal evidence.
8. DNS query and response.
9. Brief RDP 3389 capture.
10. Final view confirming resource-group deletion.

## Discussion Prompts

- Why does the Ubuntu VM not need a public IP for this design?
- What evidence distinguishes packet creation from successful delivery?
- Why does a priority of 100 override the default VNet allow rule at 65000?
- What can an analyst infer from encrypted SSH traffic?
- Why can two students receive different DNS answers for the same name?
- Why does RDP continue sending traffic while the user appears idle?
- Why is resource-group deletion preferable to deleting only the VMs?

## Portal Variations

Azure portal labels and defaults may change. Preserve the required design even if screens differ:

- One resource group
- One region
- One VNet
- One subnet
- RDP access to Windows
- Private connectivity from Windows to Ubuntu
- Temporary custom NSG deny rule
- Complete resource-group cleanup
