### Following attack scenerios were simulated to validate the system working:

1. SSH Brute-Force Login Attempts
Multiple failed login attempts were generated to simulate authentication failure to validate SIEM(Wazuh) authentication monitoring and alerting.

2. Successful login following failed attempts
Demonstrating how a valid login after multiple failures changes the investigation context and increases severity.

3. Service Stoppage Attempt
Attempts were made to stop critical Event log service, validating integrity and availability monitoring.

4. Unauthorized User Account Creation (Persistence)
An unauthorized user account was created to simulate the establishment of persistence on the target system.

5. Unauthorized Access to Sensitive Resource
Simulated  access to sensitive file stored in a protected directory. 

6. Malware Test File Execution (EICAR)
A standard EICAR test string was executed to safely simulate malware detection using host-based intrusion detection mechanisms.

7- Security Log Clearing 
System security logs were cleared to simulate anti-forensic behavior and assess log integrity monitoring.

- A complete attack chain was tried to built.
