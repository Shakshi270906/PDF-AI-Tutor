# PDF AI Tutor

A Retrieval-Augmented Generation (RAG) project that answers questions using information retrieved from a PDF document.

## Features
- Loads and extracts text from a PDF.
- Splits the extracted text into smaller chunks.
- Creates embeddings and stores them in an in-memory Qdrant vector store.
- Retrieves relevant text chunks for a question.
- Uses an NVIDIA language model to generate an answer based on the retrieved context.

## Technologies Used
- Python
- LangChain
- FastEmbed
- Qdrant
- NVIDIA AI Endpoints

## Setup

1. Clone or download this repository.
2. Create and activate a Python virtual environment.
3. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file in the project folder and add your NVIDIA API key:

   ```env
   NVIDIA_API_KEY=your_nvidia_api_key
   ```

5. Place the PDF at the file path configured in `main.py`.

## Run

```bash
python main.py
```

The current version runs a test question defined in `main.py`. The project is a prototype, and answer quality depends on the PDF content and model availability.

## Security
Keep your `.env` file private. Do not upload API keys or other secrets to GitHub.
