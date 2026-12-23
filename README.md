# caresetu-ai
Zero-app WhatsApp post-discharge patient care &amp; escalation assistant powered by Kipps.AI, n8n, and Google Sheets.
# CareSetu AI — Post-Discharge Patient Care & Escalation Assistant

A zero-app, WhatsApp-based post-discharge patient care, medication reminder, and red-flag escalation system built with **Kipps.AI**, **n8n**, and **Google Sheets**.

## Demo & Links
- **Demo Video (YouTube):[** [Paste your YouTube link here]](https://youtu.be/Qb3q_ZbXDsA)
- **Hospital Tracker (Google Sheet):** [CareSetu AI - Post-Discharge Patient Tracker](https://docs.google.com/spreadsheets/d/1CXfa4_zHzI_0hQgzb1985DWjJteQ0r1Hjgd-bop7VLE/edit?usp=sharing)

---

## Problem Statement
After hospital discharge, patients frequently miss medication timings, overlook warning symptoms, or fail to update caregivers in time. Asking elderly or non-tech-savvy patients to download and learn a dedicated mobile app leads to poor adoption.

## Solution
**CareSetu AI** removes app-download friction by using **WhatsApp** as the patient/caregiver interface and **Google Sheets** as a familiar hospital-side dashboard. Behind the scenes, **n8n** and **Kipps.AI** automate onboarding, smart medication reminders, Hinglish/Hindi/English conversations, and urgent caregiver/human-agent escalation.

---

## How We Used Kipps.AI (Dual-Channel Setup)
1. **Kipps CMS / Contacts:** When a new patient is added to the hospital sheet, `WF 2` automatically saves and tags the patient contact inside Kipps Contacts (`onboarded`) for structured lifecycle tracking.
2. **Kipps WhatsApp Agent:**
   - Sends approved interactive templates (*Post-Discharge Care Registration* and *Medication Reminder*) with quick-reply buttons (`Feeling Good`, `Need Help / Pain`, `Call Nurse`, `Taken`, `Remind Later`, `Facing Issue`).
   - Handles multilingual patient replies (**English, Hindi, and Hinglish**).
   - Executes backend agent tools (`caresetu_handle_whatsapp_reply`, `caresetu_caregiver_intake`, and `assign_to_human_agent`) when red-flag symptoms like severe pain (*"tez dard ho raha hai"*) are detected.

---

## Automated Workflow Depth (SAVE → ACTION → FOLLOW-UP)
- **SAVE:** Patient & prescription records stored in Google Sheets (`Patients`, `Medications_Schedule`) and synced/tagged in **Kipps Contacts**. All check-ins and red-flag incidents are logged in `Checkin_Logs` and `Escalations`.
- **ACTION:**
  - `WF 2` — Detects new patient rows and triggers the WhatsApp welcome template.
  - `WF 3` — Sends scheduled medication reminders while automatically skipping `SOS` (as-needed) medicines.
  - `WF 4` — Parses patient replies, detects red-flag symptoms, and triggers urgent caregiver alerts + human handoff.
- **FOLLOW-UP:** Interactive quick-reply confirmation, dose logging (`Taken`), language preference lock, and caregiver/hospital escalation without infinite loops.

---

## Architecture
- **Hospital UI:** Google Sheets (`Patients`, `Medications_Schedule`, `Checkin_Logs`, `Escalations`, `Error_Logs`)
- **Patient / Caregiver UI:** WhatsApp (via Kipps.AI)
- **Backend / Automation:** n8n (`WF 2`, `WF 3`, `WF 4`) + Kipps.AI Agent Tools

*(Add workflow screenshots in the `assets/` folder and embed them here using `![WF2](assets/wf2.png)` for bonus points.)*

---

## Current MVP Scope & Future Roadmap
- **Current MVP:** Hospital-side spreadsheet entry, Kipps CMS contact sync, WhatsApp onboarding, smart reminders (with SOS filtering), Hinglish support, and caregiver/human escalation.
- **Future Scope:** Automated prescription Image/PDF OCR via direct webhook upload, voice-note triage, and EHR/HMIS API integration.
