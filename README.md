# LangGraph Scratch

A project for testing and exploring LangGraph concepts.

## Setup

```bash
# Create and activate virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install langgraph langchain langchain-openai langchain-anthropic langchain-community python-dotenv
```

## Configuration

Copy `.env.example` to `.env` and add your API keys:

```bash
cp .env.example .env
```

Required keys (depending on which LLM provider you use):
- `OPENAI_API_KEY`
- `ANTHROPIC_API_KEY`
