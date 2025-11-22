# SepStratify AI: Hybrid Sepsis Risk Stratification

[![Dataset](https://img.shields.io/badge/Dataset-MIMIC--IV-red)](https://physionet.org/content/mimiciv/)
[![Dataset](https://img.shields.io/badge/Dataset-eICU-orange)](https://physionet.org/content/eicu-crd/)
[![Framework](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![LLM](https://img.shields.io/badge/GenAI-Llama--3.1-blue?logo=meta)](https://llama.meta.com/)
[![Inference](https://img.shields.io/badge/Hardware-Groq%20LPU-green)]()

**SepStratify AI** is an advanced clinical decision support system designed to stratify sepsis risk in ICU patients. By bridging deep learning with generative AI, the system acts as a "second opinion" that refines raw algorithmic predictions using semantic clinical reasoning.

> **Affiliation:** Taipei Medical University (TMU) & National Science and Technology Council (NSTC-IIPP).
> **Supervisor:** Prof. Dr. Shabbir Syed Abdul

---

## 🚀 Project Overview
Traditional ICU scoring systems (like SOFA) are often limited by linear thresholds, failing to detect the subtle, non-linear deterioration patterns typical of sepsis.

**The Solution:**
We engineered a **"Semantic Probability Refinement"** engine. Instead of relying solely on numerical probability, our system employs an LLM Agent to "review" the deep learning model's focus. This hybrid approach allows the system to correct false negatives by analyzing the patient's holistic clinical narrative.

**Key Outcomes:**
* **Data Mining:** Extracted and aligned cohorts from **MIMIC-IV** and **eICU** databases.
* **Performance:** Achieved a **12.9% increase in F1-score** compared to standard ResNet baselines.
* **Reliability:** Reduced critical misdiagnosis rates in "Medium Risk" patients by **2.7%**.

---

## 🏗️ System Architecture
The pipeline implements a 4-stage "predict-explain-refine" loop:

![System Architecture](assets/architecture.png)
*Figure 1: High-level data flow integrating temporal feature extraction with LLM-based reasoning.*

### Technical Workflow
1.  **Trajectory Modeling (ResNet1D):**
    * Ingests 24-hour sliding windows of **38 clinical variables** (including vitals and lab panels).
    * Establishes a baseline risk trajectory using temporal convolution.
2.  **Feature Attribution (XAI):**
    * Deploys **Integrated Gradients (IG)** to isolate exactly which physiological changes drove the initial prediction.
3.  **Semantic Refinement Agent:**
    * An agentic **Llama-3.1-8B** (via **Groq LPU**) evaluates the patient profile alongside the IG attributions.
    * It outputs a scalar "correction factor" based on clinical logic.
4.  **Augmented Fusion:**
    * The system fuses the numerical embedding with the semantic correction score to generate the final, calibrated risk tier.

---

## 📊 Evaluation Metrics
The framework was rigorously tested against standard deep learning baselines on the MIMIC-IV cohort. The hybrid model demonstrated superior sensitivity in ambiguous clinical scenarios.

| Metric | Baseline (ResNet1D) | **SepStratify (Hybrid)** | Improvement |
| :--- | :--- | :--- | :--- |
| **Accuracy** | 0.78 | **0.81** | **+2.7%** |
| **Macro F1** | 0.61 | **0.76** | **+12.9%** |
| **AUROC** | 0.90 | **0.92** | **+2.0%** |
*Table 1: Performance impact of the LLM refinement mechanism.*

---

## 💻 Tech Stack
* **Deep Learning:** PyTorch, ResNet1D, Captum (XAI).
* **Generative AI:** Llama-3.1-8B, LangGraph (Agentic Workflow), Groq API.
* **Data Engineering:** PostgreSQL (Large-scale Clinical Mining), Pandas.
* **Deployment:** Docker, Gradio (Decision Support Dashboard).

## 📸 Dashboard Demo
![Clinical Dashboard](assets/zq.gif)
*Figure 2: The decision support interface visualizing real-time risk trajectories and AI-generated clinical context.*

---

## 🔐 Code & Data Policy
**Source Code:**
To maintain research integrity during the peer-review process, the source code is currently stored in a **private repository**.
* **Access:** Recruiters or collaborators may request access for review purposes. Please contact the author directly.

**Data Privacy:**
This study utilizes the **MIMIC-IV** and **eICU** databases. These are restricted-access clinical assets governed by PhysioNet credentialing. No patient data is hosted in this repository.

## ⚖️ Copyright & License
**© 2025 Umar Ali Khan. All Rights Reserved.**

This repository contains the architecture and results of a research project conducted at Taipei Medical University.
* **Strictly Prohibited:** Unauthorized copying, modification, distribution, or use of this content.
* **Citation:** Please refer to the forthcoming publication for the full methodology.
* **Contact:** For collaboration inquiries, please contact the author directly.

---
*Developed during the NSTC International Internship Pilot Program (IIPP) 2025.*