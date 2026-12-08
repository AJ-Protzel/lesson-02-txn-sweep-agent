# Transaction Sweep Agent

**An LLM agent that audits a Supabase transaction table, then categorizes every
merchant into a clean copy, graded against answers computed by hand in SQL.**

## Why

Raw bank-feed data arrives with missing categories, missing accounts and
duplicate charges. An agent is only useful on it if its answers can be scored.

## How it works

1. **Sweep** (`sweep.py`, read-only key): SQL finds null categories, missing
   accounts and duplicate candidates; the model judges each candidate and writes
   the findings report.
2. **Clean** (`clean.py`, write key limited to two tables): the model maps each
   merchant to an allowed category; code does every write.
3. **Grade** (`test_sweep.py`, `test_clean.py`): repeated runs checked against
   the expected answers in `eval_cases.md`.

## Results

- Sweep: 25 of 27 runs passed all seven checks, and a later batch passed 9 of 9.
- Clean: 14 of 14 runs passed all seven checks; a planted wrong category made
  the grader fail, as it should.
- Every failure and fix is logged in `decisions.md`.

## Design choices

- Code counts, joins and writes; the model only judges and names.
- Sorting the input and adding a header fixed merged duplicate groups better
  than prompt wording did.
- Each phase holds only the database access it needs.

## Run it

```bash
pip install -r requirements.txt
python sweep.py        # audit report
python test_sweep.py   # grade the sweep
python clean.py        # build the clean tables
python test_clean.py   # grade the clean step
```

Load `sample_data/` (generated data, with `schema.sql`) into your own Postgres,
then set `DATABASE_URL` (read-only) and `CLEAN_DATABASE_URL` (write) in `.env`.
Model calls go through `claude_backend.py`: the Anthropic API (`--backend api`,
needs `ANTHROPIC_API_KEY`) or the `claude` command line (`--backend cli`).

## Tools

Python, PostgreSQL, Supabase, SimpleFIN data shape, Anthropic API, psycopg.
