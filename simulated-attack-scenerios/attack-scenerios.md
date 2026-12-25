### Following attack scenerios were simulated to validate the system's working:

 1. SSH Brute-Force Login Attempts:   
 ssh service was configured on windows endpoint.
 Multiple failed login attempts were generated to simulate authentication failure to validate SIEM(Wazuh) authentication monitoring and alerting.   

Description:     
At first, machine IP scanning, Network enumeration to find the machine to be targeted and Port scanning was done to find open ports on the target machine.      
After that hydra brute force was executed to capture target machine’s login credentials using a pre-built usernames and passwords word-lists.        
Commands used:        
ip a    
nbtscan -r  < subnet >     
nmap -p 22 < target ip >     
hydra  -L < usernames.txt path > -P < passwords.txt path > -f  ssh://< target ip >     
 
 
<img width="1000" height="800" alt="brf 1 masked" src="https://github.com/user-attachments/assets/03eae64b-8654-4e47-92cd-1524ab165bff" />   

<img width="1000" height="800" alt="brf2 masked" src="https://github.com/user-attachments/assets/606afeda-fcd1-42ee-9c8e-2e7856fb0fd8" />   
 
<br>
 

2. Successful login following failed attempts:  
Demonstrating how a valid login after multiple failures changes the investigation context and increases severity.  

Description:  
Through Hydra brute force correct login credentials were accessed, the attacker successfully logged into the target machine via ssh login.  
Compromised credentials :   
username : admin    
Password : target-password
Command : sshadmin@< target ip > : target-password    
 

<img width="1000" height="678" alt="brf 8 masked" src="https://github.com/user-attachments/assets/a3f627b2-6be6-4e6d-81d2-ace555444cf0" />   

<img width="1000" height="800" alt="brf 9" src="https://github.com/user-attachments/assets/c30c5306-e5ab-4b50-acea-5bf42035c38a" />    
 
<br> 

3. Service Stoppage Attempt:  
Attempts were made to stop critical Event log service, validating integrity and availability monitoring.  

Description:  
After gaining access to the system, a failed attempt was showcased to stop the critical event log service as a measure trying to prevent detection via command prompt.  
Command : sc stop eventlog    
 

<img width="1000" height="800" alt="sc 3 1" src="https://github.com/user-attachments/assets/32504d23-95e6-464a-bfbb-8fa8a8d653b8" />   

<br>

4. Unauthorized User Account Creation (Persistence):  
An unauthorized user account was created to simulate the establishment of persistence on the target system.  

Description:  
While logged into the system through credential compromise the attacker creates a new user account as a backdoor account to maintain persistence.  
Command : net user < username > < password > /add    

<img width="1000" height="800" alt="sc 4 1" src="https://github.com/user-attachments/assets/60c01e11-639c-41be-b9d1-9afd642592d4" />   
 
<br>

5. Unauthorized Access to Sensitive Resource:  
Simulated  access to sensitive file stored in a protected directory.  

Description:  
After creating a new user account, attacker further explores the system and discover’s a directory containing sensitive files.  
Command :   
cd \  
dir  
cd < directory >  
dir  
type < file_name.txt >    

<img width="1000" height="800" alt="sc 5 1 1" src="https://github.com/user-attachments/assets/3741176c-fc1d-4497-9b69-6ea84e4a8c18" />

<br>

6. Malware Test File Execution (EICAR):  
A standard EICAR test string was executed to safely simulate malware detection using host-based intrusion detection mechanisms.  

Description:  
Next, the attacker tries to execute malware on the target syatem. This scenario was simulated through the execution of the European Institute of Computer Antivirus Research (EICAR) test  file. The EICAR file is a harmless test string recognized by antivirus and security monitoring solutions as a malware indicator.  
Command/Test string:   
Set-Content -Path C:\Users\admin\Desktop\eicar.com -Value 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*'   

<img width="1000" height="800" alt="sc 6 1" src="https://github.com/user-attachments/assets/e2d052cf-e64c-4b8b-9e02-b7dfa2e25e69" />

<br>

7- Security Log Clearing:  
System security logs were cleared to simulate anti-forensic behavior and assess log integrity monitoring.  

Description:  
This scenario simulates the clearing of Windows Security Event Logs on the target system.   
The attacker clears security logs to remove evidence of system activity and security events in order to prevent detection.  
Command : wevtutil cl security  

<img width="1000" height="800" alt="sc 7 1 1" src="https://github.com/user-attachments/assets/01620d2c-1bd8-4b45-9a44-054a1ba4e7d9" />

<br>
 



- A complete attack chain was tried to built.
