-Attacker activities were detected and investigated via alerts generated and displayed by wazuh components.   
-Following are the details:

1-SSH Brute-Force Login Attempts:    

<img width="1920" height="970" alt="brf 5 masked" src="https://github.com/user-attachments/assets/6b5cc0f6-373d-42a4-b0c9-2d68704448bf" />    

<img width="1920" height="973" alt="brf 6 masked" src="https://github.com/user-attachments/assets/ed2832b1-2bc9-4634-a945-786dd6ebeade" />    


Investigative Findings:   
Alert name: Possible SSH/Windows brute force attack detected   
Rule ID : 100300    
Rule Description: Possible SSH/Windows brute force attack detected    
Time stamp: Dec 23, 2026 @ 00:21:19.620         
Destination Host: windows01    
Destination IP ; [Windows-Victim-IP]            
Severity level : 12 (High)    
MITRE attack mapping:     
-Technique ID: T1110 
-Technique Name: Brute Force 
-Tactic: Credential Access

Conclusion: Malicious    
Reasoning:     
-A total of 13 failed authentication attempts were recorded against the target system.
-Alert triggered after the threshold of 5 failed logins was exceeded. 
-Repeated  failures within a short timeframe indicate automated credential guessing activity.
-Such behavior suggests an attempt to gain unauthorized access by testing multiple credential combinations.
-The detected behaviour corresponds to MITRE Attack technique T1110 (Brute Force).




2-Successful login following failed attempts:    

<img width="1000" height="974" alt="brf 10 masked" src="https://github.com/user-attachments/assets/6b44fac2-b2c9-43f4-b192-61ef89548d15" />

<img width="1000" height="977" alt="brf 11 masked" src="https://github.com/user-attachments/assets/e7349393-fdcd-44e6-96bd-dc040a5d350a" />     


Investigative Findings:    
Alert name: Successful login following failed authentication attempts     
Rule ID : 100350      
Rule Description: Successful login following failed authentication attempts    
Time stamp: Dec 23, 2026 @ 00:21:23.032     
Destination Host: windows01     
Destination IP ; [Windows-Victim-IP]     
Severity level : 14 (High)
MITRE attack mapping:      
-Technique ID: T1078    
-Technique Name: Valid Accounts
-Tactic: Defense Evasion, Persistence, Privilege Escalation, Initial Access

Conclusion: Malicious    
Reasoning:     
-Multiple failed SSH authentication attempts were detected before a successful login. 
-The successful login occurred within a short time window after the failed attempts. 
-The event pattern matches a brute-force/password-guessing attack.
-The activity is consistent with MITRE Attack techniques T1110 (Brute Force) and T1078 (Valid Accounts).



3-Service Stoppage Attempt:    

<img width="1000" height="800" alt="sc 3 2" src="https://github.com/user-attachments/assets/743dd1c9-eabe-4e68-ae9b-e96c4493f3b3" />     

<img width="1000" height="800" alt="sc 3 3 masked" src="https://github.com/user-attachments/assets/189b068d-d25d-4d55-9b09-ac94a9f8f517" />     

Investigative Findings:     
Alert name: Attempt to stop Windows Event Log service    
Rule ID : 100201    
Rule Description: Attempt to stop Windows Event Log service   
Command used: sc stop eventlog     
Time stamp: Dec 23, 2026 @ 23:26:02.798    
Destination Host: windows01     
Destination IP ; [Windows-Victim-IP]    
Severity level : 10 (Medium)     
MITRE attack mapping:     
-Technique ID: T1562    
-Technique Name: Impair Defenses   
-Tactic: Defense Evasion     

Conclusion: Malicious     
Reasoning:    
-An attempt was made to stop the Windows Event Log service, which was a failed attempt because the service is considered critical and is protected by built-in Windows service protection mechanisms.    
-The Windows Event Log service is responsible for recording security, system, and application events. 
-Disabling the service can prevent security events from being logged and monitored.
-The activity aligns with MITRE Attack T1562 – Impair Defenses: Disable or Modify Tools.
-Such behavior is not typically observed during normal system operation and should be treated as a security concern.



4-Unauthorized User Account Creation:     

<img width="1000" height="800" alt="sc 4 2" src="https://github.com/user-attachments/assets/95a7c49f-b473-47f3-add4-6ebe5139b145" />    

<img width="1000" height="800" alt="sc 4 3 masked" src="https://github.com/user-attachments/assets/7842018c-bc17-494c-888e-7dd8ab7d2a89" />  

Investigative Findings:    
Alert name: New user account enabled or created on Windows system    
Rule ID : 100400    
Rule Description: New user account enabled or created on Windows system   
Account created: admin2    
Time stamp: Jun 5, 2026 @ 15:30:40.030    
Destination Host: windows01    
Destination IP ; [Windows-Victim-IP]    
Severity level : 12 (High)    
MITRE attack mapping:     
-Technique ID: T1136
-Technique Name: Create account
-Tactic: Persistence

Conclusion: Malicious    
Reasoning:     
-Wazuh detected the creation of a new local user account on the Windows host. 
-When mapped with previous attacker activities, this activity represents a potential persistence mechanism commonly used by attackers. 
-Creating unauthorized accounts allows attackers to establish long-term access to a system.
-Such accounts can be leveraged for future logins while appearing as legitimate users. 
-The detected behavior corresponds to MITRE Attack Technique T1136 (Create Account).






5-Unauthorized Access to Sensitive Resource:



6-Malware Test File Execution (EICAR):



7-Security Log Clearing:     


