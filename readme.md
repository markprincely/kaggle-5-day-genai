# Kaggle 5-Day Generative AI

Capstone notebook from the [Kaggle 5-Day Generative AI course](https://www.kaggle.com/learn-guide/5-day-genai), Summer 2025. Written and run under Anaconda rather than the Kaggle sandbox.

**Document understanding with an evaluation loop.** Summarizes a Bureau of Labor
Statistics CPI release, scores the summary against a rubric — instruction following,
groundedness, fluency — using a second model as evaluator, and feeds those scores back into prompt refinement.

**Few-shot JSON cataloging, and fixing a hallucination with tools.** A few-shot prompt asks the model to catalog objects in a photograph and report the image's dimensions and MIME type. Discovered that the model had no file access, so it hallucinated file metadata. Built metadata using Python function calls `get_img_size` and `get_img_mimetype`, turning a fabricated field into a retrieved one.

Runs on `gemini-2.0-flash` and `gemini-1.5-pro-latest` via `google-genai` 1.7.0, with
retry handling for quota errors.

A closing postscript covers what came next: a private MBOX-cleanup project where local models under Ollama (qwen2.5-coder, llama3.1 8B and 70B) couldn't hold enough context to combine natural-language interaction with data processing, and why I rewrote against Gemini.  