# Verity — the Financial Report Analysis Agent

Name one company. Three AI agents read its SEC filings and its latest earnings call, calculate 63 indicators in Python, compare it with up to five similar companies and with its own history, and write a sourced, research-note-style report: on screen, as a PDF or as a Word file.

Built for finance students and individual investors: people without an analyst team, a paid data terminal or much time. Course 30754, AI in Strategic Management. For educational purposes only; not investment advice.

## The three agents

| Agent | Job | Where |
|---|---|---|
| **1 · Financial analyst** | Takes the company's figures from SEC EDGAR (each tied to its filing and tag), reads the latest 10-K and 10-Q, calculates 63 indicators in Python, picks peers by SEC industry code and size, and compares the company with the peer median and with its own 3, 5 or 10 fiscal years of history. | `backend/agents/financial_analyst.py` |
| **2 · Call analyst** | Fetches the earnings call of the same fiscal quarter (Alpha Vantage) and summarises it: management's key points, guidance, and the analysts' questions with who answered. | `backend/agents/call_analyst.py` |
| **3 · Report writer** | Combines both: executive summary, where the filings and the call disagree, key risks, commentary for each comparison section, an explanation of the valuation summary, and answers to up to three questions from the user. | `backend/agents/report_combiner.py` |

`backend/pipeline.py` runs them in order: peers, Agent 1, Agent 2, Agent 3, save.

**Why agents and why Python.** Reading filings, summarising a call and writing a report are different jobs, so each agent does one. The language model only reads and writes; every number is calculated in Python (`backend/indicators.py`, following `docs/indicator_definitions.md`), and the valuation verdict (expensive, fairly priced or cheap relative to the peers and to the company's own history, with a ±15% band) is decided in Python (`backend/comparisons.py`).

## The system prompts

All prompts are in `backend/prompts.py`. Each request is built from three parts, and the data is always sent separately, as material to analyse, never as instructions:

1. **Shared rules** for every task: use only the data given; never do arithmetic; quote each number exactly as written; cite every statement (a document and page, a call turn, or a calculated result); never call a company expensive or cheap without naming its benchmark; never give buy, sell or hold advice; answer only in the JSON format given.
2. **Task instructions**: `summarise_reports` (Agent 1), `analyse_call` (Agent 2), `combine_report`, `write_commentary` and `answer_questions` (Agent 3), and `extract_figures` for reports that have no structured SEC data.
3. **An answer format** in JSON, so every statement arrives with its citations.

## Checked, not trusted

Every sentence the model writes is checked in Python before it is shown (`backend/validation.py`). A sentence is labelled *unverified*, with the reason, if:

- a number in it is not on the cited page or call turn and is not one of the calculated results;
- it says "above" or "below" when the figures show the opposite;
- it calls the company expensive, cheap or fairly priced without a benchmark, or against Python's verdict;
- it presents the peers' figure as the company's own, or names a speaker who is not in the cited turn;
- it recommends buying or selling, or claims an event moved the share price.

The report keeps unverified sentences visible and lists them in an appendix; nothing is silently dropped.

## What the user gets

- **Dashboard**: an overview with the valuation summary, key comparisons and key data; financials and peers with commentary for each section; the earnings call; and the final report.
- **Research-note report**: executive summary, your questions, financial summary, trading comparables, historical valuation, financial analysis, business overview, earnings call highlights, disagreements, risks and the valuation summary, with footnoted sources and appendices; downloadable as PDF or Word.
- **My reports**: every finished analysis is kept on the computer that ran it and can be reopened.

## Run it

Requires Python 3.11 or newer (tested on 3.13).

```bash
python3 -m venv .venv && source .venv/bin/activate     # Windows: python -m venv .venv  then  .venv\Scripts\activate.bat
pip install -r requirements.txt
uvicorn backend.main:app --reload                       # then open http://127.0.0.1:8000
pytest                                                  # all tests; no network, keys or FFmpeg needed
```

Put the settings in a `.env` file in the project folder (`.env.example` lists the names). The main ones:

```
LLM_PROVIDER=
LLM_API_KEY=
TEXT_MODEL=
SEC_APP_NAME=
SEC_CONTACT_EMAIL=
MARKET_DATA_PROVIDER=twelve_data
MARKET_DATA_API_KEY=
CALL_TRANSCRIPT_PROVIDER=alpha_vantage
CALL_TRANSCRIPT_API_KEY=
```

A service without its settings returns a clear setup message (HTTP 424); the app never falls back to sample or made-up data. Twelve Data's API is used under the group's documented exception in `docs/twelvedata_robots_exception.md`.

## Where things are

- `backend/` — the FastAPI app (`main.py`), the three agents (`agents/`), all external data through one polite HTTP client (`fetchers/`), indicators, comparisons, the checker, and the report layout and PDF/Word export.
- `frontend/` — plain HTML, CSS and JavaScript.
- `tests/` — one test file per feature, with a fictional sample company in `tests/sample/`.
- `docs/indicator_definitions.md` — the definitions and calculation rules; `docs/indicator_spec.md` — the log of every decision.

## Our original hypothesis

> We believe finance students and individual investors will save time and better understand a company’s performance through three agents that read its financial reports, analyse its management meeting and recent news, and combine both into one document. The agents will use the LLM’s strengths in reading and summarising complex text in any language, extracting information, and interpreting management commentary to explain results and identify inputs for user-selected financial indicators. This approach breaks if the model invents figures, confuses reporting periods, units or translations, performs calculations incorrectly, or presents unsupported news or claims as facts. We will mitigate these risks by citing source passages, calculating indicators using Python, labelling which agent made each statement, and flagging missing or ambiguous information. We would know it works if at least 95% of extracted figures across ten sample reports match a manually verified benchmark, calculated indicators match independently computed results within a predefined rounding tolerance, every news item and management statement in the final document links to a verifiable source, and users complete a standard analysis task faster than manually.

**What changed since.** News analysis was removed on 27 November 2026 to focus the presentation on the filings and the earnings call. Statements are no longer labelled with the agent that wrote them; instead every sentence carries footnoted sources and is checked in Python. For US filers, figures come from the SEC's structured data rather than being extracted by the model, so each figure is tied to its filing and tag.
