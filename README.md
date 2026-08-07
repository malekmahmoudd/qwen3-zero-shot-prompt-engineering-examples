# Qwen3 — Zero-Shot Prompt Engineering Examples

A hands-on demonstration of zero-shot prompting with the Qwen3 LLM: presenting tasks to the model with no examples or fine-tuning and evaluating the quality of its raw responses.

[Kaggle notebook](https://www.kaggle.com/code/malekmahmoudd/qwen3-zero-shot-prompt-engineering-examples)

## Overview

Zero-shot prompting means giving a language model a task description alone — no worked examples, no fine-tuning — and seeing how well it generalizes. This notebook loads Qwen3 via Hugging Face `transformers` and walks through the tokenization → generation pipeline on a set of zero-shot prompts (e.g., open-ended questions, explanation requests).

## Problem Statement

How well does a general-purpose LLM perform on previously unseen task framings when given nothing but a clear instruction? This is a foundational prompt-engineering technique that later, more complex strategies (few-shot, chain-of-thought) build on.

## Features

- Loads Qwen3 with `transformers` (`pipeline`, `AutoTokenizer`, `AutoModelForCausalLM`)
- Demonstrates the tokenization → generation → decoding pipeline explicitly
- Multiple worked zero-shot prompt examples with the model's actual generated output shown for each

## Technologies Used

- Hugging Face Transformers, PyTorch

## Dataset

None — this is a prompting/inference demonstration, not a trained-model project.

## Model Details

- Model: Qwen3 (causal LM), used purely for zero-shot inference — no fine-tuning
- Technique: zero-shot prompting (task instruction only, no examples)

## Installation

```bash
git clone https://github.com/malekmahmoudd/qwen3-zero-shot-prompt-engineering-examples.git
cd qwen3-zero-shot-prompt-engineering-examples
pip install -r requirements.txt
```

A GPU is recommended for reasonable generation speed.

## Usage

```bash
jupyter notebook qwen3-zero-shot-prompt-engineering-examples.ipynb
```

Run top to bottom to load the model and reproduce the zero-shot prompt examples.

## Results and Performance

Qualitative, not benchmarked numerically — see the notebook for the actual model outputs on each example prompt (e.g. self-description, explaining relativity in simple terms).

## Future Improvements

- Add a structured comparison against this portfolio's [few-shot](https://github.com/malekmahmoudd/few-shot-prompt-engineering) and [chain-of-thought](https://github.com/malekmahmoudd/chain-of-thought-prompt-engineering) notebooks on the *same* prompts, to make the technique-by-technique difference concrete
- Add a simple rubric-based scoring pass (correctness, completeness, relevance) instead of purely qualitative inspection
