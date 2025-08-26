# 📄 PDF Question & Answering System

Interactively ask questions about your PDF documents using state-of-the-art AI models!  
Upload one or more PDFs, click **Load PDFs**, and then ask questions about their content.  
Built with 🤗 Transformers, Sentence Transformers, FAISS, and Gradio.

---

## 🚀 Features

- **Multiple PDF Upload:** Combine and query multiple PDFs at once.
- **Semantic Search:** Fast, relevant context retrieval using vector embeddings and FAISS.
- **Question Answering:** Extracts precise answers from your documents using a QA model.
- **Suggested Questions:** Automatically generates helpful question prompts.
- **User-Friendly UI:** Built with Gradio for an interactive web interface.
- **Robust Guardrails:** Detects out-of-scope questions and low-confidence answers.

---

## 🛠️ How It Works

1. **Upload PDFs**  
   Upload one or more PDF files (text-based, not scanned images).

2. **Load & Index**  
   The system extracts text, splits it into overlapping chunks, and builds a FAISS vector index for semantic search.

3. **Ask Questions**  
   Enter your question or click a suggested question. The system retrieves the most relevant chunks and uses a QA model to extract the answer.

4. **Get Answers**  
   Answers are shown with confidence scores and source snippets. Guardrails ensure only in-scope, high-confidence answers are returned.

---

## 📦 Dependencies & Module Explanations

| Module                | Purpose                                                                 | Why Used / Performance Notes                                                                                  |
|-----------------------|-------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| `transformers`        | Provides the question-answering pipeline (DistilBERT)                   | State-of-the-art QA, lightweight and fast. Good accuracy for extractive QA.                                   |
| `torch`               | Backend for transformers                                                | Required for running transformer models. Efficient tensor computation.                                         |
| `sentence-transformers` | Generates vector embeddings for text chunks and queries                | Enables semantic similarity search. Small model (`all-MiniLM-L6-v2`) is fast and memory-efficient.            |
| `faiss-cpu`           | Builds and searches the vector index                                    | Enables fast nearest-neighbor search for relevant context. Scales to thousands of chunks, real-time retrieval.|
| `gradio`              | Builds the interactive web UI                                           | Simple, no-code interface for users. Fast, responsive, easy to deploy.                                        |
| `pypdf`               | Extracts text from PDF files                                            | Handles multi-page PDFs robustly. Fast for text-based PDFs.                                                   |
| `numpy`               | Array and vector operations                                             | Needed for embedding normalization and FAISS. Highly optimized.                                               |
| `re`                  | Regular expressions for text cleaning and splitting                     | Cleans and parses text efficiently. Negligible overhead.                                                      |
| `traceback`           | Error reporting                                                         | Debugging and robust error handling. Only used on errors.                                                     |
| `html.escape`         | Escapes HTML in answers/snippets                                       | Prevents UI injection issues. Negligible overhead.                                                            |
| `os`                  | Environment and file path handling                                      | Suppresses warnings, gets filenames. Negligible overhead.                                                     |
| `typing`              | Type hints for clarity                                                  | Improves code readability. No runtime cost.                                                                   |

---

## 📚 Notebook Cell-by-Cell Breakdown

### 1️⃣ Install Dependencies

- Installs all required Python packages.
- Sets an environment variable to reduce noisy warnings.
- Prints a completion message.

### 2️⃣ Core Logic, Models, and Helpers

#### **Configuration & Constants**
- Sets chunk size, overlap, retrieval count, and thresholds for similarity and QA confidence.

#### **Model Loading**
- Loads the Sentence Transformer for embeddings.
- Loads the DistilBERT QA pipeline.

#### **Text Processing**
- `extract_text_from_pdfs`: Reads and combines text from uploaded PDFs.
- `split_into_chunks`: Splits text into overlapping chunks for better context retrieval.

#### **Vector Store (FAISS)**
- `build_faiss_index`: Encodes chunks and builds a FAISS index for fast similarity search.
- `retrieve_relevant_chunks`: Finds the most relevant chunks for a given question.

#### **Question Answering & Content Analysis**
- `answer_with_qa_model`: Uses the QA model to extract answers from the most relevant chunks.
- `detect_topic`: Heuristically summarizes the document topic.
- `generate_suggested_questions`: Suggests questions based on headings or provides generic ones.
- `guard_out_of_scope`: Ensures answers are in-scope and confident, otherwise suggests alternatives.

### 3️⃣ Gradio User Interface

- `load_pdfs_handler`: Handles PDF upload, extraction, chunking, indexing, and updates the UI.
- `ask_question_handler`: Handles user questions, retrieves context, runs QA, applies guardrails, and formats the answer.
- **UI Layout:**  
  - File upload, load button, status/topic display  
  - Question box, ask button, answer display  
  - Suggested question buttons  
- **Event Handlers:**  
  - Load PDFs button triggers document processing  
  - Ask button triggers answer generation  
  - Suggested question buttons auto-fill the question box  
- **App Launch:**  
  - `demo.launch(share=True, debug=True)` starts the Gradio app.

---

## 🏎️ Performance Notes

- **Fast Indexing:** Handles up to 1500 chunks per session.
- **Efficient Retrieval:** FAISS enables real-time semantic search.
- **QA Model:** DistilBERT is lightweight, balancing speed and accuracy.
- **UI:** Gradio provides a smooth, interactive experience.

---

## ⚠️ Limitations

- Only works with text-based PDFs (not scanned images).
- Answers are extractive (copied from the document), not generative.
- Large PDFs may take longer to process.

---

## 💻 Usage

1. **Run all cells in the notebook.**
2. **Upload your PDF(s) and click "Load PDFs".**
3. **Ask questions or click a suggested question.**
4. **View answers, confidence, and source snippets.**

---

## 🤝 Credits

- [HuggingFace Transformers](https://huggingface.co/transformers/)
- [Sentence Transformers](https://www.sbert.net/)
- [FAISS](https://github.com/facebookresearch/faiss)
- [Gradio](https://gradio.app/)
- [PyPDF](https://pypdf.readthedocs.io/)

---

## 📝 License

MIT License

---

> _Made with ❤️ for
