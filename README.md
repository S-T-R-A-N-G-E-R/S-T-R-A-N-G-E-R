# Swapnil Roy

Machine Learning Engineer building LLM document AI for insurance and healthcare: OCR, classification, extraction and RAG on locally hosted open-source models.

### What I'm working on

At **Connect and Heal** I led ML development of a production medical-claims OCR pipeline. Moving it from Ollama (~1.5 min/page) to vLLM-served Gemma 4 with async batching took it to **200 pages/min, about 300x the throughput**. I also build the ML behind document classification, field extraction, a RAG chatbot for claim adjudicators and a payout/reject recommender that raises fraud flags.

### Selected work

| Project | What it does | Stack |
|---|---|---|
| [MedQuest](https://github.com/S-T-R-A-N-G-E-R/MedQuest) | Local RAG chatbot over medical PDF, Word, CSV, JSON and TXT files | LangChain, FAISS, Ollama (llama3:8b), Streamlit |
| [hiring_pred_shap_CF](https://github.com/S-T-R-A-N-G-E-R/hiring_pred_shap_CF) | Hiring prediction with SHAP explanations and DiCE counterfactuals; code for the IDSCS 2025 paper | Random Forest, SHAP, DiCE, Streamlit |
| [churn_prediction_app](https://github.com/S-T-R-A-N-G-E-R/churn_prediction_app) | Churn prediction with real-time SHAP explanations, 98.3% accuracy | FastAPI, React, SHAP |
| [Credit_Card_Fraud_Detection_with_PySpark](https://github.com/S-T-R-A-N-G-E-R/Credit_Card_Fraud_Detection_with_PySpark) | Fraud detection on the IEEE-CIS dataset, F1 0.97 | PySpark GBT, FastAPI, React, Docker, Prometheus, Grafana |
| [Brain_Tumor_Detection](https://github.com/S-T-R-A-N-G-E-R/Brain_Tumor_Detection) | Detects and localises glioma, meningioma and pituitary tumours in MRI; 91.1% mAP50, 11.7 ms/image | YOLOv8-nano |

### Publications (Springer, 2026)

- Sivasakthivel R., Das R., **Roy S.**, Ramar G., Rajasekaran N., Stephen R. "Strategic framework design for prompt engineering analysis: GEMINI." *Quality & Quantity* (Q1). [doi:10.1007/s11135-026-03017-0](https://doi.org/10.1007/s11135-026-03017-0)
- **Roy S.**, Das R., Misra B., Das N., Desai L.R., Hemanth K.S. "AI-Guided Candidature Enhancement: A Counterfactual and Interpretability Framework for Recruitment Decisions." *Data Science & Security, IDSCS 2025*, LNNS Vol. 1947. [doi:10.1007/978-3-032-24360-7_4](https://doi.org/10.1007/978-3-032-24360-7_4)

### Stack

- **LLMs and RAG:** vLLM, Gemma 4, LLaMA 3, Ollama, LangChain, FAISS, LangFuse, Vertex AI
- **ML:** scikit-learn, PySpark, YOLOv8, SHAP, DiCE
- **MLOps and serving:** ZenML, MLflow, FastAPI, Docker, GCP
- **Languages:** Python, SQL, R

### Contact

swapnilroydata@gmail.com · [LinkedIn](https://www.linkedin.com/in/swapnilroy001/)
