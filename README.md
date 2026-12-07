<div align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-Backend-111827?style=for-the-badge&logo=flask" alt="Flask">
  <img src="https://img.shields.io/badge/AI-OpenRouter%20LLM-0EA5E9?style=for-the-badge" alt="OpenRouter AI">
  <img src="https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/MITRE%20ATT%26CK-Mapped-10B981?style=for-the-badge" alt="MITRE ATT&CK">
  <h1>🛡️ PhishSim.ai</h1>
  <p><strong>AI-Powered Phishing Simulation, Attack Surface Reconnaissance &amp; Human Risk Analytics Platform</strong></p>
</div>

---

> **⚠️ AUTHORIZED USE ONLY:** PhishSim.ai is built exclusively for **authorized security awareness training, defensive research, and educational testing**. Written organizational consent is required before targeting any domain or workforce inbox.

---

## 🎯 Overview

PhishSim.ai helps security teams measure and strengthen their **human defense layer**. Instead of sending generic, static templates, it combines **dynamic LLM lure generation**, **real-time behavioral telemetry**, **MITRE ATT&CK debriefs**, and **passive OSINT reconnaissance** into a single cohesive platform.

- **Instant Live Sandbox (`/demo-login`):** One-click zero-signup demo pre-loaded with 6 realistic campaigns, 24 employee profiles across 3 departments, and full interactive debriefs.
- **Adaptive Light & Dark UI:** Built with custom CSS design tokens, smooth theme transitions, responsive mobile navigation, and zero bloated frontend frameworks.

---

## 🚀 Core Platform Capabilities

### 1. 3-Step AI Campaign Wizard (`/new-campaign`)
- **6 Realistic Pretext Scenarios:** CEO Fraud, IT Password Reset, HR Policy Update, Urgent Invoice, Shared Document, and Delivery Notice — complete with live webmail preview.
- **Email Format & Intent Control:**
  - *Standard Corporate* (Included)
  - *Escalated Follow-up* & *Mobile Compact Alert* (Pro)
  - **Custom AI Directive (*"Explain to AI what you want"*):** Free-form prompt box with quick-fill presets that directly steers the LLM's tone, sender persona, pretext, and urgency.
- **Target Ingestion + OSINT Email Finder (Beta):**
  - Upload `targets.csv`, paste emails, load saved department groups, or run the **SSRF-protected OSINT Website Scraper** (`/api/osint/discover`) to extract publicly listed corporate emails.
- **4 Delivery Modes (Hybrid Email Engine):**
  - **Preview Only:** Safe in-app sandboxed email viewer (`/campaign-emails/<id>`) with zero outbound traffic.
  - **Local Test (`smtp4dev`):** Zero-egress local SMTP inspection.
  - **Safe Send (`Mailtrap`):** Isolated quarantine inbox testing.
  - **Live Send (Gmail SMTP + Cloud Brevo):** Real inbox delivery (free tier up to 5 recipients; Pro unlimited). Uses **Gmail SMTP (`smtp.gmail.com:587`)** locally and automatically switches to **Brevo HTTP API** in cloud/deployed environments where port 587 may be restricted.

### 2. The Debrief — AI Campaign Report (`/campaign-report/<id>`)
- **MITRE ATT&CK Mapping:** Automatically maps each simulation to its tactic (`TA0001 · Initial Access`), technique (`T1534`, `T1566.002`, `T1598.003`), and psychological lever.
- **Human Risk Score (0–100):** Transparent scoring breakdown factoring clicks, opens, repeat-click liability, and prompt reporting credit.
- **Behavioral Velocity Metrics:** Tracks **Fastest Report**, **Median Time-to-Report**, and **Fastest Click** from real event timestamps.
- **8-Second Attack Replay:** Interactive 5-lane timeline (*Dispatched → Opened → Clicked → Submitted → Reported*) with scrubber and live lane counters.
- **5-Axis AI Lure Risk Profile & Trigger Inspector:** Scores lures on *Urgency, Authority, Believability, Obfuscation, and Personalization*, with toggleable red-flag highlights inside the email body.
- **Persisted Remediation & Exports:** One-click remediation workflow backed by MySQL, anonymised simulation logs, one-page **Executive PDF**, **CSV Event Evidence**, and formatted clipboard summary.

### 3. Executive Dashboard & Campaigns Hub (`/dashboard`, `/campaigns`)
- **Readiness & Department Benchmarks:** Interactive SVG trend charts, sparklines, real-time simulation feed, and department exposure risk bars.
- **Campaigns Hub:** Default Grid & List views, status/date filters, search (`/`), bulk CSV export, single/bulk campaign deletion, and **Side-by-Side Campaign Comparison** (`/api/campaigns/compare`).
- **Executive Print Summary:** Dedicated white corporate `@media print` report layout.

### 4. PhishRecon & Defensive Security Tools (`/exposure-report`, `/briefing`)
- **PhishRecon (`/exposure-report`):** 100-point passive external attack surface audit across 6 checks (*Look-alike Domains, SPF/DMARC Auth, Domain Age/RDAP, TLS Hygiene, Certificate Transparency Subdomains, Public Surface*) with strict SSRF protection.
- **Security Utilities:** Email Threat Analyzer (`/threat-analyzer`), Header Forensics (`/header-analyzer`), URL Decoder (`/url-decoder`), and Password Breach Check (`/password-breach`).
- **Executive Risk Briefing (`/briefing`):** Board-level narrative summary spotlighting reporting culture, trajectory, and repeat-clicker coaching.

### 5. Enterprise Account & Security Controls
- **Developer API Keys (`ps_live_...`)**, **Two-Factor Authentication (TOTP)**, **Email Verification**, and **Role-Based Access Control** (`admin`, `pro`, `company_user`, and isolated read-only `demo` sessions).

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Python 3.11+, Flask, Flask-WTF (CSRF), Werkzeug |
| **Database** | MySQL (Relational schema with lazy-safe migrations) |
| **AI Engine** | OpenRouter API (Dynamic free-tier model discovery + `openai` SDK) |
| **Email Delivery** | Hybrid `smtplib` (Gmail SMTP / Mailtrap / Local) + Brevo HTTP API |
| **Frontend** | Vanilla HTML/CSS/JS, Custom CSS Design System, SVG Charts, Canvas 3D Sphere |
| **PDF & Sanitization** | `fpdf2`, `bleach`, `DOMPurify` |
| **Testing** | `pytest`, Playwright, `axe-core` |

---

## ⚙️ Local Setup

### 1. Clone & Install Dependencies
```bash
git clone https://github.com/Kavy-Sharma/phishsim-ai.git
cd phishsim-ai
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
# source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure Environment Variables
Copy `.env.example` to `.env` and fill in your credentials:
```bash
cp .env.example .env
```

Key settings in `.env`:
```env
APP_BASE_URL=http://127.0.0.1:5050
FLASK_SECRET_KEY=replace-with-a-random-hex-secret

DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your-mysql-password
DB_NAME=phishsim_db
DB_SSL_DISABLED=true

OPENROUTER_API_KEY=your-openrouter-api-key

# Email delivery (Local Gmail SMTP + Cloud Brevo fallback)
EMAIL_MODE=local
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-gmail@gmail.com
SMTP_PASS=your-16-char-gmail-app-password
EMAIL_FROM=your-gmail@gmail.com
BREVO_API_KEY=your-optional-brevo-api-key
```

### 3. Run the Application
```bash
python app.py
```
Open `http://127.0.0.1:5050` in your browser (or jump straight into `http://127.0.0.1:5050/demo-login`).

---

## 📄 CSV Target Upload Format

```csv
name,email,department,title,seniority
Alice Sharma,alice@example.com,Finance,Accounts Manager,Manager
Bob Patel,bob@example.com,IT,System Administrator,Mid
```

---

## 🧪 Running Tests

```bash
# 1. Hermetic unit tests (no database or network required)
pytest tests/test_phishrecon.py tests/test_part_c_ai_report.py

# 2. Full Pytest suite
pytest

# 3. Playwright production smoke matrix (Desktop, Mobile 390px, Light/Dark, Accessibility)
python scratch/playwright_smoke_test.py
```

---

<div align="center">
  <p>Built by <strong>Kavy Sharma</strong> — <em>Securing the human element, one simulation at a time.</em></p>
</div>
