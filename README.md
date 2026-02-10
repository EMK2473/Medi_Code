# MediCode  
**A Medication Management & Interaction Checking System**

## Project Overview
MediCode is a medication management system designed to help users create, update, and maintain personal medication lists while checking for potential drug–drug interactions. The system leverages **openFDA drug label data** to identify and highlight known interactions between medication ingredients and provides direct access to the official source information.

This tool is intended for patients, prescribers, and caregivers—especially those managing multiple prescriptions—who want a quick and reliable way to review medication interactions.

---

## Core Features
- Create, edit, and maintain a personal medication list
- Automatically deduplicate medication ingredients
- Check for known drug–drug interactions using openFDA label data
- Highlight detected interactions between medications
- Display source information directly from openFDA drug labels
- Persist medication list data using **local storage**

---

## Data Source
- **openFDA Drug Label API**
  - Used to retrieve official drug label information
  - Interaction data is derived from documented label sections

---

## Data Persistence
- Medication list data is saved locally using browser local storage
- Allows users to retain medication data between sessions without requiring authentication

---

## Technologies Used
- JavaScript (ES Modules)
- openFDA API
- Browser Local Storage
- HTML / CSS (UI rendering)

---

## How to Run the Project

MediCode is a client-side web application and must be served using a local web server in order to properly load JavaScript ES modules.

### Option 1: Run Using VS Code Live Server (Recommended)

1. Download or clone the repository to your local machine.
2. Open the project folder in **Visual Studio Code**.
3. Install the **Live Server** extension by Ritwick Dey (if not already installed).
4. In VS Code, right-click on `index.html` and select **“Open with Live Server”**.
5. The application will open automatically in your default web browser.

---

### Option 2: Run Using a Local HTTP Server (Alternative)

If Live Server is unavailable, any local HTTP server can be used.

#### Using Python (if installed):
```bash
python -m http.server
```
---

## Group Members
- Wilber Castillo  
- Aqib Akhtar  
- Zachary Sugarman  
- **Eric Keeton**  
- Darell Limtsen  
- Jorge Castillo  

---

## Academic Context
This project was developed as part of a database/software engineering coursework assignment focused on:
- Real-world problem modeling
- Data retrieval from external APIs
- Data normalization and deduplication
- User-managed data persistence
- Clear presentation of sourced results

---

## Disclaimer
MediCode is an academic project and **not a medical diagnostic tool**. Interaction results are based solely on publicly available openFDA label data and should not replace professional medical advice.
