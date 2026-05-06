# 🧠 Semantic RAG Meeting Intelligence System

An AI-powered meeting intelligence platform designed to transform raw meeting recordings into structured, searchable, and actionable insights using speech recognition, semantic retrieval, and Large Language Models (LLMs).

The platform enables users to upload audio or video meetings and automatically generates transcriptions, summaries, action items, participant insights, and context-aware conversational retrieval for efficient meeting analysis.

---

# 🚀 Features

- 🎙️ Automatic meeting transcription using Whisper.cpp
- 🧠 AI-generated meeting summaries and action items
- 🔍 Semantic search across meeting conversations
- 💬 Conversational querying over meeting content
- 📚 Vector-based retrieval using ChromaDB
- ⚡ Context-aware information extraction
- 📈 Participant interaction and meeting analytics
- 🌐 Interactive React + Tailwind frontend
- 🔄 End-to-end AI pipeline with FastAPI backend

---

# 🧠 Problem Statement

Meetings often contain critical discussions, decisions, and action items that become difficult to track manually. Traditional note-taking methods are time-consuming and inefficient, especially for long meetings or collaborative sessions.

This project addresses the problem by combining speech-to-text systems, semantic retrieval, and LLM-powered reasoning to automatically extract meaningful insights from meeting recordings and make them searchable through natural language interaction.

---

# 🏗️ System Architecture

The platform follows a multi-stage AI workflow:

1. Users upload audio or video meeting recordings.
2. Whisper.cpp transcribes speech into structured text.
3. Transcripts are segmented and converted into embeddings.
4. Embeddings are stored inside ChromaDB vector database.
5. Relevant meeting context is retrieved using semantic similarity search.
6. Ollama-hosted LLM processes retrieved context.
7. The system generates summaries, action items, and conversational responses.

---

# ⚙️ Tech Stack

## Programming Languages
- Python
- JavaScript

## Frontend
- React (Vite)
- Tailwind CSS

## Backend
- FastAPI
- SQLModel
- SQLite

## AI/ML Components
- Whisper.cpp
- Ollama
- ChromaDB
- Semantic Search
- Retrieval-Augmented Generation (RAG)
- NLP Pipelines

## Developer Tools
- Git
- GitHub
- Docker
- Postman

---

# 📂 Project Structure

```bash
ai-meeting-intelligence/
│
├── backend/
│   ├── app.py
│   ├── transcription.py
│   ├── llm.py
│   ├── search.py
│   ├── extract.py
│   ├── models.py
│   ├── crud.py
│   ├── db.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   ├── components/
│   ├── App.jsx
│   └── api.js
│
├── docs/
│   └── TECHNICAL_WRITEUP.md
│
├── scripts/
│
├── Dockerfile
└── README.md
```

---

# 🔄 AI Pipeline Workflow

## 1. Audio/Video Upload
Users upload meeting recordings through the frontend interface.

## 2. Speech Transcription
Whisper.cpp converts meeting audio into structured text transcripts.

## 3. Transcript Processing
Meeting transcripts are segmented and cleaned for embedding generation.

## 4. Embedding & Vector Storage
Embeddings are generated and stored in ChromaDB for semantic retrieval.

## 5. Context Retrieval
Relevant transcript chunks are retrieved based on user queries.

## 6. LLM Processing
Ollama-hosted LLM processes retrieved context for reasoning and response generation.

## 7. Insight Generation
The system produces:
- Meeting summaries
- Action items
- Key decisions
- Participant insights
- Conversational responses

---

# 📊 Key Functionalities

## 🎙️ Automated Meeting Transcription
Converts raw meeting audio into searchable text transcripts.

## 📝 AI-Powered Summarization
Generates concise meeting summaries and extracts critical discussion points.

## ✅ Action Item Extraction
Identifies tasks, responsibilities, and follow-up actions discussed during meetings.

## 🔍 Semantic Meeting Search
Supports natural language queries over meeting transcripts using vector similarity search.

## 💬 Conversational Meeting Intelligence
Enables users to interact with meeting content using conversational prompts.


---

# 📈 Challenges Addressed

- Handling long meeting transcripts efficiently
- Improving retrieval relevance for conversational queries
- Managing semantic chunking for vector search
- Extracting actionable insights from unstructured speech
- Reducing hallucinated responses during summarization
- Optimizing transcription and retrieval workflows

---

# 🔍 Future Improvements

- Multi-language meeting transcription
- Speaker diarization and participant identification
- Real-time meeting analytics
- Voice-based conversational querying
- Hybrid search (keyword + semantic retrieval)
- Cloud deployment and distributed storage
- Meeting sentiment and engagement analysis

---

# 📌 Learning Outcomes

This project strengthened understanding of:

- Speech-to-text pipelines
- Semantic retrieval systems
- Vector databases and embeddings
- Retrieval-Augmented Generation (RAG)
- LLM orchestration workflows
- AI-powered summarization systems
- End-to-end AI application development
- FastAPI backend architecture

---

# 📄 License

This project is intended for educational and learning purposes.

---

# 👨‍💻 Author

Himanshu Kumar

- GitHub: https://github.com/himanshukumar8
- LinkedIn: https://www.linkedin.com/in/himanshuhhk/