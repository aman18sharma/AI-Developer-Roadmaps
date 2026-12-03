# LangChain Course

Hands-on notebooks and experiments for learning **LangChain** and building agentic AI workflows.

## Project Structure

```text
.
├── notebooks/
│   ├── 1-langchain-intro.ipynb
│   ├── 2-model-integration.ipynb
│   ├── 3-tools-creation.ipynb
│   ├── 4-messages.ipynb
│   ├── 5-structured-output.ipynb
│   └── 6-middleware.ipynb
├── src/
│   └── langchain_course/
│       └── __init__.py
├── pyproject.toml
├── requirements.txt
└── .env
```

## Prerequisites

- Python **3.14+**
- [uv](https://docs.astral.sh/uv/) (recommended) or `pip`

## Setup

1. **Clone the repository** and navigate to the project directory:

   ```bash
   cd Langchain
   ```

2. **Install dependencies** using `uv`:

   ```bash
   uv sync
   ```

   Or with `pip`:

   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment variables** in a `.env` file at the project root for the model providers you plan to use:

   ```env
   OPENAI_API_KEY=your_openai_api_key
   GROQ_API_KEY=your_groq_api_key
   GOOGLE_API_KEY=your_google_api_key
   ```

4. **Run the notebooks**:
   - Open any notebook in `notebooks/` (for example, `notebooks/1-langchain-intro.ipynb`).
   - Select the `.venv` Python interpreter as your Jupyter kernel.
