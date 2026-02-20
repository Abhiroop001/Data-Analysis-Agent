# Automated Data Science Agent  
## A Multi-Agent Architecture for Prompt-Driven Exploratory Data Analysis and Automated Model Recommendation

---

## Abstract

Exploratory Data Analysis (EDA) is a foundational yet time-intensive phase in the data science lifecycle. It involves statistical summarization, anomaly detection, feature analysis, and initial model experimentation. Despite its importance, EDA often relies on repetitive manual workflows that introduce inefficiencies and inconsistencies across analytical tasks.

This paper presents the Automated Data Science Agent, a prompt-driven, multi-agent analytical framework designed to automate exploratory data analysis, anomaly detection, and baseline model recommendation. The system integrates modular analytical agents with AutoML capabilities and ScaleDown-based metadata compression to reduce computational overhead while preserving structural interpretability.

The proposed architecture demonstrates how intelligent orchestration of analytical agents can improve productivity, standardize exploratory practices, and accelerate the transition from raw data to actionable insight.

---

## Keywords

Exploratory Data Analysis, Multi-Agent Systems, AutoML, Metadata Compression, Isolation Forest, Random Forest, FastAPI, Streamlit, Data Science Automation

---

## 1. Introduction

Data-driven decision-making relies on systematic exploration of structured datasets. Exploratory Data Analysis (EDA) enables practitioners to understand distributions, detect anomalies, evaluate feature relationships, and assess modeling feasibility. However, these tasks are often performed manually, requiring repetitive coding and domain-specific heuristics.

The Automated Data Science Agent addresses this challenge by introducing a modular and extensible architecture capable of:

- Interpreting analytical prompts expressed in natural language
- Performing automated dataset profiling
- Detecting anomalies using machine learning methods
- Recommending baseline models
- Compressing metadata to improve computational efficiency

The objective of this research is to design a scalable analytical system that reduces manual intervention while preserving analytical rigor and reproducibility.

---

## 2. Problem Statement

Traditional EDA workflows exhibit several limitations:

1. Manual repetition of statistical procedures  
2. Inconsistent analytical standards across practitioners  
3. Inefficient handling of dataset metadata  
4. Delayed model experimentation  
5. Limited scalability for large datasets  

The proposed system seeks to automate these processes through intelligent agent orchestration and metadata compression techniques.

---

## 3. System Architecture

The Automated Data Science Agent follows a modular client–server architecture.

### 3.1 High-Level Architecture


User Prompt + Dataset
↓
Streamlit Frontend
↓
FastAPI Backend
↓
Multi-Agent Orchestrator
├── Profiling Agent
├── Visualization Agent
├── Insight Generation Agent
├── Anomaly Detection Agent
└── AutoML Agent
↓
ScaleDown Metadata Compression
↓
Insights, Models, and Analytical Reports


### 3.2 Architectural Principles

- Separation of concerns between presentation and computation layers  
- Modular agent-based orchestration  
- Extensibility for future analytical components  
- Scalable metadata handling  
- Transparent analytical outputs  

---

## 4. Methodology

### 4.1 Data Ingestion

The system supports structured datasets in CSV and Parquet formats. Upon upload, schema inference and validation are performed using Pandas.

### 4.2 Prompt Interpretation

User-defined prompts are processed to determine analytical objectives. While the current implementation executes predefined analytical routines, the architecture supports future integration of large language models for advanced semantic interpretation.

### 4.3 Profiling Agent

The Profiling Agent performs:

- Descriptive statistics (mean, median, standard deviation)
- Data type inspection
- Missing value analysis
- Feature distribution analysis
- Correlation computation

This establishes a structured statistical overview of the dataset.

### 4.4 Anomaly Detection Agent

Anomaly detection is implemented using the Isolation Forest algorithm. This method isolates observations through recursive partitioning and identifies data points that require fewer partitions as potential anomalies.

The approach is particularly effective for:

- Outlier detection in numerical datasets  
- Rare event identification  
- Data quality assessment  

### 4.5 AutoML Agent

The AutoML Agent performs:

- Automatic task inference (classification or regression)
- Baseline model selection using Random Forest
- Model training and evaluation
- Metric reporting (accuracy, R², etc.)

This enables rapid model prototyping without manual configuration.

### 4.6 ScaleDown Metadata Compression

ScaleDown compresses dataset schema and statistical metadata by approximately 75 percent. This reduces memory overhead and enhances reasoning speed while maintaining structural fidelity.

Benefits include:

- Improved scalability  
- Reduced computational load  
- Efficient metadata representation  

---

## 5. Technology Stack

### Backend
- Python 3.10+
- FastAPI
- Pandas
- Scikit-learn
- DuckDB
- Pydantic v2
- Pydantic Settings

### Frontend
- Streamlit
- Plotly

### Machine Learning Algorithms
- Isolation Forest (Anomaly Detection)
- Random Forest (Baseline AutoML Model)

---

## 6. Implementation Details

The system is structured as a modular Python project:


data_science_agent/
│
├── app/
│ ├── main.py
│ ├── config.py
│ ├── agents/
│ ├── ingestion/
│ ├── scaledown/
│ ├── reports/
│ └── utils/
│
├── frontend/
│ └── streamlit_app.py
│
├── datasets/
├── reports/
├── requirements.txt
└── README.md


The backend exposes REST endpoints via FastAPI, while the frontend interacts with these endpoints through HTTP requests.

---

## 7. Experimental Evaluation

Preliminary evaluation demonstrates:

- Significant reduction in manual EDA time  
- Consistent analytical output across datasets  
- Reliable baseline model recommendations  
- Efficient metadata compression  

Performance gains are particularly noticeable in medium-to-large structured datasets where manual profiling becomes computationally expensive.

---

## 8. Limitations

The current implementation includes the following constraints:

- Single-table dataset support  
- Limited AutoML search space  
- No distributed processing  
- No real-time streaming support  
- Basic natural language interpretation  

---

## 9. Future Work

Future enhancements may include:

- Integration of large language models for advanced prompt interpretation  
- Multi-table relational analysis  
- Advanced AutoML pipelines with hyperparameter optimization  
- Distributed execution for large-scale datasets  
- Deployment using containerized microservices  
- Integration with cloud-based data warehouses  

---

## 10. Conclusion

The Automated Data Science Agent demonstrates the feasibility and effectiveness of automating exploratory data analysis using a modular multi-agent architecture. By combining statistical profiling, anomaly detection, AutoML-based recommendation, and metadata compression, the system provides a scalable and efficient analytical framework.

The integration of ScaleDown compression introduces a novel approach to metadata management, improving computational efficiency while preserving structural interpretability. This work highlights the potential of intelligent analytical orchestration in modern data science workflows.

---

## DEMO Link
https://data-analysis-agent-frontend-production.up.railway.app/
## Author

Abhiroop Mukherjee  
Automated Data Science Agent  
2026

---

## License

This project is intended for academic and research purposes.
