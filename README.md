# README: Setting Up Your Environment with Pipenv

## Prerequisite: Install Pipenv
Follow the official Pipenv installation guide to set up Pipenv on your system:  
[Install Pipenv Documentation](https://pipenv.pypa.io/en/latest/installation.html)

---

## Steps to Set Up the Environment

### Install Required Packages
Run the following commands in your terminal (assuming Pipenv is already installed):

```bash
pipenv install langchain langchain_community langchain_huggingface faiss-cpu pypdf
pipenv install huggingface_hub
pipenv install streamlit





## Data and vector store (not included in this repository)

The source PDFs and the FAISS index are **not** committed. The PDFs are copyrighted medical textbooks, and the index is built from their text.

To run the chatbot:

1. Put the PDFs you are licensed to use into a `data/` folder.
2. Create a `.env` file containing `GOOGLE_API_KEY=<your key>`.
3. Build the vector store with `python create_memory_for_llm.py`. This writes `vectorstore/db_faiss`.
4. Start the app with `streamlit run medibot.py`.
