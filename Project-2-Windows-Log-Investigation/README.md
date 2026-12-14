
# Windows Endpoint Log Investigation
### SOC Analyst Portfolio – Project 2

## 1. Project Overview

This project focuses on investigating command-line and PowerShell activities performed on a Windows 10 endpoint in a controlled virtual lab environment.

The investigation was designed to understand how common Windows administrative tools and PowerShell operations appear in endpoint telemetry, and how a SOC analyst can use system logs to review and interpret these activities.

The lab included Command Prompt execution, PowerShell execution, PowerShell script creation, an Execution Policy Bypass launch, and script execution.

Sysmon and Windows Event Viewer were used to examine the endpoint activity and understand the relevant event records.

**Investigation focus:**
- Windows command-line activity.
- PowerShell process execution.
- PowerShell script creation.
- PowerShell Execution Policy Bypass.
- Script execution and related endpoint telemetry.
- Identification of relevant Sysmon event IDs.

---

## 2. Investigation Objectives

The main objectives of this project were:

- Understand how command-line tools are executed on a Windows endpoint.
- Examine PowerShell process execution and script-related activity.
- Understand the purpose and security implications of the PowerShell Execution Policy Bypass parameter.
- Review endpoint logs using Sysmon and Windows Event Viewer.
- Identify relevant event IDs associated with process creation and file creation.
- Understand how a SOC analyst can investigate suspicious-looking endpoint activity without immediately classifying it as malicious.
- Document the investigation in a structured incident-analysis format.

---

## 3. Lab Environment

The investigation was performed using a Windows 10 virtual machine hosted in Oracle VirtualBox.

**Lab components:**

- **Endpoint:** Windows 10 Virtual Machine
- **Virtualization:** Oracle VirtualBox
- **Process and File Telemetry:** Sysmon
- **Log Investigation:** Windows Event Viewer
- **Command-Line Interface:** Windows Command Prompt
- **Scripting Environment:** Windows PowerShell

**Log sources examined:**

- Sysmon Operational Log
- Windows Event Viewer

**Sysmon log location:**

`Applications and Services Logs → Microsoft → Windows → Sysmon → Operational`

The Sysmon Operational log was used to review endpoint events generated during the investigation.

---

## 4. Investigation Methodology

The investigation followed a sequence of endpoint activities. Each activity was performed and reviewed separately to understand the associated process or file activity.

### 4.1 Command Prompt Execution

Command Prompt (`cmd.exe`) was opened on the Windows endpoint.

Basic commands were executed to examine the command-line environment and understand how Windows records the execution of command interpreters.

This activity provided an opportunity to examine process creation telemetry associated with `cmd.exe`.

**Relevant log source:**
- Sysmon Event ID 1 – Process Create.

**Evidence:**

![Command Prompt Execution](./Evidence/01_cmd_execution.png)

---

### 4.2 PowerShell Execution

Windows PowerShell (`powershell.exe`) was launched on the endpoint.

This step was included to examine PowerShell as a commonly used Windows administration and scripting tool.

PowerShell is also frequently investigated by SOC analysts because attackers can abuse legitimate scripting functionality to execute commands and automate activities.

The process execution was reviewed using endpoint telemetry.

**Relevant log source:**
- Sysmon Event ID 1 – Process Create.

**Evidence:**

![PowerShell Execution](./Evidence/02_powershell_execution.png)

---

### 4.3 PowerShell Script Creation

A PowerShell script named `update.ps1` was created in the lab environment.

This activity was performed to understand how script files are created on a Windows endpoint and how file creation can be investigated using Sysmon.

File creation is an important investigation point because scripts may be used for legitimate administrative tasks as well as suspicious activity.

The investigation considered the file creation event and its associated endpoint context.

**Relevant log source:**
- Sysmon Event ID 11 – File Create.

**File examined:**
- `update.ps1`

**Evidence:**

![PowerShell Script Creation](./Evidence/03_script_creation.png)

---

### 4.4 PowerShell Execution Policy Bypass

PowerShell was launched using the `-ExecutionPolicy Bypass` parameter.

This parameter allows the PowerShell session to run without enforcing the configured execution policy for that session.

Execution Policy Bypass is important from a SOC investigation perspective because it can appear in command-line arguments and may warrant further investigation when combined with other suspicious activity.

However, the use of this parameter alone does not prove that malware was executed or that an endpoint was compromised.

The process command line should be reviewed to understand how PowerShell was launched and what activity followed.

**Relevant log source:**
- Sysmon Event ID 1 – Process Create.

**Evidence:**

![PowerShell Execution Policy Bypass](./Evidence/04_executionpolicy_bypass.png)

---

### 4.5 PowerShell Script Execution

The previously created `update.ps1` script was executed in the Windows lab environment.

This step helped examine the relationship between script creation and subsequent script execution.

From a SOC analyst perspective, investigating script execution involves reviewing the process that launched the script, its command-line arguments, and the surrounding endpoint activity.

A script filename by itself is not sufficient to determine whether the activity is malicious. The script contents, execution context, process information, and related events must also be considered.

**Relevant log source:**
- Sysmon Event ID 1 – Process Create.

**Script examined:**
- `update.ps1`

**Evidence:**

![PowerShell Script Execution](./Evidence/05_script_execution.png)

---

## 5. Log Analysis

Sysmon and Windows Event Viewer were used to review the endpoint activity generated during the investigation.

The following Sysmon event IDs were relevant to the activities performed.

### Sysmon Event ID 1 – Process Create

Event ID 1 records process creation activity on the Windows endpoint.

It is useful for investigating:

- Process image name.
- Process execution details.
- Parent process information.
- Command-line arguments.
- Process identifiers.
- User context associated with the process event.

**Relevance to this investigation:**

Event ID 1 is relevant to the execution of:

- `cmd.exe`
- `powershell.exe`
- PowerShell commands involving the Execution Policy Bypass parameter.
- PowerShell script execution.

This event helps an analyst understand which process was started and how it was launched.

### Sysmon Event ID 11 – File Create

Event ID 11 records file creation activity.

It is useful for investigating:

- Newly created files.
- File paths.
- File creation activity associated with processes.

**Relevance to this investigation:**

Event ID 11 is relevant to the creation of the `update.ps1` script file.

It helps an analyst identify file creation activity that may require further examination.

### Log Investigation Approach

The investigation used the available endpoint telemetry to understand the activities performed during the lab.

The key areas of interest were:

- Process creation.
- Command-line execution.
- PowerShell usage.
- Script file creation.
- Script execution.

The event IDs above describe the relevant Sysmon telemetry. They should not be interpreted as proof of malicious activity by themselves.

---

## 6. Investigation Findings

The investigation covered the following endpoint activities:

**Finding 1 – Command Prompt Activity**

Command Prompt was executed on the Windows endpoint. This activity is relevant to Windows command interpreter monitoring.

**Finding 2 – PowerShell Activity**

PowerShell was launched and used during the investigation. PowerShell process execution is relevant to endpoint monitoring because it can support both legitimate administration and attacker activity.

**Finding 3 – Script File Creation**

A PowerShell script named `update.ps1` was created in the lab environment. File creation telemetry is relevant for tracking scripts introduced onto an endpoint.

**Finding 4 – Execution Policy Bypass**

PowerShell was launched using the Execution Policy Bypass parameter. This is a useful command-line detail for SOC analysts to review during PowerShell investigations.

**Finding 5 – Script Execution**

The created PowerShell script was executed. This allowed the investigation to examine script execution as part of the endpoint activity sequence.

### Overall Assessment

The lab demonstrated several types of Windows endpoint activity that are relevant to SOC monitoring and investigation.

The activities were performed as part of a controlled lab exercise. The observations should not be treated as confirmation of malware infection, unauthorized access, persistence, command-and-control communication, or data exfiltration.

---

## 7. MITRE ATT&CK Mapping

The observed activities can be mapped to the following MITRE ATT&CK techniques.

### T1059.003 – Windows Command Shell

**Description:** Command and scripting interpreter – Windows Command Shell.

**Relevance:**

The `cmd.exe` execution performed during this investigation is associated with the Windows Command Shell technique.

Reference: https://attack.mitre.org/techniques/T1059/003/

### T1059.001 – PowerShell

**Description:** Command and Scripting Interpreter – PowerShell.

**Relevance:**

PowerShell execution and the execution of the `update.ps1` script are associated with the PowerShell technique.

Reference: https://attack.mitre.org/techniques/T1059/001/

**Mapping note:**

The Execution Policy Bypass parameter is documented as part of the observed PowerShell command-line activity. It is not assigned a separate ATT&CK technique in this project.

---

## 8. SOC Analyst Learning Outcomes

Through this investigation, I gained practical experience in:

- Examining Windows command-line activity.
- Understanding PowerShell process execution.
- Identifying the importance of command-line arguments.
- Understanding PowerShell script creation and execution.
- Reviewing Sysmon Event ID 1 for process creation activity.
- Reviewing Sysmon Event ID 11 for file creation activity.
- Using Windows Event Viewer to investigate endpoint logs.
- Mapping observed activities to relevant MITRE ATT&CK techniques.
- Distinguishing suspicious-looking activity from confirmed malicious activity.

---

## 9. Project Conclusion

This project provided practical experience in investigating Windows endpoint activity using Sysmon and Windows Event Viewer.

By examining Command Prompt execution, PowerShell activity, script creation, Execution Policy Bypass, and script execution, I developed a better understanding of how endpoint telemetry supports SOC investigations.

The project also helped me understand the importance of reviewing process information, command-line arguments, and file activity before drawing conclusions about a potential security incident.

This investigation forms part of my hands-on SOC Analyst portfolio and demonstrates foundational Windows endpoint log analysis skills.

---

## 10. Project Documentation

Additional investigation documentation is available in the following folders:

- [Evidence Screenshots](./Evidence/)
- [Incident Timeline](./Timeline/Incident_Timeline.md)
- [Incident Investigation Report](./Report/Incident_Report.md)
