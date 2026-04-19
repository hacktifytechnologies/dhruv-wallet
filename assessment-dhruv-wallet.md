# Assessment — Dhruv Wallet: SQL Injection Authentication Bypass

---

## Question 1 — MCQ

**What directory enumeration finding gives the attacker an initial username?**

- A) A leaked API response containing all usernames
- B) A log file at `/logs/auth.log`
- C) **An exposed `/backup` directory containing a database file** ✅
- D) A JavaScript file that hardcodes user IDs

> **Answer:** C — The `/backup` directory is publicly accessible and contains a database file with usernames including the target `rahul.sharma`.

---

## Question 2 — MCQ

**Which SQL injection payload successfully bypasses authentication for the target user?**

- A) `rahul.sharma' --`
- B) `' OR 1=1 --`
- C) `rahul.sharma'; DROP TABLE users; --`
- D) **`rahul.sharma' OR '1'='1' --`** ✅

> **Answer:** D — This payload closes the string literal after the username and appends a condition that is always true, bypassing the password check entirely.

---

## Question 3 — MCQ

**What OWASP category best describes the exposure of the `/backup` directory?**

- A) A03: Injection
- B) A07: Identification and Authentication Failures
- C) **A05: Security Misconfiguration** ✅
- D) A01: Broken Access Control

> **Answer:** C — A publicly accessible backup directory containing database files is a Security Misconfiguration finding. Backup files should never reside in the web root.

---

## Question 4 — Fill in the Blank

**What publicly accessible directory path contains the leaked database file?**

**Answer:** `/backup`

> The `/backup` directory is not restricted and is discoverable through directory brute-forcing. It contains a database file that, when opened, reveals valid usernames including `rahul.sharma`, which is then targeted for SQL injection.

---

## Question 5 — Fill in the Blank

**What username is targeted with the SQL injection payload to retrieve the private wallet key?**

**Answer:** `rahul.sharma`

> This username is identified from the leaked database file in the `/backup` directory. When combined with the SQL injection payload `rahul.sharma' OR '1'='1' --`, the application authenticates as this user and exposes their private wallet key.

---

*Lab target:* `http://localhost:8096`
