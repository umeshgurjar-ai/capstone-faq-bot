# Coaching-Class FAQ Chatbot (Hindi RAG)

A RAG chatbot that answers common questions about a coaching class (batch timings, fees, holidays, demo class, batch size) from the class's own FAQ, and says "मुझे नहीं पता" when the answer is not there.

## Problem

Parents and students ask the same questions about fees, timings and holidays again and again. The bot answers them instantly from a fixed FAQ, without making up information.

## How It Works

1. FAQ lines from `faq.txt` are embedded and stored in ChromaDB (cosine distance).
2. A question retrieves the 3 closest FAQ lines.
3. If the closest distance is above a threshold (adjustable in the sidebar), the bot says "मुझे नहीं पता" **without calling the LLM**.
4. Otherwise Gemini answers using only the retrieved lines.
5. Embedding calls retry up to 3 times, and if Gemini is busy the bot shows the closest FAQ line instead of failing.

## Evaluation (Small Test Set)

Retrieval was tested in `capstone_retrieval_day2.ipynb` on 6 paraphrased Hindi questions (for example "संडे को क्लास होती है क्या?") using the multilingual `paraphrase-multilingual-MiniLM-L12-v2` model:

| Metric | k = 1 | k = 3 |
|---|---|---|
| Hit-rate | 4/6 | 6/6 |
| MRR | 0.67 | 0.81 |

**What I learned:** with this model, an out-of-scope question ("बारिश कब होगी?", distance 0.623) scored the same distance as a real one ("फ़ीस कितनी है?", 0.623). A distance threshold alone could not reject it, so the app also instructs the LLM to answer only from the retrieved context, and the threshold is a tunable setting rather than a fixed value.

## Tests

8 pytest tests for the answer and fallback logic passed (run in `capstone_tests_day4.ipynb`).

## Tech

Python · Gemini API · ChromaDB · Sentence-Transformers · Streamlit · pytest

## Run Locally

```bash
pip install -r requirements.txt
# put your key in .streamlit/secrets.toml:
# GEMINI_API_KEY = "your-key"
streamlit run app.py
```

## Next Steps

- A larger test set with more out-of-scope questions, re-measured with the Gemini embeddings the app uses
- Move the logic and tests into `.py` files and run them automatically with GitHub Actions
