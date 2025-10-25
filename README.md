# Web Research Assistant - LangGraph Agent

A comprehensive web research agent built with LangGraph that performs automated research using Tavily search, web content extraction, and AI-powered summarization.

## Features

- **Web Search**: Multi-source search using Tavily API
- **Content Extraction**: Intelligent web page content loading with WebBaseLoader
- **Summarization**: AI-powered document summarization using Google Gemini
- **Report Generation**: Comprehensive research reports with citations
- **Streaming Support**: Real-time progress updates during research
- **Memory Management**: Session persistence with LangGraph checkpointing

## Architecture

This agent implements a LangGraph workflow with the following nodes:

1. **Web Search Agent** - Searches multiple sources using Tavily
2. **Content Loader** - Extracts and cleans content from URLs
3. **Document Summarizer** - Summarizes individual pages with LLM
4. **Report Writer** - Combines summaries into coherent report
5. **Citation Cache** - Manages citations and caches results

## Requirements

- Python 3.11+
- Google Gemini API key
- Tavily API key (for web search)

## Installation

```bash
pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file with:

```env
GOOGLE_API_KEY=your-google-api-key
TAVILY_API_KEY=your-tavily-api-key
```

## Usage

### Basic Research

```python
from agent import run_research

result = run_research("Latest developments in renewable energy 2024")
print(result["final_report"])
```

### Streaming Research

```python
from agent import run_research_stream

for update in run_research_stream("AI trends 2024"):
    if update["type"] == "status":
        print(f"Progress: {update['progress']}% - {update['message']}")
    elif update["type"] == "result":
        print("Research complete!")
        print(update["data"]["report"])
```

## Testing

Run the agent directly:

```bash
python agent.py
```

This will execute a test query and display the results.

## Project Type

- **Framework**: LangGraph
- **Agent Type**: Research & Summarization
- **Runtime**: Python 3.11
- **Dependencies**: langchain, langgraph, tavily-python

## License

Private - For testing purposes only
