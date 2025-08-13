# Flan-T5 Small – Instruction-Following Demo

This notebook demonstrates how to use **Flan-T5 small**, an instruction-finetuned language model released by Google Research, to perform a variety of natural language tasks **without any additional fine-tuning**.

The model is based on the research from the paper:

> **Scaling Instruction-Finetuned Language Models**  
> *Hyung Won Chung et al., Google Research, 2022*  
> [arXiv:2210.11416](https://arxiv.org/abs/2210.11416)

## 📄 Background

The paper explores **instruction finetuning** — training language models on large collections of tasks, all presented as natural language instructions.  
Key contributions include:
- **Scaling the number of tasks** to 1,836 (from multiple datasets and task categories).
- **Scaling model size** up to 540B parameters (Flan-PaLM).
- Including **chain-of-thought (CoT)** datasets to improve reasoning ability.
- Achieving **state-of-the-art** performance on multiple benchmarks (e.g., MMLU, BBH, TyDiQA, MGSM).

**Flan-T5** models are part of this work, ranging from 80M to 11B parameters. They inherit the **T5 architecture** but are instruction-finetuned to better follow prompts without extra examples.

## 🧪 What This Notebook Does

This notebook shows how to:
1. **Install dependencies** (`transformers`, `datasets`).
2. **Load** the `google/flan-t5-small` model and tokenizer.
3. **Run inference** on a few sample instruction-style prompts, covering:
   - Explanation of a financial concept.
   - Translation.
   - Practical tips generation.
   - Summarization.

No fine-tuning or task-specific training is required  thanks to the model’s prior instruction tuning, it generalizes to unseen instructions.

