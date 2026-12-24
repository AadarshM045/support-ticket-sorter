# 🎫 Support Ticket Sorter

A small Python project that uses a large language model (LLM) to sort customer support tickets for an online shop. I built it while learning LLM fundamentals.

For each ticket, the model returns a category and a priority:

```json
{"category": "shipping", "priority": 3}
```

- **Category:** `billing`, `shipping` or `other`
- **Priority:** 1 (can wait) to 5 (urgent)

## ✨ What It Does

- Runs 7 labelled test tickets through two versions of a system prompt (before and after improving it)
- Guides the model with few-shot examples
- Validates each reply with Pydantic
- Reports accuracy, input and output tokens, cost and time per ticket for each prompt

## 📁 Project Structure

```
├── prompt.py           # Prompts, examples, test tickets and validation
├── sort.py             # Calls the model and prints the results
├── requirements.txt    # Python dependencies
└── README.md
```

## 🚀 Getting Started

You need Python 3 and a [Groq API key](https://console.groq.com/keys).

1. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Set your API key:
   ```bash
   # macOS / Linux
   export GROQ_API_KEY="your_key_here"

   # Windows PowerShell
   $env:GROQ_API_KEY="your_key_here"
   ```
3. Run it:
   ```bash
   python sort.py
   ```

The model used is `openai/gpt-oss-120b` on Groq.

## 🧠 What I Learned

- Writing system prompts with clear category definitions
- Few-shot prompting
- Getting structured JSON output and validating it
- Comparing prompts with a test set
- Tracking tokens, cost and latency

## ⚠️ Limitations

- The test set has only 7 tickets, so the accuracy score is a rough guide.
- The improved prompt was tested on the same tickets, so it may do worse on new ones.
- Only the category is scored. Priority is checked to be between 1 and 5, but not for correctness.

## 🛠️ Tech Stack

Python, Groq API and Pydantic.
