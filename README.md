# Hi, I'm Manith

I'm an AI data engineer working with Python, SQL, dbt and DuckDB to build data pipelines that are tested and traceable. On top of that data, I build machine learning and AI applications: alert ranking with XGBoost, explanations with SHAP, experiment tracking with MLflow, and document question answering with RAG, using the OpenAI API and ChromaDB.

I care about systems you can check. My AML triage project reconciles data between pipeline layers, tests for data leakage and records analyst decisions in an append-only audit log. My RAG tool instructs the model to answer only from the text it retrieves.

## Projects

### [Auditable AML Alert Triage](https://github.com/manith-ops/auditable-aml-triage)

A prototype that ranks and explains anti-money-laundering alerts, built on public synthetic data.

- Tested bronze, silver and gold pipeline over 5 million transactions, with reconciliation between layers
- XGBoost model on a time-based split, with SHAP reasons for each alert
- Analyst queue with an append-only audit log ([live demo](https://manith-ops-auditable-aml-triage-appstreamlit-app-8womei.streamlit.app/))

**Built with:** Python, SQL, dbt, DuckDB, XGBoost, MLflow, Streamlit, GitHub Actions

### [Document Q&A (RAG)](https://github.com/manith-ops/document-qa-rag)

A command-line tool that answers questions about a PDF using retrieval-augmented generation: chunking, embeddings, vector search, and a prompt that restricts answers to the retrieved text.

**Built with:** Python, OpenAI API, ChromaDB, pypdf
