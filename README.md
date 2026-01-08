# 📄 Multimodal Document Retrieval (ChromaDB)

This project implements a **multimodal document retrieval system** using **ChromaDB**, where both **text and images extracted from PDF documents** are embedded, indexed, and searched together.

---

## 🚀 Features
- Extracts **text blocks** from PDFs
- Extracts **images + captions** from PDFs
- Generates **text and image embeddings**
- Stores embeddings in **ChromaDB**
- Supports **unified text + image search**
- Returns **page number & bounding box metadata**

---

## 🧠 Architecture
PDF → Text Embeddings → ChromaDB
PDF → Image Embeddings → ChromaDB
Query → Search → Merge → Ranked Results


---

## 🛠 Tech Stack
- Python
- ChromaDB
- PyMuPDF
- Text Embeddings (LLM-based)
- Image Embeddings (CLIP / Vision model)

---

## 🔍 Example Query
```python
answer_query("Explain the architecture diagram")
