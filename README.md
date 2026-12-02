<div align="center">

<img src="frontend/src/assets/App_logo2.0.png" alt="V-Recruitment logo" width="220"/>

# V-Recruitment

### Interview Evaluation App

**An intelligent, role-based recruitment and interview evaluation platform designed to streamline candidate assessment, interview coordination, and hiring decisions.**

<br/>

![React](https://img.shields.io/badge/React-19-4F46E5?style=flat-square&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-6366F1?style=flat-square&logo=vite&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-REST_API-4338CA?style=flat-square&logo=flask&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.8+-3B82F6?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20.19+-2563EB?style=flat-square&logo=nodedotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Auth_%7C_DB_%7C_Storage-7C3AED?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-6D28D9?style=flat-square&logo=postgresql&logoColor=white)
![Google GenAI](https://img.shields.io/badge/Google_GenAI-AI_Summaries-8B5CF6?style=flat-square&logo=googlegemini&logoColor=white)
![ReportLab](https://img.shields.io/badge/ReportLab-PDF_Reports-4F46E5?style=flat-square)

<br/>

[Overview](#project-overview) ·
[Architecture](#system-architecture) ·
[Features](#feature-showcase) ·
[Screenshots](#interface-showcase) ·
[Tech Stack](#technology-stack) ·
[Database](#database-architecture) ·
[Evaluation](#evaluation-and-analytics) ·
[API](#api-reference) ·
[Setup](#installation-and-local-setup) ·
[Security](#security) ·
[Roadmap](#limitations-and-roadmap)

</div>

---

## Project Overview

V-Recruitment is a web application that manages the hiring process for an academic institution end to end: candidate onboarding, interview scheduling, multi-round evaluation, analytics, and report generation. Five user roles share one platform, each with its own scoped view of the workflow.

### The Problem

| Challenge | Impact |
| :-- | :-- |
| Candidate data, resumes, and schedules are spread across spreadsheets and email | Information is hard to find and keep consistent |
| Interviewers score candidates with no common structure | Results are subjective and hard to compare |
| Panel feedback is collected informally | Little traceability and no audit trail |
| Compiling final reports is manual | Slow, error-prone hiring decisions |

### The Solution

V-Recruitment centralises the process in one role-aware platform:

- **Structured evaluation** across five fixed assessment dimensions with a 0–10 Likert scale and written comments.
- **Controlled scheduling** with an approval step before interviews go live.
- **Time-boxed evaluation** with a live countdown and automatic submission.
- **Aggregated analytics** with PDF and CSV exports and AI-generated summaries of qualitative feedback.
- **Data protection** through Supabase Auth, role-based access, and Row Level Security.

### Target Users

| Role | Purpose in the platform |
| :-- | :-- |
| **Administrator** | Creates candidates, schedules and approves interviews, manages schedules, views analytics |
| **Principal** | Accesses evaluation assignments, views analytics, submits the final verdict |
| **Faculty / Professor** | Takes part in multi-round evaluations, reviews past feedback |
| **Student** | Evaluates the Classroom Round only, reviews past feedback |
| **Candidate** | Registers and completes their profile, uploads a resume |

> [!NOTE]
> `candidate` is a valid value of `users.role` in the schema. The original documentation describes permissions for four evaluator-side roles; Candidate-side capabilities beyond registration, profile completion, and resume upload are not documented here.

### Key Capabilities

<table>
<tr>
<td width="50%" valign="top">

**For hiring teams**
- Role-scoped dashboards
- Multi-round, multi-evaluator interviews
- Approval-gated scheduling
- Analytics with a recommendation verdict
- PDF and CSV reports

</td>
<td width="50%" valign="top">

**For the platform**
- React 19 and Vite 7 frontend
- Flask REST API
- Supabase Auth, PostgreSQL, and Storage
- Row Level Security on core tables
- Google GenAI qualitative summaries

</td>
</tr>
</table>

> [!TIP]
> A full recruitment flowchart is available as a PDF: [V-RECRUITMENT_FLOWCHART.pdf](frontend/src/assets/V-RECRUITMENT_FLOWCHART.pdf)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [System Architecture](#system-architecture)
3. [Feature Showcase](#feature-showcase)
4. [Interface Showcase](#interface-showcase)
5. [Technology Stack](#technology-stack)
6. [Database Architecture](#database-architecture)
7. [Evaluation and Analytics](#evaluation-and-analytics)
8. [API Reference](#api-reference)
9. [Installation and Local Setup](#installation-and-local-setup)
10. [Security](#security)
11. [Project Structure](#project-structure)
12. [Limitations and Roadmap](#limitations-and-roadmap)
13. [Contributors](#contributors)

---

## System Architecture

The platform follows a three-tier architecture: a **React/Vite frontend**, a **Flask REST backend**, and a **Supabase data layer** (PostgreSQL, Auth, Storage). The backend integrates ReportLab for PDF generation and Google GenAI for qualitative summaries.

### A. High-Level System Architecture

```mermaid
flowchart LR
    subgraph Users["Users"]
        ADM["Administrator"]
        PRN["Principal"]
        FAC["Faculty / Professor"]
        STU["Student"]
        CAN["Candidate"]
    end

    FE["React 19 + Vite 7 Frontend"]
    API["Flask REST API"]

    subgraph SB["Supabase"]
        AUTH["Supabase Auth"]
        DB[("PostgreSQL + RLS")]
        STO[("Storage: resumes bucket")]
    end

    GENAI["Google GenAI"]
    RL["ReportLab PDF Generation"]

    ADM --> FE
    PRN --> FE
    FAC --> FE
    STU --> FE
    CAN --> FE

    FE -->|"Sign in and sign up"| AUTH
    FE -->|"REST calls"| API
    FE -.->|"Supabase client (supabase.js)"| DB
    API --> DB
    API --> STO
    API -->|"Comments for summary"| GENAI
    API -->|"Report data"| RL
```

> [!NOTE]
> The frontend includes `supabase.js`, so it talks to Supabase directly for authentication; the dotted edge to the database reflects that client. Confirm exactly which reads go through the client versus the Flask API in the source before relying on this distinction.

### B. Recruitment Workflow

```mermaid
flowchart TD
    A["Candidate Registration"] --> B["Profile Completion"]
    B --> C{"Profile complete?"}
    C -- "No" --> B
    C -- "Yes" --> D["Resume Upload (max 5MB)"]
    D --> E{"Candidate approved?"}
    E -- "No" --> X1["Not progressed"]
    E -- "Yes" --> F["Admin creates interview schedule"]
    F --> G["Status: Pending Approval (12-hour window)"]
    G --> H{"Admin decision"}
    H -- "Cancel" --> X2["Status: Cancelled"]
    H -- "Approve" --> I["Status: Scheduled"]
    I --> J["Evaluators gain access 15 min before start"]
    J --> K["Interview Evaluation"]
    K --> L["Status: Completed"]
    L --> M["Feedback Aggregation"]
    M --> N["Analytics"]
    N --> O{"Final verdict"}
    O -- "Above 80%" --> P["Recommended"]
    O -- "60 to 80%" --> Q["Waitlist"]
    O -- "Below 60%" --> R["Not Recommended"]
```

### C. Role-Based Access Control

Only permissions documented in the project are shown.

```mermaid
flowchart LR
    ADM["Administrator"]
    PRN["Principal"]
    FAC["Faculty / Professor"]
    STU["Student"]

    CM["Candidate management"]
    SCH["Scheduling and approval"]
    EVA["Evaluation"]
    ANA["Analytics dashboard"]
    FV["Final verdict"]
    PF["Past feedback"]

    ADM --> CM
    ADM --> SCH
    ADM --> ANA

    PRN --> EVA
    PRN --> ANA
    PRN --> FV

    FAC --> EVA
    FAC --> PF

    STU -->|"Classroom Round only"| EVA
    STU --> PF
```

| Capability | Administrator | Principal | Faculty | Student |
| :-- | :-: | :-: | :-: | :-: |
| Candidate management (creation) | Yes | - | - | - |
| Scheduling and approval | Yes | - | - | - |
| Evaluation | - | Assignment access | Multi-round | Classroom Round only |
| Analytics dashboard | Yes | View | - | - |
| Final verdict | - | Yes | - | - |
| Past feedback | - | - | Yes | Yes |

A dash means the capability is not documented for that role, not that it is confirmed to be blocked.

### D. Interview Evaluation Lifecycle

```mermaid
flowchart TD
    A["Evaluation assigned to evaluator"] --> B["Evaluator opens evaluation form"]
    B --> C["Timer initialised from start_time and duration_minutes"]
    C --> D["Assessment modules"]
    D --> D1["Appearance"]
    D --> D2["Communication"]
    D --> D3["Psychometric"]
    D --> D4["HR Assessment"]
    D --> D5["Technical"]
    D1 --> E["Quantitative scoring (0 to 10)"]
    D2 --> E
    D3 --> E
    D4 --> E
    D5 --> E
    E --> F["Qualitative comments"]
    F --> G{"Submitted before timer ends?"}
    G -- "Yes" --> H["Manual submission"]
    G -- "No" --> I["Automatic submission on expiry"]
    H --> J["Evaluation locked (immutable)"]
    I --> J
    J --> K["Results aggregated for analytics"]
```

### E. Data Flow

```mermaid
flowchart LR
    subgraph Inputs["Inputs"]
        CP["Candidate information"]
        RS["Resume file"]
        SC["Schedule details"]
        EV["Evaluation scores and comments"]
    end

    FE["React frontend"]
    API["Flask REST API"]

    subgraph Stores["Supabase"]
        T1[("candidate_profiles")]
        T2[("schedules")]
        T3[("evaluations")]
        ST[("Storage: resumes")]
    end

    GENAI["Google GenAI"]
    OUT1["PDF report"]
    OUT2["CSV export"]
    OUT3["AI summary text"]

    CP --> FE
    RS --> FE
    SC --> FE
    EV --> FE
    FE --> API

    API --> T1
    API --> T2
    API --> T3
    API -->|"Upload"| ST
    ST -->|"resume_url"| T1

    T3 -->|"Comments"| GENAI
    GENAI --> OUT3
    T3 --> OUT1
    T3 --> OUT2
```

### Report and Summary Sequence

```mermaid
sequenceDiagram
    actor U as Authorised User
    participant FE as React Frontend
    participant API as Flask API
    participant DB as Supabase PostgreSQL
    participant AI as Google GenAI
    participant RL as ReportLab

    U->>FE: Open analytics for a candidate
    FE->>API: GET /api/report?candidate_id=uuid
    API->>DB: Fetch completed evaluations
    DB-->>API: Scores and comments
    API->>RL: Build formatted PDF
    RL-->>API: PDF document
    API-->>FE: PDF report

    U->>FE: Request qualitative summary
    FE->>API: POST /api/summarize (array of comments)
    API->>AI: Summarise comments
    AI-->>API: Summary text
    API-->>FE: AI-generated summary
```

---

## Feature Showcase

| # | Feature | What it does | Main functionality | Roles |
| :-: | :-- | :-- | :-- | :-- |
| 1 | **Multi-role authentication** | Controls who can sign in and what they see | Supabase Auth, JWT sessions, role assignment, profile completion before dashboard access | All |
| 2 | **Candidate profile management** | Captures a full candidate record | Personal, academic (X, XII, Graduation, Post-Graduation), professional, computer skills, languages, self-ratings, family and other information | Candidate, Administrator |
| 3 | **Resume upload and storage** | Stores candidate resumes | File upload with a 5MB limit to the Supabase Storage `resumes` bucket | Candidate, Administrator |
| 4 | **Multi-round evaluation** | Structures interviews into rounds | Classroom, HR, Technical, and Final rounds across five assessment dimensions | Administrator, Principal, Faculty, Student |
| 5 | **Real-time evaluation timer** | Enforces the interview time limit | Server-synchronised countdown, green above 60s and red at 60s or less, no pause or resume, automatic submission on expiry | Evaluators |
| 6 | **Interview scheduling and approval** | Plans and authorises interviews | Create schedule, 12-hour pending approval, approve or cancel, evaluator access 15 minutes before start, completion status | Administrator |
| 7 | **Analytics dashboard** | Summarises evaluation outcomes | Round-wise score clustering, overall metrics, dimension-wise breakdown, individual evaluator responses, recommendation view | Administrator, Principal |
| 8 | **PDF and CSV reports** | Exports results | ReportLab PDF with dimension analysis and recommendation; CSV with scores and comments | Administrator, Principal |
| 9 | **AI qualitative summaries** | Condenses written feedback | Sends an array of comments to Google GenAI and returns summary text | Administrator, Principal |
| 10 | **Historical feedback** | Lets evaluators revisit past evaluations | Past Feedback page | Faculty, Student |

### Role Permissions Summary

| Role | Documented permissions |
| :-- | :-- |
| **Administrator** | Complete system access, candidate creation, interview scheduling and approval, analytics dashboard access, advanced schedule management |
| **Principal** | Evaluation assignment access, analytics dashboard viewing, final verdict submission |
| **Faculty (Professor)** | Multi-round evaluation participation, past feedback review |
| **Student** | Classroom Round evaluation only, past feedback review |

### Scheduling Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PendingApproval: Admin creates schedule
    PendingApproval --> Scheduled: Admin approves within 12 hours
    PendingApproval --> Cancelled: Admin cancels
    Scheduled --> Completed: Evaluation finished
    Scheduled --> Cancelled
    Completed --> [*]
    Cancelled --> [*]
```

---

## Interface Showcase

All images below are real screenshots from the repository. Captions are based on each screen's role in the workflow.

### 1. Access: Sign In and Registration

<table>
  <tr>
    <td align="center" width="50%">
      <img src="frontend/src/assets/login.PNG" alt="Login page" width="100%"/>
      <br/><sub><b>Login</b> — role-aware sign in with Supabase Auth</sub>
    </td>
    <td align="center" width="50%">
      <img src="frontend/src/assets/signUp.png" alt="Sign up page" width="100%"/>
      <br/><sub><b>Sign Up</b> — new user registration</sub>
    </td>
  </tr>
</table>

### 2. Dashboard and Approvals

<table>
  <tr>
    <td align="center" width="50%">
      <img src="frontend/src/assets/home-page.PNG" alt="Home page" width="100%"/>
      <br/><sub><b>Home</b> — landing dashboard after sign in</sub>
    </td>
    <td align="center" width="50%">
      <img src="frontend/src/assets/approval-page.PNG" alt="Approval page" width="100%"/>
      <br/><sub><b>Approvals</b> — administrator review and approval</sub>
    </td>
  </tr>
</table>

### 3. Scheduling and Evaluation

<table>
  <tr>
    <td align="center" width="50%">
      <img src="frontend/src/assets/scheduler.PNG" alt="Scheduler page" width="100%"/>
      <br/><sub><b>Scheduler</b> — create and manage interview schedules</sub>
    </td>
    <td align="center" width="50%">
      <img src="frontend/src/assets/questions.PNG" alt="Evaluation questions" width="100%"/>
      <br/><sub><b>Evaluation</b> — scoring questions and feedback entry</sub>
    </td>
  </tr>
</table>

### 4. Analytics and Reporting

<table>
  <tr>
    <td align="center" width="50%">
      <img src="frontend/src/assets/analytics.PNG" alt="Analytics dashboard" width="100%"/>
      <br/><sub><b>Analytics</b> — aggregated scores and recommendation</sub>
    </td>
    <td align="center" width="50%">
      <img src="frontend/src/assets/pdf-results.PNG" alt="PDF results" width="100%"/>
      <br/><sub><b>PDF Report</b> — exported evaluation results</sub>
    </td>
  </tr>
</table>

---

## Technology Stack

### Frontend

![React](https://img.shields.io/badge/React_19.2.0-4F46E5?style=for-the-badge&logo=react&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router_DOM-6366F1?style=for-the-badge&logo=reactrouter&logoColor=white)
![Vite](https://img.shields.io/badge/Vite_7.1.10-7C3AED?style=for-the-badge&logo=vite&logoColor=white)
![Lucide](https://img.shields.io/badge/Lucide_React-4338CA?style=for-the-badge&logo=lucide&logoColor=white)
![CSS Modules](https://img.shields.io/badge/Custom_CSS_Modules-3B82F6?style=for-the-badge&logo=css3&logoColor=white)

### Backend

![Python](https://img.shields.io/badge/Python-3B82F6?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask_REST_API-4338CA?style=for-the-badge&logo=flask&logoColor=white)

### Database

![Supabase](https://img.shields.io/badge/Supabase-7C3AED?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-6D28D9?style=for-the-badge&logo=postgresql&logoColor=white)

### Authentication and Security

![Supabase Auth](https://img.shields.io/badge/Supabase_Auth-4F46E5?style=for-the-badge&logo=supabase&logoColor=white)
![JWT](https://img.shields.io/badge/JWT_Sessions-6366F1?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![RLS](https://img.shields.io/badge/Row_Level_Security-7C3AED?style=for-the-badge)

### Storage

![Supabase Storage](https://img.shields.io/badge/Supabase_Storage-8B5CF6?style=for-the-badge&logo=supabase&logoColor=white)

### Reporting

![ReportLab](https://img.shields.io/badge/ReportLab_PDF-4F46E5?style=for-the-badge)
![CSV](https://img.shields.io/badge/CSV_Export-3B82F6?style=for-the-badge)

### AI Integration

![Google GenAI](https://img.shields.io/badge/Google_GenAI-8B5CF6?style=for-the-badge&logo=googlegemini&logoColor=white)

### Development Tools

![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)
![npm](https://img.shields.io/badge/npm-6366F1?style=for-the-badge&logo=npm&logoColor=white)

> [!NOTE]
> ESLint is listed because `eslint.config.js` exists in the repository. The original documentation also uses Netlify as a deployment example; it is not a dependency.

---

## Database Architecture

### Entity Relationship Diagram

```mermaid
erDiagram
    users {
        uuid uid PK
        text email UK
        text full_name
        text role
        boolean profile_complete
        text profile_image_url
    }

    candidate_profiles {
        int id PK
        uuid user_id FK
        text position_applied_for
        jsonb academic_details
        jsonb experience_details
        text resume_url
        text final_verdict
    }

    schedules {
        uuid id PK
        uuid candidate_id FK
        uuid_array evaluator_uids
        text round_type
        text status
        date date
        time start_time
        int duration_minutes
    }

    evaluations {
        uuid id PK
        uuid schedule_id FK
        uuid evaluator_uid FK
        uuid candidate_uid FK
        jsonb quantitative_scores
        jsonb qualitative_comments
        numeric total_score
        numeric total_max_score
        boolean is_complete
    }

    users ||--o| candidate_profiles : "has profile"
    users ||--o{ schedules : "is interviewed in"
    schedules ||--o{ evaluations : "produces"
    users ||--o{ evaluations : "evaluates as evaluator_uid"
    users ||--o{ evaluations : "is evaluated as candidate_uid"
```

### Core Tables

| Table | Primary key | Foreign keys | Important fields |
| :-- | :-- | :-- | :-- |
| **users** | `uid` (uuid) | — | `email` (unique), `full_name`, `role` (admin, principal, professor, student, candidate), `profile_complete`, `profile_image_url` |
| **candidate_profiles** | `id` (serial) | `user_id` → `users.uid` | `position_applied_for`, `academic_details` (jsonb), `experience_details` (jsonb), `resume_url`, `final_verdict` |
| **schedules** | `id` (uuid) | `candidate_id` → `users.uid` | `evaluator_uids` (uuid[]), `round_type`, `status`, `date`, `start_time`, `duration_minutes` |
| **evaluations** | `id` (uuid) | `schedule_id` → `schedules.id`, `evaluator_uid` → `users.uid`, `candidate_uid` → `users.uid` | `quantitative_scores` (jsonb), `qualitative_comments` (jsonb), `total_score`, `total_max_score`, `is_complete` |

### Documented Versus Assumed

| Item | Status |
| :-- | :-- |
| Table names, keys, and listed fields | Documented in the original README |
| Exact column types for `text`, `date`, `time`, `numeric`, `boolean` in the ER diagram | **Assumed** for diagram readability; verify against the real schema |
| `evaluator_uids` as an array without a foreign key constraint | Documented as `uuid[]`; no relational link is drawn because arrays cannot carry one |
| Database trigger creating the `users` row after sign up | Documented |

### Candidate Data Structure

```json
{
  "personal_details": {},
  "academic_details": [],
  "experience_details": [],
  "computer_skills": { "ms_office", "tally", "custom_skills" },
  "languages_known": { "english", "marathi", "hindi", "other" },
  "self_ratings": {},
  "reporting_officers": [],
  "resume_url": "supabase_storage_url"
}
```

### Schedule Configuration

```json
{
  "candidate_id": "uuid",
  "evaluator_uids": ["uuid1", "uuid2"],
  "round_type": "Technical Round",
  "date": "YYYY-MM-DD",
  "start_time": "HH:MM:SS",
  "end_time": "HH:MM:SS",
  "duration_minutes": "calculated",
  "mode": "Online|Offline",
  "location": "meeting_link_or_room",
  "status": "Pending Approval|Scheduled|Completed|Cancelled"
}
```

> [!NOTE]
> The first block above is carried over from the original documentation as a structural outline, not strict JSON.

---

## Evaluation and Analytics

### Interview Rounds

| Round | Focus |
| :-- | :-- |
| **Classroom** | Teaching demonstration assessment |
| **HR** | Cultural fit and behavioural evaluation |
| **Technical** | Domain expertise verification |
| **Final** | Comprehensive review and verdict submission |

### Scoring Mechanism

| Aspect | Detail |
| :-- | :-- |
| Quantitative | Likert scale from 0 to 10 |
| Qualitative | Comment boxes for detailed feedback |
| Time enforcement | Real-time timer, automatic submission on timeout, no pause or resume |
| Immutability | Evaluations cannot be edited after submission |

### Assessment Dimensions

| Dimension | Covers |
| :-- | :-- |
| **Appearance** | Attire, grooming, posture, presentation |
| **Communication** | Verbal skills, listening, non-verbal cues, coherence |
| **Psychometric** | Problem-solving, adaptability, teamwork, leadership, stress management |
| **HR Assessment** | Background verification, cultural fit, work ethic |
| **Technical** | Core skills, problem-solving, code quality, system design |

### Recommendation Thresholds

```mermaid
flowchart LR
    S["Overall score percentage"] --> D{"Score band"}
    D -- "Above 80%" --> R["Recommended"]
    D -- "60% to 80%" --> W["Waitlist"]
    D -- "Below 60%" --> N["Not Recommended"]
```

| Score | Verdict |
| :-: | :-- |
| Above 80% | Recommended |
| 60–80% | Waitlist |
| Below 60% | Not Recommended |

### Hypothetical Evaluation Breakdown

> [!WARNING]
> **Illustrative data only.** The figures below are invented to show how a breakdown could look. They are not real results and do not represent project performance.

```mermaid
pie showData
    title Hypothetical average score per dimension (out of 10)
    "Appearance" : 8
    "Communication" : 7
    "Psychometric" : 6
    "HR Assessment" : 8
    "Technical" : 9
```

---

## API Reference

| Method | Endpoint | Description | Functionality |
| :-: | :-- | :-- | :-- |
| `POST` | `/api/candidate/add` | Add a candidate | Creates a candidate profile and uploads the resume to Supabase Storage. Returns the candidate UID |
| `GET` | `/api/report?candidate_id={uuid}` | Generate PDF report | Aggregates evaluation data and generates a formatted PDF report |
| `GET` | `/api/report/excel?candidate_id={uuid}` | Export CSV | Exports evaluation data as CSV, including scores and comments |
| `POST` | `/api/summarize` | Summarise feedback | Accepts an array of qualitative comments and returns AI-generated summary text |
| `GET` | `/api/test` | Health check | Confirms the API is running |

### Illustrative Examples

> [!WARNING]
> The examples below are **illustrative**. Only the endpoint paths and the `candidate_id` query parameter come from the project documentation. The port and request body formats are not documented, so they are not shown.

```bash
# Health check (replace the host and port with your running backend)
curl http://<backend-host>:<port>/api/test

# PDF report for a candidate
curl -o report.pdf "http://<backend-host>:<port>/api/report?candidate_id=<candidate-uuid>"

# CSV export for a candidate
curl -o report.csv "http://<backend-host>:<port>/api/report/excel?candidate_id=<candidate-uuid>"
```

---

## Installation and Local Setup

### Prerequisites

| Requirement | Version / Detail |
| :-- | :-- |
| Node.js | `>= 20.19.0` |
| Python | `>= 3.8` |
| Supabase project | Project URL and Service Role Key |
| Google GenAI access | Needed for the AI summary feature |

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd v-recruitment
```

### 2. Backend Setup (Flask)

<details open>
<summary><b>Windows PowerShell</b></summary>

```powershell
cd backend
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

If script execution is blocked, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` first.

</details>

<details>
<summary><b>Linux / macOS</b></summary>

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

</details>

### 3. Environment Variables

Create `backend/.env`. A `.env.example` is not included in the repository, so this list covers only what the documentation confirms.

```env
# Confirmed by the backend error message
SUPABASE_URL=your-supabase-project-url
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

> [!IMPORTANT]
> - The Google GenAI key variable name, and any frontend variables read by `supabase.js`, are **not documented**. Check `backend/app.py` and `frontend/src/supabase.js` for the exact names.
> - Never commit `.env` files. The service role key bypasses Row Level Security and must stay on the backend only.

### 4. Start the Backend

```bash
python app.py
```

### 5. Frontend Setup (React and Vite)

Open a second terminal at the repository root.

```bash
cd frontend
npm install
npm run dev
```

Vite prints the local URL in the terminal when it starts.

### 6. Supabase Setup

1. Create a Supabase project.
2. Create the core tables: `users`, `candidate_profiles`, `schedules`, `evaluations`.
3. Add the database trigger that creates a `users` row after sign up.
4. Configure Row Level Security policies for each table.
5. Create a storage bucket named `resumes` and review its permissions (see [Security](#security)).

### 7. Local Testing

```bash
# Check the backend is up
curl http://<backend-host>:<port>/api/test
```

```powershell
# Windows PowerShell equivalent
Invoke-RestMethod -Uri "http://<backend-host>:<port>/api/test"
```

Then sign in through the frontend, complete a profile, and try the scheduling and evaluation flow.

> [!NOTE]
> `check_metrics.py` exists at the repository root, but its purpose is not documented, so it is not described here.

### Troubleshooting

| Issue | Solution |
| :-- | :-- |
| `SUPABASE_URL or SUPABASE_SERVICE_ROLE_KEY is missing` | Verify that `backend/.env` exists with correct values |
| Schedule data fails to load on the Evaluation page | Check RLS policies on the `schedules` table for the user's role |
| Resume upload fails | Verify the `resumes` bucket exists with proper permissions |
| Evaluation form shows "Time Expired" immediately | Verify `schedule.start_time` and `schedule.duration_minutes` are correctly set |
| Analytics shows "No completed evaluations found" | Ensure the `evaluations` table has records where `is_complete = true` |

### Deployment Notes

The original documentation gives these as examples, not as a live deployment:

- **Frontend (Netlify):** build command `npm run build`, publish directory `dist`, environment variables set in the dashboard. `frontend/public/_redirects` is present in the repository.
- **Backend (Heroku, Railway, or Render):** use the Python buildpack, set environment variables, deploy from Git, then update the frontend API URL to the production backend.

---

## Security

| Area | Documented behaviour | Verification needed |
| :-- | :-- | :-- |
| **Supabase Auth** | Handles registration and sign in | Review auth settings in the Supabase dashboard |
| **JWT sessions** | Session management uses JWT tokens | Confirm whether the Flask API validates tokens on each request |
| **Role-based access** | Roles are `admin`, `principal`, `professor`, `student`, `candidate`; profile completion is required before dashboard access | Confirm roles are enforced server-side and not only in the UI |
| **Row Level Security** | Policies are documented per table (below) | Confirm policies are enabled and match the table below |
| **Backend secrets** | `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` are read from `backend/.env` | Ensure `.env` is git-ignored |
| **Resume storage** | `resumes` bucket, 5MB upload limit | The documentation sets the bucket to **public read** |
| **Evaluation immutability** | No edit functionality after submission | Confirm no update path is exposed by the API or RLS |

### Documented RLS Policies

| Table | Policy | Access |
| :-- | :-- | :-- |
| **users** | Authenticated users | Read own profile |
| | Service role | Full CRUD |
| **candidate_profiles** | Admin | Full CRUD |
| | Authenticated | Read access for evaluation purposes |
| **schedules** | Authenticated users | Read assigned schedules |
| | Admin | Full CRUD |
| **evaluations** | Evaluators | Create and read own evaluations |
| | Admin / Principal | Read all evaluations |

### Authentication Flow

```mermaid
sequenceDiagram
    actor U as User
    participant FE as React Frontend
    participant AUTH as Supabase Auth
    participant DB as PostgreSQL

    U->>FE: Register
    FE->>AUTH: Create account
    AUTH->>DB: Trigger creates users row
    U->>FE: Sign in
    FE->>AUTH: Authenticate
    AUTH-->>FE: JWT session
    FE->>DB: Request data (RLS applies)
    Note over FE: Profile completion required before dashboard access
```

> [!CAUTION]
> **Security-sensitive items to review before any real deployment**
> - Public read access on the `resumes` bucket means anyone with a file URL can view a resume. Consider private storage with signed URLs for personal data.
> - The service role key bypasses RLS. Keep it out of the frontend and out of version control.

---

## Project Structure

The tree below preserves the original structure. Image and PDF assets referenced elsewhere in this README are included in `assets/` and marked.

```
v-recruitment
├── backend
│   ├── app.py                         # Flask REST API
│   └── requirements.txt               # Python dependencies
├── check_metrics.py
└── frontend
    ├── eslint.config.js               # ESLint configuration
    ├── index.html                     # Vite HTML entry
    ├── package.json                   # Frontend dependencies and scripts
    ├── public
    │   ├── _redirects                 # Hosting redirect rules
    │   └── vite.svg
    ├── src
    │   ├── App.jsx                    # Root component and routing
    │   ├── assets
    │   │   ├── App_logo.png
    │   │   ├── App_logo2.0.png        # Logo used in this README
    │   │   ├── Dashboard.css
    │   │   ├── IntervieweeForm.css
    │   │   ├── signup_logo.png
    │   │   ├── V-RECRUITMENT_FLOWCHART.pdf   # Referenced flowchart
    │   │   └── *.PNG / *.png          # Screenshots: login, signUp, home-page,
    │   │                              #   approval-page, scheduler, questions,
    │   │                              #   analytics, pdf-results
    │   ├── components
    │   │   ├── AdminDashboard.jsx
    │   │   ├── EvaluationForm.jsx
    │   │   ├── Sidebar.jsx
    │   │   └── StudentDashboard.jsx
    │   ├── index.css
    │   ├── main.jsx                   # React entry point
    │   ├── pages
    │   │   ├── AdminPage.jsx
    │   │   ├── AdvancedAdminPage.jsx
    │   │   ├── AnalyticsDashboardPage.jsx
    │   │   ├── Auth.module.css
    │   │   ├── CompleteProfilePage.jsx
    │   │   ├── EvaluationDisclaimerPage.jsx
    │   │   ├── EvaluationListPage.jsx
    │   │   ├── FacultyPage.jsx
    │   │   ├── HomePage.jsx
    │   │   ├── IntervieweeListPage.jsx
    │   │   ├── LoginPage.jsx
    │   │   ├── PastFeedbackPage.jsx
    │   │   ├── PrincipalPage.jsx
    │   │   ├── SchedulerPage.jsx
    │   │   ├── SignupPage.jsx
    │   │   └── StudentPage.jsx
    │   └── supabase.js                # Supabase client setup
    └── vite.config.js
```

| Path | Purpose |
| :-- | :-- |
| `backend/app.py` | Flask API: candidate creation, report generation, CSV export, AI summarisation, health check |
| `frontend/src/pages/` | Role-specific and workflow pages (admin, principal, faculty, student, scheduler, analytics, evaluation, past feedback, authentication) |
| `frontend/src/components/` | Shared UI: dashboards, evaluation form, sidebar |
| `frontend/src/supabase.js` | Supabase client configuration |
| `frontend/public/_redirects` | Hosting redirect configuration |

---

## Limitations and Roadmap

### Known Limitations

| Limitation | Detail |
| :-- | :-- |
| **No offline support** | The application requires a network connection |
| **No post-submission editing** | Evaluations are immutable once submitted |
| **No concurrent evaluation locking** | Simultaneous evaluation submissions are not restricted |
| **Direct resume upload only** | No integration with external document services |
| **Browser compatibility** | Chrome and Edge are recommended |

### Future Enhancements

- [ ] Email notification system for schedule changes
- [ ] Calendar integration for evaluators
- [ ] Mobile-responsive evaluation interface
- [ ] Batch candidate import via CSV
- [ ] Interview recording integration
- [ ] Automated interview slot suggestions
- [ ] Candidate self-service portal for profile updates and schedule viewing
- [ ] Advanced analytics with trend visualisation and predictive modelling
- [ ] Interview feedback sharing with candidates
- [ ] Integration with external HRMS platforms

---

## Contributors

<table>
  <tr>
    <th>Name</th>
    <th>Email</th>
    <th>LinkedIn</th>
  </tr>
  <tr>
    <td><b>Shrut Patil</b></td>
    <td><a href="mailto:shrut.patil@vit.edu.in">shrut.patil@vit.edu.in</a></td>
    <td><a href="https://www.linkedin.com/in/shrutmpatil/">LinkedIn Profile</a></td>
  </tr>
  <tr>
    <td><b>Shubhan Telang</b></td>
    <td><a href="mailto:shubhan.telang@vit.edu.in">shubhan.telang@vit.edu.in</a></td>
    <td><a href="https://www.linkedin.com/in/shubhan-telang-29b089308/">LinkedIn Profile</a></td>
  </tr>
  <tr>
    <td><b>Siddhi Lad</b></td>
    <td><a href="mailto:siddhi.lad@vit.edu.in">siddhi.lad@vit.edu.in</a></td>
    <td><a href="https://www.linkedin.com/in/lad-siddhi/">LinkedIn Profile</a></td>
  </tr>
</table>

---

<div align="center">

**V-Recruitment Interview Evaluation App**

<sub>[Back to top](#v-recruitment)</sub>

</div>
