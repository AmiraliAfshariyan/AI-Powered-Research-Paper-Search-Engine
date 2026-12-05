# AI-Powered Research Paper Search Engine

An intelligent research paper search engine powered by Large Language Models (LLMs) and Retrieval-Augmented Generation (RAG).

This project helps users discover academic research papers based on their topics, access and download PDF documents, view papers online, and interact with an AI assistant to ask questions about research content.

## Features

- **Smart Paper Search:** Find relevant academic papers based on user-defined topics.
- **PDF Download:** Download available research papers in PDF format.
- **Online Paper Viewer:** Read research papers directly within the application.
- **AI-Powered Q&A:** Ask questions about research papers and receive AI-generated explanations and answers.
- **RAG Architecture:** Retrieve relevant information from research content to provide context-aware responses.
- **Local LLM Integration:** Run language models locally using Ollama and Qwen.

## Technologies

- Python
- Retrieval-Augmented Generation (RAG)
- Ollama
- Qwen
- Large Language Models (LLMs)
- Natural Language Processing (NLP)

## Architecture

The application combines an academic paper search system with a RAG-based question-answering pipeline.

Users search for research papers based on a topic. After selecting a paper, they can access its PDF, read it online, and ask questions about its content through an AI assistant.

The RAG architecture retrieves relevant information and provides it as context to the language model, helping generate more relevant answers.

## Installation

### Prerequisites

- Python
- Ollama
- Qwen model
- Git

### Setup

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/AI-Powered-Research-Paper-Search-Engine.git
```

2. Navigate to the project directory:

```bash
cd AI-Powered-Research-Paper-Search-Engine
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Make sure Ollama is installed and running.

5. Download the required Qwen model using Ollama:

```bash
ollama pull YOUR_QWEN_MODEL
```

6. Run the application using the provided startup script or the appropriate Python entry point.

## Project Status

Currently runs locally. Server deployment is not implemented yet.

## Future Improvements

- Cloud deployment
- Improved semantic search
- Support for additional research sources
- Enhanced document processing
- Improved RAG retrieval performance

## Author

Developed as an AI-powered research paper search and question-answering project.
