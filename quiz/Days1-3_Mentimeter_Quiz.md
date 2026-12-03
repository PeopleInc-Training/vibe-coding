# Mentimeter Quiz — Days 1 to 3

15 multiple-choice questions covering Days 1–3 (Docker excluded).
Mentimeter slide type: **Select Answer** (Quiz Competition). Four options each, one correct answer.

**Setup notes**
- Turn off answer-option shuffling, so the key below matches the screen.
- Suggested timer: 20–30 seconds per question.

---

## Day 1 — LLMs, Codex, prompting, Python setup

### 1. How does an LLM produce its reply?
- A. It looks up the answer in a database
- B. It predicts the next token, one at a time ✅
- C. It runs the code first to check it
- D. It searches the web for every question

### 2. In a long Codex session, it starts ignoring instructions you gave at the start. Most likely cause?
- A. The model's knowledge cutoff
- B. Your Python version is out of date
- C. Your internet connection dropped
- D. The context window has filled up ✅

### 3. Which part of a prompt tells Codex when the task is finished?
- A. Goal
- B. Context
- C. Constraints
- D. Done criteria ✅

### 4. Where do the team's standing coding rules go, so Codex reads them every session?
- A. README.md
- B. requirements.txt
- C. AGENTS.md ✅
- D. .env

### 5. Code runs on your laptop but fails on a colleague's with `ModuleNotFoundError`. Most likely cause?
- A. A package installed on your machine is missing on theirs ✅
- B. Their laptop is slower than yours
- C. Codex wrote different code for them
- D. The file name is too long

---

## Day 2 — Review, testing, validation

### 6. In a diff, what does a line starting with `+` mean?
- A. A line that was removed
- B. A line with an error
- C. A line that was added ✅
- D. A line with a merge conflict

### 7. Codex's `/review` finds no issues. What does that tell you?
- A. The code is correct
- B. It's safe to merge without tests
- C. It's one more opinion, not proof; you still review it ✅
- D. No human review is needed

### 8. A rule flags accounts inactive for "more than 90 days". A test checks exactly 90 days. What kind of test is it?
- A. Happy path
- B. Boundary value ✅
- C. Null input
- D. Duplicate data

### 9. You fix a bug in the scoring logic. Why run the old tests again?
- A. To make the tests run faster
- B. To check the fix didn't break something that worked ✅
- C. To create new test cases automatically
- D. Because Git requires it before a commit

### 10. Codex uses a pandas function you've never seen. What's the best way to confirm it's real and used correctly?
- A. Ask Codex whether it is sure
- B. Accept it if the code runs without errors
- C. Ask Codex to explain the function
- D. Check pandas' official documentation ✅

---

## Day 3 — Deployment basics and version control

### 11. What does `requirements.txt` record?
- A. Every package the app needs, with exact versions ✅
- B. The steps to run the application
- C. The app's passwords and settings
- D. Every change made to the code

### 12. Where should the application's API key live?
- A. Written into the Python code
- B. In the README, so others can find it
- C. In the commit message
- D. In a .env file listed in .gitignore ✅

### 13. The app fails after a change. What's the first step of the troubleshooting method?
- A. Paste the error into Codex
- B. Reinstall Python
- C. Read the error message in full ✅
- D. Undo all of today's changes

### 14. You saved a file but haven't run `git add` or `git commit`. Where is the change?
- A. Only in your working directory ✅
- B. In the staging area
- C. In your local repository
- D. On Bitbucket

### 15. Who should approve your pull request?
- A. You, once your tests pass
- B. A teammate other than the author ✅
- C. Codex, using /review
- D. Nobody, if the change is small

---

## Answer key

| Q | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|----|----|----|----|----|----|
| Answer | B | D | D | C | A | C | C | B | B | D | A | D | C | A | B |

Distribution: A ×3, B ×4, C ×4, D ×4.
