# Vanessa Donato

Data Scientist | Data Analyst | Business Analytics & Optimization | Python • SQL • Machine Learning • Agentic AI

Data Scientist with a background in Production Engineering, focused on transforming complex data into actionable insights through statistical analysis, machine learning, optimization and applied AI.

My projects span predictive modeling, model explainability, MLOps, model monitoring, forecasting, experimentation, AI agents and interactive data applications, combining technical expertise with business decision-making.

LinkedIn: https://www.linkedin.com/in/vanessadonato/ 

---

## Projects

### Supply Chain Analytics | Forecasting, Optimization & Agentic AI

End-to-end retail analytics project combining demand forecasting, operations research, risk simulation and AI-powered decision support across **180K+ transactional records**.

- **Agentic AI & Tool Calling:** developed an AI agent using **LangChain, LangGraph and Gemini API**, integrating four analytical tools and enabling dynamic what-if analysis through natural language.
- **Agent Evaluation & LLM Observability:** achieved a **100% pass rate across five test cases** for tool selection, parameter accuracy and execution handling. Integrated **LangSmith** for execution tracing and latency analysis.
- **Demand Forecasting & MLflow:** compared forecasting methods using 20-week walk-forward validation, achieving **7.4% WAPE** against a 9.9% Naive benchmark, with product-level model selection and experiment tracking.
- **Linear Programming (PuLP):** optimized simulated stock transfers and purchases, identifying **50.2% potential replenishment cost savings** ($3,285) and developing a reusable **Optimization POC**.
- **Monte Carlo Simulation:** evaluated demand uncertainty across 1,000 scenarios, identifying stock shortages in **91.3% of simulated scenarios**.
- **Business & LLM Analytics:** applied RFM segmentation, profitability analysis and structured LLM response evaluation comparing ChatGPT and Claude using scoring rubrics and human feedback.

[Analytics Project](https://github.com/Vanessa22400/Supply_Chain_Analytics) | [AI Decision Support Agent](https://github.com/Vanessa22400/Supply_Chain_Analytics/blob/main/notebooks/supply_chain_ai_agent.ipynb)


### Marketing Measurement & Incrementality Analysis | DACH Region

End-to-end marketing measurement project simulating Google Ads campaign evaluation across Germany, Austria and Switzerland.

- **Conversion Lift & Statistical Testing:** simulated a 10,000-user experiment, identifying **+50.0% lift in Switzerland** (p = 0.0459) and **-16.4% in Germany** (not statistically significant).
- **Marketing Mix Modeling (MMM):** applied Adstock and regression modeling, achieving **R² = 0.768**; SQL analytics identified Switzerland as the top-ROI market across all 36 months.
- **ROI & Budget Optimization:** identified a nearly **4x ROI difference** between Switzerland (1,144%) and Germany (291%), supporting simulated budget reallocation recommendations.

[View Project](https://github.com/Vanessa22400/Marketing_Measurement_Incrementality_Analysis/tree/main)

### Railway Delay Analysis & Predictive Modeling | Explainability & MLOps - Tübingen, Germany

Three-stage Data Science project investigating railway delay patterns, predictive modeling, model explainability and model reliability over time using **24K+ historical railway records**.

- **Stage 1: Data Analytics & Predictive Modeling:** applied EDA, hypothesis testing, geospatial analysis and Random Forest models for critical delay prediction (**82% accuracy**).
- **Stage 2: Advanced ML & Explainability:** compared XGBoost, LightGBM and CatBoost, achieving a **MAE of 2.30 minutes**, and applied SHAP to interpret model predictions.
- **Stage 3: MLOps & Model Monitoring:** developed a reusable offline monitoring pipeline using **Evidently AI**, covering temporal validation, data drift, target and prediction drift, performance monitoring and rule-based alerts.
- **Model Generalization:** applied segment-level evaluation to identify performance weaknesses associated with previously unseen categories.

[Stage 1: Analytics](https://github.com/Vanessa22400/Railway_Delay-Analysis_DB) | [Stage 2: Explainability](https://github.com/Vanessa22400/Railway_Delay2_Prediction_Explainability) | [Stage 3: Model Monitoring](https://github.com/Vanessa22400/Railway_Delay2_Prediction_Explainability/tree/main/model_monitoring)

### Credit Card Fraud Detection | Machine Learning, Risk Analytics & Power BI

Fraud analytics project combining predictive modeling, risk-based investigation prioritization, cost-sensitive evaluation and interactive Business Intelligence.

- **Machine Learning:** compared Logistic Regression and Random Forest on a highly imbalanced dataset of **284K+ transactions**, achieving **ROC-AUC of 0.9524** and **Average Precision of 0.8515**.
- **Risk Analytics & Investigation Optimization:** identified **84 of 98 fraud cases (85.7% recall)** within the top 100 alerts, covering **82.8% of fraudulent transaction value**.
- **Cost-Sensitive Analysis & Power BI:** evaluated investigation capacity and hypothetical operational costs, with Random Forest achieving **380 vs. 460 simulated cost units**. Developed an interactive dashboard using **Power BI, Microsoft Fabric and DAX**.

[View Project](https://github.com/Vanessa22400/Credit_Card_Fraud_Risk_Analytics) | [Analysis Notebook](https://github.com/Vanessa22400/Credit_Card_Fraud_Risk_Analytics/blob/main/notebooks/Fraud_Risk_Analytics.ipynb) | [Power BI Dashboard](https://github.com/Vanessa22400/Credit_Card_Fraud_Risk_Analytics/tree/main/bi)

### Insurance Claim Risk Analytics + Interactive Simulator
Healthcare analytics project focused on high-cost claim prediction and risk-oriented decision support.
- Smoking was associated with **$23,500 higher annual healthcare costs (~4x higher)**.
- Random Forest classification achieved ~**0.96 precision** in identifying high-risk claims
- Threshold tuning and risk segmentation to improve decision-making 
- Developed an interactive Streamlit simulator for prevention-oriented analytical insights  
[Analytics Project](https://github.com/Vanessa22400/Insurance_Risk_Analytics) | [Interactive App](https://github.com/Vanessa22400/insurance_risk_prediction_simulator/tree/main)

### Preventive Health Analytics + AI Assistant
Analysis of healthcare cost drivers to support prevention strategies using statistical methods and machine learning
- SQL Analysis & Risk Segmentation: applied SQL, K-Means clustering and risk scoring to identify high-risk healthcare profiles.
- Causal Inference & Experimentation: used Propensity Score Matching (PSM) to investigate smoking-related cost differences and outlined an A/B testing framework for prevention programs.
- Predictive Modeling: Random Forest achieved R² = 0.86 and MAE = $2,560, outperforming Linear Regression (R² = 0.78).
- AI Assistant (RAG): developed a prototype combining analytical insights with external health knowledge to support prevention-oriented questions.  
[View Project + AI Assistant](https://github.com/Vanessa22400/Preventive_Health_Analytics)

### Education Intervention in Brazil + Interactive Dashboard

Socioeconomic and educational analysis focused on identifying vulnerable educational contexts and supporting data-driven educational decision-making in Brazil.
- **Ceará** achieved the highest public education performance (**264.6**) despite belonging to a historically more vulnerable region
- Educational gaps between public and private systems averaged **17%**
- Developed clustering, vulnerability scoring, prioritization models and interactive monitoring dashboards  
[View Project + Interactive Dashboard](https://github.com/Vanessa22400/Education_Performance_Analysis)

### Rental Price Forecasting in Rio de Janeiro
Time series analysis to understand long-term rental price trends and support housing market insights.
- 16 years of rental data analyzed (2010–2025)
- Applied ARIMA modeling and trend decomposition techniques
- Forecast suggests rental prices may reach ~**R$60/m²** by 2027  
[View Project](https://github.com/Vanessa22400/Rental_Price_Forecast_Rio_de_Janeiro)


## Tools & Technologies

- **Programming & Data Analysis:** Python, SQL, Pandas, NumPy, SciPy, Statsmodels
- **Machine Learning:** Scikit-learn, Random Forest, XGBoost, LightGBM, CatBoost, regression, classification, clustering, feature engineering, model evaluation, SHAP
- **Generative AI & Agentic AI:** LangChain, LangGraph, Gemini API, AI agents, agent orchestration, tool calling, prompt engineering, Retrieval-Augmented Generation (RAG)
- **LLM Evaluation & Observability:** LangSmith, agent evaluation, automated tool evaluation, execution tracing, latency analysis, groundedness assessment, structured LLM response evaluation, scoring rubrics, human feedback
- **MLOps & Model Monitoring:** MLflow, Evidently AI, experiment tracking, ML pipelines, temporal validation, data drift detection, target drift, prediction drift, model performance monitoring, rule-based alerts
- **Data Engineering & Integration:** BigQuery, dbt, PySpark, ETL/ELT, data pipelines, FastAPI, REST APIs
- **Forecasting & Operations Research:** time series analysis, ARIMA, demand forecasting, walk-forward validation, linear and mixed-integer programming (PuLP), Monte Carlo simulation, dynamic what-if analysis
- **Statistics & Business Analytics:** EDA, hypothesis testing, A/B testing, causal inference, Propensity Score Matching, Marketing Mix Modeling (MMM), incrementality analysis, RFM segmentation
- **Data Visualization & Applications:** Power BI, DAX, Microsoft Fabric, Streamlit, Plotly, Matplotlib, Seaborn, GeoPandas, Folium
- **Development & Productivity:** Git, GitHub, Google Colab, Jupyter, VS Code, Advanced Excel (VBA)


 ## Languages

Portuguese (native) | English (advanced)  | Spanish (advanced)  | German (intermediate)
