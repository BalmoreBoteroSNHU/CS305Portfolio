# CS305Portfolio
CS 305 Portfolio: Artemis Financial — Secure Software Practices

This repository has my completed Practices for Secure Software Report (CS 305 Project Two Botero.docx) and my updated Spring Boot SSL server project (ssl-server_student/) for Artemis Financial. Together, they show how I find security issues, set up encryption, protect network traffic, and scan dependencies.

Portfolio Reflection & Assessment Q&A

My client was Artemis Financial, a financial company that handles private savings, retirement, investment, and insurance records. They wanted help fixing security gaps in cryptography, API access, client-server traffic, error handling, and third-party libraries. In particular, they needed safer data transfers over HTTPS, checksums to verify data integrity, and proof that code changes did not add new flaws.   

I did well recommending proven encryption (AES-256 for data, SHA-256 for checksums, and 2048-bit RSA for certificates), limiting /hash to GET requests with @GetMapping, and hiding stack traces on errors. Secure coding matters because finance apps are prime targets; good habits cut breach risk, lower repair costs, help meet rules like GLBA or PCI-DSS, and protect customer trust.   

Setting up HTTPS on port 8443, creating the certificate and keystore, and reading the OWASP Dependency-Check report were the most helpful parts because they turned ideas into working code. The hardest part was sorting out the scan results, since the starter project already had 16 vulnerable dependencies (295 total issues) and I had to separate old library flaws from my own changes.   

I added security in layers by turning on HTTPS with a 2048-bit RSA certificate (server.cer and keystore.jks), adding SHA-256 checksums with MessageDigest, and running OWASP Dependency-Check in Maven (pom.xml). Next time, I would pair threat modeling and flow diagrams with automated security scans in CI, dependency rules, and fixes ranked by risk and impact.   

I checked that the app worked and stayed safe by running clean Maven builds (BUILD SUCCESS), clearing IDE errors, starting Spring Boot on port 8443, and testing https://localhost:8443/hash in a browser. After changing the code, I ran OWASP Dependency-Check again and got the same 16 vulnerable dependencies and 295 findings, which showed my edits added no new library flaws, though the starter libraries still need upgrades before production.   

Tools and habits I can reuse include Java MessageDigest (SHA-256), keytool for RSA certificates, Spring Boot SSL settings (server.port=8443 and PKCS12), @GetMapping, safe error handling, NVD lookups, and the OWASP Dependency-Check Maven plugin.   

For future employers, I can share CS 305 Project Two Botero.docx—which covers my cipher choices, HTTPS setup, test results, and compliance notes—and the ssl-server_student/ folder with SslServerApplication.java, application.properties, pom.xml, and dependency-check-report.html, along with a quick walkthrough of before-and-after scan results.  
