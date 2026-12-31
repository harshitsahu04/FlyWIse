# FlyWise

Answers questions about Air India's passenger policies, names the document and page it used, and says so when the documents don't cover the question.

![FlyWise answering a question about hotel rooms for delayed flights](docs/answer.png)

An academic project, not an official Air India product. The screenshots replay answers saved in the evaluation run.

## Results

Two ways of searching, compared on 15 questions the documents can answer:

| Measure | Search by meaning | Meaning and keywords together |
|---|---|---|
| Recall at 5: share of the relevant pages found | 0.96 | **1.00** |
| Mean reciprocal rank: how near the top the first right page is | 0.90 | **0.95** |
| Precision at 5: share of results that are relevant | 0.25 | **0.28** |

Precision looks low partly because most questions have only one or two relevant pages, so five results can't all be right. The scores for each question are in [`data/evaluation_results`](data/evaluation_results).

The test set also has 5 questions that go beyond the documents, to see whether the model declines:

![FlyWise declining to state a current baggage allowance](docs/declined.png)

## How it works

1. **Check the question.** If none of its words appear in the policies and its meaning is far from all of them, the app declines before searching.
2. **Search twice.** ChromaDB finds passages with a similar meaning (`all-MiniLM-L6-v2`). BM25 finds passages with the same words. Each returns up to 20.
3. **Merge.** Reciprocal rank fusion combines the two lists, then a second pass reorders them and keeps the best 5.
4. **Answer.** An OpenAI model may use only those passages, and is told to give the document and page.
5. **Show the evidence.** The app lists the passages it retrieved, and adds a notice when the answer declined.

The policies are six PDFs, split into 238 passages.

## Run it

Built with Python 3.11. Needs an OpenAI API key.

```bash
git clone https://github.com/harshitsahu04/FlyWIse.git
cd FlyWIse
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
echo "OPENAI_API_KEY=your-key" > .env
streamlit run app.py
```

The search index is already in `vector_store/`. The first start also downloads the small embedding model.

To repeat the evaluation:

```bash
python evaluate_retrieval.py     # the table above, no API key needed
python evaluate_generation.py    # the 5 questions beyond the documents, uses your key
```

## Where things are

| File | What it does |
|---|---|
| `app.py`, `ui_theme.py` | The Streamlit chat |
| `backend_service.py` | Runs the five steps above |
| `guardrails.py` | The question check, reordering, and the sources shown |
| `hybrid_retrieval.py` | Both searches and the merge |
| `generation.py` | The prompt and the call to the model |
| `build_vector_store.py` | Rebuilds the index from `data/flywise_air_india_chunks_v2.csv` |

## Limits

- The test set is small: 20 questions.
- Two of the five questions beyond the documents have hand-written guidance in `generation.py`, so they aren't independent evidence.
- Some of the PDFs are old or undated. The app says so in its answers, but don't use it to make travel decisions.
- The app lists the passages it searched. It doesn't check that every sentence in an answer matches its page.

The policy PDFs belong to Air India.

More about the decisions behind it: [the FlyWise case study](https://harshitsahuportfolio.vercel.app/work/flywise).

Built by [Harshit Sahu](https://harshitsahuportfolio.vercel.app).
