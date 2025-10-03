# Clinical NLP Fine-Tuning & Quality Assessment

## Project Overview
This project demonstrates the **fine-tuning of QA and NER models on clinical notes** with evaluation against custom rubrics. Building on a previous NLP pipeline, the workflow includes generating synthetic clinical notes, creating QA pairs, and annotating entities for relation extraction.  

The goal is to showcase **end-to-end clinical NLP fine-tuning and quality assessment** using domain knowledge as a biotechnologist, while demonstrating workflow reproducibility and evaluation methodology.

---

## Data Preparation
- **Synthetic clinical notes**: 15 JSON-formatted notes created for this project.  
- **NER annotations**: Entities and relations labeled using domain knowledge.  
- **QA dataset**: Questions generated from synthetic notes with answers span-selected in Label Studio.  
- **Annotation approach**: Self-curated based on biotechnological and clinical knowledge (no formal annotation guidelines).  

---

## Models
- **NER**: BioBERT fine-tuned for entity recognition.  
- **QA**: BERT fine-tuned for question-answering.  
- **Training**: CPU-based fine-tuning using the synthetic dataset.  

---

## Evaluation
- **Metrics**:  
  - QA: Exact Match (EM), F1 score, per-question CSV outputs.  
  - NER: Precision, Recall, F1, per-entity CSV outputs.  
- **Results snapshot**:  
  - QA EM: 0.0, F1 ≈ 9.5  
  - NER F1: ≈ 0.018 overall  
- **Evaluation files**:  
  - `/rubrics/qa_eval_results.csv`  
  - `/rubrics/ner_eval_results.csv`  

---

## Limitations & Considerations
1. **Synthetic Data**  
   - Synthetic notes do not capture full real-world variability.  
   - Models may overfit to generated patterns and struggle to generalize.  

2. **Annotation Approach**  
   - Self-curated labeling without formal guidelines may introduce inconsistencies.  
   - Some entity labels triggered seqeval warnings (e.g., Symptom, Procedure) due to formatting differences.  

3. **Small Dataset**  
   - Only 15 notes were used for training and evaluation, limiting statistical reliability.  
   - Tokenization mismatches and subword splits further affected exact span matching.  

4. **Computational & Time Constraints**  
   - Fine-tuning performed on CPU due to hardware limitations.  
   - Short project timeline (7 days) limited hyperparameter tuning and iterative improvements.  

**Summary:**  
Despite these constraints, this project demonstrates **a complete workflow for clinical NLP fine-tuning and evaluation**, from synthetic note generation to per-question/entity assessment. The focus is on **learning, workflow reproducibility, and methodological rigor** rather than production-level performance.

---

# Project Structure

01_Data/  
02_Rubrics/  
03_Models/  
04_Notebooks/  
README.md  


---

## Takeaways
- Successfully applied **domain knowledge to NLP model fine-tuning**.  
- Demonstrated **end-to-end workflow**: data preparation → fine-tuning → evaluation.  
- Learned the impact of **dataset size, annotation consistency, and tokenization** on model performance.  
- Prepared **reproducible pipeline and evaluation artifacts** for portfolio presentation.

## 📬 Contact

- **Name:** Azka Maryam  
- **Email:** [azkamaryam0806@gmail.com] 
- **LinkedIn:** [Azka Maryam](https://www.linkedin.com/in/azka_maryam-55582b26a)   

