# Burp Suite Brute Force Attack

### Hands-on Web Application Security Testing Project

**Tools:** Kali Linux, bWAPP, Burp Suite, Firefox

## Project Overview

Demonstrated brute force vulnerabilities in the deliberately vulnerable bWAPP web application by testing its authentication mechanism across Low, Medium and High security levels.

## Activities Performed

- Configured Firefox to route HTTP traffic through Burp Suite Proxy.
- Intercepted login requests and identified the password parameter.
- Used Burp Suite Intruder to automate password testing with a wordlist.
- Analysed HTTP response codes to identify successful authentication.
- Compared the application's behaviour across all three security levels.

## Key Findings

The test successfully identified the password in six attempts across all three security levels.

The application did not provide effective rate limiting, account lockout or CAPTCHA protections.

## Security Recommendations

Recommended protections include rate limiting, account lockout, CAPTCHA, multi-factor authentication and security logging.

## Environment

Kali Linux, bWAPP (bee-box virtual machine), Burp Suite and Firefox.

All testing was conducted in a controlled educational lab environment.

## Project Report

[View Full Project Report](Burp_Suite_Brute_Force_Project_Report.pdf)
