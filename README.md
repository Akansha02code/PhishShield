PhishShield AI — Vernacular Phishing Detection
License: ISC Node.js Framework: Express AI Engine: Groq Llama 3.3 DB: Supabase Extension: Chrome MV3

An AI-powered, multilingual cybersecurity platform that detects phishing scams targeting Indian citizens — in real-time, across text, audio, and URLs.

Built for a Hackathon by a team of 4 | Production Ready 🚀

📖 Table of Contents
Overview
Live Demo
Key Features
How It Works
Tech Stack
Project Structure
Installation & Setup
Browser Extension Setup
API Reference
Supported Languages
Risk Level System
Security & Privacy
Project Status
Team
License
🌐 Overview
India loses ₹1.25 lakh crore annually to cyber fraud. Over 92% of Indians receive phishing attempts monthly — delivered through WhatsApp, SMS, and phone calls — increasingly in regional languages that traditional antivirus tools cannot understand.

PhishShield AI is built to close this gap. It combines:

A 3-layer detection engine (hard-coded rules → keyword patterns → Groq Llama 3.3 LLM)
Support for 9+ Indian languages (Hindi, Marathi, Tamil, Bengali, Telugu, Punjabi, Gujarati, Malayalam, English)
A Chrome Extension for real-time browser protection
A full web dashboard with scan history, charts, and downloadable PDF reports
🎯 Live Demo
npm install && npm start
# → Open http://localhost:3000
✨ Key Features
🔍 3-Layer Threat Detection Engine
Layer	Method	Speed	Coverage
1 — Hard Pre-check	Exact phrase matching (OTP, PIN, bank details)	Instant	High-confidence threats
2 — Pattern Pre-check	Keyword / scam-pattern matching (KYC, click links, loan offers)	Instant	Suspicious patterns
3 — Groq LLM	Llama 3.3 70B semantic analysis	~500ms	Complex/novel threats
🌍 Multilingual Semantic Analysis
Detects scam intent across 9+ Indian languages:

English, Hindi, Marathi, Tamil, Bengali, Telugu, Punjabi, Gujarati, Malayalam
Language is auto-detected from input — no user selection required
Vernacular-specific threat phrases and OTP/PIN request patterns per language
🎙️ Audio Scam Intelligence
Upload call recordings (.mp3, .wav, .ogg, etc.)
Keyword extraction from filenames and mock transcript analysis
Detects high-risk audio indicators: OTP requests, bank impersonation, loan fraud
🔗 Brand Spoof / URL Intelligence
Detects impersonation of major Indian brands: SBI, HDFC, Amazon, KBC/Sony
Compares link hostnames against official domains
Flags mismatched domains as CRITICAL risk automatically
📊 Real-time Analytics Dashboard
Risk Score: 0–100 probability gauge per scan
Live stats: total scans, threats blocked, suspicious flags, safe scans
Chart.js visualizations: donut charts, bar graphs, trend lines
Activity Feed: timestamped scan history from Supabase cloud DB
Clear History: one-click database reset
🔔 Intelligent Alert System
Toast notifications: slide-in banners for every scan result
Inline alert banners: color-coded (🔴 HIGH_RISK / 🟡 SUSPICIOUS / 🟢 SAFE)
Manipulation tactics meter: Urgency, Authority, Fear, Greed scores
Highlighted phrases: exact flagged text from the scanned message
🛡️ Chrome Browser Extension (Manifest V3)
Popup UI to scan the current webpage URL with one click
Manual text input for SMS/link analysis from the extension
Background content.js that auto-scans all links on every page visited
Visual highlighting of suspicious links (dashed red border + tooltip)
📄 PDF Report Generation
Download professional security reports for any scan
Powered by jspdf — fully client-side, no server required
⚙️ How It Works
User Input (Text / Audio / URL)
        │
        ▼
┌─────────────────────────────┐
│  Layer 1: Hard Pre-Check    │  ← OTP, PIN, CVV, bank details in 9 languages
│  (Instant pattern matching) │
└──────────┬──────────────────┘
           │ No match?
           ▼
┌─────────────────────────────┐
│  Layer 2: Suspicious Check  │  ← KYC, click links, free offers, loan fraud
│  (Keyword pattern matching) │
└──────────┬──────────────────┘
           │ No match?
           ▼
┌─────────────────────────────┐
│  Layer 3: Groq LLM (AI)     │  ← Llama 3.3 70B semantic understanding
│  (Deep NLP analysis)        │
└──────────┬──────────────────┘
           │
           ▼
┌─────────────────────────────┐
│  URL Intelligence Overlay   │  ← Brand spoof check on any URLs in message
└──────────┬──────────────────┘
           │
           ▼
   Result: SAFE / SUSPICIOUS / HIGH_RISK
   (Risk Score 0–100, Reasons, Highlighted Phrases)
           │
           ▼
   Saved to Supabase → Dashboard Updated
🚀 Tech Stack
Layer	Technology
Frontend	HTML5, CSS3 (Dark glassmorphism UI), Vanilla JS, Chart.js
Backend	Node.js, Express.js v5, Multer (file uploads)
AI Engine	Groq API → Llama 3.3 70B (NLP / semantic analysis)
Database	Supabase (PostgreSQL, cloud-hosted)
Extension	Chrome Extension Manifest V3
PDF Export	jspdf (client-side)
Fonts	Syne (headings), DM Sans (body) via Google Fonts
OCR (planned)	Tesseract.js + trained data for Bengali, Hindi, Marathi, Tamil, Telugu
📂 Project Structure
PhishShield/
│
├── backend/
│   └── server.js           # Express server, all API routes, AI logic
│
├── extension/
│   ├── manifest.json       # Chrome MV3 manifest
│   ├── popup.html          # Extension popup UI
│   ├── popup.js            # Popup logic (scan current tab / manual text)
│   ├── content.js          # Background link scanner (injected on all pages)
│   └── icons/              # Extension icons (16px, 48px, 128px)
│
├── public/
│   ├── index.html          # Main web dashboard (SPA with sidebar navigation)
│   ├── about.html          # About page (team, tech stack, mission)
│   └── auth.html           # Authentication page (archived, not active)
│
├── *.traineddata           # Tesseract OCR language models (ben, eng, hin, mar, tam, tel)
│
├── .env                    # Environment variables (API keys — NOT committed)
├── .gitignore
├── package.json
├── phishshield.db          # Local SQLite DB (legacy, Supabase is primary)
└── README.md
🛠️ Installation & Setup
Prerequisites
Node.js v18 or higher
A Groq Cloud account and API key
A Supabase project with a scans table
Supabase Table Schema
Create a table named scans in your Supabase project:

create table scans (
  id bigserial primary key,
  type text,           -- 'TEXT' or 'AUDIO'
  content text,        -- First 500 chars of scanned content
  risk_level text,     -- 'HIGH_RISK', 'SUSPICIOUS', 'SAFE'
  risk_score integer,  -- 0-100
  language text,       -- Detected language
  summary text,        -- One-line summary
  tactics text,        -- JSON string of manipulation tactics
  timestamp timestamptz default now()
);
1. Clone the Repository
git clone https://github.com/yourusername/phishshield.git
cd phishshield
2. Install Dependencies
npm install
3. Configure Environment Variables
Create a .env file in the root directory:

PORT=3000
GROK_API_KEY=your_groq_api_key_here
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_anon_key
⚠️ Never commit your .env file. It is already in .gitignore.

4. Start the Server
# Production
npm start

# Development (with auto-reload via nodemon)
npm run dev
Open: http://localhost:3000

🔌 Browser Extension Setup
Open Google Chrome and go to chrome://extensions/
Enable Developer Mode (toggle in the top-right corner)
Click "Load unpacked"
Select the extension/ folder from this project
Pin the PhishShield icon to your toolbar
Note: The extension connects to http://localhost:3000 — the backend server must be running for extension scans to work.

📡 API Reference
Base URL
http://localhost:3000
GET /api/health
Health check — returns server uptime, API key status, and timestamp.

Response:

{
  "status": "ok",
  "uptime": 123.45,
  "port": 3000,
  "apiKeyConfigured": true,
  "timestamp": "2026-06-13T10:00:00.000Z"
}
POST /api/analyze/text
Analyze a text message, SMS, or URL for phishing.

Request Body:

{
  "text": "Your SBI account has been blocked. Share your OTP immediately.",
  "language": "auto-detect"
}
Response:

{
  "success": true,
  "result": {
    "riskLevel": "HIGH_RISK",
    "riskScore": 95,
    "language": "English",
    "threats": 1,
    "links": 0,
    "tactics": 1,
    "reasons": ["Requesting sensitive information: 'otp'", "Sharing this is NEVER safe"],
    "highlighted_phrases": ["Share your OTP"],
    "summary": "Message requests OTP — this is a phishing attempt",
    "recommendation": "🚨 DO NOT share any information. Block and report immediately."
  }
}
POST /api/analyze/audio
Upload an audio file for scam analysis.

Request: multipart/form-data with field files[]

Response:

{
  "success": true,
  "result": {
    "overallRiskLevel": "HIGH_RISK",
    "overallRiskScore": 92,
    "summary": "Audio analyzed - high_risk detected",
    "files": [...],
    "manipulationTactics": { "Urgency": 90, "Authority": 85 },
    "recommendation": "BLOCK & REPORT"
  }
}
GET /api/history
Fetch the last 50 scan records from Supabase.

POST /api/history/clear
Delete all scan history records from the database.

🌐 Supported Languages
Language	Script	OTP Phrase Detection	Keyword Detection
English	Latin	✅	✅
Hindi	Devanagari	✅	✅
Marathi	Devanagari	✅	✅
Tamil	Tamil	✅	✅
Bengali	Bengali	✅	✅
Telugu	Telugu	✅	✅
Punjabi	Gurmukhi	✅	✅
Gujarati	Gujarati	✅	✅
Malayalam	Malayalam	✅	✅
🎯 Risk Level System
Level	Score Range	Meaning	Action
🔴 HIGH_RISK	70–100	OTP/PIN/bank request, impersonation, arrest threat	Block & report immediately
🟡 SUSPICIOUS	35–69	Urgency, unverified links, vague offers	Verify through official channels
🟢 SAFE	0–34	Normal conversation, no demands	No action needed
🔒 Security & Privacy
No PII Retention: PhishShield analyzes message intent, not personal identity. Only the first 500 characters of a message are stored.
Transparency: Every scan generates a detailed report explaining why a message was flagged, with exact highlighted phrases.
API Key Security: All credentials are stored in .env and never exposed to the client.
Cloud DB: Supabase with Row-Level Security (RLS) support for production hardening.
🏆 Project Status
Feature	Status
Text Phishing Analysis	✅ Stable
Audio Upload Analysis	✅ Stable
Browser Extension (MV3)	✅ Stable
Multilingual Detection (9 languages)	✅ Stable
Supabase Cloud DB Integration	✅ Stable
PDF Report Generation	✅ Stable
Brand Spoof / URL Intelligence	✅ Stable
Real-time Dashboard & Charts	✅ Stable
Vision / OCR Image Scanning	🚧 In Development
Mobile App	🔮 Planned🛡️ PhishShield AI

Multilingual, AI-Powered Phishing Detection for India
PhishShield AI is a cybersecurity platform designed to help users
identify phishing attempts and digital scams across text messages,
audio uploads, and URLs. It combines rule-based checks with AI-powered
semantic analysis to detect suspicious content in 9+ Indian
languages.
Built as a hackathon project by a team of four.

✨ Highlights
- Multilingual detection: Supports English, Hindi, Marathi, Tamil,
  Bengali, Telugu, Punjabi, Gujarati, and Malayalam.
- Three-layer detection engine: Combines exact phrase checks,
  suspicious-pattern matching, and Groq Llama 3.3 analysis.
- Text and URL scanning: Analyzes messages and links for phishing
  indicators, impersonation, and suspicious requests.
- Audio scam analysis: Accepts audio uploads and checks available
  filename/transcript indicators for common scam signals.
- Chrome extension: Scans the current page URL and can highlight
  suspicious links while browsing.
- Analytics dashboard: Displays scan history, risk scores, threat
  statistics, and visual reports.
- PDF reports: Generates downloadable reports for scan results.
🧠 How It Works
PhishShield AI processes submitted content through a layered detection
pipeline:
1. Hard pre-check -- Looks for high-risk requests and phrases
   involving OTPs, PINs, CVVs, and banking details.
2. Pattern pre-check -- Checks for suspicious terms and common scam
   patterns, such as KYC requests, urgent link clicks, and fraudulent
   loan offers.
3. AI semantic analysis -- Uses Groq's Llama 3.3 model to analyze
   content that is not conclusively classified by the earlier checks.
4. URL intelligence -- Checks links for brand impersonation and
   mismatches with known official domains.
5. Risk result -- Returns a classification, risk score,
   explanation, and recommended action.
Detection flow
        Text / Audio / URL
                |
                v
       Hard Phrase Checks
                |
          No clear match
                v
      Suspicious Pattern Checks
                |
          No clear match
                v
       Groq Llama 3.3 Analysis
                |
                v
         URL / Brand Checks
                |
                v
     SAFE / SUSPICIOUS / HIGH_RISK
                |
                v
       Save Scan to Supabase
                |
                v
       Update Analytics Dashboard
🌍 Supported Languages
The detection engine supports:
- English
- Hindi
- Marathi
- Tamil
- Bengali
- Telugu
- Punjabi
- Gujarati
- Malayalam
Language detection is handled automatically; users do not need to select
a language before submitting text.
🚦 Risk Classification
  Risk level                 Score range Meaning          Suggested action
  🔴 HIGH_RISK               70--100 Strong           Do not share
indicators such  information;
as OTP/PIN       block and report
requests,
banking details,
or impersonation 

  🟡                              35--69 Possible         Verify through
SUSPICIOUS                         manipulation,    official
unverified       channels
links, or
suspicious
offers           
🟢 SAFE                      0--34 No significant   Continue with
threat           normal caution
indicators
detected
A SAFE result does not guarantee that content is harmless. Always
verify unexpected requests through official channels.
🧩 Key Features
1. Three-Layer Threat Detection
- Exact phrase matching for high-risk requests.
- Keyword and scam-pattern matching.
- AI-based semantic analysis using Groq Llama 3.3 70B.
2. Multilingual Analysis
- Supports 9+ Indian languages.
- Automatically detects the language of submitted text.
- Includes language-specific threat phrases and OTP/PIN request
  patterns.
3. Audio Scam Analysis
- Accepts common audio formats such as MP3, WAV, and OGG.
- Checks available filename and mock-transcript indicators for
  scam-related signals.
- Identifies indicators such as OTP requests, bank impersonation, and
  loan fraud.
4. URL and Brand Spoof Detection
- Checks URLs for possible brand impersonation.
- Includes checks for brands such as SBI, HDFC, Amazon, and KBC/Sony.
- Flags suspicious hostname and official-domain mismatches.
5. Real-Time Analytics Dashboard
- Displays total scans, threats blocked, suspicious scans, and safe
  scans.
- Shows risk scores and scan history.
- Uses charts to visualize scan activity and risk distribution.
- Stores scan records in Supabase.
6. Chrome Extension
- Scans the active webpage URL with one click.
- Allows users to submit text or links manually.
- Checks links on visited pages and visually highlights suspicious
  ones.
7. PDF Security Reports
- Generates downloadable reports for individual scan results.
- Uses jsPDF for client-side report generation.
🏗️ Tech Stack
  Component           Technologies
  Frontend            HTML5, CSS3, JavaScript, Chart.js
Backend             Node.js, Express.js v5, Multer
AI engine           Groq API -- Llama 3.3 70B
Database            Supabase (PostgreSQL)
Browser extension   Chrome Extension Manifest V3
PDF generation      jsPDF
Planned OCR         Tesseract.js
📁 Project Structure
PhishShield/
├── backend/
│   └── server.js
├── extension/
│   ├── manifest.json
│   ├── popup.html
│   ├── popup.js
│   ├── content.js
│   └── icons/
├── public/
│   ├── index.html
│   ├── about.html
│   └── auth.html
├── .env
├── .gitignore
├── package.json
└── README.md
Language data files and other project assets may also be present in the
repository.
⚙️ Getting Started
Prerequisites
Install or prepare the following:
- Node.js v18 or higher
- npm
- A Groq Cloud API key
- A Supabase project
1. Clone the repository
Replace the URL below with the repository's actual clone URL.
git clone <YOUR_REPOSITORY_URL>
cd PhishShield
2. Install dependencies
npm install
3. Configure environment variables
Create a .env file in the project root:
PORT=3000
GROQ_API_KEY=your_groq_api_key
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_anon_key
Use the exact environment variable names expected by your application.
Keep credentials private and never commit your .env file.
4. Set up the Supabase table
Create a table named scans using the following SQL:
create table scans (
  id bigserial primary key,
  type text,
  content text,
  risk_level text,
  risk_score integer,
  language text,
  summary text,
  tactics text,
  timestamp timestamptz default now()
);
For a deployed application, configure appropriate Supabase Row Level
Security (RLS) policies before exposing database access.
5. Start the application
Production:
npm start
Development:
npm run dev
Open the application at:
http://localhost:3000
🧩 Chrome Extension Setup
1. Start the PhishShield backend locally.
2. Open Google Chrome and navigate to chrome://extensions/.
3. Enable Developer mode.
4. Select Load unpacked.
5. Choose the project's extension/ directory.
6. Pin the PhishShield extension to the browser toolbar.
7. Open a webpage and use the extension to scan its URL or submit text
   for analysis.
The extension is configured to connect to the local backend at
http://localhost:3000. The backend must be running for scans to work.
🔌 API Reference
Base URL:
http://localhost:3000
  Method                  Endpoint                Description
  GET                   /api/health           Checks server health
and configuration
status

  POST                  /api/analyze/text     Analyzes a text message
or URL

  POST                  /api/analyze/audio    Accepts audio files for
scam analysis

  GET                   /api/history          Retrieves the latest
scan records
POST                  /api/history/clear    Clears stored scan
history
Analyze text
Endpoint: POST /api/analyze/text

Example request:
{
  "text": "Your SBI account has been blocked. Share your OTP immediately.",
  "language": "auto-detect"
}
The response includes the detected risk level, risk score, language,
reasons, highlighted phrases, summary, and recommendation.
Analyze audio
Endpoint: POST /api/analyze/audio

Send audio files using multipart/form-data with the field name:
files[]
The response provides an overall risk classification, score, summary,
and detected manipulation indicators.
🔐 Security and Privacy
- API credentials are stored in environment variables and should never
  be exposed in frontend code or committed to source control.
- The application stores scan information in Supabase. The current
  implementation is documented as retaining up to the first 500
  characters of submitted text.
- Configure Supabase RLS policies and validate all incoming data
  before production deployment.
- Avoid submitting real OTPs, passwords, PINs, banking credentials, or
  other sensitive personal information.
🛠️ Project Status
  Feature                                Status
  Text phishing analysis                 Stable
Audio upload analysis                  Stable
Chrome Extension (Manifest V3)         Stable
Multilingual detection (9 languages)   Stable
Supabase database integration          Stable
PDF report generation                  Stable
Brand spoof / URL intelligence         Stable
Analytics dashboard and charts         Stable
Image-based scanning with OCR          In development
Mobile application                     Planned
👥 Team
Built by a team of four as a hackathon project.
