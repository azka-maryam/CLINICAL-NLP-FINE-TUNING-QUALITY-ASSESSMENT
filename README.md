# 🧠 Clinical NLP Fine-Tuning & Quality Assessment

## Project Overview
This project demonstrates the **fine-tuning and evaluation of QA and NER models on synthetic clinical notes**, using **AI-assisted workflows executed in Jupyter Notebook**.  
While the code components were generated with the support of **AI tools (ChatGPT)**, the **workflow design, methodology decisions, data preparation, and result validation** were fully conceptualized and managed by me.

The goal was to build an **end-to-end reproducible clinical NLP fine-tuning and quality assessment pipeline**, showcasing domain understanding as a biotechnologist and practical use of medical NLP evaluation methods.

---

## 🧩 Data Preparation
- **Synthetic Clinical Notes** – 15 JSON-formatted notes created specifically for this project.  
- **NER Annotations** – Entities and relations labeled using biomedical domain knowledge.  
- **QA Dataset** – Question-answer pairs generated from synthetic notes and annotated in Label Studio.  
- **Annotation Logic** – Self-curated based on clinical understanding rather than formal guidelines.

> 🧠 Focus: Applying clinical interpretation and logical annotation consistency rather than rule-based labeling.

---

## ⚙️ Models & Training
- **NER Model** – BioBERT fine-tuned for clinical entity recognition.  
- **QA Model** – BERT fine-tuned for question answering.  
- **Training Setup** – CPU-based fine-tuning using a small synthetic dataset executed in Jupyter.  
- **AI Assistance** – Python scripts were generated using ChatGPT to implement and automate workflow steps.

> 🔍 My contribution involved pipeline design, experiment setup, metric validation, and interpreting model outputs.

---

## 📊 Evaluation
- **Metrics**
  - QA: Exact Match (EM), F1 score (per-question analysis).  
  - NER: Precision, Recall, F1 (per-entity evaluation).  
- **Results Snapshot**
  - QA EM: 0.0 | F1 ≈ 9.5  
  - NER F1: ≈ 0.018 overall  
- **Evaluation Files**
  - `/rubrics/qa_eval_results.csv`  
  - `/rubrics/ner_eval_results.csv`  

---

## ⚠️ Limitations & Considerations
1. **Synthetic Dataset**  
   - Limited diversity compared to real clinical notes.  
   - Models may overfit synthetic language patterns.  

2. **Annotation Method**  
   - Self-defined schema introduced minor label inconsistencies.  
   - Some entity tags triggered `seqeval` warnings due to formatting.  

3. **Dataset Size**  
   - Only 15 notes were available, reducing statistical confidence.  
   - Tokenization and subword splits affected span matching accuracy.  

4. **Hardware & Time Constraints**  
   - Training was performed on CPU, limiting iteration cycles.  
   - The entire project was completed within a 7-day timeline.

> Despite these constraints, the project successfully demonstrates **workflow reproducibility, evaluation design, and biomedical NLP understanding**.

---

## 📁 Project Structure

01_Data/
02_Rubrics/
03_Models/
04_Notebooks/
README.md

yaml
Copy code

---

## 🎯 Key Takeaways
- Applied **biomedical knowledge** to NLP fine-tuning tasks.  
- Designed and executed an **AI-assisted Jupyter-based NLP pipeline**.  
- Learned the effect of **dataset scale and annotation quality** on model results.  
- Built a **reproducible fine-tuning and evaluation framework** suitable for portfolio demonstration.  

---

## 📬 Contact

**Name:** Azka Maryam  
**Email:** [azkamaryam0806@gmail.com](mailto:azkamaryam0806@gmail.com)  
**LinkedIn:** [Azka Maryam](https://www.linkedin.com/in/azka_maryam-55582b26a)

---
