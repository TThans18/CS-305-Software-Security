# CS-305 Software Security

## Artifact
This repository holds my Practices for Secure Software Report for Artemis Financial from CS 305 Project Two.

## Reflection

**Client and requirements**
My client was Artemis Financial, a consulting company that makes personal financial plans for its customers, covering savings, retirement, investments and insurance. Artemis has a public web application and wanted help protecting its clients' data and financial information. The company asked for a checksum to be added as a file verification step, so data sent through the app could be checked for changes, and it wanted the app to communicate securely over HTTPS.

**What I did well and why secure coding matters**
I think I did a good job of picking a hash algorithm that fit what Artemis actually needed. I went with SHA-256 because MD5 and SHA-1 have known collision problems, and I backed that choice up with sources from NIST instead of just guessing. Coding securely matters because one weak spot can expose people's savings and retirement information. Good security protects a financial company's biggest asset, which is its clients' trust, and preventing a breach costs a lot less than cleaning one up.

**Challenging or helpful parts**
Getting the tools to work on my own computer was the hardest part. Windows couldn't find keytool at first, the browser wouldn't trust my self-signed certificate until I added it to the trusted root store, and the newest dependency-check plugin needed a free NVD API key before it would finish. Working through those problems actually helped me understand how certificates and dependency scanning work, instead of just following steps. The dependency-check report was eye-opening too, since it found 168 known vulnerabilities in libraries that came with the framework.

**Layers of security**
I added security in layers. HTTPS with TLS 1.2 and 1.3 protects data while it moves, the SHA-256 checksum shows whether data was changed, and the code escapes its output, checks for missing data and hides error details from users. I also updated Spring Boot and the dependency-check plugin to newer versions. Going forward, I would use the Vulnerability Assessment Process Flow Diagram from this class as a checklist, along with the OWASP Top 10 and dependency-check scans, to decide where to look and which fixes to make first.

**Making sure it was functional and secure**
I wrote unit tests for the checksum, including one that compares my code against a known SHA-256 value, and all 5 tests passed. I also made the checksum a second time in PowerShell and got the same value my web page showed, then confirmed the browser showed the lock icon at https://localhost:8443/hash. After refactoring, I ran the OWASP dependency-check again and made sure the only vulnerabilities it found were in framework libraries, not in anything I added.

**Resources and practices for the future**
Tools I'll keep using are the Java keytool, OWASP dependency-check with Maven, JUnit and the National Vulnerability Database. A few practices I want to hold onto are using built-in, tested libraries instead of writing my own encryption, never showing stack traces to users, and keeping dependencies up to date.

**What I'd show employers**
I would show employers this report along with my refactored code, because it proves I can find security problems in an existing application and fix them. It covers HTTPS setup, certificate generation, hashing and dependency scanning, which are all skills I'd use in an IT or security role.
