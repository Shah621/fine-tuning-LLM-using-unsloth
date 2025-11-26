# Fine‑Tuning using Unsloth

This repository contains a Jupyter notebook **`Fine_tuning_using_Unsloth.ipynb`** that demonstrates how to fine‑tune large language models with the **Unsloth** library.

---

## 📖 Overview

- **Goal**: Show a step‑by‑step workflow for fine‑tuning a pretrained model on a custom dataset using Unsloth’s efficient training loop.
- **Key Features**:
  - Minimal GPU memory footprint.
  - Simple data‑loading utilities.
  - Automatic mixed‑precision support.
  - Evaluation metrics (perplexity, accuracy) after each epoch.

---

## 🛠️ Prerequisites

| Requirement | Version |
|-------------|---------|
| Python | `>=3.9` |
| Jupyter Notebook | `>=6.0` |
| `torch` | `>=2.0` |
| `transformers` | `>=4.35` |
| `unsloth` | `latest` |
| `datasets` | `>=2.14` |

Install the dependencies with:

```bash
pip install torch transformers unsloth datasets notebook
```

---

## 🚀 Usage

1. **Open the notebook**
   ```
   jupyter notebook Fine_tuning_using_Unsloth.ipynb
   ```
2. **Configure the model** – edit the `model_name` variable to the pretrained checkpoint you wish to fine‑tune.
3. **Prepare your dataset** – place your training and validation files in the `data/` folder and adjust the `load_dataset` call accordingly.
4. **Run the cells** – the notebook will:
   - Load the model with Unsloth’s `FastModel` wrapper.
   - Tokenize the dataset.
   - Set up the `Trainer` with gradient accumulation and mixed‑precision.
   - Train and evaluate, printing loss and accuracy after each epoch.
5. **Save the fine‑tuned model** – the final checkpoint is saved to `outputs/`.

---

## 📂 Repository Structure

```
├─ Fine_tuning_using_Unsloth.ipynb   # Main notebook
├─ data/                             # Your custom dataset files
├─ outputs/                          # Saved checkpoints after training
└─ README.md                         # This file
```

---

## 🎨 Aesthetic Note

The notebook uses a dark theme with syntax‑highlighting that matches the **Unsloth** branding for a clean, modern look.

---

## 📚 Further Reading

- Unsloth documentation: https://github.com/unslothai/unsloth
- Hugging Face Transformers: https://huggingface.co/docs/transformers
- PyTorch tutorials: https://pytorch.org/tutorials/

---

*Generated on 2025‑11‑26*
