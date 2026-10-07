## Satyam Mishra

**AI/ML Engineer | LLM Systems | Production ML**

Building production-grade AI systems with deep expertise in generative AI, RAG pipelines, multi-agent architectures, and end-to-end ML deployment.

---

## About

I design and deploy intelligent systems that solve real problems at scale. My work spans:

- **Generative AI & LLMs** — Building multi-agent systems, RAG pipelines, and LLM applications with LangGraph and LangChain
- **Production ML Systems** — End-to-end ML pipelines with proper versioning, experiment tracking, and containerized deployment
- **Backend Engineering** — FastAPI services with authentication, vector databases, and cloud infrastructure
- **AI Memory Systems** — Architecting persistent knowledge graphs and vector indexing for AI agents

---

## What I Build

| Category | Focus |
|----------|-------|
| **Generative AI** | LangGraph workflows, multi-agent systems, prompt engineering, LLM fine-tuning |
| **RAG Systems** | Vector retrieval, semantic search, knowledge bases, hallucination mitigation |
| **ML Infrastructure** | Data versioning (DVC), experiment tracking (MLflow), model serving, CI/CD |
| **Production Deployment** | Docker, Kubernetes, FastAPI, AWS, cloud-native architecture |
| **Data & ML** | Time-series forecasting, predictive maintenance, text classification, NLP |

---

## Featured Projects

### Research Knowledge Assistant (MARKA)

Production-grade multi-agent RAG platform with adaptive query routing across documents, academic papers, and live web search. Answers research questions with source-grounded citations and confidence-based fallback strategies.

**Tech:** LangGraph • Groq LLMs • ChromaDB • FastAPI • PostgreSQL • Firebase • Docker • AWS

**Highlights:**
- Dynamic intent classification routing between specialized agents
- Source-grounded retrieval with similarity scoring and citation tracking
- OCR-capable PDF ingestion (PyMuPDF + Tesseract fallback)
- Hallucination detection via confidence thresholding with automatic web search fallback
- Per-user vector namespacing with full chat history persistence
- Dockerized deployment with ECR image registry and S3 document storage

[View Repository](https://github.com/satyam-311/AI-Multi-Agent-Research-Knowledge-Assistant)

---

### Aircraft Maintenance Log Classifier

Production NLP system for automated aviation maintenance narrative classification. Fine-tuned transformer models for ATA chapter assignment and severity scoring, with semantic search and retrieval-augmented Q&A over 2000+ historical reports.

**Tech:** FastAPI • PyTorch • DistilBERT • Groq API • React • HuggingFace Hub • SQLite

**Highlights:**
- ATA chapter classifier: 16-class single-label classification, 79.8% test accuracy
- Severity classifier: 3-class severity scoring (Low/Medium/High)
- Embedding model: Domain-adapted sentence embeddings via MiniLM with mean pooling
- Vector search: NumPy-based cosine similarity with keyword fallback
- RAG layer: Retrieval-augmented Q&A over structured aviation safety corpus
- Model cards and evaluation metrics published to HuggingFace Hub
- Dashboard with real-time predictions and model performance tracking

[View Repository](https://github.com/satyam-311/aircraft-maintenance-log-classifier)

---

### Aircraft Engine Remaining Useful Life Prediction

Production predictive maintenance system for turbofan engines using deep learning on multivariate time-series sensor data. Deployed with live Streamlit dashboard and FastAPI inference endpoint.

**Tech:** PyTorch (LSTM/BiLSTM) • XGBoost • Streamlit • FastAPI • SHAP • Render

**Highlights:**
- Deep learning on 21-sensor, 24-cycle sequences from NASA CMAPSS benchmark
- Asymmetric loss function: 2x penalty for optimistic predictions in danger zone (RUL < 30)
- Model comparison: LSTM (15.04 RMSE) vs BiLSTM vs XGBoost with hyperparameter optimization
- SHAP explainability: Global feature importance + per-engine waterfall explanations
- Production inference pipeline: Preprocessor + model loaded once, reused across requests
- Live deployments: Streamlit dashboard + FastAPI Swagger UI

**Live Deployments:**
- [Streamlit Dashboard](https://rul-aircraft-engine-aiml-project-jc326sqju3ue7tvwzoor6y.streamlit.app/)
- [FastAPI Inference Endpoint](https://rul-prediction-api.onrender.com/docs)

[View Repository](https://github.com/satyam-311/RUL-aircraft-engine-aiml-project)

---

### Local-First YouTube RAG Engine

Privacy-focused monolithic RAG application for conversational retrieval over YouTube video content. Runs entirely on consumer hardware with zero cloud API dependencies.

**Tech:** LangChain • OpenAI Whisper • FAISS • Streamlit • Hugging Face Transformers • FFmpeg

**Highlights:**
- Hybrid transcription pipeline: OpenAI Whisper for robust audio-to-text
- Local vector indexing: FAISS for sub-second similarity search without managed vector DB
- System-level integration: Python ML logic with FFmpeg binaries for real-time audio extraction
- Privacy-first architecture: All processing local, no external dependencies
- Tested on complex technical lectures with accurate context mapping to video segments

[View Repository](https://github.com/satyam-311/Streamlit-RAG-Engine)

---

### MLOps End-to-End ML Pipeline

Complete ML pipeline demonstrating industry-level data versioning, experiment tracking, and production deployment patterns.

**Tech:** DVC • MLflow • AWS S3 • Python • scikit-learn • Jupyter

**Highlights:**
- End-to-end data pipeline from raw ingestion to model deployment
- Data versioning with DVC and AWS S3 for reproducible experiments
- Experiment tracking with MLflow for hyperparameter tuning and model comparison
- Reproducible training: version control for data, code, and model artifacts

[View Repository](https://github.com/satyam-311/mlops-understatnding-of-ml-pipeline-by-using-mlops-for-inndustry-level-hands-on-experience-)

---

### Production Monitoring Stack

Kubernetes-based observability pipeline for real-time metrics collection, visualization, and alerting.

**Tech:** Prometheus • Grafana • Kubernetes • Docker • Python

**Highlights:**
- Container-native monitoring on Kubernetes clusters
- Custom metric dashboards and alert rules
- Real-time system and application observability

[View Repository](https://github.com/satyam-311/Basic-Prometheus-Grafana-Project-On-Kubernetes-Cluster)

---

## Technical Stack

### Languages & Core
Python | C++ | C | Bash | SQL | TypeScript | JavaScript

### Machine Learning & Data Science
PyTorch | TensorFlow | Keras | scikit-learn | XGBoost | LightGBM | Pandas | NumPy | Matplotlib | Seaborn

### Generative AI & LLMs
LangChain | LangGraph | Groq API | OpenAI | HuggingFace Transformers | Whisper

### RAG & Vector Databases
ChromaDB | FAISS | Sentence Transformers | Vector Search | Semantic Embeddings

### Backend & APIs
FastAPI | Pydantic | PostgreSQL | SQLite | Flask | Uvicorn

### MLOps & DevOps
DVC | MLflow | Docker | Kubernetes | GitHub Actions | Prometheus | Grafana

### Cloud & Deployment
AWS (S3, EC2, ECR) | Firebase | Render | Streamlit Cloud

### Frontend & Visualization
React | Streamlit | Tailwind CSS | Recharts | Plotly

---

## Current Focus

- Building scalable multi-agent AI systems with LangGraph
- Production RAG pipelines with confidence scoring and source grounding
- LLM fine-tuning and domain adaptation
- End-to-end ML system design with MLOps best practices
- Generative AI applications with safety and explainability

---

## Open Source & Learning

- Agentic LangGraph Tutorials
- LangGraph Playlist Repository
- LangSmith Debugging Masterclass
- Memory in LLMs using LangGraph
- Complete LLM Fine-tuning Resources
- PyTorch Deep Learning Materials

---

## Connect

[GitHub](https://github.com/satyam-311) | [Portfolio](https://github.com/satyam-311/satyam-portfolio)
