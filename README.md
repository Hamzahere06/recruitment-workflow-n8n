Recruiting Agent – Talent Screening (n8n Workflow)
📌 Project Overview

This project is an automated recruiting agent built using n8n (NA10).
It automatically processes job applications received via email, extracts candidate resumes (PDF), evaluates them against a predefined job role description, and then:

Sends an acknowledgment email back to the applicant.

Generates a structured evaluation (score, decision, strengths, weaknesses, gaps).

Notifies HR with candidate details and evaluation results.

This workflow removes the need for manual resume screening and improves recruitment efficiency.

⚙️ Features

Email Trigger (Gmail) → Monitors inbox for new job applications with attachments.

Resume Extraction → Extracts text from attached PDF resumes.

AI-Powered Evaluation → Uses OpenAI (GPT model) to analyze resumes and compare them with the job description.

Structured Output Parser → Ensures responses are standardized in JSON format (score, decision, summary, skills, gaps, next step, reply email).

Applicant Communication → Sends acknowledgment email to the candidate.

HR Notification → Sends evaluation details to HR for further action.

🛠️ Tech Stack

n8n
 – Workflow automation platform

Gmail – Email integration (input + notifications)

Google Drive (Docs/Links) – Job description source (static in this workflow)

OpenAI GPT (gpt-4o-mini) – Resume screening and scoring

PDF Parser – Extracts text from resumes

📂 Workflow Structure

The workflow consists of the following main nodes:

Gmail Trigger – Listens for new emails with attachments.

Get Message – Fetches email content + resume.

Text Classifier – Determines if the email is job-related.

Extract from File – Parses resume PDF text.

Edit Fields – Adds predefined job role description.

AI Agent (OpenAI) – Evaluates candidate resume.

Structured Output Parser – Ensures JSON format output.

Send Acknowledgment to Applicant – Sends polite reply email.

Send Notification to HR – Shares evaluation results with HR.

🚀 How to Use

Clone this repository:

git clone https://github.com/your-username/recruiting-agent-n8n.git


Import the workflow into n8n:

Go to Workflows → Import from File.

Upload the recruiting-agent-workflow.json file.

Configure credentials:

Connect your Gmail account in n8n.

Add your OpenAI API key.

Activate the workflow.

Send a test email with a PDF resume to the connected Gmail.

📑 Example Output

The AI agent produces a structured JSON evaluation, e.g.:

{
  "score": 78,
  "decision": "shortlisted",
  "summary": "Strong Python and ML skills, but lacks cloud deployment experience.",
  "watches": ["NLP expertise", "TensorFlow projects"],
  "gaps": ["No AWS/GCP experience"],
  "nextStep": "Schedule technical interview",
  "email": {
    "subject": "Job Application Received",
    "body": "Dear Candidate, thank you for applying. We will review your application and get back to you soon."
  }
}

📧 Notifications

Candidate → Gets a polite acknowledgment.

HR → Receives the evaluation report (score, decision, summary, and candidate details).

📜 License

This project is for educational and demo purposes.