\# Cybersecurity Task 4 – Setup and Use a Firewall on Windows



\## Objective

Configure and test basic firewall rules to allow or block network traffic using Windows Defender Firewall.



\## Tools Used

\- Windows 11

\- Windows Defender Firewall with Advanced Security

\- Windows PowerShell



\## Tasks Performed



1\. Opened Windows Defender Firewall with Advanced Security.

2\. Viewed existing inbound firewall rules.

3\. Created a new inbound firewall rule.

4\. Selected TCP protocol.

5\. Specified local port 23 (Telnet).

6\. Selected Block the Connection.

7\. Applied the rule to Domain, Private, and Public profiles.

8\. Verified the firewall rule using PowerShell.

9\. Checked the protocol and port configuration.

10\. Removed the temporary test rule after verification.



\## Firewall Rule Configuration



| Setting | Value |

|---|---|

| Rule Name | Block Telnet Port 23 |

| Direction | Inbound |

| Protocol | TCP |

| Local Port | 23 |

| Action | Block |

| Profile | Any |

| Enabled | Yes |



\## PowerShell Commands



\### Create Firewall Rule

```powershell

New-NetFirewallRule -DisplayName "Block Telnet Port 23" -Direction Inbound -Protocol TCP -LocalPort 23 -Action Block -Profile Any

```



\### Verify Firewall Rule

```powershell

Get-NetFirewallRule -DisplayName "Block Telnet Port 23"

```



\### Check Port Configuration

```powershell

Get-NetFirewallPortFilter -AssociatedNetFirewallRule (Get-NetFirewallRule -DisplayName "Block Telnet Port 23")

```



\### Remove Firewall Rule

```powershell

Remove-NetFirewallRule -DisplayName "Block Telnet Port 23"

```



\## How a Firewall Works



A firewall monitors incoming and outgoing network traffic based on predefined security rules. It allows authorized traffic and blocks unwanted or unauthorized connections to protect a computer from potential threats.



\## Outcome



Successfully created, configured, verified, and removed a temporary inbound firewall rule blocking TCP port 23 using Windows Defender Firewall and PowerShell.



\## Conclusion



This task provided practical experience in Windows Firewall configuration, network traffic filtering, port management, and basic system security.

