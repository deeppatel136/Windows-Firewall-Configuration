# Task 4: Setup and Use a Firewall on Windows

## Objective
Configure and test basic firewall rules to allow or block network traffic using Windows Defender Firewall.

## Tools Used
- Windows Defender Firewall
- PowerShell
- Windows 10/11

## Practical Implementation

### 1. Open Windows Defender Firewall
Opened Windows Defender Firewall with Advanced Security using `wf.msc`.

### 2. Check Existing Rules
Reviewed the existing inbound firewall rules.

### 3. Create a Blocking Rule
Created an inbound firewall rule with the following configuration:

- Rule Name: Block Telnet Port 23
- Protocol: TCP
- Local Port: 23
- Action: Block the connection
- Profiles: Domain, Private, Public

### 4. Test the Firewall Rule
Used PowerShell to test connectivity:

```powershell
Test-NetConnection localhost -Port 23
```

### 5. Remove the Test Rule
Deleted the temporary blocking rule after testing to restore the previous configuration.

## How Does a Firewall Work?
A firewall monitors incoming and outgoing network traffic and allows or blocks connections according to predefined security rules.

## Screenshots
Screenshots of the firewall configuration and testing are available in the `Screenshots` folder.

## Conclusion
Successfully configured and tested a Windows Defender Firewall inbound rule to block TCP port 23. This task provided practical knowledge of firewall configuration, network traffic filtering, and basic Windows security management.
