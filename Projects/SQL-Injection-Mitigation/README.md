# SQL Injection Assessment & Mitigation

### Hands-on VAPT Project

**Tools:** Kali Linux, bWAPP, SQLMap, Hashcat

## Project Overview

Performed SQL injection testing against the deliberately vulnerable bWAPP web application in a controlled virtual lab environment.

## Activities Performed

- Tested manual SQL injection payloads, including single-quote and tautology attacks.
- Used SQLMap for database and table enumeration.
- Extracted user records and password hashes.
- Used Hashcat to demonstrate password hash cracking.
- Compared application behaviour across Low, Medium and High security levels.
- Examined mitigation techniques, including parameterized queries and prepared statements.

## Key Findings

SQLMap successfully extracted database information and user credentials across all three security levels. Hashcat successfully cracked a SHA1 password hash using a wordlist.

## Environment

Kali Linux, bWAPP (bee-box virtual machine), MySQL and Oracle VirtualBox.

All testing was conducted in a controlled educational lab environment.

## Project Report

[View Full SQL Injection Project Report](SQL-Injection-Project-Report.pdf)
