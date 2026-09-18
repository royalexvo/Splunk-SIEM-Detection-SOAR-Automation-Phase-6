<h1>Active Directory SIEM Integration & Automated Response</h1>

<h2>Description</h2>

This phase integrates the Active Directory environment from the Active Directory Attack & Defense project with Splunk for centralized security monitoring. The goal of this phase is to collect and analyze Active Directory security events, detect the previously simulated Kerberoasting and password spraying attacks, and explore automated response workflows.

<br />In this phase, the following topics will be covered:
- <b>Windows Security Event ingestion</b>
- <b>Domain Controller log monitoring</b>
- <b>Active Directory authentication monitoring</b>
- <b>Kerberos event analysis</b>
- <b>Kerberoasting detection</b>
- <b>Password spraying detection</b>
- <b>Detection rule development</b>
- <b>Alert generation</b>
- <b>SIEM investigation</b>
- <b>SOAR response workflows</b>
- <b>Automated and analyst-approved response</b>
- <b>Detection and response validation</b>

This phase connects the Active Directory Attack & Defense and Splunk SIEM projects by using telemetry generated from controlled Active Directory attacks to develop centralized detection, investigation, and response capabilities.
<br />

<h2>Languages and Utilities Used</h2>

- <b>Splunk</b>
- <b>Splunk Processing Language (SPL)</b>
- <b>PowerShell</b>
- <b>Active Directory Domain Services (AD DS)</b>
- <b>Windows Event Viewer</b>
- <b>SOAR and automation tools introduced during the project</b>

<h2>Environments Used</h2>

- <b>Virtualization Platform: Oracle VirtualBox</b>
- <b>Domain Controller: Windows Server 2022</b>
- <b>Domain Workstation: Windows 11</b>
- <b>Splunk SIEM Environment</b>
- <b>SOAR Environment</b>

<h2>Program walk-through:</h2>

<p align="center">
Step 1 – Connect Active Directory Security Logs to Splunk<br/><br/>
Begin integrating the Active Directory environment with Splunk by configuring the collection of Windows security events from the domain environment for centralized monitoring and analysis: <br/>
<img src="STEP-1-SCREENSHOT-LINK" height="80%" width="80%" alt="Project Steps"/>
<br/>
