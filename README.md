# CS 305 – Software Security

## Artemis Financial Project Reflection

### Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?

Artemis Financial was a financial consulting company that wanted to improve the security of its software application. The company needed to protect sensitive information and ensure that data transmitted through its application was secure. My responsibility was to identify existing security vulnerabilities and implement appropriate security measures.

### What did you do well when you found your client's software security vulnerabilities? Why is it important to code securely? What value does software security add to a company's overall well-being?

I think I did particularly well at using dependency analysis and reviewing potential vulnerabilities within the application. Coding securely is important because vulnerabilities can expose sensitive information, compromise systems, and negatively affect customers. Software security helps protect a company's reputation, maintain customer trust, and reduce financial and operational risks.

### Which part of the vulnerability assessment was challenging or helpful to you?

One of the more challenging parts was interpreting the results of the OWASP Dependency-Check reports and determining how to address the identified vulnerabilities. However, this process helped me understand how third-party dependencies can introduce security risks into an application.

### How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

I increased security by implementing HTTPS, generating an SSL/TLS certificate, and incorporating checksum verification. In the future, I would use dependency analysis, manual code reviews, vulnerability scanning, and established security standards to identify vulnerabilities and determine appropriate mitigation techniques based on their severity and potential impact.

### How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

I tested the refactored application by running it locally and verifying that it could be accessed through HTTPS. I also verified that the browser trusted the certificate after properly configuring it. I used OWASP Dependency-Check to review the application's dependencies after making changes and identify potential security concerns.

### What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

I used Eclipse, Java, Maven, OWASP Dependency-Check, Spring Boot, and Java Keytool throughout this project. I gained experience with certificate generation, dependency analysis, secure communication, and software testing. These tools and practices will be helpful when developing and maintaining secure applications in the future.

### What might you show future employers from this assignment?

I would show future employers my Artemis Financial security report and examples of the refactored application. These demonstrate my ability to identify security vulnerabilities, implement HTTPS, configure certificates, troubleshoot security-related issues, and apply secure software development practices.
