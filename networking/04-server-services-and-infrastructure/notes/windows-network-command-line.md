# Windows Network Command-Line Validation

This Proxmox lab used a Windows 11 domain client to check access to the domain controller's SYSVOL share. Replace `dc.example.test` with your own controller's fully qualified domain name (FQDN).

## Commands

In Command Prompt:

~~~cmd
ipconfig /all
nslookup -type=A dc.example.test
ping -4 -n 4 dc.example.test
~~~

In PowerShell, from the domain user's session:

~~~powershell
Test-NetConnection dc.example.test -Port 445
dir "\\dc.example.test\SYSVOL"
~~~

## Results

| Command | What it checks | Lab result |
|---|---|---|
| `ipconfig /all` | Shows adapter settings, including DHCP, IP configuration, and DNS servers. | Ethernet used a DHCP-assigned IPv4 address on a /24 network and the lab DNS resolver. |
| `nslookup -type=A` | Queries DNS for the controller's IPv4 address. | The A record returned the controller's IPv4 address. The resolver's name appeared as `UnKnown`. [DNS output](../screenshots/07-dns-a-record-redacted.webp) |
| `ping -4 -n 4` | Sends four ICMP echo requests over IPv4. | All four requests received replies in under 1 ms, with 0% packet loss. [Ping output](../screenshots/08-icmp-replies-redacted.webp) |
| `Test-NetConnection -Port 445` | Attempts a TCP connection to the controller on the SMB port. | `TcpTestSucceeded: True`. [TCP test output](../screenshots/09-smb-port-test-redacted.webp) |
| `dir` | Lists the SYSVOL share using a UNC path. In PowerShell, `dir` is an alias for `Get-ChildItem`. | The domain session could list the domain directory in SYSVOL over SMB. [Share listing](../screenshots/10-sysvol-listing-redacted.webp) |

The A record, the ping replies, and the TCP check used the same target IPv4 address. The share listing completed the check by verifying access in the domain user's session.

The screenshots have account paths, lab hostnames, domain names, and IP addresses masked.

[Back to Server Services and Infrastructure Validation](../README.md)
