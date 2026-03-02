# Artemis Financial – Secure Software Project

## Project Overview

This project focused on improving the security of Artemis Financial's web application. Artemis Financial is a consulting company that develops individualized financial plans for its clients. Because the company handles sensitive financial and personal data, strengthening software security was a priority.

The goal of this project was to identify vulnerabilities, implement secure communication mechanisms, and ensure the application met modern security standards. I was responsible for refactoring the existing application and documenting the security improvements.

---

## Client Summary

Artemis Financial needed to modernize its public web application and improve secure communications. The company specifically wanted:

- A file verification step to ensure data integrity
- Encrypted communication between client and server
- A review of potential software vulnerabilities

To address these requirements, I:

- Implemented a SHA-256 checksum verification endpoint
- Generated and configured a self-signed SSL certificate
- Enabled HTTPS communication
- Conducted static analysis using OWASP Dependency-Check

---

## What I Did Well

One area I performed well in was systematically identifying and layering security controls rather than applying a single fix. Instead of only enabling HTTPS, I also implemented hashing, certificate validation, and dependency scanning.

Coding securely is critical, especially in financial applications. Weak security can result in:

- Data breaches
- Financial loss
- Reputational damage
- Legal consequences

Strong software security protects users, builds trust, and supports long-term business stability.

---

## Challenges and Key Takeaways

The most challenging part of this project was interpreting the results from the vulnerability assessment tool. Reviewing CVE reports required careful analysis to determine:

- Whether the vulnerability applied to my project
- Whether it was a real risk or a false positive
- Whether mitigation was required

This process helped me understand that application security is not only about writing code. It also involves evaluating third-party dependencies and understanding the broader ecosystem.

---

## How I Increased Layers of Security

I strengthened the application by applying a layered security approach:

- Implemented SHA-256 hashing to verify data integrity
- Enabled HTTPS encryption for secure data transmission
- Generated a 2048-bit RSA key pair using Java Keytool
- Configured SSL properties within Spring Boot
- Ran static vulnerability analysis using OWASP Dependency-Check
- Performed manual functional and logic testing

In future projects, I would continue using static analysis tools, secure coding standards, and regular dependency reviews to assess risk and select mitigation strategies.

---

## Ensuring Functionality and Security

After refactoring the application, I verified that it remained both functional and secure by:

- Testing the checksum endpoint to confirm correct SHA-256 output
- Accessing the application through `https://localhost:8443/hash`
- Running dependency-check again to confirm no new vulnerabilities were introduced
- Reviewing the code manually for syntactical and logical errors

The application compiled and executed successfully without runtime errors.

---

## Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Java | Primary programming language |
| Spring Boot | Application framework |
| Maven | Build and dependency management |
| Java Keytool | SSL certificate generation |
| OWASP Dependency-Check | Static vulnerability analysis |
| SHA-256 Cryptographic Hashing | Data integrity verification |
| HTTPS / SSL Configuration | Secure communications |

These tools strengthened both my technical implementation skills and my understanding of secure development practices.

---

## Portfolio Value

This project demonstrates my ability to:

- Refactor existing code to meet security requirements
- Implement modern cryptographic techniques
- Configure secure communications using HTTPS
- Conduct static vulnerability assessments
- Document and communicate security improvements clearly

If asked to showcase my skills, I would highlight:

- The checksum implementation
- The HTTPS configuration
- The vulnerability assessment process
- The documented security improvements

This project reflects my ability to approach software development with a security-first mindset.