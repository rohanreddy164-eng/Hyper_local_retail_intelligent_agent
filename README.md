# Hyper-Local Retail Intelligent Agent

Inventory intelligence for hyper-local retail: detects phantom inventory, predicts stock-out risk, and recommends store-to-store transfers and shelf-space reallocation. An MCP server gives an AI assistant privacy-safe access to the insights.

## Files

- phantom_inventory.ipynb: data prep, model training (scikit-learn, XGBoost) and generation of prediction and action files
- app.py: Streamlit dashboard with risk filters, phantom-inventory history, transfer recommendations and email alerts
- inventory_mcp_server.py: MCP server with tokenized store and SKU IDs and sensitive columns removed
- create_secure_mappings.py: creates the store and SKU tokenization mapping files
- verification_tool.py: password-protected tool to map tokenized IDs back to real stores and SKUs

## Setup

pip install -r requirements.txt

## Run

- Dashboard: streamlit run app.py
- MCP server: python inventory_mcp_server.py
- Verification tool: streamlit run verification_tool.py

Data files are not included in this repository for privacy reasons.

## Tech stack

Python, pandas, scikit-learn, XGBoost, Streamlit, MCP (FastMCP)
