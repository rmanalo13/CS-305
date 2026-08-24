# CS-305
Artemis Financial - Secure Software Practices

Project Overview

Who was the client and what issue did they want addressed?

Artemis Financial is a consulting company that develops individualized financial plans for its customers, including savings, retirement, investments, and insurance. As part of an initiative to modernize its operations, the company needed to secure its public web interface. The primary issue was that the existing web application lacked secure communication mechanisms and data integrity checks. Artemis Financial required a data verification step (a checksum) and a secure transport protocol to protect sensitive client financial information from interception or tampering.

Security Assessment and Business Value

What did you do well when finding vulnerabilities, and what value does software security add?

During the vulnerability assessment, I successfully identified that the application transmitted data in plaintext and lacked a mechanism to verify if files were modified during transfer. I excelled at mapping these technical vulnerabilities to actionable mitigation strategies (cryptographic hashing and SSL certificates). Coding securely is vital because it protects against data breaches and unauthorized access. For a company like Artemis Financial, robust software security adds immense value by ensuring regulatory compliance, protecting the company from financial liability, and maintaining client trust. Ultimately, it fulfills the organizational mandate that "Security is everyone’s responsibility."

Challenges and Learnings

Which part of the vulnerability assessment was challenging or helpful?

Running and interpreting the static application security testing (SAST) reports using the OWASP Dependency-Check tool was both challenging and incredibly helpful. Navigating legacy framework vulnerabilities and configuring the Maven plugin to bypass unauthorized secondary analyzers (like the Sonatype OSS Index) provided a highly realistic look at how developers manage technical debt. Learning to differentiate between vulnerabilities introduced by new code versus legacy framework issues was a valuable takeaway.

Mitigation Strategies

How did you increase layers of security, and what would you use in the future?

I implemented a defense-in-depth approach by adding two distinct layers of security:

Data Integrity: I deployed a RESTful HashController utilizing the SHA-256 cryptographic hash function (java.security.MessageDigest) to generate a checksum for data verification.

Data in Transit: I generated a self-signed RSA-2048 certificate using the Java Keytool and refactored the Spring Boot application.properties to enforce the HTTPS protocol over port 8443.

In the future, I will continue to use SAST tools, dynamic application security testing (DAST), and the OWASP Top 10 framework to continuously assess vulnerabilities and select appropriate cryptographic mitigation techniques.

Testing and Verification

How did you make certain the code was functional and secure?

To ensure functionality, I performed manual code reviews and functional testing by running the embedded Tomcat server and verifying that the REST endpoints successfully generated and displayed the SHA-256 hash over an HTTPS connection. To ensure security and confirm no new vulnerabilities were introduced after refactoring, I executed a secondary static analysis scan using the dependency-check-maven plugin. Because the refactored code relied exclusively on standard Java cryptography libraries, the scan verified that zero new dependencies (and therefore zero new vulnerabilities) were added to the environment.

Tools and Practices

What resources, tools, or coding practices did you use that might be helpful in future assignments?


Java Keytool: For generating and managing cryptographic keys and certificates.

OWASP Dependency-Check: For automating the identification of known vulnerabilities (CVEs) within project dependencies.

Spring Boot Configuration: For modifying embedded server properties to enforce SSL/TLS.

Secure Coding Practices: Utilizing established, industry-standard cryptographic libraries (SHA-256, RSA) rather than attempting to write custom encryption algorithms.

Portfolio Value

What might you show future employers from this assignment?

This project serves as a strong artifact for future employers to demonstrate my practical understanding of secure software development. Specifically, I would showcase the HashController.java file and the application.properties configuration to prove I can implement data integrity (hashing) and secure transport (HTTPS) in a Spring Boot environment. Additionally, providing the vulnerability assessment report and the generated OWASP dependency-check output demonstrates my ability to utilize standard SAST tools to audit and secure an existing codebase.
