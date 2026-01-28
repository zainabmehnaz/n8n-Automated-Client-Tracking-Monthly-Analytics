🚀 Automated Client Project Tracking & Monthly Analytics

A ready-to-use n8n workflow to manage client projects, track deadlines, send notifications, and generate monthly analytics — all fully automated.

🌟 Features

Automatic project collection from any source (Fiverr, LinkedIn, Email, etc.)

Project status detection: urgent, missed, or normal

Email notifications for urgent or missed projects

Logging in Google Sheets for all orders

Monthly analytics:

Most popular project

Total orders

Total earnings

⚡ Quick Start / How to Use

Clone or download the repo

git clone <your-repo-url>


Import workflow into n8n

Go to n8n → Workflows → Import → select the JSON file from this repo

Connect your credentials

Gmail (for notifications)

Google Sheets (for logging orders)

Trigger the workflow

Using Webhook node (recommended for automation):

curl -X POST "http://localhost:5678/webhook-test/project_lin" \
-H "Content-Type: application/json" \
-d '{
  "client_name": "John Doe",
  "project_name": "AI Chatbot",
  "budget": 200,
  "deadline": "2026-02-28"
}'


Or trigger manually in n8n to test.

Check outputs

Normal projects → Google Sheets

Urgent/Missed → Gmail notifications

Monthly Analytics → automated email report

📸 Screenshots
<img width="1348" height="626" alt="n8n workflow screenshot" src="https://github.com/user-attachments/assets/3a31786b-328d-467b-9b38-1f47ddaaf4a4" />
📊 Outcome Example

Most popular project: Old Website Update

Orders this month: 2

Total earnings: $200

✅ Why Use This Workflow

Save hours of manual work

Never miss a client deadline

Easily track earnings & trends

Fully ready-to-use — just import, connect credentials, and run

💡 Optional Enhancements

Track which source brings the most clients (source column)

Add skill-based analytics to see which services are in demand

Connect Google Sheets data to Data Studio or Tableau for visual dashboards
