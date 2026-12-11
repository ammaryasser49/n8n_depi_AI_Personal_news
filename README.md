# AINews – AI Personal News & Content Curator

## Project Overview
AINews is an AI-powered platform that collects, analyzes, and personalizes news articles based on users' interests. It helps users discover relevant news through a web dashboard, an AI chatbot, and automated Telegram reports.

## Technologies Used
- HTML, CSS, JavaScript
- Supabase (PostgreSQL Database & Authentication)
- n8n Workflow Automation
- Google Gemini AI
- Telegram Bot API
- Vercel (Frontend Deployment)

## Project Structure
```text
AINews_Source_Code/
├── Frontend/
├── N8N_Workflows/
└── README.md
```

## Main Workflows
1. **WF1 – Content Collector:** Collects news articles from configured RSS sources.
2. **WF2 – AI Personalization Engine:** Analyzes user interests and matches them with relevant articles.
3. **WF3 – AI News Chatbot:** Provides an interactive AI-powered news assistant.
4. **WF4 – Get Personalized News:** Retrieves personalized news for users.
5. **WF5 – Daily Personalized News Report:** Sends scheduled personalized news reports through Telegram.

## Live Application
https://ai-personal-news-platform.vercel.app

## Configuration Requirements
To run the project, configure:
- Supabase project URL and publishable key.
- n8n instance and imported workflow credentials.
- Google Gemini API credentials.
- Telegram Bot credentials.

**Important:** API keys, passwords, bot tokens, and other private credentials are not included in this source code package. They must be configured securely before running the workflows.

## Setup Instructions
1. Download or extract the project source code.
2. Configure the Supabase connection in the frontend configuration file.
3. Import the five JSON workflows into n8n.
4. Configure the required credentials in n8n.
5. Activate the workflows that require scheduled or production execution.
6. Deploy the frontend using a hosting platform such as Vercel.

## Developer
**Ammar Yasser Mohamed**  
Faculty of Engineering – Artificial Intelligence Department  
New Ismailia National University
