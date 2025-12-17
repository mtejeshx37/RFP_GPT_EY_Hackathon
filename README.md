# Shadow Strikers RFP Automation

## Project Structure

- **app.py**: Main Streamlit application entry point.
- **src/**: Core application logic.
  - **crew.py**: CrewAI agents and tasks orchestration.
  - **vector_store.py**: Logic for catalog indexing and searching using FAISS.
- **data/**: Data files (e.g., product catalog).
- **static/**: Static assets like CSS.
- **scripts/**: Utility and debug scripts.

## Setup

1. Create a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Set up `.env` with your Google API Key:
   ```
   GOOGLE_API_KEY=your_key_here
   ```

## Running the App

```bash
streamlit run app.py
```
