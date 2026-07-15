# RAG Example — Chat with PDF using LangChain + Gemini + ChromaDB

A simple, educational example of a **RAG (Retrieval-Augmented Generation)** pipeline: it loads a PDF, indexes its content in a vector database, and lets you chat with the document via terminal using Google's Gemini models.

## How it works

1. **Document loading** — the PDF is read with `PyPDFLoader`.
2. **Chunking** — the text is split into smaller pieces (`RecursiveCharacterTextSplitter`) to fit the model's context.
3. **Embeddings + Vector DB** — each chunk is turned into an embedding (`gemini-embedding-001`) and stored in **ChromaDB**, persisted locally in `./chroma_db`.
4. **Retriever + Prompt** — when a question is asked, the most relevant chunks are retrieved and injected into a prompt template.
5. **Generation** — the Gemini model (`ChatGoogleGenerativeAI`) answers based solely on the retrieved context.

Everything is chained together with **LangChain Expression Language (LCEL)**:

```python
rag_chain = (
    {"context": retriever | format_docs, "question": RunnablePassthrough()}
    | prompt
    | llm
)
```

## Project structure

```
.
├── app.py                                      # Full RAG pipeline (terminal chat)
├── google_llm_test.py                          # Sanity check script for the Gemini API
├── TechCorp_Official_Employee_Handbook.pdf     # Sample document used in the RAG
├── requirements.txt
└── .env.example
```

## Requirements

- Python 3.10+
- A [Google AI Studio API key](https://aistudio.google.com/apikey) (Gemini)

## Installation

```bash
# 1. Clone the repository
git clone <your-repository-url>
cd rag-project-example

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up your API key
cp .env.example .env
# edit .env and paste your GOOGLE_API_KEY
```

## Usage

```bash
python app.py
```

The script will:

1. Load and index the sample PDF (`TechCorp_Official_Employee_Handbook.pdf`).
2. Open a terminal chat — type questions about the document's content.
3. Type `exit` or `quit` to end the session.

Example:

```
Your Question: What days can I work from home?
Answer: Employees may work from home on Mondays and Fridays...
```

To test only the connection to the Gemini API, without the RAG pipeline:

```bash
python google_llm_test.py
```

## Using your own document

Replace the PDF referenced in `app.py` (`PyPDFLoader("YOUR_FILE.pdf")`) with the path to your file. Delete the `chroma_db/` folder before reindexing a new document, to avoid mixing embeddings from different files.

## Stack

- [LangChain](https://python.langchain.com/) — RAG pipeline orchestration
- [Google Gemini](https://ai.google.dev/) — embeddings and LLM
- [ChromaDB](https://www.trychroma.com/) — local vector database

## References

- [RAG Explained Simply, With a Real Project](https://www.freecodecamp.org/news/rag-explained-simply-with-a-real-project/) — freeCodeCamp

## License

Example project for educational purposes.
