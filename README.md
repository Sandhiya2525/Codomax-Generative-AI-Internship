# Codomax-Generative-AI-Internship
Codomax Generative AI Internship

About

This repository contains my practical work completed during the Generative AI internship at Codomax Digital Solutions.

Modules

Module 01: Generative AI Foundations

- Practical exercises and learning activities.
- Notebook: "module_01_Generative_AI_Foundations.ipynb"

Module 02: Prompt Engineering & AI Productivity

- Zero-shot and few-shot prompting
- Role-based prompting and constraints
- Structured JSON outputs
- Text summarization and classification
- AI text generation
- Python coding and debugging
- Prompt evaluation and testing
- AI productivity toolkit

Notebook: "Codomax_Generative_AI_Module_02_Prompt_Engineering.ipynb"

Tools Used

- Python
- Google Colab
- Hugging Face Transformers
- GitHub

Author
## Module 03 – LLM APIs & Application Development

### Project: AI Chatbot using Gemini API

Technologies: Python, Google Gemini API, Google GenAI SDK, Streamlit.

### Features
- AI-generated responses
- Conversation history
- Model parameter configuration
- Structured JSON responses
- API error handling
- Token optimization
- Interactive chatbot website

### Run the Application

Install dependencies:

pip install -r requirements.txt

Run:

streamlit run app.py

### Internship
Codomax Generative AI Internship – Module 03

Generative AI Intern

# Chat With Your Documents – RAG Project

## Codomax Generative AI Internship – Module 04

### Project Overview
This project demonstrates a Retrieval-Augmented Generation (RAG) system that allows users to ask questions about an uploaded document and receive answers based on its content.

### Technologies Used
- Python
- Google Colab
- Sentence Transformers
- FAISS
- Hugging Face Transformers
- FLAN-T5

### Project Workflow
1. Document Upload
2. Text Extraction
3. Text Chunking
4. Embedding Generation
5. Vector Database Creation using FAISS
6. Relevant Document Retrieval
7. Answer Generation using FLAN-T5

### Features
- Extracts text from PDF documents.
- Converts text into embeddings.
- Stores embeddings in a FAISS vector database.
- Retrieves relevant document content.
- Generates answers using an LLM.
- Supports question answering based on document content.

### Learning Outcomes
- Understood Retrieval-Augmented Generation (RAG).
- Learned embeddings and vector databases.
- Implemented document processing and retrieval.
- Connected retrieved context with a language model.

### Internship
Codomax – Generative AI Internship  
Module 04: RAG, Embeddings & Vector Databases

# Module 05 – AI Agents, Tools & Automation

## Internship
Codomax Generative AI Internship

## Project Overview
This project demonstrates a basic AI agent that understands tasks, selects suitable tools, executes actions, processes results, and responds to users.

## Technologies Used
- Python
- FLAN-T5
- Hugging Face Transformers
- GitHub API
- SQLite

## Features
- LLM-based tool selection
- Calculator tool
- GitHub API integration
- SQLite database memory
- Agent state management
- Safety and error handling

## Agent Workflow
Understand Task → Decide Action → Use Tool → Process Result → Respond

## Learning Outcomes
- Understanding AI agents and chatbots
- Tool calling and API integration
- Agent memory and state management
- Database operations
- Agent frameworks, safety, and limitations
# Generative AI Capstone Project

## 1. Project Overview

This project demonstrates an integrated Generative AI application built using Python and Hugging Face Transformers.

The application combines a Large Language Model (LLM), Prompt Engineering, Retrieval-Augmented Generation (RAG), FAISS vector search, Python tools, and an AI agent with an interactive Gradio interface.

The project was developed as part of the **Codomax Generative AI Internship – Module 06**.

## 2. Technologies Used

- Python
- Google Colab
- Hugging Face Transformers
- FLAN-T5 Base
- Sentence Transformers
- FAISS
- Gradio
- NumPy

## 3. Key Features

### 3.1 LLM Integration
Uses the `google/flan-t5-base` language model locally to understand prompts and generate responses.

### 3.2 Prompt Engineering
Uses structured prompts with clear instructions to generate relevant and understandable answers.

### 3.3 Retrieval-Augmented Generation (RAG)
- Stores knowledge documents in a knowledge base.
- Converts documents into numerical embeddings using Sentence Transformers.
- Uses FAISS for similarity-based document retrieval.
- Provides retrieved context to the language model to generate answers.

### 3.4 Python Tools
The application includes two tools:

- **Calculator:** Performs mathematical calculations.
- **Knowledge Search:** Retrieves relevant information from the knowledge base.

### 3.5 AI Agent
The AI agent analyses the user's task, selects an appropriate tool, executes it, and returns the result.

### 3.6 Interactive User Interface
Uses Gradio to provide a simple interface where users can enter questions or calculations and receive AI-generated responses.

## 4. System Architecture

The application follows this workflow:

1. User enters a question or task.
2. Gradio receives the input.
3. The AI agent analyses the task.
4. The agent selects the appropriate tool.
5. The selected tool executes the task.
6. For knowledge questions, relevant documents are retrieved using FAISS.
7. Retrieved context is passed to FLAN-T5.
8. The application displays the final response.

Refer to `architecture.png` for the system architecture diagram.

## 5. Project Structure

```text
Module-06-GenAI-Capstone/
│
├── Codomax_Module_06_GenAI_Capstone.ipynb
├── README.md
└── architecture.png
```

## 6. How to Run the Project

1. Open `Codomax_Module_06_GenAI_Capstone.ipynb` in Google Colab.
2. Install the required Python libraries.
3. Import the necessary modules.
4. Load the FLAN-T5 language model.
5. Create the knowledge base and FAISS index.
6. Initialize the Python tools and AI agent.
7. Run the Gradio interface cell.
8. Enter a question or calculation to interact with the application.

## 7. Sample Test Cases

| User Input | Expected Function |
|---|---|
| Explain Generative AI | Knowledge Search |
| What is Retrieval-Augmented Generation? | Knowledge Search |
| Calculate 25 * 4 + 10 | Calculator |

## 8. LLM Implementation Note

This project currently uses the locally loaded Hugging Face `google/flan-t5-base` model for text generation.

A hosted external LLM API is not integrated in this implementation.

## 9. Project Deliverables

- Python Jupyter Notebook
- README documentation
- System architecture diagram
- Interactive Gradio application

## 10. Project Status

Core capstone components have been integrated and tested.

**Developed as part of the Codomax Generative AI Internship – Module 06.**
