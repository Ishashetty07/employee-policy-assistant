# 🏢 Employee Policy Assistant (RAG using Azure AI)

A simple **Retrieval-Augmented Generation (RAG)** command-line application that allows employees to ask questions about internal company policy documents (PDFs) and receive answers grounded strictly in those documents using **Azure AI Search** and **Azure OpenAI**.

This project was built as part of an internship assignment to demonstrate document ingestion, search, and AI-powered question answering on Azure.

---

## 🚀 Features

- Ask questions about internal employee policies and handbook documents
- Retrieves relevant content from Azure AI Search
- Generates answers using Azure OpenAI
- Answers are grounded only in indexed PDF content
- If information is not found, the assistant clearly says so
- Handles Azure rate-limit errors safely (retry logic included)

---

## 🛠️ Tech Stack

- Python
- Azure AI Search
- Azure OpenAI
- Azure Blob Storage
- REST API (for Azure AI Search)
- OpenAI Python SDK (AzureOpenAI)

---

## 🧩 Project Structure

employee-policy-assistant
│
├── main.py
├── requirements.txt
├── .gitignore
└── .env (not committed)


---

## 🌐 Azure Services Used

- **Azure Blob Storage** – stores the policy PDF files
- **Azure AI Search** – indexes and searches extracted PDF text
- **Azure OpenAI** – generates final answers

---

## 📄 Prerequisites

Before running this project, make sure:

- Your policy PDFs are uploaded to Azure Blob Storage
- An Azure AI Search index is created and indexed
- Your index contains a text field named:


(This project uses the `content` field to read document text.)

---

## 🔐 Environment Variables

Create a `.env` file in the project root:

AZURE_SEARCH_ENDPOINT=https://<your-search-service>.search.windows.net
AZURE_SEARCH_API_KEY=<your-search-admin-key>
AZURE_SEARCH_INDEX=docqna-index

AZURE_OPENAI_ENDPOINT=https://<your-openai-resource>.openai.azure.com
AZURE_OPENAI_KEY=<your-azure-openai-key>
AZURE_OPENAI_DEPLOYMENT=<your-deployment-name>
AZURE_OPENAI_API_VERSION=2024-02-15-preview


⚠️ Do not commit the `.env` file.

---

## ▶️ Run the Application

### 1. Install dependencies

pip install -r requirements.txt


### 2. Start the assistant

python main.py


You will see:

Employee Policy Assistant
Type 'exit' to stop


---

## 💡 Example Questions

- What are the official working hours?
- What is the leave policy?
- Is remote work allowed?
- What is the attendance policy?

---

## 🧠 How It Works (RAG Flow)

1. The user enters a question in the terminal.
2. The application sends the question to Azure AI Search.
3. Azure AI Search retrieves the most relevant policy content from the index.
4. The retrieved content is sent to Azure OpenAI as context.
5. Azure OpenAI generates an answer strictly using the provided context.
6. The answer is displayed to the user.

---

## 🏗️ Architecture

User
↓
Python CLI Application
↓
Azure AI Search (docqna-index)
↓
Relevant policy text (content field)
↓
Azure OpenAI
↓
Final grounded answer


---

## 🔒 Grounded Answers

The assistant is instructed to:

- Answer only using retrieved policy content
- Respond with:

I could not find this information in the policy documents.


when the requested information is not present.

---

## ⚠️ Note on Azure Rate Limits

This project includes retry logic to handle Azure OpenAI rate-limit (HTTP 429) errors.  
If the shared Azure resource is busy, the application waits and retries automatically.

---

## ✏️ Customization

- Change the number of retrieved documents by editing:

```python
"top": 5
in search_documents().

You can replace the indexed PDFs with your own company documents and re-run the indexer.

👤 Author

Isha Shetty
Intern – Agentic AI Bootcamp

GitHub: https://github.com/Ishashetty07
