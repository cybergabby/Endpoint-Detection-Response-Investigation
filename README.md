# Endpoint-Detection-Response-Investigation

### Detecting Credential Dumping via LSASS Memory Access

## Project Overview

This project demonstrates how an Endpoint Detection and Response (EDR) platform can detect malicious activity on a host system. The investigation focuses on identifying **credential dumping attempts targeting the LSASS process**, a common attacker technique used to extract user credentials from memory.

Using the EDR dashboard, I analyzed detection alerts, investigated process chains, and reviewed indicators of compromise to understand the attack behavior and potential impact.


## Objective

The goal of this project was to:

* Investigate EDR alerts generated from suspicious endpoint activity
* Identify attacker techniques using process analysis
* Understand how credential dumping attacks are detected
* Map the activity to the **MITRE ATT&CK framework**
* Determine appropriate response actions


## EDR Dashboard Overview

The EDR dashboard provides real-time visibility into endpoint activity across the environment.

<img width="1366" height="726" alt="EndPoint Detecttion" src="https://github.com/user-attachments/assets/cda8218c-7923-46fb-9cbe-75857373f74f" />


Key metrics observed:

* **Active Hosts:** 55 endpoints being monitored
* **New Detections:** 4 alerts generated
* **Detection Sources:**

  * Behavioral analysis
  * Threat intelligence
  * Anomaly detection

Recent detections included:

| Severity | Detection                                    | Host              |
| -------- | -------------------------------------------- | ----------------- |
| High     | Initial Access via Malicious Office Document | DESKTOP-HR01      |
| High     | Credential Dumping via LSASS Memory Access   | WIN-ENG-LAPTOP03  |
| Medium   | Execution from AppData Directory             | DESKTOP-DEV01     |
| Medium   | Suspicious Persistence via Scheduled Task    | DESKTOP-UATSERVER |

These alerts indicate multiple phases of a potential attack chain.


# Investigation: Credential Dumping via LSASS

## Alert Details

The EDR generated a **High Severity alert** indicating suspicious access to the LSASS process memory.

Credential dumping attempts target **Local Security Authority Subsystem Service (LSASS)** because it stores sensitive authentication data such as:

* Password hashes
* Kerberos tickets
* NTLM credentials

Attackers commonly use tools like:

* **Mimikatz**
* **ProcDump**
* **Custom memory dump utilities**

<img width="1366" height="681" alt="edr contd" src="https://github.com/user-attachments/assets/9bc9e80f-b54c-4b04-880c-b30b730a7707" />


## Process Analysis

The EDR shows the following **process chain**:

```
explorer.exe
      ↓
syncsvc.exe
      ↓
lsass.exe (memory access)
```

### Suspicious Process

```
Process Name: syncsvc.exe
Path: C:\Users\haris.khan\AppData\Local\Temp\syncsvc.exe
Parent Process: explorer.exe
User: haris.khan
Signed: No
```

### Suspicious Command Line

```
syncsvc.exe -ma lsass.exe C:\Users\Public\dump_2025.dmp
```

This command indicates that the process attempted to **dump the LSASS memory contents** into a file.

---

## Indicators of Compromise (IOCs)

| Indicator      | Value                                                            |
| -------------- | ---------------------------------------------------------------- |
| File Name      | syncsvc.exe                                                      |
| Path           | AppData\Local\Temp                                               |
| Dump File      | dump_2025.dmp                                                    |
| Target Process | lsass.exe                                                        |
| Hash           | 7a1c5f2c2d451e9e27b2d3eec5a1989b7796f5c45a647889bf36c1f71d6fe8e0 |

Indicators such as **execution from the Temp directory** and **unsigned binaries** strongly suggest malicious activity.

<img width="1366" height="691" alt="EDR 11" src="https://github.com/user-attachments/assets/b2d2eb87-4e90-42e9-9df4-9aef6e1f9fec" />


# MITRE ATT&CK Mapping

| Tactic            | Technique              |
| ----------------- | ---------------------- |
| Credential Access | OS Credential Dumping  |
| Execution         | Command Line Execution |
| Defense Evasion   | Masquerading           |
| Persistence       | Scheduled Task         |

Primary technique:

**T1003 – OS Credential Dumping**



# Security Risks

If successful, credential dumping can allow attackers to:

* Steal domain administrator credentials
* Move laterally across the network
* Escalate privileges
* Maintain persistence

This technique is widely used by threat actors and ransomware groups.



# Response Actions

A security team should immediately take the following actions:

### 1. Isolate the Host

Disconnect the compromised endpoint from the network.

### 2. Terminate the Malicious Process

Kill the `syncsvc.exe` process.

### 3. Remove the Dump File

Delete the memory dump file containing sensitive credentials.

### 4. Investigate User Activity

Review activity associated with the account:

```
haris.khan
```

### 5. Reset Credentials

Force password resets for affected accounts.

### 6. Perform Threat Hunting

Search for similar activity across endpoints.



# Lessons Learned

This investigation highlights the importance of:

* **Endpoint monitoring**
* **Behavior-based detection**
* **Process chain analysis**
* **Memory access monitoring**

EDR solutions play a critical role in detecting **post-exploitation techniques** that traditional antivirus tools often miss.



# Tools Used

* Endpoint Detection & Response Platform
* Threat intelligence detection rules
* MITRE ATT&CK framework
* Security monitoring dashboard



# Conclusion

This project demonstrates how EDR solutions can detect advanced attack techniques such as credential dumping. By analyzing process behavior, command-line execution, and endpoint telemetry, security teams can quickly identify and respond to malicious activity before attackers escalate privileges or move laterally within the network.



## Portfolio Value

This project demonstrates skills in:

* Threat detection analysis
* SOC investigations
* Endpoint security monitoring
* MITRE ATT&CK mapping
* Incident response workflow


