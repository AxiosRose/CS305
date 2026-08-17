# CS305
# CS 305 Portfolio Reflection – Artemis Financial

## Artemis Financial

Artemis Financial is a financial consulting company that develops individualized financial plans for its customers. Because the company works with sensitive financial information, it wanted to improve the security of its software application. The main issue I was asked to address was identifying security vulnerabilities in the existing application and improving the application so that information could be transmitted and processed more securely.

## Identifying Software Security Vulnerabilities

One area I did well was identifying vulnerabilities and considering how they could affect the confidentiality and integrity of the application. I used vulnerability scanning and reviewed the application's dependencies to determine whether any known security issues were present. I also looked at how information was being transmitted and how secure communication could be added.

Secure coding is important because even a functional application can create serious risks if security is ignored. Vulnerabilities can expose customer information, damage a company's reputation, interrupt business operations, and create financial consequences. Adding software security helps protect both the organization and its customers while increasing trust in the application.

## Challenges During the Vulnerability Assessment

One of the most challenging parts of the vulnerability assessment was working with the dependency-check results and determining which reported vulnerabilities were actually relevant to the application. The reports can contain a large amount of information, so I had to learn how to review the results instead of assuming every warning represented the same level of risk.

This was also one of the most helpful parts of the project because it showed me how automated security tools can assist developers. I learned that the results still require a developer to evaluate the vulnerability and decide what action should be taken.

## Increasing Layers of Security

I increased the application's security by implementing multiple security techniques instead of relying on only one protection. I configured the application to use HTTPS so that communication between the client and server would be encrypted. I also implemented SHA-256 hashing to generate a checksum for data. These changes helped protect information during transmission and provided a method for verifying data integrity.

In future projects, I would continue using vulnerability-scanning tools such as OWASP Dependency-Check along with manual code review and current vulnerability databases. I would evaluate the severity of each vulnerability, how the vulnerable component is being used, and the potential impact on the application before selecting an appropriate mitigation technique.

## Verifying Functionality and Security

After refactoring the application, I tested it to make sure the security improvements did not prevent the application from functioning correctly. I ran the Spring Boot application and verified that the application could be accessed through HTTPS. I also tested the hash functionality to confirm that the application successfully generated the expected SHA-256 checksum.

After making the changes, I ran dependency checks again and reviewed the results for vulnerabilities. This was important because changing code or adding dependencies can sometimes introduce new security problems. Testing both functionality and security helped verify that the refactored application continued to work while maintaining the new security improvements.

## Resources, Tools, and Coding Practices

Some of the most useful resources and tools from this course were Java, Spring Boot, Maven, OWASP Dependency-Check, HTTPS/SSL certificates, and SHA-256 hashing. I also learned the importance of reviewing dependency versions, testing software after making security changes, and using multiple layers of security.

These practices will be useful in future assignments because security should be considered throughout the software development process rather than added only after an application has been completed. I can also apply these techniques when working on larger applications that handle private or sensitive information.

## What I Would Show Future Employers

I would show future employers my Artemis Financial Practices for Secure Software Report because it demonstrates more than my ability to write code. It shows that I can analyze an existing application, identify potential vulnerabilities, implement secure communication, use cryptographic hashing, perform vulnerability testing, and verify that an application remains functional after security improvements.

This project demonstrates my understanding of secure software development and my ability to use security tools as part of the development process. It also shows that I understand why security is an important part of creating reliable software for organizations and their customers.
