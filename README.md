# 🧠 Medical NLP System – Physician Notetaker

## 📌 Project Overview  
This project is an AI-based Medical NLP system designed to extract structured medical information from doctor–patient conversations.  
It converts raw conversation transcripts into:

✔ Medical Entities (Symptoms, Diagnosis, Treatment, Prognosis)  
✔ Medical Summary (T5-based Summarization)  
✔ Patient Sentiment & Intent  
✔ SOAP Note (Subjective, Objective, Assessment, Plan)  
✔ Final Structured JSON Report  

This system can help in medical documentation, EHR automation, and clinical data analysis.

---

## 🎯 Objectives

| Task | Description |
|------|-------------|
| Named Entity Recognition | Extract Symptoms, Diagnosis, Treatment, Prognosis |
| Summarization | Convert conversation transcript into concise medical summary |
| Sentiment Analysis | Detect whether patient feels Anxious, Neutral, or Reassured |
| Intent Detection | Identify purpose (Reporting Symptoms / Seeking Reassurance) |
| SOAP Note Creation | Auto-generate Subjective, Objective, Assessment, and Plan |
| JSON Output | Provide structured and ready-to-submit medical report |

---

## 🛠 Technologies Used

| Category | Tools / Models |
|----------|-----------------|
| Programming | Python |
| NLP Libraries | spaCy, Transformers, NLTK |
| Pre-trained Models | T5-small, DistilBERT, en_core_web_sm |
| Frameworks | Jupyter Notebook / Google Colab |
| Data Format | JSON, Text |

---

## 📂 Project Structure

Medical-NLP-Project/
│
├── notebooks/
│ └── medical_nlp_pipeline.ipynb # Main implementation file
│
├── src/
│ ├── ner_extraction.py # Medical entity extraction
│ ├── summarization.py # T5 summarization
│ ├── sentiment_intent.py # Patient sentiment & intent
│ ├── soap_generator.py # SOAP note creation
│
├── README.md # Project documentation
└── requirements.txt # Dependencies


---

## ⚙️ Installation & Setup

```bash
pip install spacy transformers scispacy torch pandas nltk
pip install https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/v0.5.1/en_core_sci_md-0.5.1.tar.gz
python -m spacy download en_core_web_sm