# 🛡️ PhishShield AI

### Multilingual, AI-Powered Phishing Detection for India

PhishShield AI is a cybersecurity platform designed to help users
identify phishing attempts and digital scams across **text messages,
audio uploads, and URLs**. It combines rule-based checks with AI-powered
semantic analysis to detect suspicious content in **9+ Indian
languages**.

> Built as a hackathon project by a team of four.

------------------------------------------------------------------------

## ✨ Highlights

-   **Multilingual detection:** Supports English, Hindi, Marathi, Tamil,
    Bengali, Telugu, Punjabi, Gujarati, and Malayalam.
-   **Three-layer detection engine:** Combines exact phrase checks,
    suspicious-pattern matching, and Groq Llama 3.3 analysis.
-   **Text and URL scanning:** Analyzes messages and links for phishing
    indicators, impersonation, and suspicious requests.
-   **Audio scam analysis:** Accepts audio uploads and checks available
    filename/transcript indicators for common scam signals.
-   **Chrome extension:** Scans the current page URL and can highlight
    suspicious links while browsing.
-   **Analytics dashboard:** Displays scan history, risk scores, threat
    statistics, and visual reports.
-   **PDF reports:** Generates downloadable reports for scan results.

------------------------------------------------------------------------

## 🧠 How It Works

PhishShield AI processes submitted content through a layered detection
pipeline:

1.  **Hard pre-check** -- Looks for high-risk requests and phrases
    involving OTPs, PINs, CVVs, and banking details.
2.  **Pattern pre-check** -- Checks for suspicious terms and common scam
    patterns, such as KYC requests, urgent link clicks, and fraudulent
    loan offers.
3.  **AI semantic analysis** -- Uses Groq's Llama 3.3 model to analyze
    content that is not conclusively classified by the earlier checks.
4.  **URL intelligence** -- Checks links for brand impersonation and
    mismatches with known official domains.
5.  **Risk result** -- Returns a classification, risk score,
    explanation, and recommended action.

### Detection flow

``` text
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
```

------------------------------------------------------------------------

## 🌍 Supported Languages

The detection engine supports:

-   English
-   Hindi
-   Marathi
-   Tamil
-   Bengali
-   Telugu
-   Punjabi
-   Gujarati
-   Malayalam

Language detection is handled automatically; users do not need to select
a language before submitting text.

------------------------------------------------------------------------

## 🚦 Risk Classification

  ------------------------------------------------------------------------
  Risk level                 Score range Meaning          Suggested action
  ---------------- --------------------- ---------------- ----------------
  🔴 **HIGH_RISK**               70--100 Strong           Do not share
                                         indicators such  information;
                                         as OTP/PIN       block and report
                                         requests,        
                                         banking details, 
                                         or impersonation 

  🟡                              35--69 Possible         Verify through
  **SUSPICIOUS**                         manipulation,    official
                                         unverified       channels
                                         links, or        
                                         suspicious       
                                         offers           

  🟢 **SAFE**                      0--34 No significant   Continue with
                                         threat           normal caution
                                         indicators       
                                         detected         
  ------------------------------------------------------------------------

A `SAFE` result does not guarantee that content is harmless. Always
verify unexpected requests through official channels.

------------------------------------------------------------------------

## 🧩 Key Features

### 1. Three-Layer Threat Detection

-   Exact phrase matching for high-risk requests.
-   Keyword and scam-pattern matching.
-   AI-based semantic analysis using Groq Llama 3.3 70B.

### 2. Multilingual Analysis

-   Supports 9+ Indian languages.
-   Automatically detects the language of submitted text.
-   Includes language-specific threat phrases and OTP/PIN request
    patterns.

### 3. Audio Scam Analysis

-   Accepts common audio formats such as MP3, WAV, and OGG.
-   Checks available filename and mock-transcript indicators for
    scam-related signals.
-   Identifies indicators such as OTP requests, bank impersonation, and
    loan fraud.

### 4. URL and Brand Spoof Detection

-   Checks URLs for possible brand impersonation.
-   Includes checks for brands such as SBI, HDFC, Amazon, and KBC/Sony.
-   Flags suspicious hostname and official-domain mismatches.

### 5. Real-Time Analytics Dashboard

-   Displays total scans, threats blocked, suspicious scans, and safe
    scans.
-   Shows risk scores and scan history.
-   Uses charts to visualize scan activity and risk distribution.
-   Stores scan records in Supabase.

### 6. Chrome Extension

-   Scans the active webpage URL with one click.
-   Allows users to submit text or links manually.
-   Checks links on visited pages and visually highlights suspicious
    ones.

### 7. PDF Security Reports

-   Generates downloadable reports for individual scan results.
-   Uses jsPDF for client-side report generation.

------------------------------------------------------------------------

## 🏗️ Tech Stack

  Component           Technologies
  ------------------- -----------------------------------
  Frontend            HTML5, CSS3, JavaScript, Chart.js
  Backend             Node.js, Express.js v5, Multer
  AI engine           Groq API -- Llama 3.3 70B
  Database            Supabase (PostgreSQL)
  Browser extension   Chrome Extension Manifest V3
  PDF generation      jsPDF
  Planned OCR         Tesseract.js

------------------------------------------------------------------------

## 📁 Project Structure

``` text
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
```

Language data files and other project assets may also be present in the
repository.

------------------------------------------------------------------------

## ⚙️ Getting Started

### Prerequisites

Install or prepare the following:

-   [Node.js](https://nodejs.org/) v18 or higher
-   npm
-   A [Groq Cloud](https://console.groq.com/) API key
-   A [Supabase](https://supabase.com/) project

### 1. Clone the repository

Replace the URL below with the repository's actual clone URL.

``` bash
git clone <YOUR_REPOSITORY_URL>
cd PhishShield
```

### 2. Install dependencies

``` bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root:

``` env
PORT=3000
GROQ_API_KEY=your_groq_api_key
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_anon_key
```

Use the exact environment variable names expected by your application.
Keep credentials private and never commit your `.env` file.

### 4. Set up the Supabase table

Create a table named `scans` using the following SQL:

``` sql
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
```

For a deployed application, configure appropriate Supabase Row Level
Security (RLS) policies before exposing database access.

### 5. Start the application

Production:

``` bash
npm start
```

Development:

``` bash
npm run dev
```

Open the application at:

``` text
http://localhost:3000
```

------------------------------------------------------------------------

## 🧩 Chrome Extension Setup

1.  Start the PhishShield backend locally.
2.  Open Google Chrome and navigate to `chrome://extensions/`.
3.  Enable **Developer mode**.
4.  Select **Load unpacked**.
5.  Choose the project's `extension/` directory.
6.  Pin the PhishShield extension to the browser toolbar.
7.  Open a webpage and use the extension to scan its URL or submit text
    for analysis.

The extension is configured to connect to the local backend at
`http://localhost:3000`. The backend must be running for scans to work.

------------------------------------------------------------------------

## 🔌 API Reference

Base URL:

``` text
http://localhost:3000
```

  -----------------------------------------------------------------------
  Method                  Endpoint                Description
  ----------------------- ----------------------- -----------------------
  `GET`                   `/api/health`           Checks server health
                                                  and configuration
                                                  status

  `POST`                  `/api/analyze/text`     Analyzes a text message
                                                  or URL

  `POST`                  `/api/analyze/audio`    Accepts audio files for
                                                  scam analysis

  `GET`                   `/api/history`          Retrieves the latest
                                                  scan records

  `POST`                  `/api/history/clear`    Clears stored scan
                                                  history
  -----------------------------------------------------------------------

### Analyze text

**Endpoint:** `POST /api/analyze/text`

Example request:

``` json
{
  "text": "Your SBI account has been blocked. Share your OTP immediately.",
  "language": "auto-detect"
}
```

The response includes the detected risk level, risk score, language,
reasons, highlighted phrases, summary, and recommendation.

### Analyze audio

**Endpoint:** `POST /api/analyze/audio`

Send audio files using `multipart/form-data` with the field name:

``` text
files[]
```

The response provides an overall risk classification, score, summary,
and detected manipulation indicators.

------------------------------------------------------------------------

## 🔐 Security and Privacy

-   API credentials are stored in environment variables and should never
    be exposed in frontend code or committed to source control.
-   The application stores scan information in Supabase. The current
    implementation is documented as retaining up to the first 500
    characters of submitted text.
-   Configure Supabase RLS policies and validate all incoming data
    before production deployment.
-   Avoid submitting real OTPs, passwords, PINs, banking credentials, or
    other sensitive personal information.

------------------------------------------------------------------------

## 🛠️ Project Status

  Feature                                Status
  -------------------------------------- ----------------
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

------------------------------------------------------------------------

## 👥 Team

Built by a team of four as a hackathon project.

------------------------------------------------------------------------

## 📄 License

This project is licensed under the **ISC License**. See the `LICENSE`
file for details.
