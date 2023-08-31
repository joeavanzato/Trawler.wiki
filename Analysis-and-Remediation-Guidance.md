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
* [PowerShell Profiles](#powershell-profiles)
* [Office Startup Addins](#office-startup-addins)
* [SilentProcessExit Monitoring](#silentprocessexit-monitoring)
* [Winlogon Helper DLL Hijacking](#winlogon-helper-dll)
* [Image File Execution Option Hijacking](#image-file-execution-option)
* [RDP Shadowing](#rdp-shadowing)
* [Remote UAC Settings](#remote-uac-settings)
* [Print Monitor DLLs](#print-monitor-dlls)
* [LSA Security/Authentication Packages](#lsa-securityauthentication-packages)
* [Time Provider DLLs](#time-provider-dlls)
* [Print Processor DLLs](#print-processor-dlls)
* [Boot/Logon Active Setup](#bootlogon-active-setup)
* [User Initialization Logon Scripts](#user-initialization-logon-scripts)
* [ScreenSaver Executable](#screensaver-executable)
* [Netsh DLLs](#netsh-dlls)
* [AppCert DLLs](#appcert-dlls)
* [AppInit DLLs](#appinit-dlls)
* [Application Shimming](#application-shimming)
* [COM Objects](#com-objects)
* [LSA Notification](#lsa-notification)
* ['Office test' Usage](#office-test-usage)
* [Office GlobalDotName Usage](#office-globaldotname-usage)
* [Terminal Services / Autodial DLL](#terminal-services--autodial-dll)
* [Command AutoRun Processor Abuse](#command-autorun-processor-abuse)
* [Outlook OTM](#outlook-otm)
* [Trust Provider Hijacking](#trust-providers)
* [LNK Target Scanning (Suspicious Terms, Multiple Extensions, Multiple EXEs)](#lnk-targets)
* [Commonly-Masqueraded Windows DLL Names in running process (eg. un-signed WptsExtensions.dll)](#windows-phantom-dlls)
* [Scanning Critical OS Directories for Unsigned EXEs/DLLs](#unsigned-exedll-in-critical-locations)
* [Un-Quoted Service Path Hijacking](#service-paths)
* [PATH Binary Hijacking](#path-os-binary-hijacks)
* [Common File Association Hijacks and Suspicious Keywords](#file-association-hijacks)
* [Suspicious Certificate Hunting](#installed-certificates)
* [GPO Script Discovery/Scanning](#gpo-scripts)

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
* [Service contains known-RAT keyword](#service-contains-known-rat-Keyword)

### Non-Standard Service Path
Like Scheduled Tasks, trawler maintains an allow-list of common Windows Services and alerts when a 'non-standard' service is detected - this can be very common depending on the amount of third-party applications deployed on the system.  Each service should be inspected to ensure it is legitimate.

### Service launching from cmd.exe
This detection indicates that an installed service is directly using cmd.exe rather than a native service binary - this is uncommon for legitimate applications but often used by malware.

### Service launching from powershell.exe
This detection indicates that an installed service is directly using powershell.exe rather than a native service binary - this is uncommon for legitimate applications but often used by malware.

### Service contains known-RAT Keyword
This detection indicates that the service path and arguments contain a keyword often associated with Remote Access Control tools.  A list of these keywords is used to check against with RegEx - if the term appears anywhere in the Service command-line, an alert is triggered.

## Running Processes
trawler will scan all running processes for a few common IOCs which may indicate some form of abuse.

### Running Process has known-RAT Keyword
trawler uses regex to check the commmandline of all active processes against a list of Remote Access Tool (RAT) keywords to see if there is a match.

### IP Address Pattern detected in Process CommandLine
trawler uses regex to check the commandline of all active processes against IPv4 and IPv6 regex patterns to determine if the commandline contains an IP address - which often is the case for reverse-tunnel or remote access tool software.

### Suspicious Executable Path on Running Process
trawler uses regex to check whether the executable for each running process is operating from a 'suspicious' path such as \users\administrator, \users\public or \windows\temp.

## Network Connections
trawler checks each active TCP connection for common signs of abuse to help defenders identify suspicious connections.

### Process Listening on Ephemeral Port
trawler checks for any processes which have an actively listening TCP connection on an ephemeral port - this can include lots of false positives.

### Established Connection on Suspicious Port
trawler checks for any process which has an established TCP connection on a list of suspicious ports such as 20, 21, 22, 23, 25, 137, 138, 445, 3389 and 443.

### Process running from suspicious path has Network Connection
trawler does a final check for any process running from a suspicious path which has a TCP port open in any state.

## WMI Event Consumers
trawler performs checks to hunt for WMI Consumers which have been setup on the system - often as a means of persistence since most normal users do not employ these techniques.

### WMI ActiveScript Consumer
trawler will alert when any ActiveScript based consumer is detected - these consumers will trigger a script when the relevant event occurs.

### WMI CommandLine Consumer
trawler will also alert when any CommandLine consumer is detected - these consumers will trigger the listed commandline when the relevant event occurs.

## Startup Items
In this section, trawler will check all items returned by Win32_StartupCommand as well as the common Run/RunOnce/RunEx/RunOnceEx/RunServices for all HKLM/HKCU hives for any entry.

### Startup Item Review
There is no filtering done on these basic startup items - each item should be reviewed to ensure legitimacy.

## BITS Jobs
trawler will check for any active BITS Job and the associated commandline to help analysts detect suspicious persistence.

### BITS Item Review
No filtering is done on results returned by these queries - all items should be reviewed for legitimacy.

## Windows Accessibility Features
trawler will first check files that are commonly modified by adversaries to help achieve persistence on Windows - these include the following:
* AtBroker.exe
* DisplaySwitch.exe
* Magnify.exe
* Narrator.exe
* osk.exe
* sethc.exe
* utilman.exe
* HID.dll
If any of these files has a creation date that is not equal to the last modified data, trawler will alert.

### Potential modification of Windows Accessibility Feature
This alert indicates that one of the files above has a modification timestamp that does not match the creation timestamp - something that is typically uncommon in most Windows installations since these files do not typically receive updates.

## PowerShell Profiles
trawler will hunt for customized PowerShell profiles that exist on disk - it is possible for adversaries to abuse these for persistence and they should be reviewed to ensure tampering has not occurred.

### Review: Custom PowerShell Profile
No filtering is performed here - these should be reviewed to ensure they are legitimate.

### Review: Global Custom PowerShell Profile
No filtering is performed here - this indicates a PowerShell profile has been created that applies to all users - it should be reviewed for legitimacy.

## Office Startup Addins
trawler performs a variety of checks focused on Outlook/Word/Excel/etc Startup/Addins.

### Potential Persistence via Outlook Application Startup
This indicates a file was identified at a location such as AppData\Roaming\Microsoft\Outlook\VbaProject.OTM - this file should be reviewed to ensure it is legitimate.

### Non-Standard Office Trusted Location
This logic will scan the registry key located at HKEY_CURRENT_USER\SOFTWARE\Microsoft\Office\16.0\Word\Security\Trusted Locations to identify locations which are 'non-standard' and potentially have been added by an adversary.

## SilentProcessExit Monitoring
trawler will scan for potential abuse of process exit monitoring by adversaries via checking HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\SilentProcessExit

### Process Launched on SilentProcessExit
This alert indicates that a process has been detected which will be launched upon the exiting of another specified process - this should be reviewed to ensure the use is legitimate.

## Winlogon Helper DLL
trawler will review all currently enabled Winlogon helper DLLs (HKLM\Software\Microsoft\Windows NT\CurrentVersion\Winlogon) to identify any non-standard executables.

### Potential WinLogon Helper Persistence
This detection indicates the presence of a non-standard Winlogon Helper DLL at the above registry path that will be executed when a user logs on to the system.

## Image File Execution Option
trawler will review keys at HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows NT\CurrentVersion\Image File Execution Options to identify any programs which have a debugger executable setup to inject into the process at runtime.

### Potential Image File Execution Option Debugger Injection
This detection indicates that the listed program will have the listed debugger program injected at runtime.

## RDP Shadowing
trawler will scan the key located at HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services to determine the current status of RDP Shadow Consent - if enabled, this can allow the 'shadowing' of RDP sessions without user consent and may be used to steal information from unsuspecting users.

### RDP Shadowing without Consent is Enabled
This detection indicates that RDP Shadowing Consent is disabled - most often this is not the case for 'normal' environments.

## Remote UAC Settings
trawler will check whether or not UAC is enabled for remote sessions on the target computer (HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System) - disabling this can lead to easier privilege escalation for threat actors.

### UAC Disabled for Remote Sessions
This detection indicates UAC is disabled for remote sessions.

## Print Monitor DLLs
trawler will scan all currently enabled Print Monitor DLLs (HKLM\SYSTEM\$currentcontrolset\Control\Print\Monitors) to identify anomalous programs.

### Non-Standard Print Monitor DLL
This detection indicates a DLL was identified that is not part of the default Windows installation (APMon, AppMon, FXSMON, localspl, tcpmon, usbmon, WSDMon).

## LSA Security/Authentication Packages

## Time Provider DLLs

## Print Processor DLLs

## Boot/Logon Active Setup

## User Initialization Logon Scripts

## ScreenSaver Executable

## Netsh DLLs

## AppCert DLLs

## AppInit DLLs

## Application Shimming

## COM Objects

## LSA Notification

## 'Office test' Usage



## Office GlobalDotName Usage

## Terminal Services / Autodial DLL

## Command AutoRun Processor Abuse

## Outlook OTM 

## Trust Providers

## LNK Targets

## Windows 'Phantom' DLLs

## Unsigned EXE/DLL in critical locations

## Service Paths

## PATH OS Binary Hijacks

## File Association Hijacks

## Installed Certificates

## GPO Scripts