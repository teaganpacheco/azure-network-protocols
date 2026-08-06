# Student Knowledge Check

Answer each question after completing the lab. Support answers with packet, addressing, or NSG evidence where appropriate.

## Questions

1. Why did both VMs need to be placed in the same virtual network and subnet?

2. What is the difference between the Windows VM's public IP address and private IP address?

3. Why did the custom NSG deny rule require a priority smaller than `65000`?

4. What Wireshark evidence showed that the NSG was dropping replies rather than stopping the Windows VM from sending requests?

5. Why could Wireshark not display the commands typed inside the SSH session?

6. Why did `ipconfig /renew` normally retain the same private IP address in Azure?

7. What information appears in a DNS query and response?

8. Why does an active RDP session generate traffic even when the user appears idle?

9. Why is deleting the resource group better than deleting only the two VMs?

## Optional Analysis Questions

10. What information about an SSH session remains visible even though the payload is encrypted?

11. How would the lab design change if the Ubuntu VM were placed in a different VNet?

12. What security risk is introduced by allowing RDP from `Any` instead of limiting it to the student's current public IP?

13. Which layers of the TCP/IP model are represented by ICMP, TCP, SSH, DHCP, DNS, and RDP?

14. How could an analyst distinguish an NSG block from a DNS-resolution failure?

## Submission Format

Submit one of the following:

- A Markdown document containing the answers and links to sanitized evidence images.
- A PDF export of the completed worksheet.
- A short recorded walkthrough explaining the NSG and protocol observations.
