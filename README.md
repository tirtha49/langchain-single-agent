# 🤖 Single Agentic AI Assistant

A single-agent AI research assistant built using **LangChain, Groq, and Tavily Search**. The agent intelligently decides when to search the web, retrieves external information, analyzes the results, and generates informative responses.

## 🚀 Features

- **LLM Integration:** Groq
- **Web Search:** Tavily Search integration.
- **Agentic Workflow:** Reasoning and tool execution using LangChain.
- **Intelligent Search:** Uses external search only when required.
- **Interactive Execution:** Run and test the agent using Jupyter Notebook.

## 🛠️ Tech Stack

- Python
- LangChain
- LangChain Groq
- LangChain Tavily
- Tavily Search
- Jupyter Notebook

## 📂 Project Structure

```text
langchain-single-agent/
│
├── single_agent.ipynb    # Main Jupyter Notebook
├── requirements.txt      # Project dependencies
├── README.md             # Project documentation
├── .gitignore            # Git ignored files
└── .env                  # API keys (not committed)
```

## ⚙️ Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/tirtha49/langchain-single-agent.git
cd langchain-single-agent
```

### 2. Create and Activate Virtual Environment

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API Keys

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

API keys:

- [Groq API](https://console.groq.com/keys)
- [Tavily API](https://app.tavily.com/)

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `single_agent.ipynb` and execute the cells sequentially.

## 🧠 Agent Workflow

```mermaid
flowchart TD
    A[User Query] --> B[LangChain Agent]
    B --> C{External Information Required?}
    C -->|No| D[Generate Direct Answer]
    C -->|Yes| E[Tavily Search]
    E --> F[Retrieve Search Results]
    F --> G[LLM Analyzes Results]
    G --> H[Generate Final Answer]
    D --> I[Display Response]
    H --> I
```

### Execution Process

1. User submits a query through the notebook.
2. LangChain agent processes the query.
3. Groq LLM decides whether external information is required.
4. If required, Tavily Search retrieves relevant information.
5. The LLM analyzes the retrieved information.
6. The agent generates the final response.

## 💡 Example Queries

```text
What is Retrieval-Augmented Generation (RAG)?
```

```text
What are the latest developments in Generative AI?
```

```text
Compare LangChain and LlamaIndex.
```

## 📦 Dependencies

See `requirements.txt` for the project dependencies.

## 🔑 Key Concepts Learned

- Agentic AI fundamentals
- LangChain `create_agent()`
- LLM integration with Groq
- Tool integration using Tavily
- ReAct-style agent execution
- AI message and tool message handling
- Agent invocation using `agent.invoke()`

---
