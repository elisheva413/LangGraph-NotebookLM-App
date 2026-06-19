# 🏗️ LangGraph NotebookLM Mini

A research assistant app powered by LangGraph and GPT-4o-mini.  
The agent autonomously searches the internet for sources, lets you pick which ones to keep, and generates a final summary — all through a clean Streamlit UI.

---

## 🧠 How It Works

1. **Enter a topic** — you type in any research topic
2. **Agent searches** — the agent queries Tavily and retrieves relevant sources
3. **You approve** — a checklist lets you select which sources to include
4. **Agent summarizes** — the agent generates a detailed summary based only on your approved sources

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/elisheva413/LangGraph-NotebookLM-App.git
cd LangGraph-NotebookLM-App
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Set up environment variables
Create a `.env` file in the root folder (you can copy from `.env.example`):
```
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
```
- Get your OpenAI key at [platform.openai.com](https://platform.openai.com/api-keys)
- Get your Tavily key at [app.tavily.com](https://app.tavily.com)
- If one of these keys is missing, the app raises a clear startup error from `config.py`.

### 4. Run the app
```bash
streamlit run app.py
```

---

## 📁 Project Structure

```
├── app.py            # Streamlit UI
├── agent.py          # LangGraph agent logic
├── search.py         # Tavily search calls
├── config.py         # Settings and constants
├── requirements.txt
├── .env.example      # Example env variables template
└── .env              # Local secrets (not committed)
```

---

## 💡 Example Questions

| Topic | What the agent does |
|---|---|
| `Latest AI research papers 2024` | Finds recent papers and summarizes key findings |
| `Python vs JavaScript for backend development` | Gathers comparison articles and pros/cons |
| `Climate change solutions 2024` | Collects news and reports on current initiatives |
| `Best practices for React performance` | Finds technical guides and summarizes tips |
| `Electric vehicles market trends` | Pulls industry reports and news articles |

---

## 🛠️ Tech Stack

- [LangGraph](https://github.com/langchain-ai/langgraph) — agent orchestration
- [LangChain OpenAI](https://github.com/langchain-ai/langchain) — GPT-4o-mini integration
- [Tavily](https://tavily.com) — real-time web search
- [Streamlit](https://streamlit.io) — UI framework
