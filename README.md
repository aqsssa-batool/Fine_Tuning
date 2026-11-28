# 🧠 Emotion Classification Using Fine-Tuning (LoRA)

## 📌 Project Overview

This is an individual Machine Learning and Large Language Model (LLM) project focused on emotion classification using fine-tuning.

The project fine-tunes the **Qwen2.5-0.5B-Instruct** language model using **LoRA (Low-Rank Adaptation)** on the Emotion Dataset from Hugging Face.

The objective is to train the model to identify the emotion expressed in a given text and classify it into one of six emotion categories.

## 🎯 Objectives

- Understand the fine-tuning process of Large Language Models.
- Apply Parameter-Efficient Fine-Tuning (PEFT) using LoRA.
- Prepare and analyze an emotion classification dataset.
- Evaluate model performance before and after fine-tuning.
- Test the fine-tuned model on new text inputs.

## 📊 Dataset

**Dataset:** [Emotion Dataset – Hugging Face](https://huggingface.co/datasets/dair-ai/emotion)

The dataset contains text samples categorized into six emotion classes:

1. Sadness
2. Joy
3. Love
4. Anger
5. Fear
6. Surprise

**Dataset Distribution:**

| Dataset Split | Samples |
|---|---:|
| Training | 16,000 |
| Validation | 2,000 |
| Testing | 2,000 |
| **Total** | **20,000** |

## 🤖 Model and Fine-Tuning

**Base Model:** [Qwen2.5-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct)

**Fine-Tuning Technique:** LoRA (Low-Rank Adaptation)

LoRA makes fine-tuning more efficient by training a small number of additional parameters instead of updating all the parameters of the original model.

### LoRA Configuration

- Rank (r): 16
- LoRA Alpha: 32
- LoRA Dropout: 0.05
- Target Modules: q_proj, k_proj, v_proj, o_proj
- Training Epochs: 3
- Batch Size: 16
- Learning Rate: 0.0002

## ⚙️ Technologies and Libraries

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- PEFT
- LoRA
- Accelerate
- TorchAO
- tqdm

## 🔄 Project Workflow

1. Install the required Python libraries.
2. Load the Emotion Dataset from Hugging Face.
3. Explore the dataset and analyze emotion distribution.
4. Load the pretrained Qwen2.5-0.5B-Instruct model.
5. Prepare prompts and tokenize the input text.
6. Evaluate the original model.
7. Configure LoRA adapters.
8. Fine-tune the model using the training dataset.
9. Evaluate the fine-tuned model on validation and test datasets.
10. Test predictions using new text samples.
11. Save the trained LoRA adapter.

## 📈 Model Performance

The model was evaluated before and after fine-tuning.

| Evaluation | Accuracy |
|---|---:|
| Majority-Class Baseline | 35.2% |
| Before Fine-Tuning | 31.9% |
| After Fine-Tuning (Validation) | 94.0% |
| After Fine-Tuning (Test) | 92.8% |

**Key Observation:**

Fine-tuning significantly improved the model's emotion classification performance.

The final model achieved **92.8% accuracy on the test dataset**, demonstrating the effectiveness of LoRA-based fine-tuning for this classification task.

```

## 📚 Key Learning Outcomes

Through this individual project, I gained practical experience in:

- Understanding Large Language Models (LLMs).
- Working with pretrained transformer models.
- Understanding the fine-tuning process.
- Implementing Parameter-Efficient Fine-Tuning (PEFT).
- Applying LoRA to optimize model training.
- Working with Hugging Face datasets and Transformers.
- Evaluating model performance using accuracy.
- Analyzing model predictions and classification errors.
- Saving trained LoRA adapters.

**👩‍💻 Author**

**Aqsa Batool**

Aspiring AI Engineer | Python | Data Analysis | Machine Learning | Deep Learning

---

⭐ If you find this project interesting, feel free to explore the repository!

