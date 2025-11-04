# Multimodal RAG

This project implements a **multimodal RAG** system that unifies **text, image, audio, and video** retrieval in a single vector database.

## 🔍 Overview
- **Vector database:** ChromaDB with multimodal collections.
- **Embeddings:**
  - Text → SentenceTransformers (all-MiniLM-L6-v2)
  - Images → OpenCLIP (ViT-L/14)
  - Audio → CLAP (Contrastive Language–Audio Pre-training)
  - Video → Frame-based embeddings using CLIP
- **Retrieval:** Cross-modal similarity search (e.g., text→image, text→audio, text→video).
- **Generation:** Integration with vision-capable LLMs (GPT-4 Omni) for RAG synthesis using retrieved context.

## 🧠 Technologies
Python · PyTorch · ChromaDB · Hugging Face · LangChain · OpenCLIP · CLAP
