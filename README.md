# OWASP Mutillidae II — SQL Injection Lab

## 1. Overview

This project documents a practical SQL injection investigation conducted against OWASP Mutillidae II in an isolated, intentionally vulnerable lab environment.

The objective was to investigate unexpected application behaviour, identify potential SQL injection vulnerabilities, and understand the role of automated testing tools.

## 2. Lab Environment

- Target: OWASP Mutillidae II
- Environment: OWASP Broken Web Applications (BWA)
- Vulnerability investigated: SQL Injection
- Testing tool: SQLmap
- Scope: Authorized local lab environment

## 3. Initial Manual Testing

I started by inspecting the application's login page and testing an input with the following SQL injection payload:

' OR 1=1; --

The application returned an "Exception occurred" message.

This unexpected response was treated as an indication requiring further investigation, rather than conclusive proof of SQL injection.

## 4. Automated Vulnerability Assessment

I used SQLmap to investigate the application.

SQLmap identified three injection points and reported their associated vulnerability types and payloads. I personally tried each of the payloads
myself and I was able to bypass authentication using only the first reported injection point. The second and third injection points returned the messages "Exception occurred" and "Account does not exist", respectively.

It also successfully retrieved database information during the assessment. 

See the evidence in the screenshots below.

## 5. Evidence

### Application login page

![Mutillidae login page](screenshots/mutillidae-login.png)

### SQLmap results

![SQLmap results](screenshots/sqlmap-results.png)

## 6. Technical Observations

- Unexpected application errors can provide useful clues during security testing.
- SQLmap can automate the detection and exploitation of SQL injection vulnerabilities.
- Automated findings should be understood and independently investigated.
- Manual testing and automated testing complement each other.

## 7. Remediation

Developers should use parameterized queries (prepared statements) rather than constructing SQL queries by concatenating untrusted user input.

Additional defensive measures include:

- Input validation.
- Least-privilege database accounts.
- Proper error handling.
- Avoiding disclosure of database errors to users.

## 8. Learning Outcomes

This exercise provided practical experience with:

- Initial manual SQL injection testing.
- Interpreting unexpected application behaviour.
- Using SQLmap to investigate injection points.
- Understanding the importance of verifying automated findings.

## 9. Disclaimer

This exercise was performed exclusively in an intentionally vulnerable, isolated lab environment for educational purposes.
