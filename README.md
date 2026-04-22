# 📚 RAG con Llama 3 para Investigación Operativa

Este proyecto implementa un sistema de **RAG** utilizando **LangChain**, **Python**, **HuggingFace (embeddings)** y **LLM local con Llama 3**.

El objetivo es permitir que un modelo de lenguaje responda **únicamente en base a un PDF específico** (en este caso, un libro de Investigación Operativa), facilitando el estudio con respuestas precisas, definiciones y explicaciones basadas en el material académico.

---

## 🚀 Características

- 📄 Carga de documentos PDF
- 🔍 Búsqueda semántica mediante embeddings
- 🧠 Integración con LLM local (Llama 3)
- 📚 Respuestas basadas exclusivamente en el contenido del documento
- ⚡ Ideal para estudiar y preparar exámenes

---

## 🧱 Tecnologías utilizadas

- **Python**
- **LangChain**
- **HuggingFace(Para los Embeddings)**
- **Ollama(llama3)**
- **Chroma (Vector Store)**

---

## 🧠 ¿Cómo funciona?

1. Se carga el PDF del libro.
2. El texto se divide en fragmentos (chunks).
3. Se generan embeddings usando un modelo de HuggingFace.
4. Los embeddings se almacenan en una base vectorial local.
5. Cuando el usuario hace una pregunta:
   - Se busca el contenido más relevante en el documento.
   - Se envía ese contexto al modelo LLM (Llama 3).
   - El modelo responde basándose **solo en ese contexto**.

---
