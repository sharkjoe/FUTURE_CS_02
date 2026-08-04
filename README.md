# 🔒 FUTURE_CS_02 — Phishing Email Detection & Awareness



## 📋 Internship Details

| Property | Details |
|----------|---------|
| **Organization** | Future Interns |
| **Intern** | Sharkjoe Andson Mwalukasa |
| **CIN ID** | FIT/JUL26/CS9735 |
| **Task** | 02 — Phishing Email Detection & Awareness |
| **Date** | August 2026 |
| **Classification** | CONFIDENTIAL |

---

## 🎯 Overview

This repository contains the deliverables for **Task 2** of the Future Interns Cyber Security Internship program. The task involved conducting a comprehensive **Phishing Email Detection & Awareness** study, including:

- Analysis of **4 email samples** (3 phishing, 1 legitimate control)
- Email header inspection and authentication protocol verification (SPF/DKIM/DMARC)
- URL/IP reputation scanning via **VirusTotal**
- Phishing database verification via **PhishTank**
- Development of a **User Awareness Guide** with the S.T.O.P. method
- Professional reporting with actionable recommendations

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose | Link |
|------|---------|------|
| **MXToolbox** | Email header analysis, SPF/DKIM/DMARC verification | [mxtoolbox.com](https://mxtoolbox.com) |
| **VirusTotal** | URL/IP reputation scanning, multi-engine detection | [virustotal.com](https://www.virustotal.com) |
| **PhishTank** | Community-driven phishing database verification | [phishtank.org](https://phishtank.org) |
| **Browser DevTools** | Link inspection and redirect analysis | Built-in |

---

## 📊 Key Findings Summary

### Email Samples Analyzed

| # | Type | Technique | Target | Confidence |
|---|------|-----------|--------|------------|
| 1 | 🚨 **Phishing** | Authentication Failure (No SPF/DKIM/DMARC) | Generic | 95% |
| 2 | 🚨 **Phishing** | Display Name Spoofing (USAA) | Banking | 98% |
| 3 | 🚨 **Phishing** | Legitimate ESP Abuse (FedEx via SendGrid) | Shipping | 95% |
| 4 | ✅ **Legitimate** | All protocols passing | Banking | 100% |

### Critical Insights

- **Zero authentication** (SPF/DKIM/DMARC) detected on 2 out of 3 phishing samples
- **Display name spoofing** is highly effective — users see "USAA" but email comes from `approject.com`
- **Legitimate ESP abuse** (SendGrid) is an advanced technique where attackers use real infrastructure to bypass detection
- **IP reputation alone is insufficient** — Email 1's IP scored 0/92 on VirusTotal but was still phishing due to auth failures

---

## 📁 Repository Structure

---

## 📧 Email Analysis Breakdown

### Email 1: Authentication Failure
- **From:** `adminKCwSu@schubert-cz.riddler.com`
- **IP:** `77.72.146.10` (Czech Republic)
- **SPF:** ❌ NONE | **DKIM:** ❌ INVALID | **DMARC:** ❌ NONE
- **Verdict:** 🚨 PHISHING — 95% Confidence

![Email 1 Analysis](screenshots/email_1_auth_failure.png)

---

### Email 2: Display Name Spoofing (USAA)
- **From:** `"USAA" <codewizard@approject.com>`
- **Spoof:** Claims "USAA" but domain is `approject.com`
- **Spam Score:** 41+ rules triggered
- **Verdict:** 🚨 PHISHING — 98% Confidence

![Email 2 Analysis](screenshots/email_2_usaa_spoof.png)

---

### Email 3: Legitimate ESP Abuse (FedEx)
- **From:** `shipment@fedex.com`
- **Actual Sender:** `bounces@sendgrid.net` (via SendGrid API)
- **DKIM:** Valid for `sendgrid.net` — **NOT** FedEx
- **Verdict:** 🚨 PHISHING — 95% Confidence

![Email 3 Analysis](screenshots/email_3_fedex_esp.png)

---

### Email 4: Legitimate Control Sample
- **From:** `"CRDB Bank" <noreply@crdbbank.co.tz>`
- **SPF:** ✅ PASS | **DKIM:** ✅ PASS | **DMARC:** ✅ PASS
- **Verdict:** ✅ LEGITIMATE — 100% Confidence

![Email 4 Analysis](screenshots/email_4_legitimate.png)

---

## 🛡️ User Awareness Guide: The S.T.O.P. Method

### S — Scrutinize the Sender
- Hover over the sender's name to reveal the actual email address
- Look for misspellings (e.g., `amaz0n.com`, `paypa1.com`)
- Verify the domain matches the real organization

### T — Test the Links
- Hover over links **BEFORE** clicking
- Check if the URL matches the claimed destination
- Look for HTTPS and valid SSL certificates

### O — Observe the Content
- Be skeptical of urgency and threats
- Look for grammatical errors and spelling mistakes
- Question requests for personal information

### P — Protect Your Data
- Never send passwords, PINs, or TINs via email
- Verify unusual requests through official channels
- When in doubt, **delete the email**

---

## 📊 Analysis Charts

![Phishing Analysis Charts](charts/phishing_analysis_charts.png)

> Comparison of confidence levels vs risk scores across all email samples, plus authentication protocol status.

---


## ⚠️ Disclaimer

This project was conducted for **educational purposes** as part of the Future Interns Cyber Security Internship program. All email samples analyzed were obtained from public phishing datasets or created for training purposes. No real user data was compromised during this assessment.




