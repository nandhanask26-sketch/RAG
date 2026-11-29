# RAG
Retrieval-Augmented Generation (RAG) Project
# 📄 RAG-Based PDF Question Answering System

An AI-powered PDF Question Answering System built using **Retrieval-Augmented Generation (RAG)**. It extracts information from PDF documents, retrieves relevant content using semantic search, and generates context-aware answers using Google Gemini.

## 🚀 Project Overview

This project allows users to upload a PDF document and ask questions based on its contents.

Instead of relying only on the LLM's pre-trained knowledge, the system retrieves relevant information from the uploaded document and uses it as context to generate answers.

## ✨ Features

- 📁 Upload PDF documents.
- 📖 Extract text from PDF files.
- ✂️ Split extracted text into smaller chunks.
- 🧠 Generate semantic embeddings using Sentence Transformers.
- 🗄️ Store and search document embeddings using ChromaDB.
- 🔍 Retrieve the top 3 relevant text chunks for a question.
- 🤖 Generate answers using Google Gemini.
- 🎯 Generate context-based answers and respond when information is unavailable in the document.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| PyPDF | PDF text extraction |
| Sentence Transformers | Text embeddings |
| all-MiniLM-L6-v2 | Embedding model |
| ChromaDB | Vector database |
| Google Gemini | Answer generation |
| google-genai | Gemini API integration |

## ⚙️ How It Works

The project follows these steps:

1. **PDF Upload:** The user uploads a PDF document.
2. **Text Extraction:** PyPDF extracts text from the document.
3. **Text Chunking:** The extracted text is divided into chunks of 500 characters with 50 characters of overlap.
4. **Embedding Generation:** Sentence Transformers converts each text chunk into numerical embeddings.
5. **Vector Storage:** ChromaDB stores the embeddings and their corresponding text.
6. **Question Processing:** The user's question is converted into an embedding.
7. **Similarity Search:** ChromaDB retrieves the top 3 relevant text chunks.
8. **Answer Generation:** Google Gemini uses the retrieved context to generate the final answer.

## 📸 project screenshot
<img width="948" height="723" alt="image" src="https://github.com/user-attachments/assets/a9465578-3493-4033-865f-184f56847943" />


## 🏗️ Project Architecture

```text
             PDF Document
                   |
                   v
             Text Extraction
                (PyPDF)
                   |
                   v
              Text Chunking
                   |
                   v
          Embedding Generation
        (Sentence Transformers)
                   |
                   v
              ChromaDB
             (Vector Store)
                   |
                   v
             User Question
                   |
                   v
          Question Embedding
                   |
                   v
           Similarity Search
                   |
                   v
          Relevant Text Chunks
                   |
                   v
           Google Gemini
                   |
                   v
             Final Answer
```

## 💻 How to Run the Project

### Step 1: Open the Google Colab Notebook

Click the button below:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nandhanask26-sketch/RAG/blob/main/RAG_PDF_Question_Answering.ipynb)

### Step 2: Install Dependencies

Run the installation cell in the notebook:

```python
%pip install -q -U google-genai chromadb pypdf sentence-transformers
```

### Step 3: Configure Gemini API Key

Create a Gemini API key and enter it when prompted by the notebook.

Keep your API key private. Never upload it to GitHub.

### Step 4: Upload a PDF

Run the PDF upload cell and select the document you want to query.

### Step 5: Ask Questions

Run the question-answering cells and ask questions related to your uploaded PDF.

The system retrieves relevant content and generates an answer using Google Gemini.

## 📂 Repository Structure

```text
RAG/
│
├── RAG_PDF_Question_Answering.ipynb
├── README.md
└── .gitignore
```

## 🔮 Future Improvements

- Support multiple PDF uploads.
- Add a user-friendly web interface.
- Display source references for generated answers.
- Improve document retrieval accuracy.
- Add conversation history.
- Support additional document formats.

## 👩‍💻 Author

**Nandhana S K**

GitHub: [@nandhanask26-sketch](https://github.com/nandhanask26-sketch)

## ⭐ Acknowledgement

This project was developed as a hands-on implementation of Retrieval-Augmented Generation, semantic search, vector databases, and Large Language Models.
