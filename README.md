# 📚 RAG Chatbot with LangChain, Chroma, and OpenAI

This project implements a **Retrieval-Augmented Generation (RAG) chatbot** using [LangChain](https://www.langchain.com/), [ChromaDB](https://www.trychroma.com/), [OpenAI](https://openai.com/), and [Gradio](https://gradio.app/).  
Following [Ed Donner’s course on LLMs](https://github.com/ed-donner) (credits to him for the dataset and learning material).
It loads Markdown documents from the `data/` folder, splits them into chunks, embeds them using **HuggingFace embeddings**, stores them in a **vector database (Chroma)**, and enables natural language Q&A via a conversational chatbot interface.

---

## 🚀 Features
- Load Markdown documents from the dataset
- Split text into manageable chunks
- Generate embeddings with HuggingFace models
- Store and query document embeddings using **Chroma**
- Use **ConversationalRetrievalChain** for chat with memory
- Interactive chatbot interface with **Gradio**

