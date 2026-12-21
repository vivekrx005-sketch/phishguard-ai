# 🛡️ PhishGuard AI — Quishing-to-Incident Shield

**Live prototype:** https://phishguard-ai-vivek.vercel.app

AI-powered scam checker for India — paste a suspicious SMS/WhatsApp/email, scan a QR code, or check a caller number and get an instant 0–100 risk score with clear reasons in English, Hindi and Kannada.

Built for **Incursion 2027** (Firewall Zero FZ-1: Quishing-to-Incident) by **Team Powerhouse** — Bharath V, Vivek R, Shishant, Sanjay K — Presidency University, Bangalore.

## Features (live now)
- **Message Checker** — phishing/KYC/OTP/prize scam detection with risk gauge
- **QR Scan** — camera-first scanner, decodes without opening destination, flags UPI receive-money/PIN traps
- **Call/Number Checker** — impersonation, digital-arrest and OTP fraud patterns + block/report guidance
- **Inbox/Spam Sorter** — bulk-sort messages into scam vs safe
- Light/dark themes, browser-only (no data stored, never asks OTP)
- Aligned with Digital India, Cyber Surakshit Bharat, CERT-In, I4C — student prototype, not an official government website. Report fraud: **1930**

## Tech
HTML/CSS/JavaScript (client-side weighted rule engine, 12+ signals) · Vercel deployment
Planned: Python FastAPI + scikit-learn ML classifier (UCI Phishing Websites dataset), login-anomaly correlation, WhatsApp bot, precision/recall evaluation.

## Run locally
Open `index.html` in any browser. No build step.
