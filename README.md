# EWU Policy AI Assistant
## Retrieval-Augmented Generation (RAG) Chatbot for University Policies
An AI-powered assistant that answers questions about East West University policies using official PDF documents.
Built with LangChain, Google Gemini, ChromaDB, and Gradio.
## Features
- Answers questions based on official policy PDFs
- Uses Retrieval-Augmented Generation (RAG)
 
- Semantic search with vector embeddings

- Powered by Google Gemini (gemini-2.5-flash)

- Multi-document support

- Interactive web interface (Gradio)

- No hallucination — answers only from provided documents

##  Tech Stack

 **LLM:** Google Gemini (via LangChain)  
 **Framework:** LangChain + LangGraph  
 **Vector Database:** ChromaDB  
 **Embeddings:** Sentence Transformers (MiniLM)  
 **PDF Processing:** PyPDFLoader  
 **UI:** Gradio  
**Environment:** Google Colab  


##  Project Workflow

1. Upload university policy PDF documents  
2. Extract text from PDFs  
3. Split into manageable chunks  
4. Generate embeddings  
5. Store in vector database (ChromaDB)  
6. Retrieve relevant context for questions  
7. Generate answer using Gemini LLM  
