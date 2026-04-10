# 🧠 Zero to AI — Quiz Management Module

> **Developer:** Kaemon Ng
> **Role:** Quiz Management (Member, Editor, Admin)
> **Stack:** ASP.NET Web Forms, C#, SQL Server, JavaScript, Gemini 2.5 Flash API, Chart.js

Zero to AI is a comprehensive, full-stack web application designed to provide the fundamental knowledge of Artificial Intelligence. Built with ASP.NET, the platform features role-based access control, interactive learning modules, and a fully integrated, context-aware AI Chatbot.

This repository covers the **Quiz Management Module**, which is responsible for the complete quiz experience across all three user roles — Member, Editor, and Administrator.

---

## ✨ Key Features

- **AI Interactive Quiz Tutor:** After quiz submission, a split-panel AI chat powered by Gemini 2.5 Flash opens, allowing members to request personalized explanations for any question.
- **AI Question Copilot:** Editors can auto-generate complete multiple-choice questions by entering a topic, powered by the Gemini 2.5 Flash API.
- **AI Risk Profiling & Early Warning System:** Admins can generate AI-driven system reports and identify at-risk students, with automated intervention email drafting and real email sending via Gmail SMTP.
- **Role-Based Access Control (RBAC):** Distinct interfaces, privileges, and database access for Admins, Editors, and Members.
- **Quiz Analytics Dashboard:** Comprehensive admin dashboard with Chart.js donut and bar charts for quiz performance analytics.
- **Random Quiz Generation:** 10 questions are randomly selected per attempt using `ORDER BY NEWID()`, ensuring a unique experience every time.
- **Countdown Timer:** A 10-minute JavaScript timer auto-submits the quiz when time runs out.

---

## 📁 File Structure

```
Member/
├── QuizTopic.aspx          # Quiz topic selection page with quiz history
├── QuizTopic.aspx.cs       # Loads quiz history from database
├── Quiz.aspx               # Quiz page with timer, questions, and AI chat panel
└── Quiz.aspx.cs            # Handles question loading, submission, score saving, AI Tutor

Editor/
├── EditorEditQuiz.aspx     # Editor quiz management page
└── EditorEditQuiz.aspx.cs  # Handles question CRUD and AI Question Copilot

Admin/
├── AdminMonitorQuiz.aspx   # Admin quiz analytics dashboard
└── AdminMonitorQuiz.aspx.cs # Handles chart data, audit log, and AI Command Center
```

---

## 👤 Member Features

| Feature | Description |
|---------|-------------|
| **Quiz Topic Selection** | Choose from Machine Learning, Robotics, or Mixed Challenge |
| **Quiz History** | View all past quiz attempts with scores and dates |
| **Random Quiz Generation** | 10 random questions per attempt using `ORDER BY NEWID()` |
| **Countdown Timer** | 10-minute JavaScript timer, auto-submits when time runs out |
| **Score Calculation** | Evaluates answers and saves score to `UserProgress` table |
| **Answer Highlighting** | Correct answers turn green, wrong selections turn red after submission |
| **🤖 AI Interactive Quiz Tutor** | Split-panel AI chat explains answers using Gemini 2.5 Flash |

---

## ✏️ Editor Features

| Feature | Description |
|---------|-------------|
| **Quiz Management** | View all questions filtered by quiz topic via dropdown |
| **Delete Question** | Delete questions with confirmation dialog, auto-logged to `ActivityLogs` |
| **Add Question Manually** | Add questions with 4 options, correct answer, and marks |
| **✨ AI Question Copilot** | Auto-generate complete MCQ questions using Gemini 2.5 Flash |

---

## 🔐 Admin Features

| Feature | Description |
|---------|-------------|
| **Quiz Analytics Dashboard** | Donut chart (questions breakdown) + Bar chart (average scores) via Chart.js |
| **Editor Audit Log** | Tracks all question additions and deletions with timestamps |
| **Recent Performances** | Filterable table of latest 15 student quiz results |
| **🎯 AI Risk Profiling** | Identifies at-risk students and auto-drafts personalized intervention emails |
| **📧 Send Intervention Email** | Sends emails directly to students via Gmail SMTP |

---

## 🤖 AI Features

| Feature | Model | Role |
|---------|-------|------|
| AI Interactive Quiz Tutor | Gemini 2.5 Flash | Member |
| AI Question Copilot | Gemini 2.5 Flash | Editor |
| AI Risk Profiling & Early Warning System | Gemini 2.5 Flash | Admin |

---

## 🗄️ Database Tables

| Table | Purpose |
|-------|---------|
| `Questions` | Stores all quiz questions |
| `Quizzes` | Stores quiz topic information |
| `UserProgress` | Stores member quiz scores and completion dates |
| `ActivityLogs` | Stores editor activity logs |
| `Users` | Stores user account information |

---

## ⚙️ Setup & Installation

### 1. Database Configuration

This project includes a complete SQL Server database script containing the schema and default data.

1. Open SQL Server Management Studio (SSMS).
2. Open the `Database_Setup.sql` file located inside the `App_Data` folder.
3. Execute the script. It will automatically create a database named `ZerotoAI` and populate it.
4. Open the project's `Web.config` file and update the `<connectionStrings>` block to point to your local SQL Server instance.

### 2. Login Credentials

The passwords in the database are secured using BCrypt hashing. Default login credentials for the Admin, Editor, and Member accounts are provided in the `userPassword.txt` file, located inside the `App_Data` folder.

### 3. API Key Configuration

For security reasons, the live API keys have been scrubbed from this repository. You must provide your own keys in the `Web.config` file to enable the AI features.

Locate the `<appSettings>` section in `Web.config` and populate the following values:

```xml
<add key="GeminiApiKey" value="YOUR_GEMINI_API_KEY"/>
<add key="EmailAppPassword" value="YOUR_GMAIL_APP_PASSWORD"/>
```

- `GeminiApiKey` — Your Google AI Studio key (Powers the Quiz Tutor, Question Copilot, and AI Command Center)
- `EmailAppPassword` — A Gmail App Password (Used by the Admin panel to send intervention emails)

### 4. Running the Application

1. Open the `.sln` file in Visual Studio.
2. Build the solution (`Ctrl + Shift + B`) to restore any NuGet packages.
3. Run the application via IIS Express.

---

## 📝 Notes

- Quiz questions are randomly selected using `ORDER BY NEWID()` to ensure variety per attempt.
- The AI Quiz Tutor chat history is stored in `Session["ChatHistory"]` and clears on sign out.
- All editor actions are automatically logged to `ActivityLogs` for admin auditing.
- Intervention emails are sent using Gmail SMTP with SSL enabled on port 587.

---

## 🏫 Project Info

**Course:** Web Applications (CT050-3-2-WAPP)

**Team Members:**
- Chan Xin Quan
- Chen Zheng Hao
- Kaemon Ng
- Sawraw Madub
