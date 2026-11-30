<h1>Active Directory SIEM Integration & Threat Detection</h1>

<h2>Description</h2>

This phase focused on integrating the Active Directory environment from the Active Directory Attack & Defense project with Splunk Enterprise for centralized security monitoring, threat detection, and security event investigation.

Building on the security detections and automated alerts developed in previous phases, this phase introduced live Windows Security Event collection, Domain Controller monitoring, Kerberos authentication analysis, and Active Directory threat detection. Controlled authentication activity and synthetic security detection tests were used to evaluate detection queries, severity classifications, and scheduled security alerts.

<br />The following topics were covered in this phase:

- <b>Active Directory and Splunk integration</b>
- <b>Splunk Universal Forwarder installation and configuration</b>
- <b>Live Windows Security Event ingestion</b>
- <b>Windows security audit policy configuration</b>
- <b>Domain Controller and workstation monitoring</b>
- <b>Active Directory authentication monitoring</b>
- <b>Authentication baseline development</b>
- <b>Kerberos authentication event analysis</b>
- <b>Kerberoasting detection</b>
- <b>Password spraying detection</b>
- <b>Security detection and severity classification</b>
- <b>Scheduled security alert development</b>
- <b>SIEM investigation and security event analysis</b>
- <b>Synthetic detection and alert validation</b>
- <b>Final security monitoring and alert verification</b>

This phase connected the Active Directory Attack & Defense and Splunk SIEM projects by integrating live security telemetry into a centralized monitoring environment and developing detection capabilities for common Active Directory attack techniques.

<br />

<h2>Languages and Utilities Used</h2>

- <b>Splunk Enterprise 10.6.1.1</b>
- <b>Splunk Universal Forwarder</b>
- <b>Splunk Processing Language (SPL)</b>
- <b>Splunk Security Alerts</b>
- <b>PowerShell</b>
- <b>Klist</b>
- <b>Active Directory Domain Services (AD DS)</b>
- <b>Active Directory Users and Computers (ADUC)</b>
- <b>Windows Event Viewer</b>
- <b>Group Policy Management</b>

<h2>Environments Used</h2>

- <b>Host Operating System: Windows 11</b>
- <b>Virtualization Platform: Oracle VirtualBox</b>
- <b>Domain Controller: Windows Server 2022 (CA-DC-01)</b>
- <b>Domain Workstation: Windows 11 (Desktop01)</b>
- <b>Active Directory Domain: Myforest.com</b>
- <b>Splunk SIEM Server: Ubuntu Server 24.04.5 LTS</b>
- <b>Splunk Server IP Address: 192.168.56.20</b>
- <b>Active Directory Security Index: active_directory</b>

<h2>Program walk-through:</h2>

<p align="center">
<b>Step 1 – Prepare the Active Directory and Splunk Environments</b><br/><br/>
Started the existing Active Directory and Splunk virtual machines. Reviewed the domain configuration, network settings, and system connectivity to prepare the Domain Controller and domain workstation for integration with the Splunk SIEM server:<br/>
<img src="Step1.png" height="80%" width="80%" alt="Active Directory and Splunk Environment Preparation"/>
</p>

<p align="center">
<b>Step 2 – Configure Windows Security Audit Policies</b><br/><br/>
Configured and reviewed Windows security audit policies to support the collection of authentication events, Kerberos authentication activity, Kerberos service ticket operations, account management events, and other relevant Windows security activity required for Active Directory monitoring:<br/>
<img src="Step2.png" height="80%" width="80%" alt="Windows Security Audit Policy Configuration"/>
</p>

<p align="center">
<b>Step 3 – Configure Splunk Receiving and Create an Active Directory Index</b><br/><br/>
Configured Splunk Enterprise to receive forwarded security events from the Active Directory environment. Enabled the receiving port and created a dedicated active_directory index to organize live Windows security events separately from previously ingested simulated security logs:<br/>
<img src="Step3.png" height="80%" width="80%" alt="Splunk Receiving and Active Directory Index Configuration"/>
</p>

<p align="center">
<b>Step 4 – Install and Configure Splunk Universal Forwarder</b><br/><br/>
Installed and configured Splunk Universal Forwarder on the Windows Server 2022 Domain Controller and Windows 11 domain workstation. Configured both forwarders to collect Windows Security Event Logs and transmit them to the centralized Splunk Enterprise server:<br/>
<img src="Step4.png" height="80%" width="80%" alt="Splunk Universal Forwarder Configuration"/>
</p>

<p align="center">
<b>Step 5 – Verify Active Directory Security Event Ingestion</b><br/><br/>
Verified that Windows security events were successfully received and indexed within Splunk Enterprise. Reviewed event timestamps, host information, source types, Windows Security Event IDs, and raw XML event data to confirm that live domain security activity was available for centralized monitoring:<br/>
<img src="Step5.png" height="80%" width="80%" alt="Active Directory Security Event Ingestion"/>
</p>

<p align="center">
<b>Step 6 – Establish an Active Directory Authentication Baseline</b><br/><br/>
Developed SPL queries to analyze successful logons, failed logons, special privilege assignments, Kerberos authentication tickets, Kerberos service tickets, and Kerberos pre-authentication failures. Created a time-based visualization using five-minute intervals and compared authentication activity across the Domain Controller and domain workstation to establish an initial security monitoring baseline:<br/>
<img src="Step6.png" height="80%" width="80%" alt="Active Directory Authentication Baseline"/>
</p>

<p align="center">
<b>Step 7 – Generate and Collect Kerberos Service Ticket Telemetry</b><br/><br/>
Used PowerShell to identify Active Directory accounts associated with Service Principal Names (SPNs). Generated a controlled Kerberos service ticket request for the SQL service account (svc_sql) using Klist and verified that the corresponding Windows Security Event ID 4769 was successfully collected and indexed within Splunk Enterprise:<br/>
<img src="Step7.png" height="80%" width="80%" alt="Kerberos Service Ticket Telemetry Collection"/>
</p>

<p align="center">
<b>Step 8 – Develop a Kerberoasting Detection Query</b><br/><br/>
Developed an SPL detection query using Windows Security Event ID 4769 to investigate potentially suspicious Kerberos service ticket requests. Extracted requesting accounts, targeted service accounts, source IP addresses, and ticket encryption types. Configured detection logic to identify ten or more service ticket requests targeting at least three unique service accounts within a fifteen-minute interval, while separately identifying RC4-encrypted service ticket activity. Classified detection results as High, Medium, or Informational and verified that the controlled AES-256 service ticket request was classified as Informational:<br/>
<img src="Step8.png" height="80%" width="80%" alt="Kerberoasting Detection Query"/>
</p>

<p align="center">
<b>Step 9 – Generate and Collect Authentication Failure Telemetry</b><br/><br/>
Reviewed Active Directory user accounts, account lockout status, and the default domain password policy using PowerShell. Identified an account lockout threshold of three failed attempts, a six-hour lockout duration, and a thirty-minute observation window. Generated controlled authentication failures and verified that Windows Security Event IDs 4625 and 4771 were successfully collected from the domain workstation and Domain Controller. Reviewed affected accounts, source IP addresses, and authentication failure status codes:<br/>
<img src="Step9.png" height="80%" width="80%" alt="Authentication Failure Telemetry Collection"/>
</p>

<p align="center">
<b>Step 10 – Develop and Validate a Password Spraying Detection Query</b><br/><br/>
Developed an SPL detection query using Windows Security Event ID 4771 and Kerberos failure status code 0x18 to identify potential password spraying activity. Configured detection logic to identify five or more failed authentication attempts targeting at least five unique accounts from a single source IP address within a fifteen-minute interval. Compared live authentication failure events against synthetic test data generated using the Splunk makeresults command. Verified that individual authentication failures were classified as Informational and that the synthetic password spraying pattern was classified as High severity:<br/>
<img src="Step10.png" height="80%" width="80%" alt="Password Spraying Detection Query and Validation"/>
</p>

<p align="center">
<b>Step 11 – Create Active Directory Security Alerts</b><br/><br/>
Created scheduled Splunk security alerts for potential Kerberoasting and password spraying activity. Configured both alerts to execute every fifteen minutes, evaluate security events from the previous fifteen minutes, and trigger when qualifying detection results were identified. Assigned appropriate alert severity levels and configured the alerts to appear within Splunk's Triggered Alerts interface:<br/>
<img src="Step11.png" height="80%" width="80%" alt="Active Directory Security Alert Configuration"/>
</p>

<p align="center">
<b>Step 12 – Verify Scheduled Active Directory Alert Execution</b><br/><br/>
Investigated Splunk's internal scheduler logs to verify that the Kerberoasting and password spraying alerts were executing successfully. Reviewed scheduled execution timestamps, search names, execution status, result counts, and alert actions. Confirmed six successful scheduled executions across both alerts, with no qualifying suspicious activity identified during the observed monitoring period:<br/>
<img src="Step12.png" height="80%" width="80%" alt="Scheduled Active Directory Alert Execution"/>
</p>

<p align="center">
<b>Step 13 – Test and Validate Automated Security Alert Triggering</b><br/><br/>
Created a temporary Active Directory validation alert using synthetic password spraying detection results to test Splunk's scheduled alert triggering mechanism without risking domain account lockouts. Configured the validation alert to execute every minute and verified three successful alert triggers through the alert trigger history. Confirmed that qualifying synthetic detection results could automatically generate security alerts. Removed the temporary validation alert after testing to prevent unnecessary alert generation:<br/>
<img src="Step13.png" height="80%" width="80%" alt="Automated Security Alert Triggering Validation"/>
</p>

<p align="center">
<b>Step 14 – Final Active Directory Integration Review</b><br/><br/>
Performed a final review of live Windows security event ingestion using SPL to identify event counts and the latest event timestamps for each monitored host. Verified that the Windows Server 2022 Domain Controller and Windows 11 domain workstation continued forwarding security events to Splunk Enterprise. Identified 100 security events within the fifteen-minute monitoring period, including 96 events from CA-DC-01 and four events from Desktop01:<br/>
<img src="Step14.png" height="80%" width="80%" alt="Final Active Directory Integration Review"/>
</p>

<p align="center">
<b>Step 15 – Final Security Monitoring and Alert Review</b><br/><br/>
Performed a final review of the centralized security monitoring environment through Splunk's Searches, Reports, and Alerts interface. Verified that all five operational security alerts remained enabled and scheduled, including the Active Directory Kerberoasting, Active Directory Password Spraying, HTTP Brute-Force, Suspicious DNS Activity, and Windows Failed Login alerts. Reviewed the final configuration to confirm that the Active Directory detection capabilities were integrated alongside the security detections developed in previous phases:<br/>
<img src="Step15.png" height="80%" width="80%" alt="Final Security Monitoring and Alert Review"/>
</p>
