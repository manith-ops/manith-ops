# Hi, I'm Manith

I'm a data engineer working with AI. I like pipelines you can test and trace, and AI systems whose answers you can check.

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
