# CS305
# CS 305 Portfolio – Artemis Financial

## Artemis Financial Practices for Secure Software

### Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?

Artemis Financial was the client for this project. The company needed improvements to the security of its existing software application. My task was to refactor the Spring Boot application so that it used secure communication and followed software security testing practices. This included creating a checksum using SHA-256, generating a certificate, configuring the application to use HTTPS, and performing vulnerability and functional testing after the changes were made.

### What did you do well when you found your client's software security vulnerabilities? Why is it important to code securely? What value does software security add to a company's overall well-being?

One thing I did well was use more than one method to evaluate the security of the application. I reviewed the code and configuration manually while also using OWASP Dependency-Check to identify known vulnerabilities in third-party components. The dependency scan reviewed 49 dependencies and identified 13 vulnerable dependencies with 213 reported vulnerabilities. Most of these findings were associated with older dependencies that were already included in the starter project.

I also made sure not to claim that the application was completely free of vulnerabilities. Instead, I identified the remaining risks and explained how they could be addressed. Secure coding is important because applications can expose customer information or create other risks if security is not considered throughout development. For a company such as Artemis Financial, secure software helps protect information, reduce the risk of a security breach, and maintain customer trust.

### Which part of the vulnerability assessment was challenging or helpful to you?

One of the more challenging parts of the vulnerability assessment was reviewing the OWASP Dependency-Check results. The report contained many vulnerability findings, and I had to understand that an automated scan does not automatically mean every finding was caused by the code I wrote. The scan showed vulnerabilities in older Spring Boot, Spring Framework, Apache Tomcat, SnakeYAML, Jackson, and other components that were already part of the starter application.

This part of the project was also helpful because it taught me how automated security tools can be used along with manual review. Instead of ignoring the findings, I learned to evaluate them, determine which components were affected, and consider how they should be prioritized and corrected.

### How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

I increased the application's security by adding several different layers. I used SHA-256 to generate a checksum that could be used to verify data integrity. I generated a self-signed certificate with a 2,048-bit RSA key pair and configured the Spring Boot application to communicate over HTTPS using port 8443. HTTPS provides protection for information while it is being transmitted between the client and server.

I also used OWASP Dependency-Check to identify known vulnerabilities in third-party dependencies. These security controls address different areas of application security instead of depending on one security method.

In the future, I would continue using automated vulnerability-scanning tools such as OWASP Dependency-Check along with manual code review and functional testing. I would look at the severity of vulnerabilities, whether the affected component is actually being used, and the potential effect on the application. I would prioritize critical and known-exploited vulnerabilities first, update affected dependencies, review release notes for compatibility issues, rebuild the application, and perform security testing again.

For a production application, I would also use a certificate issued by a trusted certificate authority instead of a self-signed certificate. Passwords and private keys should be stored in a secure secrets-management system rather than directly in configuration files.

### How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

After refactoring the application, I performed both functional and security testing. I confirmed that Eclipse showed no remaining project errors and that the Spring Boot application started successfully without exceptions. I verified that Tomcat started using HTTPS on port 8443 and tested the `/hash` endpoint in the browser.

The webpage correctly displayed my test data, identified SHA-256 as the algorithm, and generated the expected 64-character hexadecimal checksum. Refreshing the page produced the same checksum because the input data had not changed. I also verified that the application explicitly used UTF-8 encoding and included exception handling if the SHA-256 algorithm was unavailable.

After completing the changes, I ran OWASP Dependency-Check again. The scan identified vulnerabilities that were still present in older dependencies from the starter project. My SHA-256 implementation used Java's built-in `MessageDigest` and `StandardCharsets` classes, so I did not need to introduce another external cryptography library. This helped me verify that my checksum feature did not add an additional third-party dependency while also showing me that the application's existing dependencies would still need to be updated.

### What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

Several tools and practices from this project will be useful in future software development work. I used Java, Spring Boot, Maven, Java's `MessageDigest` class, SHA-256, Java `keytool`, a PKCS12 keystore, RSA certificates, HTTPS, and OWASP Dependency-Check.

I also learned the importance of using established security algorithms and built-in security libraries instead of attempting to create custom cryptographic methods. Other useful practices included explicitly selecting UTF-8 encoding, handling possible exceptions, reviewing application configuration, checking third-party dependencies, performing manual code reviews, and repeating functional and security testing after making changes.

This project also showed me the importance of using multiple layers of security. A checksum can support data integrity, a certificate helps establish server identity, HTTPS protects information in transit, and dependency scanning helps identify known risks in third-party software.

### Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?

I would show future employers my Artemis Financial Practices for Secure Software Report because it demonstrates both programming and software security skills. The project shows that I can work with an existing Java and Spring Boot application, analyze security concerns, implement a SHA-256 checksum, generate and configure a certificate, enable HTTPS, perform vulnerability scanning, and verify that an application remains functional after security changes.

I could also discuss the supporting code and configuration from the project, including the `ChecksumController.java`, `SslServerApplication.java`, `application.properties`, `pom.xml`, certificate files, and OWASP Dependency-Check report. These materials demonstrate that I understand how security fits into the software development process and that I can identify remaining risks instead of assuming that an application is secure simply because it works.
