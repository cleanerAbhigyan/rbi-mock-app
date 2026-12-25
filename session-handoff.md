# Session Handoff

**Date:** 2026-12-25  
**Workspace:** `/home/zarakari/rbi`

## 1. Repositories Setup
- **`RBI-question-predictor`** (`/home/zarakari/rbi/RBI-question-predictor`):
  - Cloned from GitHub.
  - Rebased and merged `feature` into `main` (`65fcbc8`), pushed `main` to `origin`, and deleted both `origin/feature` and local `feature`.
- **`RBI-mock-app`** (`/home/zarakari/rbi/RBI-mock-app`):
  - Cloned from GitHub.
  - Merged `origin/Feature` into `main` (`0d1d58b`) and pushed `main` to `origin`.
  - Installed dependencies (`npm install`) and started the local Vite dev server (`http://127.0.0.1:5173/`).

## 2. Reddit Exploration Progress
- **Target:** Top posts from the **last 6 months** (`2026-06-25` to `2026-12-25`) focusing on **preparation strategies, candidate hurdles, and uncertainties** for Indian banking/regulatory exams.
- **Format:** JSONL (`.jsonl`) in `/home/zarakari/rbi/reddit-exploration/` with fields: `subreddit`, `post_id`, `url`, `title`, `author`, `created_utc`, `score`, `flair`, `body`, `exam_tags`, `topic_type`, and `comments`.
- **Completed (1 / 14):**
  - `bankingexam.jsonl` — 31 posts + top comments saved.
- **Remaining (13 / 14):**
  - `BankingExamsIndia.jsonl`
  - `bank.jsonl`
  - `BankingPrepIndia.jsonl`
  - `BankExamCommunity.jsonl`
  - `Bankingexamdoubt.jsonl`
  - `bankexamsindia.jsonl`
  - `forumRBI.jsonl`
  - `RegulatoryExams.jsonl`
  - `RBI_Grade_B.jsonl`
  - `forumNABARD.jsonl`
  - `rbigradeb.jsonl`
  - `ibpssoit.jsonl`
  - `IBPS.jsonl`

## 3. Next Steps
1. Resume Reddit extraction starting with `r/BankingExamsIndia` (or `r/forumRBI`).
2. Synthesize collected insights into an exam preparation guide.
