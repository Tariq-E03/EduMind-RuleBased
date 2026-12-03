# EduMind AI — Rule-Based Edition

A domain-specific education chatbot built with Python and Gradio. It uses deterministic rules rather than a trained language model. No Ollama, LLM, RAG, embeddings, or external AI API is required.

## Features

Four modes: AI Tutor, Quiz Generator, Smart Summarization, and Study Planner. Three knowledge levels, fixed topic explanations, a predefined question bank, extractive summaries, and template-based study plans. Quiz grading helpers and self-tests are included in the notebook.

## Architecture

```mermaid
flowchart TD
    A[User input] --> B[Text normalization]
    B --> C[Keyword and regex matching]
    C --> D[Rule engine]
    D --> E[Fixed response or Python function]
    E --> F[Gradio response]
```

## Installation and usage

Python 3.11 is recommended.

```bash
conda create -n chatbot python=3.11 -y
conda activate chatbot
pip install -r requirements.txt
python -m ipykernel install --user --name chatbot --display-name "Python (Chatbot)"
jupyter notebook
```

Open `Education_Chatbot_RuleBased.ipynb`, select the Python (Chatbot) kernel, then choose Run All Cells. The notebook includes self-tests before the interface launch.

Open http://127.0.0.1:7863/?__theme=dark on the same computer. Public sharing is disabled by default. If the port is occupied, close the previous server or change the port in the launch cell.

## Example inputs

- What is the OSI model?
- Explain Python.

## Limitations

The chatbot supports predefined intents and input patterns, not arbitrary questions. Unsupported inputs may receive a fallback response. Language support is limited to implemented rules. No live external data is retrieved. Quizzes and study plans use a fixed question bank and templates; explanations are not generated dynamically.

## Project files

- `Education_Chatbot_RuleBased.ipynb` — application and self-tests
- `README.md` — documentation
- `requirements.txt` — dependencies
