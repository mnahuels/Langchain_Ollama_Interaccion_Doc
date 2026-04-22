# 📚 RAG con Llama 3 para Investigación Operativa

Este proyecto implementa un sistema de **Retrieval-Augmented Generation (RAG)** utilizando **LangChain**, **Python**, **Hugging Face (embeddings)** y **LLM local con Ollama (Llama 3)**.

El objetivo es permitir que un modelo de lenguaje responda **únicamente en base a un PDF específico** (en este caso, un libro de Investigación Operativa), facilitando el estudio con respuestas precisas, definiciones y explicaciones basadas en el material académico.

---

## 🚀 Características

- 📄 Carga de documentos PDF
- 🔍 Búsqueda semántica mediante embeddings
- 🧠 Integración con LLM local (Llama 3 vía Ollama)
- 📚 Respuestas basadas exclusivamente en el contenido del documento
- ⚡ Ideal para estudiar y preparar exámenes

---

## 🧱 Tecnologías utilizadas

- **Python**
- **LangChain**
- **Hugging Face Embeddings**
- **Ollama**
- **Llama 3**
- **FAISS / Chroma (Vector Store)**

---

## 🧠 ¿Cómo funciona?

1. Se carga el PDF del libro.
2. El texto se divide en fragmentos (chunks).
3. Se generan embeddings usando Hugging Face.
4. Los embeddings se almacenan en una base vectorial.
5. Cuando el usuario hace una pregunta:
   - Se busca el contenido más relevante en el documento.
   - Se envía ese contexto al modelo LLM (Llama 3).
   - El modelo responde basándose **solo en ese contexto**.

---
