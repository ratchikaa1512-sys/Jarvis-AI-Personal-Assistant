# 🤖 Jarvis – AI Personal Assistant

An AI-powered personal assistant built using **n8n and Google Gemini**. Jarvis helps users interact with an AI chatbot, manage tasks, and retrieve saved tasks through automated workflows.

## 🚀 Features

- 💬 AI-powered conversational assistant
- 🧠 Conversation memory
- 📝 Add tasks using natural language
- 📅 Store task names and due dates
- 📋 Retrieve and view saved tasks
- ⚙️ Automated workflow integration
- 🤖 Google Gemini AI integration

## 🛠️ Technologies Used

- n8n – Workflow Automation
- Google Gemini – AI Language Model
- n8n Data Tables – Task Storage
- Simple Memory – Conversation Context

## 🏗️ Project Architecture

The project contains three workflows:

| Workflow | Purpose |
|---|---|
| AI Personal Assistant | Main AI chatbot |
| Jarvis Task Manager | Adds and stores tasks |
| Jarvis View Tasks | Retrieves saved tasks |

## ⚙️ Example Commands

**Add a task:**
> Jarvis, add a task called Study Java with due date 2026-12-21.

**View tasks:**
> Jarvis, show me all my tasks.

## 📂 Project Structure

```text
Jarvis-AI-Personal-Assistant/
│
├── AI Personal Assistant.json
├── Jarvis Task Manager.json
├── Jarvis View Tasks.json
└── README.md
```

## 🔧 Setup Instructions

1. Create an account on n8n.
2. Import the three JSON workflow files.
3. Configure Google Gemini API credentials in n8n.
4. Connect the required workflows.
5. Configure the `Jarvis_Tasks` data table.
6. Publish the workflows and test Jarvis.

**Note:** API keys and credentials are not included. Configure your own credentials securely.

## 🎯 Project Objective

To develop an intelligent personal assistant that combines AI-powered conversations with workflow automation and task management.

GitHub: [ratchikaa1512-sys](https://github.com/ratchikaa1512-sys)
## 📸 Project Screenshots

### Main AI Assistant Workflow
![Main Workflow](Screenshots/main-workflow.png)

### Task Manager
![Task Manager](Screenshots/task-manager.png)

### View Tasks
![View Tasks](Screenshots/view-tasks.png)

### Jarvis Chat
![Jarvis Chat](Screenshots/jarvis-chat.png)
---

## 📸 Project Screenshots

⭐ If you find this project interesting, feel free to explore the workflows!
