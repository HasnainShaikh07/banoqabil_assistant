# Bano Qabil Website RAG Assistant

A terminal-based **Retrieval-Augmented Generation (RAG)** application that allows users to ask questions about the Bano Qabil website and receive context-aware, multilingual answers using website content.

The project uses **Groq LLMs, Google Gemini Embeddings, and Pinecone Vector Database** to retrieve relevant website information and generate accurate responses.

## 🚀 Features

- **Website Content Retrieval:** Processes scraped website content stored in JSON files.
- **Semantic Search:** Uses Google Gemini embeddings to understand the meaning behind user questions.
- **Vector Storage:** Stores and retrieves document embeddings using Pinecone.
- **LLM-Powered Answers:** Uses Groq's `openai/gpt-oss-20b` model to generate responses.
- **Multilingual Support:** Responds in the same language as the user's question.
- **Source References:** Displays the URLs of the website pages used to generate answers.
- **Automatic Index Management:** Creates the Pinecone index if it does not already exist.
- **Duplicate Indexing Prevention:** Uses SHA-256 fingerprints to identify previously indexed datasets and avoid unnecessary embedding operations.
- **Batch Uploading:** Uploads document chunks in batches with retry handling for API errors and rate limits.
- **Terminal Interface:** Simple interactive question-and-answer experience without requiring a frontend.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| LLM Provider | Groq |
| Language Model | `openai/gpt-oss-20b` |
| Embedding Provider | Google Gemini |
| Embedding Model | `models/gemini-embedding-001` |
| Vector Database | Pinecone |
| Document Loading | Python JSON |
| Text Splitting | RecursiveCharacterTextSplitter |
| RAG Framework | LangChain |
| Environment Management | python-dotenv |

## 🏗️ How It Works

The application follows a standard Retrieval-Augmented Generation architecture.

```text
             JSON Website Data
                     |
                     v
              Load JSON Files
                     |
                     v
             Extract Page Content
                     |
                     v
              Text Chunking
                     |
                     v
          Google Gemini Embeddings
                     |
                     v
             Pinecone Vector DB
                     |
                     |
             User's Question
                     |
                     v
          Generate Query Embedding
                     |
                     v
          Retrieve Relevant Chunks
                     |
                     v
             Build RAG Context
                     |
                     v
              Groq LLM
                     |
                     v
             Generated Answer
                     |
                     v
          Display Answer + Sources
```

### RAG Pipeline

1. **Data Loading:** Reads one or multiple JSON files containing scraped website content.
2. **Document Processing:** Extracts page text, URLs, and titles.
3. **Text Chunking:** Splits documents into smaller chunks using `RecursiveCharacterTextSplitter`.
4. **Embedding Generation:** Converts document chunks into vector embeddings using Google Gemini.
5. **Vector Storage:** Stores embeddings and their associated metadata in Pinecone.
6. **Similarity Search:** Retrieves the four most relevant chunks for a user's question.
7. **Answer Generation:** Passes the retrieved context and question to the Groq LLM.
8. **Source Attribution:** Displays the original website URLs associated with the retrieved documents.

## 📋 Prerequisites

Before running the project, make sure you have:

- Python 3.10 or higher.
- A Groq API key.
- A Google AI API key.
- A Pinecone API key.
- An active internet connection.

You'll need API keys from:

- [Groq Console](https://console.groq.com/)
- [Google AI Studio](https://aistudio.google.com/)
- [Pinecone](https://www.pinecone.io/)

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd <project-folder>
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows (PowerShell):**

```powershell
venv\Scripts\Activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install langchain-core langchain-openai langchain-google-genai langchain-pinecone langchain-text-splitters pinecone python-dotenv
```

## 🔑 Environment Configuration

Create a `.env` file in the project's root directory.

Add your API credentials:

```env
OPENAI_API_KEY=your_groq_api_key
GOOGLE_API_KEY=your_google_api_key
PINECONE_API_KEY=your_pinecone_api_key
```

**Note:** Although the environment variable is named `OPENAI_API_KEY`, the application uses it to authenticate with Groq's OpenAI-compatible API endpoint. The script also supports `GROQ_API_KEY` as an alternative.

Never commit your `.env` file or expose your API credentials publicly.

## 📂 Input JSON Format

The application expects website data in JSON format.

Each JSON file should contain a list of website page objects with the following structure:

```json
[
    {
        "url": "https://banoqabil.pk/about",
        "title": "About Bano Qabil",
        "text": "Bano Qabil is a free IT training program..."
    },
    {
        "url": "https://banoqabil.pk/courses",
        "title": "Courses",
        "text": "Explore the available IT training courses..."
    }
]
```

### JSON Fields

| Field | Description |
|---|---|
| `url` | Original URL of the website page |
| `title` | Title of the website page |
| `text` | Extracted textual content of the page |

The `text` field is required for a document to be processed. The `url` and `title` fields are optional.

You can provide multiple JSON files or a folder containing JSON files.

## ▶️ Usage

### Run with a Specific JSON File

```bash
python json_rag.py banoqabil_kb.json
```

### Run with Multiple JSON Files

```bash
python json_rag.py file1.json file2.json file3.json
```

### Run with a Folder

```bash
python json_rag.py ./website_data/
```

The application automatically discovers JSON files inside the specified folder.

### Run Without Arguments

```bash
python json_rag.py
```

The application will:

1. Use `banoqabil_kb.json` automatically if it exists in the current directory.
2. Otherwise, ask you to enter the paths of your JSON files or folders.

## 💬 Asking Questions

Once the application has finished indexing the website content, it enters an interactive question-answering mode.

Example:

```text
Ready. Ask questions about Bano Qabil. Type 'exit' to quit.

Question: What is Bano Qabil?

Answer: Bano Qabil is a free IT training initiative by
Alkhidmat Foundation Pakistan that aims to provide
technology education and digital skills.

Sources:
  - About Bano Qabil: https://banoqabil.pk/about
```

You can ask questions in different languages. The assistant is instructed to respond in the language of the question.

To exit the application:

```text
exit
```

You can also use `quit` or `q`.

## ⚡ Configuration

You can customize the following parameters directly in `json_rag.py`:

| Parameter | Default Value | Description |
|---|---|---|
| `LLM_MODEL` | `openai/gpt-oss-20b` | Groq language model |
| `EMBEDDING_MODEL` | `models/gemini-embedding-001` | Google embedding model |
| `CHUNK_SIZE` | `1000` | Maximum chunk size |
| `CHUNK_OVERLAP` | `100` | Overlap between consecutive chunks |
| `TOP_K` | `4` | Number of relevant chunks retrieved |
| `UPLOAD_BATCH_SIZE` | `50` | Number of chunks uploaded per batch |
| `PINECONE_INDEX_NAME` | `pdf-rag-index` | Pinecone index name |
| `PINECONE_CLOUD` | `aws` | Pinecone cloud provider |
| `PINECONE_REGION` | `us-east-1` | Pinecone region |

## 🧠 Important Implementation Details

### 1. Dataset Fingerprinting

The application generates a SHA-256 fingerprint of the input JSON files.

This fingerprint is used to create a unique Pinecone namespace:

```python
namespace = f"web-{fingerprint(json_paths)}"
```

If the same dataset is processed again and the namespace already contains enough vectors, the application skips the embedding and uploading process.

### 2. Pinecone Namespace Isolation

The application uses namespaces to separate website datasets within the same Pinecone index.

This makes it possible to reuse an existing Pinecone index while maintaining separate datasets.

### 3. Embedding Compatibility

The `PlainListEmbeddings` class converts Google Gemini embedding responses into standard Python lists of floating-point numbers.

This helps ensure compatibility with Pinecone serialization.

### 4. Batch Processing and Retries

Document chunks are uploaded in batches of 50.

If an upload fails, the application retries the request up to five attempts with increasing waiting periods.

### 5. Context-Based Responses

The assistant is instructed to:

- Answer questions using the retrieved website context.
- Respond in the language used by the user.
- Say "I don't know" when the answer cannot be found in the provided context.
- Restrict responses to questions related to Bano Qabil.

## 📁 Project Structure

```text
project/
│
├── json_rag.py             # Main RAG application
├── banoqabil_kb.json       # Scraped website data
├── .env                    # API credentials
├── venv/                   # Python virtual environment
└── README.md               # Project documentation
```

The JSON dataset and virtual environment are local project resources and do not need to be committed to Git.

## 🔒 Security

- Keep API keys inside environment variables.
- Add `.env` to `.gitignore`.
- Never push API credentials to GitHub.
- Avoid committing large scraped datasets unless required.

Example `.gitignore`:

```gitignore
.env
venv/
__pycache__/
*.pyc
.ipynb_checkpoints/
```

## 🚧 Limitations

- The application currently supports a terminal-based interface only.
- Answers depend on the quality and coverage of the scraped website content.
- The assistant is restricted to Bano Qabil-related questions through its prompt instructions.
- A valid internet connection and working API credentials are required.
- The project currently uses a single configured Pinecone index and a namespace for each dataset fingerprint.

## 📌 Future Improvements

Potential enhancements include:

- Web-based chat interface.
- Conversation history and memory.
- Streaming responses in a web interface.
- Improved document metadata and filtering.
- Support for additional website sources.
- Document update and deletion management.
- More advanced retrieval techniques such as reranking.

---

**Built with Python, LangChain, Groq, Google Gemini, and Pinecone.**