# Website Summarizer using Local LLM (LLaMA + Ollama)

This project is a simple end-to-end website summarizer that:
- Fetches and cleans website content
- Removes HTML noise (scripts, styles, images)
- Sends clean text to a local LLM
- Generates concise summaries

## Tech Stack
- Python
- BeautifulSoup
- Requests
- Ollama (LLaMA)
- OpenAI-compatible API format

## How it works
1. User provides a website URL
2. Website content is fetched and cleaned
3. Text is truncated to fit LLM context limits
4. A local LLaMA model (via Ollama) generates the summary

## Setup
1. Install Ollama and run a model (e.g. llama3)
2. Create a Python virtual environment
3. Install dependencies
4. Run the script locally

## Notes
- This project runs locally (IDE + Ollama)
- Built as a learning project while studying LLM engineering
- Inspired by coursework; implementation and debugging done independently
