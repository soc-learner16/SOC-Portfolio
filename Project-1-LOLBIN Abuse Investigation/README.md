
# SOC Investigation – Windows Activity Analysis Using Sysmon

## 1. Project Overview

This project focuses on investigating Windows activities using Sysmon and Windows Event Viewer. A set of controlled activities was performed in a Windows 10 virtual machine to understand how Sysmon records process creation, file creation, network connections, and registry modifications.

The objective was to examine these events from a SOC analyst's perspective, understand the information recorded in each event, and identify activities that may require further investigation.

## 2. Lab Environment

- **Operating System:** Windows 10 Virtual Machine
- **Monitoring Tool:** Sysmon
- **Log Analysis Tool:** Windows Event Viewer
- **Activity Source:** Command Prompt, PowerShell, and Notepad

## 3. Investigation and Event Analysis

### 3.1 Process Creation – Sysmon Event ID 1

**Activity Performed:**

The Windows utility `mshta.exe` was launched from Command Prompt using the following command:

```cmd
mshta.exe about:blank
```

**Investigation:**

Sysmon Event ID 1 (Process Create) recorded the execution of `mshta.exe`. The event provided details such as the process image path, command line, user account, and parent process.

The recorded parent process was `cmd.exe`, indicating that MSHTA was launched through Command Prompt.

MSHTA is a legitimate Windows utility that can be abused to execute HTA content. However, in this lab, it was launched only with `about:blank`. No HTA file, remote content, or malicious payload was executed. Therefore, this event demonstrates process monitoring rather than confirmed malicious execution.

**Evidence – Sysmon Event ID 1**

![MSHTA Process Creation](Evidence/mshta_execution.png)

### 3.2 File Creation – Sysmon Event ID 11

**Activity Performed:**

A test file named `update.exe` was created in the Public directory using Notepad.

File location:

```text
C:\Users\Public\update.exe
```

**Investigation:**

Sysmon Event ID 11 (FileCreate) recorded the creation of the file. The event identified Notepad as the process responsible for creating it and recorded the target file path.

Files created in commonly accessible directories with executable-looking extensions may deserve further investigation, especially when their origin or purpose is unclear.

In this lab, `update.exe` contained plain text only. It was not a real executable and was not executed. The filename alone does not establish that the file was malware.

**Evidence – Sysmon Event ID 11**

![File Creation](Evidence/File_creation.png)

### 3.3 Network Connection – Sysmon Event ID 3

**Activity Performed:**

A test HTTP request was generated using PowerShell:

```powershell
Invoke-WebRequest http://example.com
```

**Investigation:**

Sysmon Event ID 3 (NetworkConnect) recorded the network connection associated with the PowerShell activity.

The event provides useful network information, including the process responsible for the connection, source and destination addresses, ports, and protocol.

For a SOC analyst, this information can help investigate unexpected outbound connections and correlate network activity with process execution.

The connection in this exercise was generated separately from the MSHTA and file-creation activities. It was normal test traffic to `example.com`, not evidence of command-and-control communication or data exfiltration.

**Evidence – Sysmon Event ID 3**

![Network Connection](Evidence/Network_connection.png)

### 3.4 Registry Modification – Sysmon Event ID 13

**Activity Performed:**

A simulated Run-key entry was added to the current user's registry using the following command:

```cmd
reg add HKCU\Software\Microsoft\Windows\CurrentVersion\Run /v Updater /t REG_SZ /d "C:\Users\Public\update.exe" /f
```

**Investigation:**

Sysmon Event ID 13 (RegistryEvent – Value Set) recorded the registry value modification.

The event showed the registry target:

```text
HKCU\Software\Microsoft\Windows\CurrentVersion\Run\Updater
```

`HKCU` stands for **HKEY_CURRENT_USER**. It refers to the registry settings associated with the currently logged-in user.

The `Run` key is commonly used by Windows applications to configure programs that start when a user logs in. Therefore, unexpected changes to this location can be relevant when investigating possible persistence activity.

In this lab, the value was configured to point to the previously created `update.exe` test file. Since that file contained plain text and was not executable, successful program execution or persistence was not demonstrated.

**Evidence – Sysmon Event ID 13**

![Registry Modification](Evidence/Registry_persistence.png)

## 4. Key Investigation Findings

- Sysmon successfully recorded the four activities performed during the lab.
- Event ID 1 captured the execution of `mshta.exe`.
- Event ID 11 recorded the creation of the test file.
- Event ID 3 captured the separate PowerShell network connection.
- Event ID 13 recorded the modification of the user's Run registry key.
- The registry modification represented a simulated persistence configuration, not confirmed malware persistence.
- No actual malware execution, command-and-control activity, or system compromise was established.

## 5. MITRE ATT&CK Mapping

**T1547.001 – Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder**

This technique is relevant to the simulated modification of the current user's Windows Run registry key.

## 6. Conclusion

This project provided practical experience in collecting and investigating Windows security telemetry using Sysmon and Event Viewer.

By examining process creation, file creation, network connections, and registry modifications, I learned how different Sysmon event types provide useful information during endpoint investigations.

The exercise also demonstrated why SOC analysts must examine the context of an event before classifying an activity as malicious.
