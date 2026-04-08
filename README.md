# AI HR Auto Resume Screening System 🤖

An automated, intelligent HR system designed to evaluate applicant resumes based on specific job descriptions. Integrating **N8N workflows**, **Google Vertex AI (LangChain)**, and a **Vanilla JS Glassmorphism Frontend**.

## 🌟 Key Features

1. **Automated Resume Screening**
   - Headhunter AI Agent evaluates resumes against job descriptions based on required experiences, skills, attitudes, and minimum requirements.
   - Outputs strict structured assessments: `Hiring Position`, Candidate `Name`, `Email`, `Compatibility Score`, `Assessment Summary`, and Pass/Fail `Result` (Interview/Archive).

2. **Automated Data Tracking**
   - Automatically synchronizes, maps, and appends the screening results to a Google Sheet using the N8N Google Sheets extension.

3. **Intelligent Report Dispatch**
   - Calculates batch statistics: Total CVs, Total Passed, Total Failed.
   - Renders visually appealing HTML tables.
   - An AI Agent dynamically writes a persuasive and professional email introduction in Vietnamese.
   - Automatically dispatches via Gmail to corresponding stakeholders (e.g., HR managers, Team Leads).

4. **Beautiful Modern Frontend UI**
   - A single-file `index.html` interface built with vanilla HTML/CSS/JS.
   - Aesthetic Glassmorphism dark-mode UI with blur effects and floating blobs.
   - Drag & Drop zone for bulk uploading Resume Files (.pdf, .docx, .txt).
   - Real-time progress bar reporting step-by-step API progression.
   - Interactive data table rendering real-time AI results.

## 🛠️ System Architecture

### Frontend
- **Tech stack**: HTML5, CSS3, Vanilla JavaScript.
- **Interaction**: Calls N8N webhook APIs asynchronously for sequential batch processing.

### Backend & Automation (N8N Workflows)
- **Workflow 1 (`screen-resume`)**: 
  - Exposed via a POST Webhook endpoint. 
  - Reads `resume_file` binaries and parses strings. 
  - Analyzes data via LangChain & Google Vertex AI agent. 
  - Pushes parsed data objects directly to `Resume_Screening` Google Sheet and responds synchronously to the caller.
- **Workflow 2 (`resume-screening-report`)**: 
  - Exposed via a POST Webhook endpoint.
  - Queries Google Sheet using `hiring_campaign` filter.
  - Applies a JavaScript node to calculate analytics and design an HTML table string.
  - Invokes Google Vertex AI to craft an email summary.
  - Interacts with Gmail OAuth to send the finalized report to desired recipients.

## 💻 How To Run

1. Open the project folder.
2. Ensure you have N8N webhooks properly wired, active, and matching the URLs listed in the frontend constants.
3. Open `index.html` in your web browser. (Alternatively, run using a Live Server extension in VS Code to avoid any strict local CORS issues if they happen).
4. Fill in the **Campaign Name**, **Job Description (JD)**, and target **Recipient Email Addresses**.
5. Drag and Drop candidate resumes.
6. Click **🚀 Start AI Analysis** and watch the magic happen! Afterwards, click **📧 Send email report**.
