# ISO/IEC 27001:2022 Cloud Gap Assessment & Statement of Applicability (SoA)

## Project Overview
A console-driven **ISO/IEC 27001:2022 Gap Assessment and Statement of Applicability (SoA)** portfolio project modelled for **NovaPay Cloud Technologies Pvt. Ltd.** — a B2B FinTech SaaS startup in Bengaluru hosted on **AWS (`ap-south-1`, Mumbai Region)**.

This project demonstrates how a Cloud Compliance Analyst evaluates organisational and cloud controls against ISO/IEC 27001:2022 Clauses and Annex A controls, applies the **AWS Shared Responsibility Model**, and builds a prioritised remediation roadmap.

## Frameworks Covered
- **ISO/IEC 27001:2022** (Clauses 4–10 & Annex A Controls)
- **India DPDP Act, 2023** & **CERT-In Directions (April 2022)** (Legal Register integration)
- **AWS Cloud Security** (`ap-south-1` Mumbai Region)

## Deliverable Included
- **`Project1_ISO27001_2022_Gap_Assessment_and_SoA.xlsx`**
  1. **`Executive_Summary`** — Document control metadata, auto-calculated gap severity KPIs (`COUNTIF` formulas), and an embedded *Identified Gaps by Severity* chart.
  2. **`Gap_Assessment_Matrix`** — 9 core gaps mapped across Expected State vs. Current State, Severity (Critical / High / Medium), AWS/Org remediation actions, Owners, and status dropdowns.
  3. **`SoA_Shared_Responsibility`** — Representative Statement of Applicability distinguishing **Customer-Managed** controls vs. **AWS-Inherited** physical/datacenter controls (referencing AWS Artifact SOC 2 Type II & ISO 27001 reports).
  4. **`AWS_Evidence_Checklist`** — Audit evidence tracker covering IAM, S3, KMS, VPC, CloudTrail, AWS Config, Security Hub, and AWS Artifact.

## Key Findings Highlighted
- **Access Governance (`A.5.15`, `A.8.2`):** Permanent `AdministratorAccess` replaced with IAM Identity Center (SSO) and least-privilege roles.
- **Logging (`A.8.15`):** Single-region trail upgraded to multi-region **CloudTrail** with Log File Validation and **S3 Object Lock** (180–365 days).
- **Network Security (`A.8.20`, `A.8.22`):** Unrestricted `0.0.0.0/0` SSH (Port 22) access removed in favour of **AWS SSM Session Manager**.
- **Data Residency (`A.5.23`):** Region restrictions enforced via **AWS Organizations SCP** targeting `ap-south-1`.

## How to Use
Open the `.xlsx` workbook in Microsoft Excel or Google Sheets to filter gaps by severity, update remediation statuses via dropdowns, and track audit evidence collection.
