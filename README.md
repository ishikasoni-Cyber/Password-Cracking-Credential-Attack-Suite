# Password-Cracking-Credential-Attack-Suite
To analyze and test password security using ethical hacking techniques such as dictionary and brute-force attacks in a controlled environment.

•	Aim : 
To analyze and test password security using ethical hacking techniques such as dictionary and brute-force attacks in a controlled environment.

•	Introduction :
Passwords are the primary method of authentication in most systems. Weak passwords can lead to unauthorized access and data breaches. This project focuses on understanding password vulnerabilities using tools available in Kali Linux. It demonstrates how attackers use dictionary and brute-force techniques and how password strength can be evaluated.

•	Project Overview :
This project focuses on analyzing password security using Kali Linux tools. It includes dictionary generation, hash identification, password cracking, brute-force attack simulation, and password strength analysis. The project demonstrates how weak passwords can be exploited and how strong password policies can improve security.

•	Requirement :
Operating System : Kali Linux
Tools :  
	Crunch
	Hashid
	John the Ripper
	Hydra
	Cracklib

•	Steps :

Step 1: Dictionary Generation
Wordlist was generated using Crunch tool.

Step 2: Hash Generation
A SHA-256 hash was created for testing purposes. 

Step 3: Hash Identification
The hash type was identified using Hashid. 

Step 4: Password Cracking
Password was cracked using John the Ripper. 

Step 5: Brute-force Attack
Before start Brute Force Attack we have to activate SSH.

Initially, the brute-force attack failed due to connection issues caused by a large wordlist and multiple login attempts. After optimizing the wordlist and reducing attack speed, the attack was successfully executed.

Hydra was used to simulate login attack.

Step 6: Password Strength Analysis
Cracklib was used to evaluate password strength.

•	Results
The password “admin123” was successfully cracked using dictionary attack. Hydra successfully simulated a brute-force attack. Weak passwords were easily identified, while strong passwords showed better resistance.

•	Conclusion :
This project successfully demonstrated the importance of password security through practical implementation using Kali Linux tools. Various techniques such as dictionary attacks, brute-force simulations, and password strength analysis were performed to evaluate the robustness of user credentials. The results clearly showed that weak passwords, especially those based on common dictionary words, are highly vulnerable and can be cracked within a short time.
The use of tools like Crunch, John the Ripper, Hydra, and Cracklib provided a comprehensive understanding of both offensive and defensive aspects of password security. This project highlights the need for strong password policies, including the use of complex, unpredictable passwords and regular security assessments.
Overall, the project emphasizes that proper password management and awareness are essential to protect systems from unauthorized access and potential cyber threats.

•	Learning Outcomes :
• Gained practical knowledge of password security and authentication mechanisms. 
• Understood how passwords are stored using hashing techniques such as SHA-256. 
• Learned how to generate custom password dictionaries using Crunch. 
• Acquired hands-on experience in performing dictionary and brute-force attacks using tools like John the Ripper and Hydra. 
• Learned how to identify different hash types using Hashid. 
• Understood the importance of password strength and how to evaluate it using Cracklib. 
• Analyzed how weak passwords can be easily compromised and the risks associated with them. 
• Developed awareness of ethical hacking practices in a controlled and legal environment. 
• Gained knowledge of both offensive (attack) and defensive (security) approaches in cybersecurity.



