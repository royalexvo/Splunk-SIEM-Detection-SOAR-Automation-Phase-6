
<h1>Active Directory SIEM Integration & Automated Response</h1>

<h2>Description</h2>

This phase focuses on integrating the Active Directory environment from the Active Directory Attack & Defense project with Splunk Enterprise for centralized security monitoring, threat detection, and incident response.

Building on the security detections and automated alerts developed in previous phases, this phase introduces Windows Security Event collection, Domain Controller monitoring, Kerberos authentication analysis, and Active Directory attack detection. Controlled Kerberoasting and password spraying simulations will be used to validate detection queries, security alerts, and automated response workflows.

<br />The following topics will be covered in this phase:

- <b>Active Directory and Splunk integration</b>
- <b>Splunk Universal Forwarder installation and configuration</b>
- <b>Windows Security Event ingestion</b>
- <b>Windows security audit policy configuration</b>
- <b>Domain Controller log monitoring</b>
- <b>Active Directory authentication monitoring</b>
- <b>Kerberos authentication event analysis</b>
- <b>Kerberoasting detection</b>
- <b>Password spraying detection</b>
- <b>Security detection and alert development</b>
- <b>SIEM investigation and event correlation</b>
- <b>Automated incident response workflows</b>
- <b>Analyst-approved remediation</b>
- <b>Detection and response validation</b>

This phase connects the Active Directory Attack & Defense and Splunk SIEM projects by using security telemetry generated from controlled Active Directory attacks to develop centralized detection, investigation, and response capabilities.

<br />

<h2>Languages and Utilities Used</h2>

- <b>Splunk Enterprise 10.6.1.1</b>
- <b>Splunk Universal Forwarder</b>
- <b>Splunk Processing Language (SPL)</b>
- <b>Splunk Security Alerts</b>
- <b>PowerShell</b>
- <b>Active Directory Domain Services (AD DS)</b>
- <b>Active Directory Users and Computers (ADUC)</b>
- <b>Windows Event Viewer</b>
- <b>Group Policy Management</b>
- <b>SOAR and Automation Tools (To Be Determined)</b>

<h2>Environments Used</h2>

- <b>Host Operating System: Windows 11</b>
- <b>Virtualization Platform: Oracle VirtualBox</b>
- <b>Domain Controller: Windows Server 2022</b>
- <b>Domain Workstation: Windows 11</b>
- <b>Splunk SIEM Server: Ubuntu Server 24.04.5 LTS</b>
- <b>Splunk Server IP Address: 192.168.56.20</b>
- <b>Active Directory Security Index: active_directory</b>
- <b>SOAR Environment: To Be Determined</b>

<h2>Program walk-through:</h2>

<p align="center">
<b>Step 1 – Prepare the Active Directory and Splunk Environments</b><br/><br/>
Start the existing Active Directory and Splunk virtual machines. Review the domain configuration, network settings, and system connectivity to ensure that the Domain Controller and domain workstation can communicate with the Splunk SIEM server:<br/>
<img src="Step1.png" height="80%" width="80%" alt="Active Directory and Splunk Environment Preparation"/>
</p>

<p align="center">
<b>Step 2 – Configure Windows Security Audit Policies</b><br/><br/>
Configure and verify Windows security audit policies using Group Policy Management. Enable auditing for authentication events, Kerberos authentication, Kerberos service ticket operations, account management, and other relevant security activity required for Active Directory threat detection:<br/>
<img src="Step2.png" height="80%" width="80%" alt="Windows Security Audit Policy Configuration"/>
</p>

<p align="center">
<b>Step 3 – Configure Splunk Receiving and Create an Active Directory Index</b><br/><br/>
Configure Splunk Enterprise to receive forwarded security events from the Active Directory environment. Enable the receiving port and create a dedicated Active Directory security index to organize actual domain security events separately from previously ingested simulated logs:<br/>
<img src="Step3.png" height="80%" width="80%" alt="Splunk Receiving and Active Directory Index Configuration"/>
</p>

<p align="center">
<b>Step 4 – Install and Configure Splunk Universal Forwarder</b><br/><br/>
Install Splunk Universal Forwarder on the Windows Server 2022 Domain Controller and Windows 11 domain workstation. Configure the forwarders to collect relevant Windows Security Event Logs and transmit them to the Splunk Enterprise server:<br/>
<img src="Step4.png" height="80%" width="80%" alt="Splunk Universal Forwarder Configuration"/>
</p>

<p align="center">
<b>Step 5 – Verify Active Directory Security Event Ingestion</b><br/><br/>
Verify that Windows security events are successfully received and indexed within Splunk Enterprise. Review event timestamps, host information, source types, Event IDs, and extracted fields to confirm that domain security activity is available for centralized monitoring:<br/>
<img src="Step5.png" height="80%" width="80%" alt="Active Directory Security Event Ingestion"/>
</p>

<p align="center">
<b>Step 6 – Establish an Active Directory Authentication Baseline</b><br/><br/>
Analyze normal Active Directory authentication activity using Windows Security Event IDs associated with successful logins, failed logins, Kerberos authentication, and service ticket requests. Establish a baseline of legitimate domain activity to support suspicious event identification and reduce potential false positives:<br/>
<img src="Step6.png" height="80%" width="80%" alt="Active Directory Authentication Baseline"/>
</p>

<p align="center">
<b>Step 7 – Generate and Collect Kerberoasting Attack Telemetry</b><br/><br/>
Repeat the controlled Kerberoasting simulation from the Active Directory Attack & Defense project within the isolated lab environment. Collect the resulting Kerberos service ticket events and verify that the relevant security telemetry is available within Splunk Enterprise:<br/>
<img src="Step7.png" height="80%" width="80%" alt="Kerberoasting Security Event Collection"/>
</p>

<p align="center">
<b>Step 8 – Develop a Kerberoasting Detection Query</b><br/><br/>
Develop an SPL detection query using Windows Security Event ID 4769 to investigate potentially suspicious Kerberos service ticket requests. Analyze requesting accounts, targeted service accounts, source addresses, ticket encryption types, and request frequency to identify activity consistent with potential Kerberoasting:<br/>
<img src="Step8.png" height="80%" width="80%" alt="Kerberoasting Detection Query"/>
</p>

<p align="center">
<b>Step 9 – Generate and Collect Password Spraying Attack Telemetry</b><br/><br/>
Repeat the controlled password spraying simulation from the Active Directory Attack & Defense project using authorized test accounts. Collect the resulting authentication failure events and verify that the relevant Windows security telemetry is successfully ingested into Splunk Enterprise:<br/>
<img src="Step9.png" height="80%" width="80%" alt="Password Spraying Security Event Collection"/>
</p>

<p align="center">
<b>Step 10 – Develop a Password Spraying Detection Query</b><br/><br/>
Develop an SPL detection query to identify repeated authentication failures targeting multiple Active Directory user accounts. Analyze relevant Windows authentication events, source IP addresses, unique account counts, and time-based detection thresholds to identify activity consistent with potential password spraying:<br/>
<img src="Step10.png" height="80%" width="80%" alt="Password Spraying Detection Query"/>
</p>

<p align="center">
<b>Step 11 – Create Active Directory Security Alerts</b><br/><br/>
Save the Kerberoasting and password spraying detection queries as reusable security searches. Configure scheduled Splunk alerts with appropriate detection thresholds, severity classifications, execution schedules, and triggering conditions to support automated Active Directory security monitoring:<br/>
<img src="Step11.png" height="80%" width="80%" alt="Active Directory Security Alert Configuration"/>
</p>

<p align="center">
<b>Step 12 – Investigate and Correlate Active Directory Security Alerts</b><br/><br/>
Investigate the generated security alerts by correlating authentication events, Kerberos service ticket requests, affected user accounts, source IP addresses, and timestamps. Compare suspicious activity against the established authentication baseline and document relevant investigation findings:<br/>
<img src="Step12.png" height="80%" width="80%" alt="Active Directory Security Alert Investigation"/>
</p>

<p align="center">
<b>Step 13 – Develop an Automated Active Directory Response Workflow</b><br/><br/>
Develop an automation workflow that receives Active Directory security detection results and performs predefined investigation and enrichment actions. Extract affected account information, relevant security events, and detection details to support automated alert triage and incident response:<br/>
<img src="Step13.png" height="80%" width="80%" alt="Automated Active Directory Response Workflow"/>
</p>

<p align="center">
<b>Step 14 – Implement Analyst-Approved Remediation</b><br/><br/>
Configure a controlled remediation workflow requiring analyst approval before performing potentially disruptive Active Directory response actions. Test appropriate remediation procedures, such as disabling an authorized test account, while incorporating validation, safety controls, action logging, and recovery procedures:<br/>
<img src="Step14.png" height="80%" width="80%" alt="Analyst-Approved Active Directory Remediation"/>
</p>

<p align="center">
<b>Step 15 – Validate Active Directory Detection and Response</b><br/><br/>
Perform a final review of Windows security event ingestion, Active Directory detection queries, scheduled security alerts, and automated response workflows. Validate the detection and response process using controlled security events, evaluate potential false positives, and verify that approved remediation actions function as intended:<br/>
<img src="Step15.png" height="80%" width="80%" alt="Active Directory Detection and Response Validation"/>
</p>
