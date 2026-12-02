<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=220&section=header&text=Swapnil%20Roy&fontSize=58&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Machine%20Learning%20Engineer%20%C2%B7%20LLM%20Document%20AI&descSize=20&descAlignY=58" alt="Swapnil Roy, Machine Learning Engineer" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3200&pause=900&color=58A6FF&center=true&vCenter=true&width=720&height=45&lines=LLM+document+AI+for+insurance+%26+healthcare;OCR+%C2%B7+classification+%C2%B7+extraction+%C2%B7+RAG;~300x+faster+OCR+in+production;2x+Springer+author" alt="LLM document AI for insurance and healthcare"/>

<br/>

<a href="https://www.linkedin.com/in/swapnilroy001/"><img src="https://img.shields.io/badge/LinkedIn-swapnilroy001-0A66C2?style=for-the-badge" alt="LinkedIn"/></a>
<a href="mailto:swapnilroydata@gmail.com"><img src="https://img.shields.io/badge/Email-swapnilroydata@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://doi.org/10.1007/978-3-032-24360-7_4"><img src="https://img.shields.io/badge/Springer-2%20publications-F26B21?style=for-the-badge" alt="Springer publications"/></a>

</div>

<br/>

<table align="center">
<tr>
<td align="center" width="33%">
<h2>~300x</h2>
<b>OCR throughput</b><br/>
1.5 min/page &rarr; 200 pages/min<br/>
<sub>Ollama &rarr; vLLM + Gemma 4</sub>
</td>
<td align="center" width="33%">
<h2>2</h2>
<b>Springer publications</b><br/>
1 Q1 journal<br/>
<sub>1 first-author conference paper</sub>
</td>
<td align="center" width="33%">
<h2>Local-first</h2>
<b>Open-source LLMs</b><br/>
Hosted locally<br/>
<sub>No patient data sent to third-party APIs</sub>
</td>
</tr>
</table>

<br/>

## &#128188; What I'm working on

At **Connect and Heal** I led ML development of a production medical-claims OCR pipeline. Moving it from Ollama (~1.5 min/page) to vLLM-served Gemma 4 with async batching took it to **200 pages/min, about 300x the throughput**. I also build the ML behind document classification, field extraction, a RAG chatbot for claim adjudicators and a payout/reject recommender that raises fraud flags.

```mermaid
flowchart LR
    A["Unstructured<br/>claim documents"] --> B["LLM OCR<br/>vLLM + Gemma 4"]
    B --> C["Structured<br/>JSON schema"]
    C --> D["Document<br/>classification"]
    C --> E["Field<br/>extraction"]
    D --> F["RAG chatbot<br/>for adjudicators"]
    E --> F
    E --> G["Payout / reject recommender<br/>fraud flags + disease cross-check"]
```

## &#128640; Selected work

| Project | What it does | Stack |
|---|---|---|
| [**MedQuest**](https://github.com/S-T-R-A-N-G-E-R/MedQuest) | Local RAG chatbot over medical PDF, Word, CSV, JSON and TXT files | LangChain, FAISS, Ollama (llama3:8b), Streamlit |
| [**hiring_pred_shap_CF**](https://github.com/S-T-R-A-N-G-E-R/hiring_pred_shap_CF) | Hiring prediction with SHAP explanations and DiCE counterfactuals; code for the IDSCS 2025 paper | Random Forest, SHAP, DiCE, Streamlit |
| [**churn_prediction_app**](https://github.com/S-T-R-A-N-G-E-R/churn_prediction_app) | Churn prediction with real-time SHAP explanations, 98.3% accuracy | FastAPI, React, SHAP |
| [**Credit_Card_Fraud_Detection_with_PySpark**](https://github.com/S-T-R-A-N-G-E-R/Credit_Card_Fraud_Detection_with_PySpark) | Fraud detection on the IEEE-CIS dataset, F1 0.97 | PySpark GBT, FastAPI, React, Docker, Prometheus, Grafana |
| [**Brain_Tumor_Detection**](https://github.com/S-T-R-A-N-G-E-R/Brain_Tumor_Detection) | Detects and localises glioma, meningioma and pituitary tumours in MRI; 91.1% mAP50, 11.7 ms/image | YOLOv8-nano |

## &#128218; Publications (Springer, 2026)

- Sivasakthivel R., Das R., **Roy S.**, Ramar G., Rajasekaran N., Stephen R. "Strategic framework design for prompt engineering analysis: GEMINI." *Quality & Quantity* (Q1). [doi:10.1007/s11135-026-03017-0](https://doi.org/10.1007/s11135-026-03017-0)
- **Roy S.**, Das R., Misra B., Das N., Desai L.R., Hemanth K.S. "AI-Guided Candidature Enhancement: A Counterfactual and Interpretability Framework for Recruitment Decisions." *Data Science & Security, IDSCS 2025*, LNNS Vol. 1947. [doi:10.1007/978-3-032-24360-7_4](https://doi.org/10.1007/978-3-032-24360-7_4)

## &#129520; Stack

**LLMs and RAG**<br/>
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat-square)
![Gemma 4](https://img.shields.io/badge/Gemma%204-4285F4?style=flat-square)
![LLaMA 3](https://img.shields.io/badge/LLaMA%203-0467DF?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square)
![LangFuse](https://img.shields.io/badge/LangFuse-E0234E?style=flat-square)
![Vertex AI](https://img.shields.io/badge/Vertex%20AI-4285F4?style=flat-square)

**ML**<br/>
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-111F68?style=flat-square)
![SHAP](https://img.shields.io/badge/SHAP-FF0051?style=flat-square)
![DiCE](https://img.shields.io/badge/DiCE-6A5ACD?style=flat-square)

**MLOps and serving**<br/>
![ZenML](https://img.shields.io/badge/ZenML-7A3EFF?style=flat-square)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)

**Languages**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)

## &#128236; Contact

swapnilroydata@gmail.com · [LinkedIn](https://www.linkedin.com/in/swapnilroy001/)

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=110&section=footer" alt="" width="100%"/>
