# PDF RAG with Cosine Similarity

An end-to-end Retrieval-Augmented Generation (RAG) mini project. It reads a PDF knowledge base, extracts and chunks its text, creates sentence embeddings, retrieves the most relevant chunks using cosine similarity, and generates a grounded answer with the Groq API.

## Features

- PDF text extraction with PyMuPDF
- Overlapping word-based text chunking
- Semantic embeddings using `all-MiniLM-L6-v2`
- Cosine similarity ranking using NumPy
- Top-K relevant chunk retrieval
- Grounded answer generation using Groq
- Both Jupyter Notebook and standalone Python implementations
- Page numbers and similarity scores shown for retrieved chunks

## Project structure

```text
PDF-RAG-Cosine-Search/
├── sample_data/
│   └── sample_knowledge.pdf
├── notebooks/
│   └── PDF_RAG_Cosine_Similarity.ipynb
├── main.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## 1. Requirements

- Python 3.10 or newer
- Internet connection for the first embedding-model download
- A Groq API key for answer generation

## 2. Install dependencies

Open a terminal in the project folder:

```bash
python -m pip install -r requirements.txt
```

## 3. Configure Groq API key

Create a file named `.env` in the project root by copying `.env.example`.

Put your API key in `.env`:

```env
GROQ_API_KEY=your_actual_groq_api_key
GROQ_MODEL=llama-3.3-70b-versatile
```

Get an API key from https://console.groq.com/keys. Never commit `.env` or publish your API key.

## 4. Run the Python application

The repository includes a sample PDF so you can test the pipeline immediately:

```bash
python main.py
```

To use your own PDF:

```bash
python main.py --pdf "sample_data/your_document.pdf"
```

Optional chunk and retrieval settings:

```bash
python main.py --pdf "sample_data/your_document.pdf" --chunk-size 700 --overlap 120 --top-k 3
```

Ask questions in the terminal. Type `exit` to stop.

## 5. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `notebooks/PDF_RAG_Cosine_Similarity.ipynb` and run the cells from top to bottom. Change `PDF_PATH` to your own PDF.

## 6. How cosine similarity works

Each PDF chunk and the user's question are converted into embedding vectors. The vectors are normalized to unit length. Therefore, their dot product is equal to cosine similarity:

\[
\operatorname{cosine}(q,d)=\frac{q\cdot d}{\|q\|\|d\|}
\]

The application sorts the scores in descending order and selects the top-K chunks. These chunks become the context supplied to the language model.

A score closer to 1 indicates greater similarity in embedding space. Similarity is a retrieval signal, not a guarantee that a chunk answers the question.

## 7. Pipeline

1. Load PDF.
2. Extract text and page numbers.
3. Split text into overlapping chunks.
4. Convert chunks into embeddings.
5. Convert the user's question into an embedding.
6. Calculate cosine similarity between the query and all chunk embeddings.
7. Retrieve the top-K chunks.
8. Send the question and retrieved context to the LLM.
9. Display the generated answer.

## 8. Limitations and future enhancements

- Scanned PDFs need OCR before text extraction.
- The current implementation keeps embeddings in memory; a vector database can be added for larger collections.
- Chunking is word-based; semantic or recursive chunking can improve retrieval.
- The answer quality depends on the PDF content, retrieved context, embedding model, and LLM.
- Add evaluation using Precision@K, Recall@K, and faithfulness checks.

## 9. GitHub publication

Create a new repository on GitHub named `PDF-RAG-Cosine-Search` and set its visibility to **Public**. Do not initialize it with a README if you already have this local README.

Then run these commands from the project directory:

```bash
git init
git add .
git commit -m "Add end-to-end PDF RAG pipeline with cosine similarity"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/PDF-RAG-Cosine-Search.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

Before pushing, confirm that `.env` is not staged:

```bash
git status
```

The `.env` file is ignored by `.gitignore`. Only `.env.example` should be published.
