-Attacker activities were detected and investigated via alerts generated and displayed by wazuh components.   
-Following are the details:

1-SSH Brute-Force Login Attempts:    

<img width="1920" height="970" alt="brf 5 masked" src="https://github.com/user-attachments/assets/6b5cc0f6-373d-42a4-b0c9-2d68704448bf" />    

<img width="1920" height="973" alt="brf 6 masked" src="https://github.com/user-attachments/assets/ed2832b1-2bc9-4634-a945-786dd6ebeade" /> <br> 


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

<img width="1920" height="970" alt="brf 10 masked" src="https://github.com/user-attachments/assets/6b44fac2-b2c9-43f4-b192-61ef89548d15" />

<img width="1920" height="973" alt="brf 11 masked" src="https://github.com/user-attachments/assets/e7349393-fdcd-44e6-96bd-dc040a5d350a" /> <br>    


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

<img width="1920" height="770" alt="sc 3 2" src="https://github.com/user-attachments/assets/743dd1c9-eabe-4e68-ae9b-e96c4493f3b3" />     

<img width="1920" height="773" alt="sc 3 3 masked" src="https://github.com/user-attachments/assets/189b068d-d25d-4d55-9b09-ac94a9f8f517" />  <br>  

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

<img width="1920" height="770" alt="sc 4 2" src="https://github.com/user-attachments/assets/95a7c49f-b473-47f3-add4-6ebe5139b145" />    

<img width="1920" height="773" alt="sc 4 3 masked" src="https://github.com/user-attachments/assets/7842018c-bc17-494c-888e-7dd8ab7d2a89" />  <br>

Investigative Findings:    
Alert name: New user account enabled or created on Windows system    
Rule ID : 100400    
Rule Description: New user account enabled or created on Windows system   
Account created: admin2    
Time stamp: Dec 23, 2026 @ 23:40:28.094    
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

<img width="1917" height="971" alt="sc 5 2" src="https://github.com/user-attachments/assets/d6093c76-2456-406e-8305-75e799a42155" />

<img width="1920" height="968" alt="sc 5 3 masked" src="https://github.com/user-attachments/assets/0a4b32cd-2aed-40fd-b997-3e112586949d" />  <br>


Investigative Findings:     
Alert name: Sensitive Resource Access Detected     
Rule ID : 100800     
Rule Description: Sensitive Resource Access Detected    
Directory Accessed: C:\Confidential     
Time stamp: Dec 24, 2026 @ 23:55:50.918           
Destination Host: windows01     
Destination IP ; [Windows-Victim-IP]      
Severity level : 12 (High)      
MITRE attack mapping:       
-Technique ID: T1005     
-Technique Name: Data form Local System    
-Tactic: Collection      
       
Conclusion: Malicious     
Reasoning:       
-Sensitive resource access detection rule was triggered involving the directory C:\confidential, which was logged by wazuh.      
-The access occurred after attacker’s successful authentication to the target system through credential compromise, indicating that the sensitive files were accessed by the attacker  disguising as the legitimate user.     
-Accessing sensitive resources is a common post-compromise activity performed by attackers to locate and obtain valuable data.     
-The observed behaviour aligns with MITRE Attack Technique T1005 (Data from Local System.      

        



6-Malware Test File Execution (EICAR):      

<img width="1917" height="975" alt="sc 6 2" src="https://github.com/user-attachments/assets/cd2f71c8-766d-424c-a75c-583cc639a8d7" />

<img width="1920" height="974" alt="sc 6 3 masked" src="https://github.com/user-attachments/assets/d4477c53-8aa1-4399-b9ac-31b6a146589b" />  <br>

Investigative Findings:     
Alert name: EICAR Malware Simulation Detected     
Rule ID : 100700     
Rule Description: EICAR Malware Simulation Detected    
Detected category : Virus     
Detected path : file:_C:\\Users\\admin\\Desktop\\eicar.com    
Detection Source: Microsoft Defender Antivirus       
Action Taken: Suspended      
Time stamp: Dec 25, 2026 @ 01:21:49.416           
Destination Host: windows01      
Destination IP ; [Windows-Victim_IP]      
Severity level : 14 (High)     
MITRE attack mapping:       
-Technique ID: T1204    
-Technique Name: User Execution    
-Tactic: Execution     
        
Conclusion: Malicious    
Reasoning:      
-The custom rule fired and alert was generated by wazuh successfully detecting malware activity.      
-Execution of unknown or untrusted files is a common technique used by attackers to deploy malware on compromised hosts.     
-If the file had been genuine malware, its execution could have resulted in unauthorized actions, data theft, system modification, or the installation of additional malicious components. 
-The observed behaviour aligns with MITRE Attack Technique T1204 (User Execution) and is therefore classified as malicious within the context of the simulated attack scenario.       




7-Security Log Clearing:  

<img width="1912" height="975" alt="sc 7 2" src="https://github.com/user-attachments/assets/b871ffbb-0b30-471b-b421-684392eed2e3" />

<img width="1920" height="974" alt="sc 7 3 masked" src="https://github.com/user-attachments/assets/28a3fbee-3fbd-4b46-96b4-e80b5a9e932d" /> <br>


Investigative Findings:     
Alert name: Windows Security Audit Log Clearing Detected    
Rule ID : 100600     
Rule Description: Windows Security Audit Log Clearing Detected      
Time stamp: Dec 25, 2026 @ 02:00:16.182          
Destination Host: windows01     
Destination IP ; [Windows-Victim-IP]      
Severity level : 12 (High)      
MITRE attack mapping:      
-Technique ID: T1070     
-Technique Name: Indicator Removal    
-Tactic: Defense Evasion    
     
Conclusion: Malicious     
Reasoning:      
-Security log clearing alert was generated on the wazuh dashboard indicating that someone has cleared security logs.      
-Security logs contain critical records of authentication attempts, user activities, system events, and security-related actions, so it was a possible attempt to remove evidence of activities performed and evade detection.     
-Clearing security logs is a common technique used by attackers to prevent detection.    
-In the context of the previous attack scenarios, the log-clearing activity indicate an attempt to conceal evidence of unauthorized access, account creation, sensitive resource access, and malware execution.      
-The observed behaviour aligns with MITRE Attack Technique T1070 (Indicator Removal)     




