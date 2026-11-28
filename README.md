# SymptoAI

An AI-assisted symptom checker and health information app built with React, Vite, Tailwind CSS, Node.js and Express.

> **Important:** SymptoAI gives **possible explanations and general information only**. It does **not** diagnose conditions, give accuracy percentages, or replace professional medical care. It is an educational prototype and is **not clinically validated**. If you have severe or life-threatening symptoms, call emergency services immediately — in India call **112** (and **108** for ambulance in many states).

---

## What is where

| Folder | Purpose |
|---|---|
| `client/` | React frontend — the pages you see and interact with |
| `server/` | Express backend — safety rules, AI adapter, accounts and data |
| `scripts/` | HTTP smoke test |
| `docs/` | Architecture notes and the phase checklist |

The backend keeps all API keys. The browser only receives a public URL (`VITE_API_BASE_URL`, default `/api`) and never sees a secret. Never put an API key in a `VITE_` variable.

---

## Setup (Windows, PowerShell)

You need **Node.js 20 or newer**.

### 1. Open this folder

```powershell
cd "C:\Users\ISHAN RAY\Downloads\predicta"
```

### 2. Install dependencies

```powershell
npm run install:all
```

This installs the root helper plus the `server/` and `client/` packages.

### 3. Create the backend environment file

```powershell
copy server\.env.example server\.env
```

You can leave the AI key empty. The app then starts in **demo mode** with a deterministic local engine, clearly labelled in the API and the interface.

To use a real model later, edit `server/.env` and set your provider key there only. No frontend change is needed.

### 4. Start both programs

```powershell
npm run dev
```

Open these addresses:

- Frontend: **http://localhost:5173**
- Backend health check: **http://localhost:4000/api/health**

The frontend proxies `/api` calls to the backend. Press `Ctrl + C` in the terminal to stop both.

---

## What you can do in the app

- Describe one or several symptoms with duration, severity and progression.
- Get focused follow-up questions, or skip them if enough is already known.
- Read possible explanations with "why it might match", associated symptoms, missing information and next steps — never a diagnosis or percentage.
- See rule-based urgency levels: emergency, urgent, routine and self-care. Emergency signs bypass analysis and immediately show **112 / 108** guidance.
- Create an account or use **guest mode**, then save a health profile, symptom history and blood reports.
- Upload a PDF/image or paste lab text. Values, units and reference ranges are shown separately from careful interpretations.
- Use the **Medication guide** for general treatment information matched to saved findings, concerns and your profile. It links to source references, requires an acknowledgement before showing information, and never gives doses or start/stop/change instructions.
- Compare up to two history entries and delete any record.
- Generate a downloadable/printable doctor visit summary from selected records.
- Browse plain-language health articles in **Learn**.
- Export your data or delete records/account in **Settings**.

Data is stored in `server/data/store.json` for development. Before any real deployment use a proper database, HTTPS, backups and a published privacy policy.

---

## Testing

### Backend unit tests

```powershell
npm --prefix server test
```

18 tests cover analysis schema output, demo answers, lab parsing (including units and short aliases), report interpretation, emergency detection, urgency levels and medication-guide matching/guardrails.

### HTTP smoke test

With the backend running on port 4000:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\smoke-test.ps1
```

11 checks cover health, emergency bypass, analysis, guest account, profile, history, report parsing, the medication guide, visit summary and education articles.

### Production build

```powershell
npm run build
```

The optimised frontend is written to `client/dist`.

### Dependency audit

```powershell
npm audit
npm --prefix server audit
npm --prefix client audit
```

Both client and server currently report **0 vulnerabilities**.

---

## Safety rules for developers

- Keep API keys in `server/.env` only; `VITE_` variables are public.
- The rule-based emergency check must run **before** any AI call or follow-up question.
- Do not log request bodies containing symptoms or report contents.
- Never present output as a confirmed diagnosis or attach accuracy percentages.
- Always show uncertainty and recommend professional care when appropriate.
- Medication details come from a curated educational library. AI may only rank pre-approved topics; it never writes medicine details, doses or instructions.
- Require acknowledgement and clinician approval before medication information is shown. Never recommend starting, stopping or changing a medicine.
- Do not claim clinical validation.
