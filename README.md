# Campus-Helpdesk-AI
AI-powered student helpdesk assistant using NLP, semantic search and RAG
# 🎓 Campus Helpdesk AI

### AI-Powered Student Support and FAQ Assistant

## 📌 Project Overview

Campus Helpdesk AI is an AI-powered student support assistant developed using Natural Language Processing (NLP) and modern machine learning techniques.

The project aims to help students find relevant information about common campus-related enquiries through automated text classification, semantic FAQ retrieval, and Retrieval-Augmented Generation (RAG).

This project was developed as part of an AI Hands-On Workshop.

## 🎯 Project Objectives

- Understand and apply fundamental AI concepts.
- Classify student helpdesk enquiries into relevant support categories.
- Retrieve relevant FAQ information using semantic similarity.
- Implement transformer-based text classification.
- Explore Retrieval-Augmented Generation (RAG).
- Generate answers using a Large Language Model (LLM).

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Hugging Face Transformers | NLP and classification |
| BART Large MNLI | Zero-shot classification |
| Sentence Transformers | Semantic FAQ search |
| DistilBERT | Fine-tuned text classification |
| Groq API | Language model integration |
| Gradio | Chat interface development |
| Pandas | Dataset processing |
| Scikit-learn | Model evaluation |

## 📂 Project Structure

```text
Campus-Helpdesk-AI/
│
├── README.md
├── requirements.txt
│
├── 01_hw_campus_helpdesk_sankalpa_2024s20936.ipynb
│
├── docs/
│   ├── helpdesk_tickets.csv
│   └── helpdesk_faq.csv
│
├── screenshots/
│   ├── fine_tuned_confusion_matrix.png
│   ├── dataset_loading_and_overview.png
│   └── ai_model_initialization.png
│
└── report/
    └── Campus_Helpdesk_AI_Project_Report.pdf
```

## ⚙️ Main Features

### 1. Zero-shot Classification
Uses a pretrained BART model to classify student enquiries into appropriate support categories.

### 2. Semantic FAQ Search
Uses Sentence Transformers to convert questions into embeddings and identify relevant FAQ entries through similarity search.

### 3. Fine-tuned Text Classification
Uses DistilBERT to develop a classification model trained on the sample helpdesk ticket dataset.

### 4. Retrieval-Augmented Generation (RAG)
Retrieves relevant FAQ information and supplies it to a language model to generate context-based answers.

### 5. Language Model Integration
Integrates the Groq API to generate responses using a language model.

## 📊 Project Outputs

The project includes:

- Dataset loading and exploration.
- Zero-shot classification results.
- Semantic FAQ retrieval results.
- Fine-tuned model evaluation.
- Confusion matrix visualisation.
- RAG-based question-answering examples.

See the `screenshots/` folder for selected outputs.

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open the notebook using Google Colab.
3. Upload or provide access to the required CSV datasets.
4. Install the required Python libraries.
5. Execute the notebook cells in order.
6. Configure your Groq API key securely using Colab Secrets before running the LLM integration section.

## 📁 Dataset Information

The project uses two sample datasets:

- `helpdesk_tickets.csv`
- `helpdesk_faq.csv`

The sample dataset contains student enquiries from six support categories:

- Examinations
- Finance
- Hostel
- IT Services
- Library
- Registration

**Note:** These are illustrative workshop datasets. Their information, rules and procedures are not verified official university policies.

## 🔮 Future Improvements

- Expand the FAQ knowledge base.
- Improve answer accuracy and source grounding.
- Integrate verified institutional information.
- Improve the conversational user interface.
- Add more student-support categories.
- Explore secure real-world deployment.

## 👨‍💻 Author

**Sankalpa Munasinghe**

AI | Machine Learning | Data Science | Python

---

*Developed as an AI Hands-On Workshop Project.*
