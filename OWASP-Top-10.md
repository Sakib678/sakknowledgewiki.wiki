# OWASP Top 10

## The OWASP Top 10 covers the top 10 most critical security risks for web application security.


***
### AO1:2021 Broken Access Control 

Access Control is a security feature that can control which users are allowed to access certain features.  Access Control can be split into 4 types:

Discretionary Access Control: The administrator or resource owner determines who is allowed to access a resource and what actions they are allowed to perform.
Mandatory Access Control: Access is determined by a defined set of rules. Only those with a particular clearance can access certain areas. The rules are enforced by the system.
Role Based Access Control: Users are assigned access levels based on the level of access needed for their job responsibilities. Typically used within an enterprise system. 
Attribute Based Access Control: Access to resources is determined by attributes such as user role, time of day, location and device. 


Broken Access Control is a type of vulnerability where a user is able to access a resource or carry out an action that they shouldn't have access to. 
In CVE-2025-48741, users are able to access log and alert files, even if the user does not have permission to do this, via a specific API endpoint. 

This type of vulnerability can be discovered by manipulating a URL to bypass access controls and gain unauthorised access to privileged data. Improperly secured endpoints can be used to access or modify data using the access level of the endpoint.

Mitigation:
 - Deny access by default unless it is a public resource
 - A user should be given the minimum level of access necessary for a user to perform their function
 - Regularly and comprehensively auditing access controls, analysing possible gaps in security that an attacker could exploit. 

Tools one could use to exploit this:
- Burp Suite
- OWASP ZAP

TryHackMe room: https://tryhackme.com/room/owaspbrokenaccesscontrol

Room Writeup:

Summary:
This is a low risk attack, if access control is set correctly. If an account is breached, but it is an account with limited access, it limits the attacker, unless they are able to escalate privileges. It is essential to ensure that access levels are completely locked down. The impact of this attack is huge as if an attacker is able to escalate privileges vertically, after gaining initial access, it can lead to considerable data exfiltration. 

***
### AO2:2021 Cryptographic Failures

When a cryptographic algorithm or a protocol is not implemented or configured correctly, it can lead to attackers accessing data such as passwords and credit card numbers. Poorly hashed passwords can be targets for brute force or dictionary attacks. Attackers look for areas of weakness in cryptographic systems in order to access sensitive data. 

For example, in 2019, Facebook accidentally revealed over 540 million records as they were cached on unsecured Amazon servers. These records should have been held in a secure private and definitely not a publicly available server.

Mitigation:
- Ensure sensitive data is stored only if it's needed. Simply because if the data isn't there, what are the hackers going to get, besides a big bowl of nothing?
- Encrypt all data in transit
- Ensure that up to date and strong cryptographic algorithms are used. Keys for these algorithms should be managed securely.
- Outdated protocols should not be used. 
- Store password as hashes using strong hashing functions.


***
### AO3:2021 Injection

This type of vulnerability can be exploited when users are entering data that is processed by the application, and the data is not sanitised and validated correctly. Hostile data is used to try to trick the form into outputting additional records, that should not be displayed. Common injections include SQL, NoSQL, LDAP and Object Relational Mapping. 

For example, the Equifax breach in 2017 was a major attack where attackers entered malicious SQL queries and they extracted confidential customer information/

Mitigation:
- Ensure all inputs are sanitised, validated and filtered before using them. 
- Regularly test the application in order to find weaknesses.
- Use the principles of least access and zero trust to restrict users. 


***
### AO4:2021 Insecure Design

This is a vulnerability related to how flaws in development can lead to vulnerabilities that an attacker can exploit. Developers, quality auditors and the security teams should adhere to best design practices so that the vulnerabilities are not released with the product. 

For example, an application may not limit the number of login attempts needed, which would make it vulnerable to a brute force attack. 

Mitigation:
- Using a secure development lifecycle AND SECURE CODING PRACTICES
- Applying the defense in depth principle which establishes multiple layers of security

***
### AO5:2021 Security Misconfiguration

Sort of what the name says, the application might be vulnerable if settings are not configured properly. Perhaps, features shouldn't be installed or enabled or default accounts and their passwords are unchanged. 

For example, a company may onboard a new laptop or server, and it may come with a lot of sample applications. These applications are known to have security vulnerabilities. An attacker could exploit the vulnerabilities and gain access to data that the application can also access. 

Mitigation:
- Ensuring access controls are strong and restrictive
- Centralise configuration management, perhaps using Active Directory
- Regularly audit systems

***
### AO6:2021 Vulnerable and Outdated Components

Again, as the name says, if a component is not up to date or no longer supported, it may mean the application is at a high risk of an attack. A company may not be aware that their applications are not up to date. 

For example, in 2019, a website belonging to the Australian government was hacked due to a vulnerability in a PHP library called SimplePie. This vulnerability was known and an update had been released, however it had not been patched. 

Mitigation:
- Regularly monitoring and checking for security updates for all components, and applying these patches as soon as they are released
- Create and implement a robust process for updating and patching components
- Maintain a software inventory, which includes a comprehensive list of all the components, including their dependencies and versions

***
### AO7:2021 Identification and Authentication Failures
This type of vulnerability occurs when a system fails to correctly verify a user's identity. An attacker can exploit this flaw to access data that they shouldn't be able to access, typically by posing as another user. 

For example, an application could allow (by accident) a brute force attack, allowing an attacker to try every password and pose as an authenticated user. It could also expose a session identifier in the URL, allowing an attacker to hijack the session. 

Mitigation:
- Implement multi-factor authentication to prevent brute force and other attacks. 
- Do not deploy applications with default credentials and definitely do not hard code these
- Ensure passwords are complex
- Limit login attempts
- Use a secure server-side session manager that generates a NEW random session ID. 

***
### AO8:2021 Software and Data Integrity Failures

A modern application is typically built using libraries from official sources and some unknown repositories. If a repository is compromised, it can allow an attacker to introduce malicious files or code into the software cycle, allowing them to run malicious programs on the application server. 

One of the most infamous examples of this type of attack is the SolarWinds supply chain attack. Attackers infiltrated the development process and inserted malicious code into a software update for a trusted tool, which was then distributed to thousands of organisations. This gave the attackers access to critical systems. 

Mitigation:

- Use hash validation to detect tampering
- Monitor and test software to ensure the intended behaviour is occurring to find and remediate any security vulnerabilities. 
- Reduce trust in unverified sources and ensure that strong validation is applied throughout the software delivery cycle. 

***
### AO9:2021 Security Logging and Monitoring Failures

Systems are not logging incidents properly. This is risky as it can be difficult to detect that a breach has occurred, if logging is insufficient. Maybe the logs are only stored locally, and it can be simple for an attacker to change the logs and make it look like nothing happened. Maybe there is no warning message in place when suspicious activity is detected. These are all types of logging and monitoring failures.

For example, in 2013, attackers gained access to Target's network via a third party. Target failed to log failed login attempts properly, and alerts were not set up, allowing attackers to brute force their way into the network. The stores also failed to monitor their logs for suspicious activity. 

Mitigation:
- Ensure that logs are comprehensively logged
- Securely store these log files
- Create and implement a process where logs are regularly reviewed and analysed to detect possible security incidents. 
- Use real time automated monitoring systems to detect security incidents.


***
### A10:2021 Server Side Request Forgery

A Server Side Request Forgery attack occurs when an attacker tricks the server into making requests on behalf of the attacker. These requests are made from the server, which is more dangerous than a client-side request as a server can have a lot more privileges and a higher access level. This can lead to an attacker exploiting or gaining access to an internal system, extracting sensitive data or conducting further attacks. 

For example, in 2020, a vulnerability in GitHub's repository mirroring feature allowed attackers to send internal requests. 

Mitigation/Prevention Strategies:

- Validate and sanitise all input from a user
- Segment the network and ensure web servers cannot directly access other internal services, unless it is through secured and checked channels. 
- Comprehensively log all server side requests 
- Apply the principle of least privilege 

***
### Summary:

In