# AI Governance & Privacy Audit: Tactiq
By **Ethicsana** | Lead Auditor: Sana Hameed

##  Executive Summary
* **The Problem:** Tactiq processes real-time enterprise conversation data across browser extensions and platforms, introducing operational risks regarding API data sharing and third-party LLM training access.
* **The Framework:** Performed a comprehensive risk and governance audit mapped against **ISO/IEC 42001** parameters, **GDPR** mandates, and corporate data security protocols.
* **The Solution:** Analyzed Tactiq's architecture, data flows, and workspace security settings to identify where corporate data is safe and where tighter administrative guardrails are required.
* **The Impact:** Prevents proprietary corporate conversations from being ingested into public AI models, ensuring enterprise compliance and preserving data sovereignty.

* # Tactiq.io AI Governance & Privacy Audit

## Project Overview
This repository contains a real-time, black-box algorithmic audit and compliance review of **Tactiq.io**, an AI-powered meeting transcription and summarization tool. The objective of this audit is to independently verify data privacy pipelines, evaluate third-party LLM data retention risks (OpenAI Enterprise API), and map infrastructure security against international standards like **ISO 42001** and **SOC-2 Type II**.

## Key Deliverables
* **AI System Inventory & Architecture Mapping**
* **Regulatory Compliance Matrix (GDPR / EU AI Act alignment)**
* **Active Risk Register & Residual Risk Mitigation Evaluation**


## Section 1: AI System Inventory & Architecture Validation
Based on verified public documentation and API policies, the system architecture for Tactiq.io is mapped as follows:

* **AI Subsystem Integration:** Tactiq utilizes OpenAI’s Enterprise API (not the consumer-facing ChatGPT interface) for meeting transcription and summarization.
* **Data Pipelines:** Text transcripts are routed via API to Large Language Models (LLMs) for natural language processing (NLP).
* **Existing Compliance Certifications:** Tactiq holds a verified **SOC-2 Type II** attestation, confirming robust infrastructure security controls.


## Section 2: Audit Evidence & Compliance Mapping

| Governance Control Domain | Auditor Discovery / Evidence | Compliance Status | Regulatory Alignment |
| :--- | :--- | :--- | :--- |
| **Data Retention & Training Risk** | OpenAI API policy explicitly states that data submitted via the enterprise API is **never** used to train models or improve services. | **Compliant / Low Risk** | EU AI Act (Data Governance), GDPR |
| **Data Confidentiality** | SOC-2 Type II certification ensures industry-standard encryption and strict access controls for meeting data. | **Compliant / Verified** | ISO 42001 (Control Domain A.8) |


## Section 3: Risk Register & Residual Risk Evaluation

| Risk ID | System Component | Identified Risk | Discovered Controls | Residual Risk Rating |
| :--- | :--- | :--- | :--- | :--- |
| **RSK-TAC-001** | LLM Processing (OpenAI API) | **Third-Party Data Leakage:** Sensitive corporate meeting minutes being absorbed into public AI models. | Enterprise API Terms block data ingestion for training purposes. | **Low Risk** |
| **RSK-TAC-002** | Transcript Storage | **Unauthorized Access:** Data breach exposing confidential meeting texts to unverified users. | SOC-2 Type II security frameworks mandate end-to-end encryption. | **Low Risk** |
