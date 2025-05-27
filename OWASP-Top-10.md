# OWASP Top 10

## The OWASP Top 10 covers the top 10 most critical security risks for web application security.


***
### AO1:2021 Broken Access Control 

Broken Access Control is a type of vulnerability where a user is able to access a resource or carry out an action that they shouldn't have access to. 
In CVE-2025-48741, users are able to access log and alert files, even if the user does not have permission to do this, via a specific API endpoint. 

This type of vulnerability can be discovered by manipulating a URL to bypass access controls and gain unauthorised access to privileged data. Improperly secured endpoints can be used to access or modify data using the access level of the endpoint.

Mitigation:
 - Deny access by default unless it is a public resource
 - A user should be given the minimum level of access necessary for a user to perform      their function
 - Regularly and comprehensively auditing access controls, analysing possible gaps in security that an attacker could exploit. 

Tools one could use to exploit this:
- Burp Suite
- OWASP ZAP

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

***
### AO8:2021 Software and Data Integrity Failures


### ***
### AO9:2021 Security Logging and Monitoring Failures


### ***
### A10:2021 Server Side Request Forgery


***
