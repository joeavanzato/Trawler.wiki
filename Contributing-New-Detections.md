Each detection in trawler is contained within it's own function - to create a new detection, simply write a function with a descriptive name starting with "Check-ABC" where "ABC" is some relatively descriptive term telling a developer what that function is doing.

Each new detection should include a SYNOPSIS docstring that describes in greater detail what the function is doing and why it is useful.

To actually generate a new detection, a custom Detection object must be created and sent to the Write-Detection function like below:

```
$detection = [PSCustomObject]@{
    Name = 'Suspicious DLL with commonly-masqueraded name loaded into running process.'
    Risk = 'High'
    Source = 'Processes'
    Technique = "T1574: Hijack Execution Flow"
    Meta = [PSCustomObject]@{
        Location = $module.FileName
        Created = $item.CreationTime
        Modified = $item.LastWriteTime
        ProcessName = $process.ProcessName
        PID = $process.ProcessId
        Executable = $process.ExecutablePath
        Hash = Get-File-Hash $module.FileName
    }
}
Write-Detection $detection
```

At a minimum, detections must include the 5 core fields: Name, Risk, Source, Technique and Meta.  Optionally, a Reference field can be included.  All fields should be strings except for Meta - which, as seen above, is a custom object that includes additional metadata for the specific detection.

In general, please follow the below guidelines for metadata fields:

1.  Please try to use these standardized fields as much as possible:
* Location [string]
* EntryName [string]
* EntryValue [string]
* SuspiciousEntry [string]
* Created [datetime]
* Modified [datetime]

2.  When possible, include Created and Modified field as a datetime string, such as file metadata - always use LOCAL time for this, UTC time is automatically added to ALL datetime objects when processing detections.

3.  Risk should be a string value as "Very Low", "Low", "Medium", "High", "Very High"