# Document Chatbot

![Document Chatbot](DocumentChatbot.png)

## Overview

Document Chatbot is a Flask-based application for uploading documents and asking questions about their content. It uses LangChain, Ollama, and Hugging Face embeddings to process PDF, DOCX, and CSV files and provide concise, bullet-point answers.

## Features

- Upload documents in PDF, DOCX, CSV, or XLSX format
- Automatically split documents into chunks for embedding
- Build a vector store with Chroma embeddings
- Ask questions using a chatbot interface
- Streaming responses from Ollama for faster feedback
- Save chat transcripts locally

## Requirements

- Python 3.11 or newer
- `pip`
- Ollama if you want to use the built-in `OllamaLLM`

## Setup

1. Open a terminal in the project folder.
2. Create and activate a virtual environment:

   ```powershell
   python -m venv venv
   .\venv\Scripts\activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Running the app

1. Start the Flask server:

   ```bash
   python app.py
   ```

2. Open a browser and go to:

   ```text
   http://127.0.0.1:5000/
   ```

3. Upload a supported document and start chatting with the bot.

## Notes

- Make sure you have Ollama installed and configured if using the `OllamaLLM` model.
- Uploads are stored in the `uploads/` folder.
- The application currently supports `pdf`, `docx`, `csv`, and `xlsx` file formats.

## Files

- `app.py` — main Flask application
- `templates/index.html` — chat interface
- `static/style.css` — UI styling
- `uploads/` — uploaded files directory
- `DocumentChatbot.png` — project screenshot
- `requirements.txt` — Python dependencies
