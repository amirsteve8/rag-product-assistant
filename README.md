# RAG Product Assistant

A virtual assistant for a phone brand's product Q&A, built two ways and then compared:

1. **Retrieval augmented generation (RAG).** Product Q&A pairs are embedded with `sentence-transformers` (`all-MiniLM-L6-v2`) and indexed in FAISS. For each user question the top matches are pulled from the index and passed to an LLM as context. I ran the same prompt through **Google Gemini 2.5 Flash** and **OpenAI GPT-4o**.
2. **Fine-tuning.** The same Q&A data is converted to OpenAI's chat JSONL format (system, user, assistant), uploaded, and used to fine-tune `gpt-3.5-turbo`. The fine-tuned model then answers the same question for comparison.

Built as a lab for INFO 375, Intro to AI in Business, at Howard University (Fall 2025).

## How it works

```
Q&A JSON ──► embed (MiniLM) ──► FAISS index
                                   │
user question ──► embed ──► search top k ──► prompt with context ──► Gemini / GPT-4o ──► answer

Q&A JSON ──► chat JSONL ──► OpenAI fine-tune (gpt-3.5-turbo) ──► fine-tuned model ──► answer
```

## Run it

```bash
pip install -r requirements.txt
export OPENAI_API_KEY=...
export GEMINI_API_KEY=...
export FINETUNE_JOB_ID=...   # only for the fine-tuned model cells
jupyter notebook rag_product_assistant.ipynb
```

The product Q&A dataset was provided by the course and is not included. Put a JSON list of `{"model", "question", "answer"}` objects at `data/hmobile_qa_dataset.json` to run it.

## What I took away

- RAG keeps answers tied to the source data, and updating the data doesn't mean retraining anything.
- Fine-tuning shapes tone and format but is slower and costs more to update when the facts change.
- Keys are read from environment variables, never written into the notebook.
