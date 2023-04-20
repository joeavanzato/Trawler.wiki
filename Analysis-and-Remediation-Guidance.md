This page focuses on providing useful links and information regarding each possible detection present in trawler to speed up analysis and answer common questions.

# Detection Topics
* [Scheduled Tasks](#scheduled-tasks)
* [Users](#users)
* [Services](#services)
* [Running Processes](#running-processes)
* [Network Connections](#network-connections)
* [WMI Event Consumers](#wmi-event-consumers)
* [Startup Items](#startup-items)
* [BITS Jobs](#bits-jobs)
* [Windows Accessibility Features](#windows-accessibility-features)
* PowerShell Profiles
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
* [Scheduled Task contains suspicious keywords](#scheduled-task-contains-suspicious-keywords)
* [User-Created Task running as SYSTEM](#user-created-task-running-as-system)
* [User Created Task](#user-created-task)
* [Non-Standard Scheduled Task Executable](#non-standard-scheduled-task-executable)

Each of these is intended to cover a specific use-case and provide clear information to analysts to help focus efforts.  These are broken out below.

### Non-Standard Scheduled Task running as SYSTEM
This detection indicates that a scheduled task which is not stored in trawler's allow-list is currently setup to run as SYSTEM, the highest privilege on a Windows computer.  This does not mean that the task is inherently malicious - trawler's allow-list is constantly growing but is not all-inclusive of all possible Microsoft tasks and additionally, many legitimate third-party tasks run as SYSTEM by design.  This is meant to highlight **possible** threats to the system - further analysis should be performed to determine whether the task is legitimate or not.

### Scheduled Task contains an IP Address
This detection indicates that a scheduled task argument path matched regex patterns for either an IPv4 or IPv6 address - it is possible for false positives to occur should naming conventions for versions or other identifiers match these patterns.  The task arguments and path should be examined to determine whether this is a true-positive or false-positive - malware often includes C2 IP addresses as arguments when installing persistence mechanisms.  

### Scheduled Task contains suspicious keywords
This detection indicates that the scheduled task executable path/argument contains at least one 'suspicious' keyword - the list of keywords includes mostly terms that are often associated with various 'one-liner' style persistence techniques such as 'System.Net.Reflection', 'downloadstring', 'frombase64', etc.  The task should be analyzed to ensure it is legitimate.

### User-Created Task running as SYSTEM
This detection indicates that a task which appears to have been directly created by a user (rather than a corporation such as Microsoft, Google, etc) is running with SYSTEM level privileges.  Malicious tasks will often trigger this due to typically being created by a local or domain user and running with high privileges.

### User Created Task
This detection indicates that a task which appears to have been directly created by a user (rather than a corporation such as Microsoft, Google, etc) - these tasks should be inspected to ensure they are legitimate.

### Non-Standard Scheduled Task Executable
This detection is the lowest priority Scheduled Task executable and merely indicates that the alerted task is not present in the trawler allow-list.  The allow-list was initially assembled by examining all 'default' scheduled tasks which occur on Windows 10, 2016, 2019 and 2022 - it is constantly being expanded with 'known-good' items that are part of the Windows OS.  Most third-party software that utilizes a scheduled task will trigger this detection.

## Users
Currently, trawler gathers are local administrators and generates an alert for each one - threat actors often create local administrative accounts for persistence and each account should be reviewed to ensure it is legitimate.

## Services
Similarly to Scheduled Tasks, trawler executes multiple pieces of detection logic when examining Windows Services, listed below;
* [Non-Standard Service Path](#non-standard-service-path)
* [Service launching from cmd.exe](#service-launching-from-cmdexe)
* [Service launching from powershell.exe](#service-launching-from-powershellexe)

### Non-Standard Service Path
Like Scheduled Tasks, trawler maintains an allow-list of common Windows Services and alerts when a 'non-standard' service is detected - this can be very common depending on the amount of third-party applications deployed on the system.  Each service should be inspected to ensure it is legitimate.

### Service launching from cmd.exe
This detection indicates that an installed service is directly using cmd.exe rather than a native service binary - this is uncommon for legitimate applications but often used by malware.

### Service launching from powershell.exe
This detection indicates that an installed service is directly using powershell.exe rather than a native service binary - this is uncommon for legitimate applications but often used by malware.

## Running Processes

## Network Connections

## WMI Event Consumers

## Startup Items

## BITS Jobs

## Windows Accessibility Features