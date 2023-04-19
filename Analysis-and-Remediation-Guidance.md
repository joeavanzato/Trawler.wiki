This section focuses on providing useful links and information regarding each possible detection present in trawler to speed up analysis and answer common questions.

# Scheduled Tasks

Trawler performs multiple detections when examining Scheduled Tasks, listed below;
* [Non-Standard Scheduled Task running as SYSTEM](#non-standard-scheduled-task-running-as-system)
* [Scheduled Task contains an IP Address](#scheduled-task-contains-an-ip-address)
* Scheduled Task contains suspicious keywords
* User-Created Task running as SYSTEM
* User Created Task
* Non-Standard Scheduled Task Executable

Each of these is intended to cover a specific use-case and provide clear information to analysts to help focus efforts.  These are broken out below.

## Non-Standard Scheduled Task running as SYSTEM
This indicates that a scheduled task which is not stored in trawler's allow-list is currently setup to run as SYSTEM, the highest privilege on a Windows computer.  This does not mean that the task is inherently malicious - trawler's allow-list is constantly growing but is not all-inclusive of all possible Microsoft tasks and additionally, many legitimate third-party tasks run as SYSTEM by design.  This is meant to highlight **possible** threats to the system - further analysis should be performed to determine whether the task is legitimate or not.

## Scheduled Task contains an IP Address
This indicates that a scheduled task argument path matched regex patterns for either an IPv4 or IPv6 address - it is possible for false positives to occur should naming conventions for versions or other identifiers match these patterns.  The task arguments and path should be examined to determine whether this is a true-positive or false-positive - malware often includes C2 IP addresses as arguments when installing persistence mechanisms.  