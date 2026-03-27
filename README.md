Medical LLM Fine-Tuning with QLoRA and Unsloth

> Fine-tuned Meta Llama 3.1 8B on a specialized medical Q&A dataset using 
> QLoRA (4-bit quantization) and Unsloth — achieving efficient, 
> domain-specific adaptation with minimal GPU memory.

Project Overview

This project implements a complete **Parameter-Efficient Fine-Tuning (PEFT)** 
pipeline for a large language model in the medical domain. Using **QLoRA** 
(Quantized Low-Rank Adaptation) with the **Unsloth** optimization library, 
the model is fine-tuned on clinical Q&A pairs to answer medical questions 
accurately and professionally.

This work was completed as part of the **Arch Technologies Generative AI 
Internship — Month 1, Task 2**.

What is QLoRA?

Traditional fine-tuning of large language models requires enormous GPU memory. 
QLoRA solves this by:
- Loading the model in **4-bit quantization** (reduces memory by ~75%)
- Training only small **LoRA adapter layers** (~0.5% of total parameters)
- Achieving near full fine-tune quality at a fraction of the cost

Tech Stack

| Component | Tool/Library |
|-----------|-------------|
| Base Model | Meta Llama 3.1 8B |
| Fine-tuning Method | QLoRA (4-bit + LoRA) |
| Optimization Library | Unsloth |
| Training Framework | HuggingFace TRL + PEFT |
| Dataset | lavita/medical-qa-shared-task-v1-toy |
| Platform | Google Colab (T4 GPU) |
| Language | Python 3.12 |

---

## 📁 Project Structure
```
Medical-Finetuning-Unsloth/
│
└── Task_2_Medical_Finetuning.ipynb   # Main training & inference notebook
```

---

## ⚙️ How to Run

### Prerequisites
- Google account (for Colab)
- No local GPU required

### Steps

1. Open [Google Colab](https://colab.research.google.com)
2. Upload `Task_2_Medical_Finetuning.ipynb`
3. Set Runtime: **Runtime → Change runtime type → T4 GPU**
4. Run all cells from top to bottom
5. After training completes, Cell 13 will download your fine-tuned adapter

---

## 📊 Training Configuration

| Parameter | Value |
|-----------|-------|
| LoRA Rank (r) | 16 |
| LoRA Alpha | 16 |
| Quantization | 4-bit (NF4) |
| Max Sequence Length | 2048 |
| Training Steps | 60 |
| Learning Rate | 2e-4 |
| Optimizer | AdamW 8-bit |
| Batch Size (effective) | 8 |
Sample Results

After fine-tuning, the model can answer medical questions like:

**Q: What are the symptoms of Type 2 Diabetes?**
> The model generates accurate, professional medical responses based on 
> patterns learned from the clinical Q&A dataset.

Built with ❤️ using Unsloth, HuggingFace, and Google Colab*