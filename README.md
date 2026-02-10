<div align="center">

# **Security Orchestration, Automation, and Response (SOAR) + EDR Integration**

<div>
  <img src="https://img.shields.io/badge/Platform-Tines%20SOAR-red?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/EDR-LimaCharlie-blue?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Alerting-Slack%20%7C%20Email-green?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Detection-Credential%20Access%20(T1003)-purple?style=for-the-badge&logoColor=white" />
</div>

<br>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="700">

</div>

## <img src="https://user-images.githubusercontent.com/74038190/212284087-bbe7e430-757e-4901-90bf-4cd2ce3e1852.gif" width="25"> Objective

<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 10px; margin: 10px 0; color: white;">

This project builds a **fully automated detection-to-response pipeline** integrating **LimaCharlie EDR** with **Tines SOAR** to detect, alert, and respond to credential access attacks in real time. The implementation focuses on detecting the execution of **LaZagne** (a password recovery tool mapped to **MITRE ATT&CK T1003 — OS Credential Dumping**) on a Windows endpoint, automatically routing alerts through Slack and email, presenting an analyst decision prompt, and executing automated machine isolation based on analyst response — replicating a production SOC's automated incident response workflow.

</div>

<details>
<summary><b>🎯 Click to expand scope and workflow details</b></summary>
<br>

**Detection Target:** LaZagne password recovery tool execution on Windows endpoints  
**MITRE ATT&CK Mapping:** T1003 (OS Credential Dumping), T1555 (Credentials from Password Stores)  
**Automation Platform:** Tines (no-code SOAR) with webhook-based detection ingestion  
**EDR Platform:** LimaCharlie with custom D&R (Detection & Response) rules  
**Communication Channels:** Slack (#alerts channel) + Email for dual-path notification  
**Response Action:** Analyst-approved endpoint isolation via LimaCharlie API

</details>

---

## <img src="https://user-images.githubusercontent.com/74038190/212284158-e840e285-664b-44d7-b79b-e264b5e54825.gif" width="25"> Skills Learned

<table>
<tr>
<td width="50%">

### 🛡️ **Detection Engineering**
- <img src="https://img.shields.io/badge/-D%26R%20Rule%20Writing-FF6B6B?style=flat-square&logo=shield&logoColor=white" /> **Custom Detection & Response Rule Development**
- <img src="https://img.shields.io/badge/-Telemetry%20Analysis-4ECDC4?style=flat-square&logo=activity&logoColor=white" /> **Endpoint Telemetry Collection & Analysis**
- <img src="https://img.shields.io/badge/-MITRE%20Mapping-45B7D1?style=flat-square&logo=target&logoColor=white" /> **MITRE ATT&CK Technique Mapping**
- <img src="https://img.shields.io/badge/-Process%20Monitoring-96CEB4?style=flat-square&logo=cpu&logoColor=white" /> **Process Creation Event Monitoring**

</td>
<td width="50%">

### ⚡ **Security Automation**
- <img src="https://img.shields.io/badge/-SOAR%20Playbooks-FFEAA7?style=flat-square&logo=workflow&logoColor=black" /> **Automated Playbook (Story) Design**
- <img src="https://img.shields.io/badge/-Webhook%20Integration-DDA0DD?style=flat-square&logo=webhook&logoColor=white" /> **Cross-Platform Webhook Integration**
- <img src="https://img.shields.io/badge/-Analyst%20Prompts-FD79A8?style=flat-square&logo=user-check&logoColor=white" /> **Human-in-the-Loop Decision Workflows**
- <img src="https://img.shields.io/badge/-API%20Automation-A29BFE?style=flat-square&logo=code&logoColor=white" /> **REST API-Driven Response Actions**

</td>
</tr>
</table>

<div align="center">

### <img src="https://user-images.githubusercontent.com/74038190/212284175-f47d88f3-0e5f-42c0-9d20-93c6e7b83fde.gif" width="25"> SOC Operations Competencies

</div>

<details>
<summary><b>🔧 Technical Integration Skills</b></summary>

- **EDR Administration**: LimaCharlie sensor deployment, organization management, and endpoint telemetry configuration
- **SOAR Story Building**: Tines workflow design with conditional branching, variable injection, and multi-tool orchestration
- **Slack App Integration**: OAuth credential configuration, channel-based alerting, and formatted message delivery
- **Incident Response Automation**: Automated containment actions (host isolation) triggered by analyst decision logic
- **Workflow Diagramming**: draw.io-based playbook planning before implementation — mapping data flows, decision points, and tool interactions

</details>

---

## <img src="https://user-images.githubusercontent.com/74038190/212284119-fbfd994d-8c2a-4b3e-b560-e2ac2b0f8de4.gif" width="25"> Tools & Technologies Used

<div align="center">

### 🛡️ **Detection & Response**
<div>
  <img src="https://img.shields.io/badge/LimaCharlie_EDR-4B8BBE?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Custom_D%26R_Rules-FF6B6B?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Windows_Server_2022-0078D4?style=for-the-badge&logo=windows&logoColor=white" />
</div>

### ⚙️ **Orchestration & Automation**
<div>
  <img src="https://img.shields.io/badge/Tines_SOAR-4ECDC4?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Webhooks-FF9900?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/REST_APIs-45B7D1?style=for-the-badge&logoColor=white" />
</div>

### 📣 **Communication & Alerting**
<div>
  <img src="https://img.shields.io/badge/Slack-4A154B?style=for-the-badge&logo=slack&logoColor=white" />
  <img src="https://img.shields.io/badge/Email_Alerts-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  <img src="https://img.shields.io/badge/draw.io-F08705?style=for-the-badge&logo=diagramsdotnet&logoColor=white" />
</div>

</div>

---

## <img src="https://user-images.githubusercontent.com/74038190/212284136-03988914-d899-44b4-b1d9-4eeccf656e44.gif" width="25"> Architecture & Workflow

<div align="center">
  <img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="600">
</div>

### 📊 **End-to-End Detection-to-Response Pipeline**

<table>
<tr>
<td align="center" width="33%">
<img src="https://img.shields.io/badge/1-Windows%20VM%20(Endpoint)-FF6B6B?style=for-the-badge" />
<br><br>LaZagne.exe executes on target host
<br>Generates <code>NEW_PROCESS</code> telemetry
</td>
<td align="center" width="33%">
<img src="https://img.shields.io/badge/2-LimaCharlie%20(EDR)-4ECDC4?style=for-the-badge" />
<br><br>D&R rule matches process creation event
<br>Detection alert fires automatically
</td>
<td align="center" width="33%">
<img src="https://img.shields.io/badge/3-Tines%20SOAR%20(Orchestrator)-45B7D1?style=for-the-badge" />
<br><br>Webhook receives detection JSON payload
<br>Story workflow triggers immediately
</td>
</tr>
</table>

<div align="center">

⬇️ **Parallel Notification**

</div>

<table>
<tr>
<td align="center" width="50%">
<img src="https://img.shields.io/badge/4a-Slack%20Alert%20(%23alerts)-4A154B?style=for-the-badge&logo=slack&logoColor=white" />
<br><br>Formatted detection details posted to #alerts channel
<br>Hostname, file path, user, sensor ID, timestamp
</td>
<td align="center" width="50%">
<img src="https://img.shields.io/badge/4b-Email%20Alert%20(Analyst%20Inbox)-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
<br><br>Identical detection details sent via email
<br>Redundant channel ensures analyst awareness
</td>
</tr>
</table>

<div align="center">

⬇️ **Analyst Decision Gate**

<img src="https://img.shields.io/badge/5-Analyst%20Prompt%20(Web%20Page)-FFEAA7?style=for-the-badge&logoColor=black" />
<br>Full detection context displayed with **[ISOLATE]** and **[SKIP]** buttons

</div>

<table>
<tr>
<td align="center" width="50%">
<img src="https://img.shields.io/badge/✅%20YES-Isolate%20Host-success?style=for-the-badge" />
<br><br>Tines sends <code>POST /isolate</code> to LimaCharlie API
<br>Host network access revoked immediately
<br>Slack confirms: <b>"🔒 Host has been isolated."</b>
</td>
<td align="center" width="50%">
<img src="https://img.shields.io/badge/❌%20NO-Do%20Not%20Isolate-critical?style=for-the-badge" />
<br><br>No API call — host remains online
<br>Slack posts: <b>"ℹ️ No action taken. Investigate."</b>
<br>Detection remains open for manual review
</td>
</tr>
</table>

---

## <img src="https://user-images.githubusercontent.com/74038190/212284144-4d209fdf-7962-459b-9f39-e5c7db72cfa4.gif" width="25"> Implementation Steps

### <img src="https://img.shields.io/badge/STEP%201-FF6B6B?style=for-the-badge&logoColor=white" /> Environment Setup & EDR Deployment

> **🖥️ Endpoint & Sensor Configuration**

<div style="border-left: 4px solid #FF6B6B; padding-left: 20px; margin: 10px 0;">

**Windows Server 2022 VM Deployment:**
- Provisioned a Windows Server 2022 VM as the target endpoint for detection testing
- Ensured active internet connectivity for communication with LimaCharlie cloud and Tines webhook endpoints
- Disabled Windows Defender real-time protection to allow LaZagne execution for detection testing

**LimaCharlie Organization Setup:**
- Created a new LimaCharlie organization for the project
- Generated and installed the Windows sensor agent on the target VM
- Verified sensor connectivity — confirmed the host appeared as **Connected** in the LimaCharlie dashboard
- Validated telemetry flow by confirming `NEW_PROCESS` events were being generated and visible in the timeline

</div>

<details>
<summary><b>🔍 Challenges Faced During Setup</b></summary>

**Challenge 1 — Sensor Installation Fails Silently:**  
The initial LimaCharlie sensor installation completed without errors, but the host didn't appear in the dashboard. Root cause: Windows Firewall was blocking outbound communication to LimaCharlie's cloud ingestion endpoints. Adding a firewall exception for the sensor's executable and allowing outbound HTTPS (port 443) to `*.limacharlie.io` resolved the issue.

**Challenge 2 — Windows Defender Quarantining LaZagne:**  
Windows Defender immediately quarantined `LaZagne.exe` upon download, preventing detection rule testing. Simply disabling real-time protection wasn't sufficient — the file was already in quarantine. Required restoring from quarantine, adding a folder exclusion, and THEN disabling real-time protection to allow execution.

**Challenge 3 — Telemetry Delay After Sensor Install:**  
After successful sensor installation, the LimaCharlie timeline showed zero events for the first 10 minutes. Initially suspected a configuration error, but the delay was caused by the sensor's initial baseline collection process. Running manual commands on the VM (PowerShell, cmd) generated immediate `NEW_PROCESS` events confirming the pipeline was functional.

</details>

---

### <img src="https://img.shields.io/badge/STEP%202-4ECDC4?style=for-the-badge&logoColor=white" /> Workflow Planning with draw.io

> **📐 Playbook Design Before Implementation**

<div style="border-left: 4px solid #4ECDC4; padding-left: 20px; margin: 10px 0;">

**Design-First Approach:**  
Before writing any detection rules or configuring SOAR automation, created a comprehensive workflow diagram in draw.io mapping:

- **Data flow**: Endpoint → EDR → Webhook → SOAR → Slack/Email → Analyst → Response
- **Decision points**: Analyst approval gate with Yes/No branching
- **API calls**: LimaCharlie detection output, Tines webhook ingestion, Slack channel post, LimaCharlie isolation API
- **Failure modes**: What happens if the webhook is down? What if Slack credentials expire? What if the analyst doesn't respond?

**Key Design Decisions:**
- **Parallel notifications**: Slack AND email fire simultaneously (not sequentially) to ensure at least one channel reaches the analyst
- **Human-in-the-loop**: Automated isolation is powerful but dangerous — the analyst MUST approve before a host goes offline
- **Idempotent isolation**: If the analyst clicks "Isolate" multiple times, the system should not error — LimaCharlie's API handles duplicate calls gracefully

</div>

---

### <img src="https://img.shields.io/badge/STEP%203-45B7D1?style=for-the-badge&logoColor=white" /> Custom Detection Rule Development

> **🎯 LimaCharlie D&R Rule Engineering**

<div style="border-left: 4px solid #45B7D1; padding-left: 20px; margin: 10px 0;">

**Detection Rule Architecture:**

Created a custom Detection & Response (D&R) rule in LimaCharlie targeting LaZagne execution. The rule matches on multiple indicators to reduce false positives:

```yaml
# Detection Rule - LaZagne Credential Access
detect:
  target: event
  event: NEW_PROCESS
  op: and
  rules:
    - op: or
      rules:
        - op: contains
          path: event/FILE_PATH
          value: lazagne
        - op: contains
          path: event/COMMAND_LINE
          value: lazagne
        - op: is
          path: event/HASH
          value: <known_lazagne_hash>
respond:
  - action: report
    name: SOAR-EDR - LaZagne Credential Access Detected
```

**Detection Logic Breakdown:**
- **Event Type**: `NEW_PROCESS` — triggers on any new process creation
- **Matching Strategy**: OR logic across file path, command line, and file hash for comprehensive coverage
- **Response Action**: `report` — generates a detection event that triggers the webhook output

**Rule Testing:**
- Copied a sample `NEW_PROCESS` event from the timeline
- Pasted into the D&R rule testing interface
- Hit **Test Event** to confirm the rule matched correctly before deploying to production

</div>

<details>
<summary><b>🔍 Challenges Faced During Detection Rule Development</b></summary>

**Challenge 1 — Rule Syntax Errors with No Clear Feedback:**  
The initial D&R rule had a YAML indentation error in the `rules` block. LimaCharlie's rule editor didn't provide a line-specific error — it just showed "Rule validation failed." Debugging required manually comparing the YAML structure against LimaCharlie's documentation examples and using an online YAML validator to identify the extra space on line 8.

**Challenge 2 — Overly Broad Detection (False Positives):**  
The first version of the rule only checked `event/FILE_PATH contains "lazagne"`. This triggered on any file with "lazagne" in the path — including documentation files and rule definition files being edited. Adding command line and hash matching as additional indicators (OR logic) maintained coverage while reducing noise.

**Challenge 3 — Hash Value Mismatch Between Downloads:**  
Downloaded LaZagne from the GitHub releases page, but the file hash changed between the x86 and x64 builds. The detection rule initially only included one hash. To handle this, switched the primary detection logic to file path and command line matching, using hash as a supplementary indicator rather than the sole detection criterion.

</details>

---

### <img src="https://img.shields.io/badge/STEP%204-96CEB4?style=for-the-badge&logoColor=white" /> Tines SOAR Integration & Webhook Configuration

> **🔗 Connecting EDR to SOAR**

<div style="border-left: 4px solid #96CEB4; padding-left: 20px; margin: 10px 0;">

**Webhook Pipeline Setup:**

<table>
<tr>
<td width="50%">

**LimaCharlie → Tines Connection:**
1. Created a new **Tines Story** (playbook) for the SOAR-EDR workflow
2. Added a **Webhook** trigger as the story's entry point
3. Copied the Tines webhook URL
4. In LimaCharlie: **Outputs → Add Output → Detections → Tines**
5. Pasted the webhook URL as the destination
6. Triggered a test detection to confirm end-to-end connectivity

</td>
<td width="50%">

**Detection Payload Fields Used:**
```json
{
  "detect_id": "unique-detection-id",
  "cat": "SOAR-EDR - LaZagne Detected",
  "detect": {
    "event": {
      "FILE_PATH": "C:\\Users\\...\\lazagne.exe",
      "COMMAND_LINE": "lazagne.exe all",
      "HASH": "abc123...",
      "USER_NAME": "Administrator"
    }
  },
  "routing": {
    "hostname": "WIN-TARGET-01",
    "sid": "sensor-id-here"
  }
}
```

</td>
</tr>
</table>

</div>

<details>
<summary><b>🔍 Challenges Faced During Integration</b></summary>

**Challenge 1 — Webhook Shows No Events After Configuration:**  
After configuring the LimaCharlie output with the Tines webhook URL, the Tines story showed zero incoming events. This was initially alarming — but the issue was simply that no detection had fired yet. Running LaZagne on the Windows VM triggered the detection, which then appeared in Tines. The lesson: the webhook is event-driven, not polling-based, so no events means no triggers, not a broken connection.

**Challenge 2 — JSON Path Extraction for Variable Injection:**  
Tines uses dot-notation to reference fields from incoming webhook payloads (e.g., `retrieve_detections.body.detect.event.FILE_PATH`). Getting the exact path wrong results in empty variables in Slack messages. Required inspecting the raw webhook payload in Tines' "Events" tab and manually tracing the nested JSON structure to build correct field references.

**Challenge 3 — Tines Credential Management for LimaCharlie API:**  
To allow Tines to call LimaCharlie's isolation API, it needed an API key with appropriate permissions. Initially created a key with read-only permissions, which caused the isolation POST request to fail with a 403 Forbidden. Generating a new key with "Sensor Isolation" permissions and reconfiguring the Tines credential resolved the issue.

</details>

---

### <img src="https://img.shields.io/badge/STEP%205-FFEAA7?style=for-the-badge&logoColor=black" /> Slack & Email Alert Configuration

> **📣 Multi-Channel Analyst Notification**

<div style="border-left: 4px solid #FFEAA7; padding-left: 20px; margin: 10px 0;">

**Slack Integration Setup:**
1. Created a dedicated Slack workspace for security operations
2. Created an **#alerts** channel for detection notifications
3. Installed the **Tines Slack App** via Slack's Automations menu
4. Configured Slack OAuth credentials in Tines (**Your Teams → Credentials → New Credential → Slack**)
5. Used the **"Send a message"** Slack template in Tines
6. Retrieved the #alerts channel ID (right-click channel → View Channel Details → Copy Channel ID)

**Formatted Alert Message Template:**
```
🚨 *SOAR-EDR Detection Alert*

📋 *Detection:* LaZagne Credential Access Detected
💻 *Computer:* {{ retrieve_detections.body.routing.hostname }}
📁 *File Path:* {{ retrieve_detections.body.detect.event.FILE_PATH }}
⌨️ *Command Line:* {{ retrieve_detections.body.detect.event.COMMAND_LINE }}
👤 *User:* {{ retrieve_detections.body.detect.event.USER_NAME }}
🔗 *Sensor ID:* {{ retrieve_detections.body.routing.sid }}
⏰ *Time:* {{ retrieve_detections.body.detect_time }}
🔒 *Isolation Status:* Not Isolated

⚠️ Please review and take action via the analyst prompt.
```

**Email Alert:** Configured parallel email notification with identical detection details for redundancy — ensuring the analyst receives the alert even if Slack is unavailable.

</div>

<details>
<summary><b>🔍 Challenges Faced During Alert Configuration</b></summary>

**Challenge 1 — Slack App Authentication Loop:**  
The Tines-to-Slack OAuth flow failed on the first attempt with a "redirect_uri_mismatch" error. This occurred because the Slack app's redirect URL in the Slack API dashboard didn't match the callback URL Tines was sending. Following Tines' Slack authentication guide exactly (rather than configuring OAuth manually) resolved the issue.

**Challenge 2 — Empty Variable Fields in Slack Messages:**  
The first Slack alert arrived with several blank fields. The detection payload nested data differently than expected — `FILE_PATH` was under `detect.event.FILE_PATH`, not `event.FILE_PATH`. Inspecting the raw webhook payload in Tines and updating all variable references fixed the formatting.

**Challenge 3 — Channel ID vs. Channel Name:**  
Initially used the channel name `#alerts` in the Tines Slack action. This caused a "channel_not_found" error because the Tines Slack action requires the **Channel ID** (e.g., `C06XXXXXXXX`), not the display name. Retrieving the ID from Slack's channel details panel resolved the issue.

</details>

---

### <img src="https://img.shields.io/badge/STEP%206-DDA0DD?style=for-the-badge&logoColor=white" /> Analyst Decision Prompt & Response Logic

> **🧑‍💻 Human-in-the-Loop Isolation Workflow**

<div style="border-left: 4px solid #DDA0DD; padding-left: 20px; margin: 10px 0;">

**Tines Page Component — Analyst Prompt:**

Configured a Tines **Page** action that generates a web-based decision form presented to the analyst:
- Displays the full detection context (hostname, file path, user, hash)
- Presents two buttons: **"Yes — Isolate this machine"** and **"No — Do not isolate"**
- Analyst response triggers conditional branching in the Tines story

**Conditional Response Logic:**

<table>
<tr>
<td width="50%" align="center">

**✅ Analyst Selects "YES"**
1. Tines sends `POST` request to LimaCharlie API
2. Endpoint: `/v1/sensor/{sid}/isolation`
3. Body: `{ "isolation_state": "isolated" }`
4. On success: Slack posts "🔒 **Host has been isolated.**"
5. Alert status updated to "Contained"

</td>
<td width="50%" align="center">

**❌ Analyst Selects "NO"**
1. No isolation action taken
2. Slack posts: "ℹ️ **Analyst chose not to isolate. Manual investigation recommended.**"
3. Detection remains open for review
4. No API calls to LimaCharlie

</td>
</tr>
</table>

</div>

<details>
<summary><b>🔍 Challenges Faced During Decision Logic</b></summary>

**Challenge 1 — Conditional Branching Not Firing Correctly:**  
The Tines trigger path for "Yes" and "No" was initially configured to check for the string value `"Yes"` but the Page component was returning `"yes"` (lowercase). Case-sensitive string matching caused both branches to evaluate as false, resulting in no action. Switching to case-insensitive matching (`contains` instead of `equals`) resolved the issue.

**Challenge 2 — Isolation API Call Returns 401 Unauthorized:**  
The LimaCharlie isolation API call from Tines returned 401 despite having credentials configured. The issue was that the API key was being passed as a query parameter instead of in the `Authorization: Bearer <token>` header. Reconfiguring the Tines HTTP action to use header-based authentication resolved the issue.

**Challenge 3 — Prompt Timeout Handling:**  
During testing, leaving the analyst prompt unanswered for extended periods caused the Tines story to stall indefinitely. While acceptable for a lab, this highlighted the need for timeout logic in production — where an unanswered prompt after 15 minutes should auto-escalate to a senior analyst or trigger automatic isolation for critical severity detections.

</details>

---

### <img src="https://img.shields.io/badge/STEP%207-FD79A8?style=for-the-badge&logoColor=white" /> End-to-End Validation & Testing

> **✅ Full Pipeline Verification**

<div style="border-left: 4px solid #FD79A8; padding-left: 20px; margin: 10px 0;">

**Test Execution Sequence:**

<table>
<tr>
<td align="center" width="16%"><img src="https://img.shields.io/badge/1-Run%20LaZagne-FF6B6B?style=for-the-badge" /></td>
<td align="center" width="16%"><img src="https://img.shields.io/badge/2-Detection%20Fires-4ECDC4?style=for-the-badge" /></td>
<td align="center" width="16%"><img src="https://img.shields.io/badge/3-Slack%20Alert-45B7D1?style=for-the-badge" /></td>
<td align="center" width="16%"><img src="https://img.shields.io/badge/4-Email%20Alert-96CEB4?style=for-the-badge" /></td>
<td align="center" width="16%"><img src="https://img.shields.io/badge/5-Analyst%20Prompt-FFEAA7?style=for-the-badge" /></td>
<td align="center" width="16%"><img src="https://img.shields.io/badge/6-Host%20Isolated-DDA0DD?style=for-the-badge" /></td>
</tr>
</table>

**Validation Checklist:**
- ✅ LaZagne execution generates `NEW_PROCESS` event in LimaCharlie timeline
- ✅ D&R rule matches and creates detection alert
- ✅ Detection payload arrives at Tines webhook within seconds
- ✅ Slack #alerts channel receives formatted detection notification
- ✅ Email arrives in analyst inbox with identical detection details
- ✅ Analyst prompt page loads with full context and decision buttons
- ✅ "Yes" response triggers successful host isolation via API
- ✅ Slack confirmation message posted: "Host has been isolated"
- ✅ LimaCharlie dashboard confirms sensor isolation status = `true`
- ✅ "No" response posts investigation-recommended message without isolation

</div>

---

## <img src="https://user-images.githubusercontent.com/74038190/212284145-bf2c01a8-c448-4f1a-b911-99c699e5a570.gif" width="25"> Key Achievements & Impact

<div align="center">

### 🏆 **Automated SOC Workflow**

<table>
<tr>
<td width="25%" align="center">
<img src="https://img.shields.io/badge/Detection%20to%20Alert-%3C30%20sec-success?style=for-the-badge&logo=clock" />
<br><small>End-to-End Latency</small>
</td>
<td width="25%" align="center">
<img src="https://img.shields.io/badge/Tool%20Integrations-4%20Platforms-success?style=for-the-badge&logo=link" />
<br><small>LimaCharlie + Tines + Slack + Email</small>
</td>
<td width="25%" align="center">
<img src="https://img.shields.io/badge/Response%20Action-Automated%20Isolation-success?style=for-the-badge&logo=shield-check" />
<br><small>API-Driven Containment</small>
</td>
<td width="25%" align="center">
<img src="https://img.shields.io/badge/Analyst%20Workflow-Human%20in%20Loop-success?style=for-the-badge&logo=user-check" />
<br><small>Decision-Gated Response</small>
</td>
</tr>
</table>

### 💼 **Professional Competencies Demonstrated**

</div>

<details>
<summary><b>🛡️ Detection Engineering & EDR Operations</b></summary>

- **Custom Detection Rules**: Wrote multi-indicator D&R rules matching file path, command line, and hash for precision detection
- **Telemetry Analysis**: Analyzed LimaCharlie endpoint telemetry to understand process creation events and detection trigger conditions
- **MITRE ATT&CK Alignment**: Mapped detection logic to T1003 (Credential Dumping) and T1555 (Credentials from Password Stores)
- **Rule Testing Methodology**: Validated detection rules using LimaCharlie's built-in test event framework before production deployment

</details>

<details>
<summary><b>⚙️ SOAR & Automation Skills</b></summary>

- **Playbook Design**: Built a complete Tines story from webhook ingestion through conditional branching to automated API response
- **Cross-Platform Integration**: Connected LimaCharlie, Tines, Slack, and Email into a unified detection-response pipeline
- **Variable Injection**: Extracted and formatted nested JSON fields from detection payloads for human-readable alert messages
- **Vendor-Agnostic Principles**: Core SOAR concepts (webhook triggers, conditional logic, API actions) are transferable across platforms (Splunk SOAR, Palo Alto XSOAR, Shuffle)

</details>

<details>
<summary><b>🏢 SOC Operations Readiness</b></summary>

- **Alert Triage Workflow**: Designed dual-channel (Slack + Email) notification ensuring analyst awareness
- **Containment Automation**: Implemented API-driven host isolation reducing response time from manual minutes to seconds
- **Human-in-the-Loop Design**: Balanced automation speed with analyst judgment to prevent automated false-positive isolations
- **Escalation Awareness**: Identified need for timeout-based escalation and auto-isolation for critical severity — production-ready thinking

</details>

### 🔮 **Future Enhancements**

<details>
<summary><b>🚀 Planned Improvements</b></summary>

- **VirusTotal Integration**: Automatic hash lookup enrichment before analyst prompt — providing threat intel context in the decision
- **Severity-Based Auto-Isolation**: Critical detections (known malware hashes) bypass analyst prompt and auto-isolate immediately
- **Ticket System Integration**: Auto-create ServiceNow/Jira tickets for each detection with full timeline and response actions
- **Multi-EDR Support**: Extend detection ingestion beyond LimaCharlie to CrowdStrike, Defender for Endpoint
- **Metrics Dashboard**: Track MTTD (Mean Time to Detect) and MTTR (Mean Time to Respond) across all SOAR-handled incidents

</details>

<div align="center">

## <img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="25"> Conclusion

<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 10px; margin: 20px 0; color: white;">

This **SOAR + EDR Integration** project demonstrates the ability to design, implement, and validate a **production-grade automated detection-and-response pipeline** integrating endpoint telemetry, security orchestration, analyst decision workflows, and automated containment. The end-to-end implementation — from custom **D&R rule engineering** in LimaCharlie through **Tines playbook automation** to **Slack/Email alerting** with **API-driven host isolation** — directly mirrors the workflows used in modern Security Operations Centers.

The project's emphasis on **real-world troubleshooting** (sensor connectivity, webhook debugging, API authentication), **human-in-the-loop design**, and **vendor-agnostic SOAR principles** demonstrates readiness for roles in **SOC operations**, **detection engineering**, **security automation**, and **incident response**. The skills developed — D&R rule writing, SOAR playbook design, cross-platform API integration, and automated containment — are directly transferable to enterprise SOAR platforms including Splunk SOAR, Palo Alto XSOAR, and Microsoft Sentinel.

</div>

</div>
