# SOC
## JetBrains TeamCity Task
Scenario narrates that an attacker was able to exploit a vuln and gain access to web server, allowing them to upload webshells and gain full access of the system.
A PCAP file had been provided for analysis, including understanding the timeline and methodology of the whole attack.

### 1. Finding the IP of the malicious party
| # | Task | Filter / Tool | Finding & Reasoning |
|---|------|---------------|---------------------|
| 1 | Attacker IP | `http.request.method=="POST" && http.request.uri contains "/admin/pluginUpload.html"` | A normal visitor has no reason to POST an upload to an admin plugin page. The source IP in the IPv4 header of the request would be of the attacker. |
| 2 | Server version | `ip.src==23.158.56.196 && http contains "server"` | Using the attacker's IP found from the previous question to find packets sent from their address, and then searching for "server" within HTTP packets. |
