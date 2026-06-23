# Agentic AI - Shopping Assistant

An intelligent, agent-based shopping assistant built with Python, Streamlit, LangChain, and Groq. 

This application features an interactive chatbot that allows users to search for products in a mock store via text or image uploads. The agent intelligently parses requirements, queries a local database, fetches product ratings, and even handles order placement.

## Features

- **Text-based Product Search**: Describe what you want (e.g., "I want to buy organic honey with a 4.5+ rating for under $20"), and the agent will find matching products, apply price and organic filters, and fetch reviews.
- **Shop by Image**: Upload a photo of a product. The application uses a vision model to analyze the image, extract key attributes (like product type and whether it's organic), and finds similar items in the store.
- **Automated Ordering**: Once you find the perfect product, you can confirm your purchase directly in the chat, and the agent will place the order for you.
- **Local SQLite Database**: A lightweight mock database (`store.db`) containing products, reviews, and orders.

## Tech Stack

- **Frontend**: [Streamlit](https://streamlit.io/)
- **Agent Framework**: [LangChain](https://www.langchain.com/)
- **LLMs (via [Groq](https://groq.com/))**:
  - `qwen/qwen3-32b` for the main conversational agent.
  - `meta-llama/llama-4-scout-17b-16e-instruct` for product image analysis.
- **Database**: SQLite (`sqlite3`)
- **Package Management**: `uv` (as indicated by `uv.lock`)

## Project Structure

```text
.
├── pyproject.toml              # Project metadata and dependencies
├── uv.lock                     # Lockfile for reproducible builds
├── .env.sample                 # Sample environment variables file
└── shopping_agent/
    ├── app.py                  # Main Streamlit application
    ├── shopping_agent.py       # LangChain agent and tools definition
    ├── setup_db.py             # Script to initialize and populate the SQLite database
    ├── reviews_api.py          # Helper functions for fetching product ratings
    └── store.db                # Local SQLite database (generated)
```

## Setup & Installation

1. **Clone the repository and navigate to the project directory.**

2. **Set up the environment:**
   Ensure you have Python 3.14+ installed. Install the dependencies using `uv` (or standard `pip` if you prefer):
   ```bash
   uv sync
   ```

3. **Configure Environment Variables:**
   Copy the sample environment file to `.env`:
   ```bash
   cp .env.sample .env
   ```
   Open `.env` and add your Groq API Key:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   ```

4. **Initialize the Database:**
   Run the setup script to create `store.db` and populate it with sample products and reviews:
   ```bash
   python shopping_agent/setup_db.py
   ```

## Running the Application

Start the Streamlit app:

```bash
streamlit run shopping_agent/app.py
```

The application will open in your default web browser. You can start chatting with the assistant or use the sidebar to upload a product image.
