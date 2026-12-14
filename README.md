# Master Copilot

English · [Nederlands](README.nl.md)

A local RAG application over your own course material. You put textbooks, slides,
assignments and notes in a folder structure. It answers questions with a source
you can look up ("Bishop §5.3", "week 4, slide 12"), and turns the same material
into practice questions and mock exams.

I built it for my own MSc in Data Science and study with it. The interface, the
code comments and the design documents are in Dutch.

## The rule behind it

**The model proposes, code decides.** A study tool that is confidently wrong
teaches you the wrong thing, so generated content has to pass a check that is not
another prompt:

| What the model produces | What decides whether it counts |
|---|---|
| A NumPy or pandas question | The reference answer is executed, and your answer is compared by value, not by text |
| A hypothesis test with a worked solution | The result is computed in Python, and that number has to appear in the solution |
| "What does this code print?" | The snippet runs twice, and the real output is the answer key |
| An exam question | It must rest on a literal quote from the course material |
| A grade for an open answer | A point only counts if it cites a passage that is literally in your answer |
| A figure | It is matplotlib code that has to run; if it doesn't draw, it is dropped |

## How it works

```mermaid
flowchart LR
  A[PDF, PPTX, Markdown,<br/>notebooks] --> B[Parse and chunk<br/>per document type]
  B --> C[(Qdrant<br/>dense)]
  B --> D[(BM25<br/>sparse)]
  Q[Question] --> R[Rewrite follow-up<br/>to standalone query]
  R --> C
  R --> D
  C --> F[Rank fusion]
  D --> F
  F --> G[Answer with<br/>citations]
  B --> P[Practice cards and<br/>mock exams]
```

- **Chunking per document type.** Books and papers get windows of about 425 words
  with their section path (`5 Neural Networks › 5.3 Error Backpropagation`). One
  slide is one chunk. Assignments are split per exercise.
- **Hybrid retrieval.** Dense search and BM25 each fetch 30 candidates, merged with
  reciprocal rank fusion. Both apply the same filters, so filtering on a course
  doesn't switch off the keyword half.
- **Confidence from evidence.** The model rates its own answer, and the retrieved
  evidence gets a separate rating. You see the lower of the two.
- **No spoilers.** While a graded assignment is open, solutions and submissions for
  that week are filtered out of both retrieval branches. This is always on. Coach
  mode gives hints with a source instead of the answer.

## What you can do with it

| Page | What it does |
|---|---|
| `/` | Chat over your material, with streaming answers and a source panel |
| `/weken` | One summary per week: main ideas, formulas, worked examples |
| `/oefenen` | A practice round that fits the time you have, with your earlier mistakes first |
| `/tentamen` | What the next exam is worth per topic and how you score on it, based on past exams you add |
| `/agenda` | Deadlines, quizzes and new files from Canvas, read-only |
| `/bronnen` | Why the practice method works, with the studies behind it |
| `/corpus` | Upload and manage your material |

Cards come back after 1, 3, 7, 16 and 35 days, but never later than a fifth of the
time left until your exam.

## Evaluation

`eval/cases.yml` holds questions with the pages where the answer is. Those pages
come from the book's table of contents, not from what retrieval happened to
return. The harness reports hit@k and MRR per course, compares two runs, and lists
which questions got worse:

```bash
PYTHONPATH=apps/api python -m app.cli eval
PYTHONPATH=apps/api python -m app.cli eval --compare data/eval/runs/<previous>.json
```

With `--answers` it also checks whether the coach gives away the solution to an
open assignment. The included cases belong to my own courses; replace them with
questions about your own books.

## Run it

You need Python 3.11 and Node 18 or newer.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r apps/api/requirements.txt
cp .env.example .env                                   # add your OPENAI_API_KEY

# API, from the repository root so .env is found
uvicorn app.main:app --reload --app-dir apps/api       # http://localhost:8000

# Web app, in a second terminal
cd apps/web && npm install && npm run dev              # http://localhost:3000
```

Create a folder `corpus/<course>/` with a `course.yml`, add your files and index
them. Stop the API first, because the embedded vector database allows one process
at a time:

```bash
PYTHONPATH=apps/api python -m app.cli sync --dry-run   # look first
PYTHONPATH=apps/api python -m app.cli sync
```

The folder rules are in [corpus/README.md](corpus/README.md) (Dutch), and all
settings are in [.env.example](.env.example). Canvas and phone notifications are
optional; the [Dutch README](README.nl.md) explains how to set them up.

Your material, database and keys stay out of git. With an API key, text from your
material is sent to OpenAI for embeddings and answers. Without one, the app runs on
a local hash embedder and extractive answers: enough to test the pipeline, not to
study with.

## Tests

```bash
pytest                                                 # 1,077 tests
cd apps/web && npm test && npx tsc --noEmit
```

## Known limits

- One user, no login. It is meant to run on your own machine.
- Generated code runs in a separate process with a timeout. That stops endless
  loops, but it is not a security sandbox.
- No OCR: pages without a text layer can't be searched.
- The score below which the app says it has too little evidence is a fixed number.
  As a corpus grows, off-topic questions can end up above it.

## Stack

Python, FastAPI, SQLAlchemy, SQLite, Qdrant (embedded), `rank_bm25`, the OpenAI API,
Next.js 15, React 19, TypeScript, Tailwind.

Design documents per feature are in [docs/ontwerp/](docs/ontwerp) (Dutch).

## License

MIT, see [LICENSE](LICENSE).
