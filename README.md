# Stats Assumptions Advisor

**An AI statistics assistant that computes before it answers.**

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sanimp/stats-assumptions-advisor/blob/main/Stats_Assumptions_Advisor.ipynb)

Ask an AI chatbot "which statistical test should I use?" and it usually answers from the *wording* of the question. It doesn't check whether the data meet the test's assumptions, and it can report a p-value it never computed.

This project takes a different approach: **the language model reads the question and explains the result, but every decision and every number comes from Python.**

## How it works

1. **Understand:** the LLM maps a plain-English question onto the dataset's real columns (structured output).
2. **Check:** Python runs Shapiro-Wilk (normality) and Levene (equal variances).
3. **Decide:** a transparent decision rule picks one of 8 tests, runs it, and computes an effect size and post-hoc comparisons.
4. **Explain:** the LLM writes a plain-language explanation grounded in retrieved references (RAG), with citations.
5. **Verify:** every number in the explanation is checked against the computed results, so a made-up statistic gets flagged.

![LangGraph workflow](langgraph_workflow.png)

| Question type | Normal, equal variances | Normal, unequal variances | Not normal |
|---|---|---|---|
| Compare 2 groups | Student's t-test | Welch's t-test | Mann-Whitney U |
| Compare 3+ groups | One-way ANOVA + Tukey | Welch's ANOVA + Holm | Kruskal-Wallis + Holm |
| Relationship (2 numeric) | Pearson r | – | Spearman rho |

A **follow-up agent** answers further questions by calling Python tools (column summary, group statistics, assumption checks, reference search) and may not state any number a tool did not return. A **Gradio app** lets anyone pick an example dataset or upload a CSV.

## Evaluation

28 benchmark questions (14 synthetic datasets built to trigger each branch of the rule, 14 questions on public datasets). The baseline is the same model (Groq, `openai/gpt-oss-120b`) given the column list and first 5 rows and asked to choose a test.

| | Advisor (computes first) | LLM alone |
|---|---|---|
| Correct test, all cases (28) | **100%** | 32.1% |
| Correct test, assumptions hold (9) | **100%** | 77.8% |
| Correct test, assumptions violated (19) | **100%** | 10.5% |
| Mapped question to the right columns | 100% | n/a |
| Reported a p-value it never computed | n/a | 39.3% |

![Results](results_chart.png)

The LLM alone never chose a rank-based (non-parametric) test when the data needed one (0 of 14 cases).

*Caveat:* gold labels come from the same decision rule the advisor uses, so the advisor's errors can only come from misreading the question. The comparison measures how often skipping the assumption checks leads to a test the data do not support.

## Run it

1. Open the notebook in Google Colab (button above).
2. Get a free API key from [Groq](https://console.groq.com) (or Gemini from [Google AI Studio](https://aistudio.google.com)).
3. In Colab, add it under **Secrets** (key icon) as `GROQ_API_KEY` or `GOOGLE_API_KEY`, and set `PROVIDER` in Part 3.
4. **Runtime → Run all.** All data and references load from public sources; nothing needs uploading.

## Built with

LangChain · LangGraph · LangChain agents and tools · Chroma vector database · Hugging Face embeddings (`all-MiniLM-L6-v2`) · Groq API · Wikipedia API · Gradio · SciPy · statsmodels

## Files

| File | What it is |
|---|---|
| `Stats_Assumptions_Advisor.ipynb` | The full project notebook, saved with outputs |
| `eval_results_groq.csv` | Benchmark results for all 28 cases |
| `langgraph_workflow.png` | The LangGraph workflow diagram |
| `results_chart.png` | Evaluation results chart |
| `requirements.txt` | Pinned package versions |

## Limitations and next steps

- Covers independent groups and two-variable correlation only; paired designs, regression and chi-square are next.
- Strict Shapiro-Wilk at alpha = 0.05; a large-sample rule is worth comparing.
- Independence of observations comes from the study design and cannot be checked from data.
- Expert-labelled gold answers and more LLMs would strengthen the evaluation.

I plan to keep developing this beyond the course, including evaluation on health and clinical research questions.

## Author

**Priscilla Anim**, M.S. Data Science & Analytics, Grand Valley State University
Final project for AI-402/502 Generative AI, Fall 2026.
