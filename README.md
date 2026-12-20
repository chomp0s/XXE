# 🔴 XXE (XML External Entity) in File Upload (`/file-upload`)

In-Band XXE vulnerability in OWASP Juice Shop allowing arbitrary local file disclosure (`/etc/passwd`) via XML payload sent with `Content-Type: application/pdf`.

## 🎯 Vulnerability Details

* **Target Application:** OWASP Juice Shop
* **Vulnerable Endpoint:** `POST /file-upload`
* **Vulnerability Type:** XML External Entity (XXE) / Local File Disclosure
* **Severity:** 🔴 High
* **CWE:** [CWE-611]
* **OWASP Top 10:** A05:2025 – Injection / A02:2025 – Security Misconfiguration

## 📝 Description

The `/file-upload` endpoint is marked as deprecated (`410 Gone`), yet it still parses uploaded files as XML with DTD/external entity resolution enabled. A regular PDF (`filename="1.pdf"`, `%PDF-1.7`) returns `204 No Content`, while an XML payload disguised with `Content-Type: application/pdf` triggers entity expansion and leaks `/etc/passwd` inside the HTML `<title>` error message.
