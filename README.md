# 📧 AI Email Analyzer → Google Sheets (n8n)

An automated **n8n workflow** that runs every hour, reads new Gmail emails, extracts useful information, and stores it in **Google Sheets** — fully free & production-ready.

---

## 🚀 What This Workflow Does

- ⏱ Runs automatically **every hour**
- 📩 Reads **new Gmail emails only**
- 🧠 Extracts the following details:
  - Company / Sender name
  - Purpose of the email
  - Contact number (if available)
  - Email date & time
- 📊 Appends the extracted data into **Google Sheets**
- ❌ Avoids duplicate entries
- 💸 Works on **free tier** (AI optional)

---

## 🧩 Workflow Overview

```text
Gmail Trigger (Hourly)
   ↓
Edit Fields (Data Cleaning & Extraction)
   ↓
Google Sheets (Append Row)
