# Evidence Collection Guide

Use this folder for sanitized screenshots demonstrating completion. Do not commit raw packet captures, credentials, private keys, RDP files, or sensitive Azure account information.

## Recommended Filenames

| Filename | Required evidence |
|---|---|
| `01-resource-group-overview.png` | Resource group inventory containing both VMs and supporting network resources |
| `02-windows-vm-networking.png` | Windows NIC attached to `cc-lab-vnet` / `lab-subnet` |
| `03-linux-vm-networking.png` | Linux NIC attached to the same VNet and subnet |
| `04-icmp-request-reply.png` | Wireshark Echo request and reply pairs |
| `05-nsg-deny-rule.png` | `Deny-ICMP-Inbound` rule with priority 100 |
| `06-icmp-denied.png` | Requests continuing while replies stop or PowerShell reports timeouts |
| `07-ssh-traffic.png` | SSH or TCP port 22 traffic |
| `08-dhcp-renewal.png` | DHCP renewal traffic or documented renewal attempt |
| `09-dns-query-response.png` | DNS query and answer details |
| `10-rdp-traffic.png` | Brief TCP or UDP 3389 capture |
| `11-resource-group-deleted.png` | Final Azure portal view confirming cleanup |

## Sanitization Checklist

Before committing an image, conceal or crop:

- Azure subscription ID
- Tenant ID
- User email address when unnecessary
- Public IP address when it is not required for the lesson
- Passwords or authentication prompts
- RDP file contents
- Session tokens
- Browser account menus
- Billing or cost details
- Unrelated resources from the same subscription

Private RFC1918 addresses such as `10.x.x.x`, `172.16.x.x` through `172.31.x.x`, and `192.168.x.x` are normally acceptable for this isolated instructional environment, but follow your organization's policy.

## Add Images to the Main README

After adding a sanitized screenshot, use:

```markdown
![ICMP request and reply traffic](images/04-icmp-request-reply.png)
```

For an image stored in this `evidence` folder, use:

```markdown
![ICMP request and reply traffic](evidence/04-icmp-request-reply.png)
```

## Evidence Quality

Each screenshot should:

- Show the relevant Azure setting or packet details clearly.
- Include enough context to prove what was tested.
- Avoid excessive desktop or browser chrome.
- Use descriptive alt text in Markdown.
- Be referenced from the relevant README or lab-guide section.
