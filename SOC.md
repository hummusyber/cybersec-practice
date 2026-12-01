# SOC
## JetBrains TeamCity Task
Scenario narrates that an attacker was able to exploit a vuln and gain access to web server, allowing them to upload webshells and gain full access of the system.
A PCAP file had been provided for analysis, including understanding the timeline and methodology of the whole attack.

### 1. Finding the IP of the malicious party
| # | Task | Filter / Tool | Finding & Reasoning |
|---|------|---------------|---------------------|
| 1 | Attacker IP | `http.request.method=="POST" && http.request.uri contains "/admin/pluginUpload.html"` | A normal visitor has no reason to POST an upload to an admin plugin page, so the source IP in the IPv4 header of the request would be of the attacker. |
| 2 | Server version | `ip.src==23.158.56.196 && http contains "server"` | Filtered to show attacker's HTTP traffic and searched for "server". By following the, the full request and response in plain text could be found which revealed the web server software and version in the server's response. The server version would help in knowing which vulns could be exploited specific to that version. |
| 3 | Vulnerability | Searched vulnerabilities specific to version 2023.11.3 | Looked up vulnerabilities present in version 2023.11.3 of the web server, of which the one that matched the most was CVE-2024-27198. |
| 4 | Username and Password | `ip.src==23.158.56.196 && http.request.uri contains "/users"` | Filtered to find packets from attacker containing "/users" within the URI request; followed HTTP stream to find the username and password attacker logged in with, along with the role. |
