# Prompt Engineering Lab

A practical, beginner-friendly lab for designing, testing, and improving prompts in Google Colab.

Participants start with a weak customer-support classification prompt, improve its instructions and structured output, validate the result, then reuse the same pattern for system log messages and challenging inputs.

**Core workflow:** Specify → Run → Test → Diagnose → Revise → Verify

## Learning outcomes

By the end of the lab, participants can:

- write clear instructions, constraints, and output requirements;
- use examples when they clarify expected behavior;
- request and validate structured JSON output;
- distinguish output validation from result correctness;
- handle insufficient information with `Not determined` and `needs_human_review`;
- test edge cases and improve prompts based on observed failures.

## Environment setup

### Choose the notebook

- `prompt_engineering_lab_students.ipynb` — participant/live lab in Google Colab. Uses `google/gemini-3.5-flash-lite` and automatically switches to captured outputs if the model is unavailable.
- `prompt_engineering_lab_students_mock.ipynb` — facilitator/offline/reference version for VS Code + Jupyter, local Jupyter, or Colab. Always uses captured outputs and makes no live model calls.
- `prompt_engineering_lab_solutions.ipynb` — completed live-lab prompts and reference answers for recovery or post-session study.

### Quick launch (recommended)
Click a badge below to launch the notebook directly in Google Colab:

- **Student Workspace:** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sintijabuksa/prompt-engineering-lab-2026/blob/main/prompt_engineering_lab_students.ipynb)


1. Make a copy if you want to keep your changes.
2. Run the **Environment check** cell.
3. Continue with Step 1.

Expected live output:

```text
✅ Gemini connected: google/gemini-3.5-flash-lite
Smoke test: OK
```

If Gemini is unavailable, the notebook automatically uses captured fallback outputs. No API key is required for this Colab AI setup.

### Run from Git

Clone or download the repository, then:

- **Live:** upload `prompt_engineering_lab_students.ipynb` to Google Colab.
- **Mock/offline:** open `prompt_engineering_lab_students_mock.ipynb` in VS Code + Jupyter, local Jupyter, or Colab.

## Repository files

```text
prompt_engineering_lab_students.ipynb        # Live participant lab
prompt_engineering_lab_students_mock.ipynb   # Deterministic mock/reference lab
prompt_engineering_lab_solutions.ipynb       # Completed answers
FACILITATOR_GUIDE.md                         # Detailed facilitator guidance
README.md                                    # Setup and overview
```
