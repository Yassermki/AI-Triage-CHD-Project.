# AI-Triage-CHD-Project

A decision-support AI tool for triaging Congenital Heart Disease (CHD) in resource-limited settings. Building AI course project.

## Summary
This project aims to develop a decision-support AI tool that assists healthcare workers in resource-limited settings to triage pediatric patients for potential Congenital Heart Disease. By leveraging clinical data and digital auscultation/echocardiography indicators, the tool helps prioritize patients needing urgent specialized care.

## Background
* **The Problem**: Congenital Heart Disease is a leading cause of infant mortality in developing regions. Many cases go undiagnosed due to a lack of specialized pediatric cardiologists and limited access to diagnostic imaging tools.
* **Motivation**: My research focuses on global health metrics and cardiovascular modeling. This project is a direct extension of my work in resource-limited Southeast Asia development research.
* **Importance**: Early triage can significantly reduce morbidity and mortality rates by ensuring that high-risk infants receive timely interventions.

## How is it used?
* **Context**: The tool is designed to be used in primary healthcare clinics and remote community centers where a pediatric cardiologist is not available.
* **Users**: General practitioners, nurses, and community health workers.
* **Process**: 
  1. The healthcare worker inputs basic clinical indicators (age, symptoms, pulse oximetry, etc.) into the mobile-based interface.
  2. The AI model analyzes these inputs to categorize the patient's risk level.
  3. The system generates a triage recommendation: "Urgent Referral," "Routine Follow-up," or "No Immediate Concern."

## Data sources and AI methods
* **Data Sources**: The model is intended to be trained on clinical datasets comprising echocardiography results and patient demographics. 
* **AI Techniques**: 
    * The project employs Logistic Regression for initial risk scoring.
    * Convolutional Neural Networks (CNNs) are proposed for the classification of digital heart sound recordings and basic echocardiographic imagery.

## Challenges
* **Data Privacy**: Handling sensitive patient data requires robust encryption and compliance with medical data regulations.
* **Generalizability**: The model’s performance may vary across different geographical populations; therefore, local validation is crucial.
* **Limitations**: This tool is for decision support only and cannot replace a definitive diagnosis by a qualified cardiologist.

## What next?
* Future iterations will focus on integrating real-time telemetry from portable, low-cost ultrasound devices.
* I aim to expand the model to include more diverse datasets to improve accuracy in varied resource-limited clinical environments.

## Acknowledgments
* This project is inspired by my collaboration with the Global Burden of Disease Collaborator Network and the research conducted for my recent manuscripts on telecardiology and digital health implementation.
