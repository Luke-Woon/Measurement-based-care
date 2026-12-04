# Psychiatric Outpatient Questionnaires & Clinical Scoring

**Jabatan Psikiatri, Hospital Canselor Tuanku Muhriz (HCTM) • Universiti Kebangsaan Malaysia (UKM)**  
*Outpatient Questionnaires, Forms & Rating Scales (Schedule v5.2)*

A self-contained, zero-backend, bilingual (**English** & **Bahasa Melayu**) measurement-based care web application for outpatient psychiatric consultations at HCTM / UKM. It supports both **Clinician Mode** (preselecting questionnaires, generating patient links/QR codes, live scoring, safety alerts, and EMR note generation) and a distraction-free **Patient Portal** (`?assign=` & `?result=` URL handoff with direct email return).

## Key Features

* **Dual Clinician & Patient Portal Modes:**
  * **Clinician Mode:** Configure **Language** (`1A`), **Visit Type** (`1B`: *New Case* vs *Follow-Up*), **Multi-Select Follow-Up Conditions** (`1C`: *Bipolar*, *ADHD*, *Depression*, *Anxiety*, *Schizophrenia*), and optional add-ons. Optionally enter a **Doctor / Clinic Email** to pre-address the patient's return email.
  * **Patient Mode (`?assign=`):** Opens a clean, locked patient interface displaying only the clinician-preselected questionnaires (without clinical severity cutoffs or EMR panels), while letting patients toggle between **English** and **Bahasa Melayu**.
* **Serverless Patient-to-Clinician Return Handoff (`?result=`):**
  * Upon completion, patients tap **Complete & Send to Clinician** to generate a return URL and QR code encoding their responses and calculated scores.
  * Patients can tap **Send via Email** (pre-addressed to the clinician's email if provided), copy the return link, show the QR code, or hand the clinic tablet directly back to the doctor.
  * Clinicians can open the `?result=` link directly or paste it into **Paste Returned Patient Link / Response Code** to auto-populate all scores, interpretations, and EMR notes.
* **Real-Time Scoring & Clinical Safety Alerts:**
  * Automatically calculates subscale totals, domain means, shaded threshold counts, and severity interpretations.
  * Prominently flags elevated suicide/self-harm risk (**PHQ-9 Item 9 > 0** or **SBQ-R ≥ 7**) prior to discharge.
* **One-Click EMR Export & Print Support:** Generates a structured plain-text summary ready to copy into Electronic Medical Records (**Copy Clinical Note for EMR**) or print/save as PDF.
* **Zero-Server Privacy & Mobile-Friendly:** Runs 100% client-side in the browser—zero patient identifiers or clinical answers are stored on external servers or databases.

## Included Clinical Instruments & Schedule Mapping

### 1. New Case Baseline Pack
* **PHQ-9** (*Patient Health Questionnaire-9* / *Soal Selidik Kesihatan Pesakit-9*) — English & Bahasa Melayu
* **GAD-7** (*Generalized Anxiety Disorder-7* / *Soal Selidik Gangguan Kebimbangan Umum-7*) — English & Bahasa Melayu
* **WHODAS 2.0 (12-Item + H1–H3 Days)** (*WHO Disability Assessment Schedule 2.0*) — English & Bahasa Melayu
* **MDQ** (*The Mood Disorder Questionnaire* — Patient Self-Report in EN/BM, or Informant/Relative version in EN)
* **SBQ-R** (*Suicide Behaviors Questionnaire-Revised*)

### 2. Follow-Up Pathways (Multi-Select Enabled)

| Follow-Up Condition | Core Scales Included | Optional / Periodic Add-Ons |
| :--- | :--- | :--- |
| **Bipolar** | `PHQ-9`, `GAD-7`, `PGIC`, `PMQ-9` | `HCL-32` (if never done before), `ASRS-v1.1` (when bipolar is stable) |
| **ADHD** | `PHQ-9`, `GAD-7`, `PGIC`, `ASRS-5` *(or `ASRS-v1.1`)* | `WFIRS-S` (every 6–12 months for functional impairment) |
| **Depression** | `PHQ-9`, `GAD-7`, `PGIC` | `GDS-15` (if elderly / older adult) |
| **Anxiety** | `GAD-7`, `PHQ-9`, `PGIC` | `GDS-15` (if elderly / older adult) |
| **Schizophrenia** | `PGIC` | `PHQ-9` & `GAD-7` (optional), `WHODAS 2.0` (every 6–12 months) |

## Validated Cutoffs & Scoring Reference

* **PHQ-9 (`0–27`):** `0–4` Minimal • `5–9` Mild • `10–14` Moderate • `15–19` Moderately Severe • `20–27` Severe *(Flags Item 9 > 0)*.
* **GAD-7 (`0–21`):** `0–4` Minimal • `5–9` Mild • `10–14` Moderate • `15–21` Severe.
* **PGIC (`1–7`):** `1–4` No significant change • `5–7` Significant favorable change *(≥2-point change from prior visit is clinically significant)*.
* **ASRS-v1.1 (`18 items`):** Part A (Q1–Q6) `≥ 4` marks in shaded threshold boxes = highly consistent with adult ADHD.
* **ASRS-5 (`0–24`):** `≥ 14` indicates a positive DSM-5 adult ADHD screen.
* **MDQ:** Positive screen requires `≥ 7` "Yes" responses on Q1 + "Yes" on Q2 (co-occurrence) + "Moderate" or "Serious" problem on Q3.
* **SBQ-R (`3–18`):** `≥ 7` (general adult) or `≥ 8` (psychiatric inpatient) indicates elevated suicide risk.
* **PMQ-9 (`0–27`):** `0–4` Minimal • `5–7` Mild elevation • `8–14` Moderate • `≥ 15` Marked manic symptoms.
* **HCL-32 (`0–32`):** `≥ 14` "Yes" responses indicates hypomanic features.
* **GDS-15 (`0–15`):** `≥ 5` suggests geriatric depression *(with reverse scoring on items 1, 5, 7, 11, and 13)*.
* **WHODAS 2.0 (`12 items, 0–48`):** Simple sum disability score (`0–100%`) plus H1–H3 impairment days over the past 30 days.
* **WFIRS-S (`7 domains`):** Computes per-domain and overall count of items scored `2` or `3`, Total Score, and Mean Score (excluding `N/A`).

## Repository Structure & Deployment

This project is built as a single static HTML file (`index.html`) using Tailwind CSS via CDN and vanilla JavaScript—no build tools, servers, or databases are required.

```text
.
├── index.html    # Complete self-contained application (Clinician & Patient portals, scoring engine)
└── README.md     # Project documentation and clinical reference
