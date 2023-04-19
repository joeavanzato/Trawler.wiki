This section focuses on providing useful links and information regarding each possible detection present in trawler to speed up analysis and answer common questions.

# Detection Topics
* [Scheduled Tasks](#scheduled-tasks)
* [Users](#users)
* [Services](#services)
* Running Processes
* Network Connections
* WMI Event Consumers (CommandLine/Script)
* Startup Item Discovery
* BITS Jobs Discovery
* Windows Accessibility Feature Modifications
* PowerShell Profile Existence
* Office Add-Ins/Startup Items
* SilentProcessExit Monitoring
* Winlogon Helper DLL Hijacking
* Image File Execution Option Hijacking
* RDP Shadowing
* UAC Setting for Remote Sessions
* Print Monitor DLL Hijacking
* LSA Security and Authentication Package Hijacking
* Time Provider DLL Hijacking
* Print Processor DLL Hijacking
* Boot/Logon Active Setup Hijacking
* User Initialization Logon Script Hijacking
* ScreenSaver Executable Hijacking
* Netsh DLL Hijacking
* AppCert DLL Hijacking
* AppInit DLL Hijacking
* Application Shimming
* COM Object Hijacking
* LSA Notification Hijacking
* 'Office test' Usage
* Office GlobalDotName Usage
* Terminal Services DLL Hijacking 
* Autodial DLL Hijacking
* Command AutoRun Processor Abuse
* Outlook OTM Hijacking
* Trust Provider Hijacking
* LNK Target Scanning (Suspicious Terms, Multiple Extensions, Multiple EXEs)
* Commonly-Masqueraded Windows DLL Names in running process (eg. un-signed WptsExtensions.dll)
* Scanning Critical OS Directories for Unsigned EXEs/DLLs
* Un-Quoted Service Path Hijacking
* PATH Binary Hijacking
* Common File Association Hijacks and Suspicious Keywords
* Suspicious Certificate Hunting
* Office Trusted Location Addin Discovery/Scanning
* GPO Script Discovery/Scanning

## Scheduled Tasks

Trawler performs multiple detections when examining Scheduled Tasks, listed below;
* [Non-Standard Scheduled Task running as SYSTEM](#non-standard-scheduled-task-running-as-system)
* [Scheduled Task contains an IP Address](#scheduled-task-contains-an-ip-address)
* Scheduled Task contains suspicious keywords
* User-Created Task running as SYSTEM
* User Created Task
* Non-Standard Scheduled Task Executable

Each of these is intended to cover a specific use-case and provide clear information to analysts to help focus efforts.  These are broken out below.

### Non-Standard Scheduled Task running as SYSTEM
This indicates that a scheduled task which is not stored in trawler's allow-list is currently setup to run as SYSTEM, the highest privilege on a Windows computer.  This does not mean that the task is inherently malicious - trawler's allow-list is constantly growing but is not all-inclusive of all possible Microsoft tasks and additionally, many legitimate third-party tasks run as SYSTEM by design.  This is meant to highlight **possible** threats to the system - further analysis should be performed to determine whether the task is legitimate or not.

### Scheduled Task contains an IP Address
This indicates that a scheduled task argument path matched regex patterns for either an IPv4 or IPv6 address - it is possible for false positives to occur should naming conventions for versions or other identifiers match these patterns.  The task arguments and path should be examined to determine whether this is a true-positive or false-positive - malware often includes C2 IP addresses as arguments when installing persistence mechanisms.  