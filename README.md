# 📰 NewsGenie – An Agentic AI-Powered News Intelligence and Information Assistant

NewsGenie is an AI-powered news and information assistant built using **Google Gemini, LangChain, LangGraph, Retrieval-Augmented Generation (RAG), and Agentic AI**.

The application combines external news retrieval, web search, semantic search, and conversational AI to provide users with relevant information through an interactive Streamlit interface.

NewsGenie supports general conversations, current news queries, knowledge-base-based questions, and external research requests through an AI agent capable of dynamically selecting and executing search tools.

---

## 📌 Project Overview

With the increasing volume of information available online, finding relevant news and understanding different topics can become challenging.

NewsGenie addresses this by integrating multiple AI technologies and information retrieval techniques into a unified conversational assistant.

The application uses Google's Gemini model as its primary language model for query classification, natural-language understanding, and response generation.

It integrates:

- **GNews API** to retrieve topic-specific news articles.
- **Tavily Search API** to retrieve additional information from the web.
- **LangChain** to build prompt templates, LLM processing chains, and tool integrations.
- **LangGraph** to orchestrate workflows and manage conditional query routing.
- **ChromaDB** to store news document embeddings and support semantic retrieval.
- **Gemini Embeddings** to convert news documents and user queries into numerical vectors.
- **Pydantic** to define and validate structured news summaries.
- **Streamlit** to provide an interactive conversational interface.

The project demonstrates how LLMs, RAG, external APIs, and agent-based tool execution can work together to build an intelligent information assistant.

---

## 🎯 Project Objectives

- Develop an AI-powered assistant capable of handling general and news-related questions.
- Integrate external news retrieval through the GNews API.
- Retrieve additional information using Tavily web search.
- Implement prompt engineering and structured outputs using Pydantic.
- Develop a RAG pipeline using Gemini embeddings and ChromaDB.
- Perform semantic search over stored news documents.
- Use LangChain to integrate language models, prompts, and retrieval components.
- Use LangGraph for query classification, conditional routing, and workflow orchestration.
- Implement an AI agent capable of selecting and executing external search tools.
- Maintain conversational context across multiple interactions.
- Build an interactive Streamlit application connected to the AI backend.

---

## ✨ Key Features

### 1. Gemini LLM Integration

NewsGenie uses Google's Gemini model for natural-language understanding and response generation.

The model is integrated using the Google GenAI Python SDK and is used throughout the application's processing workflows.

**Implemented capabilities:**
- Natural-language response generation.
- Query classification.
- Context-aware answer generation.
- Gemini function calling.
- Structured output generation.

### 2. News Retrieval Using GNews API

NewsGenie integrates the GNews Search API to retrieve news articles based on user queries.

The retrieval function processes the API response and extracts relevant article information.

**Information retrieved includes:**
- Article headline.
- Description.
- Publishing source.
- Publication date.
- Article URL.

The retrieved information is passed to Gemini through LangChain for response generation.

### 3. Web Search Using Tavily

Tavily Search API provides additional information beyond conventional news articles.

It allows NewsGenie to retrieve relevant online resources and supporting information for user queries.

The search integration extracts:
- Result title.
- Source URL.
- Relevant content.

GNews and Tavily complement each other by providing different external information sources.

### 4. Prompt Engineering and Structured Outputs

NewsGenie uses task-specific prompt templates to guide Gemini's responses.

Pydantic is used to define and validate a structured news-summary schema.

The `NewsArticleSummary` model contains:

- Headline
- Category
- Summary
- Key highlights
- Source
- Publication date

Gemini's structured output capability generates JSON responses that can be validated against the Pydantic schema.

### 5. Retrieval-Augmented Generation (RAG)

NewsGenie implements a RAG pipeline to retrieve relevant information from a stored news knowledge base before generating responses.

The pipeline consists of:

1. **Document Loading:** Collect news articles using the existing retrieval functions.
2. **Text Splitting:** Divide news documents into smaller chunks using LangChain's `RecursiveCharacterTextSplitter`.
3. **Embedding Generation:** Generate embeddings using Google's `gemini-embedding-001` model.
4. **Vector Storage:** Store document chunks and embeddings in ChromaDB.
5. **Semantic Search:** Retrieve relevant chunks based on the meaning of the user's question.
6. **Response Generation:** Pass retrieved information to Gemini through the existing LangChain processing chain.

**Text splitting configuration:**
- Chunk Size: 1000
- Chunk Overlap: 150

The project uses Gemini embedding task types:
- `RETRIEVAL_DOCUMENT` for document embeddings.
- `RETRIEVAL_QUERY` for user-query embeddings.

The generated embeddings are 3,072-dimensional vectors.

ChromaDB stores the document text, embeddings, and metadata, including article titles, sources, URLs, and publication dates.

Cosine similarity is used for vector retrieval.

### 6. LangChain Integration

LangChain connects the different LLM and information retrieval components.

It is used for:
- Prompt template creation.
- Gemini integration through reusable processing chains.
- Combining retrieved information with user questions.
- Creating reusable news and general-response workflows.
- Registering GNews and Tavily as tools for the AI agent.

### 7. LangGraph Workflow Orchestration

LangGraph manages NewsGenie's query-processing workflow.

A query classifier identifies the user's request and routes it to the appropriate response node.

The application supports four query categories:

| Route | Functionality |
|---|---|
| GENERAL | Handles general questions and conversations. |
| NEWS | Retrieves recent news through GNews and additional information through Tavily. |
| RAG | Retrieves relevant information from the ChromaDB knowledge base. |
| AGENT | Uses Gemini function calling to select and execute external search tools. |

Conditional routing allows the application to process different types of requests through dedicated workflow nodes.

### 8. Agentic AI and Tool Calling

NewsGenie includes an AI agent powered by Gemini's native function-calling capability.

The agent can dynamically select between two registered external search tools:

- `gnews_search_tool`
- `tavily_search_tool`

The agent workflow:

1. Receives the user's request.
2. Sends the request and available function declarations to Gemini.
3. Identifies the function selected by Gemini.
4. Executes the corresponding search tool.
5. Sends the retrieved information back to Gemini.
6. Generates a final natural-language response.

This enables NewsGenie to retrieve external information based on the user's request rather than relying entirely on the model's existing knowledge.

### 9. Conversation Memory

NewsGenie uses LangGraph checkpointing with `InMemorySaver` to maintain conversation history.

Each conversation is associated with a separate thread ID.

This allows the application to:
- Retain previous messages within a conversation.
- Handle follow-up questions.
- Maintain separate conversation sessions.
- Provide contextual responses.

For news queries, the current question is kept separate from conversation history during external retrieval. GNews and Tavily receive the current question, while relevant conversation history can be provided to Gemini for contextual response generation.

### 10. Streamlit User Interface

NewsGenie includes an interactive chat interface developed using Streamlit.

The frontend communicates with a Flask backend API, which connects user requests to the existing LangGraph workflow.

**Interface functionality:**
- Conversational chat interface.
- User and assistant message display.
- Session-based conversation history.
- Unique conversation IDs.
- New Conversation option.
- Loading indicator while processing requests.
- Backend communication through HTTP POST requests.

The Flask backend processes incoming questions and returns AI-generated responses to the Streamlit frontend.

---

## 🏗️ Project Architecture

The overall NewsGenie architecture combines query classification, external information retrieval, vector-based retrieval, and AI response generation.

```text
                 USER
                   |
                   v
           STREAMLIT INTERFACE
                   |
                   v
             FLASK BACKEND
                   |
                   v
          LANGGRAPH WORKFLOW
                   |
                   v
            QUERY CLASSIFIER
                   |
          +--------+--------+---------+
          |        |        |         |
          v        v        v         v
        GENERAL   NEWS      RAG      AGENT
          |        |        |         |
          v        v        v         v
        GEMINI   GNEWS   CHROMADB   GEMINI
                 TAVILY     |       FUNCTION
                   |        |       CALLING
                   |        |         |
                   v        v         v
                RETRIEVED INFORMATION
                         |
                         v
                   GEMINI LLM
                         |
                         v
                 GENERATED RESPONSE
                         |
                         v
                  STREAMLIT CHAT
```

### RAG Knowledge Base Architecture

```text
       GNEWS API
           |
           v
     NEWS ARTICLES
           |
           v
     DOCUMENT LOADING
           |
           v
       TEXT CHUNKS
           |
           v
    GEMINI EMBEDDINGS
           |
           v
        CHROMADB
           |
           v
     SEMANTIC SEARCH
           |
           v
   RETRIEVED DOCUMENTS
           |
           v
      LANGCHAIN
           |
           v
       GEMINI LLM
           |
           v
    CONTEXTUAL ANSWER
```

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Gemini | Language understanding and response generation |
| Google GenAI SDK | Gemini model and embedding integration |
| Gemini Embeddings | Document and query vector generation |
| Pydantic | Structured output definition and validation |
| LangChain | Prompt templates, processing chains, and tools |
| LangGraph | Workflow orchestration and conditional routing |
| ChromaDB | Vector database and semantic retrieval |
| GNews API | News article retrieval |
| Tavily Search API | Web search and information retrieval |
| Streamlit | Interactive frontend |
| Flask | Backend REST API |
| Requests | HTTP communication and API integration |
| Google Colab | Development and execution environment |

---

## 💻 Development Environment

The project was developed and tested using:

- Google Colab
- Python
- Google Gemini API
- GNews API
- Tavily Search API

The notebook contains the implementation, installation steps, integration code, and testing sections.

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/kasulamanasa66/NewsGenie-Agentic-AI-News-Assistant.git
```

Replace `YOUR_USERNAME` with your GitHub username.

### 2. Open the Notebook

Open the notebook:

`NewsGenie_Agentic_AI_News_Assistant.ipynb`

Upload it to Google Colab or open it directly from your GitHub repository using Google Colab.

### 3. Configure API Keys

NewsGenie requires API keys for the following services:

| Service | Environment Variable |
|---|---|
| Google Gemini | `GEMINI_API_KEY` |
| GNews | `GNEWS_API_KEY` |
| Tavily | `TAVILY_API_KEY` |

Add these credentials through **Google Colab Secrets**.

Enable notebook access to the secrets.

The notebook retrieves the credentials programmatically, rather than storing them directly in the source code.

**Important:** Never commit API keys or other credentials to GitHub.

### 4. Install Dependencies

The notebook contains installation cells for the required libraries.

The main dependencies include:

```bash
pip install google-genai
pip install langchain
pip install langgraph
pip install langchain-text-splitters
pip install chromadb
pip install tavily-python
pip install streamlit
pip install flask
pip install pydantic
pip install requests
```

Run the notebook's installation cells in the provided order.

### 5. Execute the Notebook

Run the notebook sequentially from the beginning.

The notebook covers:

- Gemini configuration.
- GNews and Tavily integration.
- LangChain prompt templates and processing chains.
- LangGraph workflow creation.
- Conversation memory.
- Streamlit frontend and Flask backend.
- Pydantic structured outputs.
- RAG implementation using Gemini embeddings and ChromaDB.
- AI agent implementation and Gemini function calling.
- Final workflow integration and testing.

### 6. Launch the Streamlit Application

The notebook creates the Streamlit application file (`app.py`) and starts the Flask backend and Streamlit servers.

The application uses:
- Flask backend: Port `8503`
- Streamlit frontend: Port `8502`

Google Colab's port proxy is used to generate a browser-accessible URL for the Streamlit application.

Keep the Colab runtime active while using the application.

---

## 🧪 Testing and Validation

Different components of NewsGenie were tested independently and through the integrated workflow.

The notebook includes tests for:

- Gemini response generation.
- GNews article retrieval.
- Tavily web search.
- LangChain and Gemini integration.
- Pydantic structured output validation.
- Gemini structured news generation.
- ChromaDB document storage.
- Gemini embedding generation.
- Semantic search.
- RAG response generation.
- LangGraph query classification.
- Conditional workflow routing.
- AI agent function calling.
- External tool execution.
- Conversation memory.
- Flask backend API.
- Streamlit application integration.

The final LangGraph workflow was tested with GENERAL, NEWS, RAG, and AGENT queries.

---

## 📊 What We Achieved

Through the development of NewsGenie, we implemented an AI-powered news and information assistant that brings together multiple AI technologies and external information sources.

Key achievements include:

- Integrated Google Gemini for natural-language understanding and response generation.
- Implemented prompt engineering and Pydantic-based structured outputs.
- Integrated GNews API and Tavily web search.
- Developed a RAG pipeline using Gemini embeddings and ChromaDB.
- Implemented semantic search over stored news documents.
- Used LangChain to build LLM-powered processing chains and integrate components.
- Used LangGraph to manage workflows, query classification, and conditional routing.
- Implemented an AI agent capable of invoking news and web search tools.
- Added conversation memory for contextual follow-up questions.
- Developed a Streamlit interface connected to a Flask backend.
- Incorporated basic error handling and fallback responses for unavailable search results.

---

## 🔮 Future Enhancements

The following improvements can be explored in future versions of NewsGenie:

- **Expanded News Sources:** Integrate additional trusted news providers to improve information coverage.
- **Improved News Freshness:** Introduce better mechanisms for retrieving and prioritizing the latest news.
- **Advanced RAG:** Explore hybrid search, reranking, and improved retrieval strategies.
- **Source Citations:** Display article links and references alongside generated responses for easier verification.
- **Multilingual Support:** Enable users to search for and receive news in multiple languages.
- **News Personalization:** Introduce topic preferences to provide more relevant news based on user interests.
- **Evaluation and Monitoring:** Implement systematic evaluation of retrieval quality and response accuracy.
- **Enhanced User Experience:** Add features such as news categories and saved conversations.

---

## 📝 Conclusion

NewsGenie demonstrates the practical application of Generative AI, Retrieval-Augmented Generation, and Agentic AI in building an intelligent news and information assistant.

By integrating Google Gemini, LangChain, LangGraph, ChromaDB, external search APIs, and Streamlit, the project brings together information retrieval, contextual response generation, and tool-based interactions in a single application.

This project provided practical experience in developing LLM-powered applications, implementing RAG workflows, working with vector databases, integrating external APIs, and orchestrating AI workflows.

Overall, NewsGenie serves as a learning project demonstrating how different AI technologies can work together to create an interactive information assistant.

---

## 👩‍💻 Author

**Manasa Kasula**

B.Tech – Computer Science and Engineering

---

## ⭐ Acknowledgements

- Google Gemini and Google GenAI SDK
- LangChain and LangGraph
- ChromaDB
- GNews API
- Tavily Search API
- Streamlit
- Flask
- Simplilearn learning program
