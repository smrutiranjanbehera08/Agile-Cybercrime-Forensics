# Agile Proactive Cybercrime Evidence Analysis Model for Digital Forensics

### A Rule-Based Prototype for Cybercrime Detection, Evidence Analysis and Reporting

---

## 1. Project Overview

The **Agile Proactive Cybercrime Evidence Analysis Model** is a web-based prototype designed to demonstrate a structured workflow for analysing network traffic records and identifying potentially suspicious activities.

The system accepts network-flow data in CSV format, evaluates records using predefined security indicators, calculates risk scores, identifies suspicious records, extracts relevant evidence and generates an analysis report.

The main objective is to demonstrate how a structured and explainable forensic analysis workflow can support the identification and examination of potential cyber threats.

## 2. Project Objectives

- Analyse network traffic records using predefined security indicators.
- Identify potentially suspicious network activities.
- Calculate risk scores for individual records.
- Extract and organise suspicious evidence.
- Generate recommendations based on the analysis.
- Perform a basic evidence-support check.
- Produce a downloadable forensic analysis report.
- Demonstrate an explainable and systematic digital forensic workflow.

## 3. System Features

| Feature | Description |
|---|---|
| CSV Upload | Upload network-flow records for analysis. |
| Sample Dataset | Load synthetic records for demonstration. |
| Risk Assessment | Calculate risk scores using predefined rules. |
| Threat Classification | Categorise records as Low, Medium or High risk. |
| Evidence Extraction | Identify and display suspicious records. |
| Recommendation Engine | Display recommendations based on detected indicators. |
| Evidence Validation | Perform a basic evidence-support check. |
| Report Generation | Generate and download the analysis report. |

## 4. System Architecture

The proposed prototype follows a sequential forensic analysis workflow consisting of eight major stages.

### Architecture Diagram

![System Architecture Diagram](./system_architecture_diagram.png)

### Explanation of Architecture

1. **Data Collection:** Upload network-flow CSV files or load sample records.
2. **Data Processing:** Read, validate and prepare the available network records.
3. **Risk Analysis Engine:** Evaluate records using predefined security indicators.
4. **Threat Classification:** Classify records into High, Medium or Low risk.
5. **Evidence Extraction:** Identify and display suspicious records.
6. **Evidence Support Check:** Perform a basic relevance and evidence-support check.
7. **Recommendation Engine:** Generate suitable security recommendations.
8. **Report Generation:** Generate and download the forensic analysis report.

## 5. Working Methodology

The system performs the following five major workflow stages:

### Stage 1: Data Collection
The user uploads a CSV file containing network-flow records or loads the sample dataset.

### Stage 2: Data Processing
The application reads the records and identifies available network-related attributes.

### Stage 3: Risk Analysis
Each record is evaluated against predefined rules. The system calculates a risk score based on suspicious indicators.

### Stage 4: Threat Classification
The calculated score is used to classify the record into one of three categories:

- High Risk: Score greater than or equal to 60.
- Medium Risk: Score from 30 to 59.
- Low Risk: Score below 30.

### Stage 5: Evidence Extraction and Reporting
Suspicious records are displayed with their risk indicators. The system provides recommendations, performs a basic evidence-support check and generates a downloadable report.

## 6. Risk Scoring Algorithm

The current prototype uses an explainable rule-based scoring algorithm.

| Network Indicator | Condition | Score |
|---|---|---:|
| High network rate | rate > 1000 | +30 |
| High source packets | spkts > 100 | +15 |
| High source bytes | sbytes > 50000 | +15 |
| High connection count | ct_srv_src > 20 | +20 |
| Low TTL value | 0 < sttl < 20 | +10 |
| No destination packets | spkts > 0 and dpkts = 0 | +10 |

### Risk Score Formula

`Risk Score = Sum of all satisfied rule scores`

The final score is capped at 100.

### Classification Logic

```text
IF score >= 60:
    Risk = HIGH

ELSE IF score >= 30:
    Risk = MEDIUM

ELSE:
    Risk = LOW
```

The algorithm is transparent and allows users to understand which indicators contributed to a record's risk score.

## 7. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Web application structure |
| CSS3 | User interface and styling |
| JavaScript | Data processing and analysis logic |
| CSV | Network-flow data input |
| Git | Version control |
| GitHub | Source code hosting |

## 8. Project Directory Structure

```text
Agile-Cybercrime-Forensics/
│
├── index.html
│   └── Main web application
│
├── README.md
│   └── Project documentation
│
├── ALGORITHM.md
│   └── Risk scoring algorithm and methodology
│
└── system_architecture_diagram.png
    └── System architecture diagram
```

## 9. Installation and Execution

The application runs directly in a modern web browser. No backend server or additional software installation is required.

### Steps to Run Locally

**Step 1:** Clone the repository.

```bash
git clone https://github.com/smrutiranjanbehera08/Agile-Cybercrime-Forensics.git
```

**Step 2:** Open the project folder.

```bash
cd Agile-Cybercrime-Forensics
```

**Step 3:** Open `index.html` in Chrome, Firefox, Edge or Safari.

**Step 4:** Click **Load Sample Records** to load demonstration data.

**Step 5:** Click **Run Forensic Analysis** to execute the analysis.

**Step 6:** Upload your own compatible CSV file to test additional records.

## 10. Dataset Information

The prototype includes synthetic sample records for demonstrating its functionality.

Users can also upload their own compatible CSV files containing network-flow attributes such as:

- rate
- spkts
- sbytes
- ct_srv_src
- sttl
- dpkts

The application uses available columns to evaluate the records. Missing fields may affect which scoring rules can be applied.

**Note:** The included sample data is synthetic and is not an official UNSW-NB15 dataset.

## 11. Project Limitations

- The current implementation uses predefined rule-based scoring.
- It does not contain a trained machine-learning model.
- It does not implement the original paper's T5, BLOOM or GPT-Neo pipeline.
- It does not claim to reproduce the research paper's reported accuracy results.
- Its evidence-support check is a basic demonstration, not a complete forensic validation or chain-of-custody system.
- The application currently operates locally in the browser and does not use a backend database.

## 12. Future Enhancements

- Integration of machine-learning-based cybercrime detection.
- Implementation and evaluation of the proposed language-model pipeline.
- Integration with recognised cybersecurity datasets such as UNSW-NB15.
- Advanced digital evidence correlation and validation.
- Secure backend and database integration.
- User authentication and role-based access.
- Improved forensic reporting and visual analytics.
- Evaluation using precision, recall, F1-score and accuracy.

## 13. Expected Outcome

The expected outcome is a functional demonstration platform that illustrates how network-flow records can be processed, assessed, classified and converted into structured forensic reports.

The prototype provides an explainable foundation for further research and development of proactive cybercrime evidence analysis systems.

## 14. Academic Scope and Disclaimer

This repository contains a student-developed demonstration prototype based on a rule-based approach to cybercrime evidence analysis.

It demonstrates the proposed workflow but is not a complete reproduction of the research paper's original language-model-based implementation. No published research accuracy figures are claimed for this prototype.

The system is intended for academic demonstration and research purposes.

## 15. GitHub Repository

**Repository:** [Agile-Cybercrime-Forensics](https://github.com/smrutiranjanbehera08/Agile-Cybercrime-Forensics)

**Project Title:** Agile Proactive Cybercrime Evidence Analysis Model for Digital Forensics

**Project Type:** Academic Research and Software Prototype

## 🚀 Live Project Demo

**[Click Here to Open the Live Website](https://smrutiranjanbehera08.github.io/Agile-Cybercrime-Forensics/)**

Explore the working Cybercrime Forensics prototype.

---

*For educational and research purposes only.*
