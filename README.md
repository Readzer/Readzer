# Sean Read | Cyber security portfolio

After 14 years in physical security and CCTV, I’m moving into cyber security. I’ve completed my HNC and I’m now studying for an HND in Cyber Security in Scotland. I’m interested in security operations and digital forensics.

## Network defence lab

[View the pfSense and Snort lab, network diagram and test results](https://github.com/Readzer/pfsense-snort-lab)

**Snort · Detection and prevention**  
How could I tell whether Snort had actually stopped the traffic? I compared alerts with the blocked hosts list. After I removed the test source from the list and repeated the test, Snort blocked it again. That second test helped me distinguish a fresh block from one left over from the first run.

**pfSense · Network segmentation**  
I placed two Kali Linux virtual machines on separate virtual networks. I configured a pfSense interface and DHCP range for each network so traffic between the machines passed through the firewall. This gave me a single point to monitor traffic during the Snort tests.

## Windows administration

**Active Directory · Group Policy**  
I set up a Windows Server 2025 domain, joined a Windows 11 client and configured a Group Policy to restrict writes to removable storage. The aim was to prevent users from copying files to USB drives while keeping read access available.

## Digital forensics

**Guymager · PCAPdroid · Wireshark**  
In a simulated insider investigation, I used Guymager to image storage and record hashes for integrity checks. I also captured network traffic with PCAPdroid and examined it in Wireshark. The two evidence sources answer different questions about what was stored on a device and what travelled over the network.

## Other projects

- [Network security assessment](https://github.com/Readzer/cyber-security-assessment-lab) — A controlled lab assessment with a written report and remediation recommendations.
- [Smart environment monitor](https://github.com/Readzer/smart-environment-monitor) — A Raspberry Pi project using Python and Flask to display sensor data and automate responses.
- [Stargate](https://github.com/Readzer/stargate-recon-tool) — A Python network diagnostics and logging tool built during my HNC.
