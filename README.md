# Conversational AI - Assignment 1

This repository contains the completed submission for **AIMLZG521 - Conversational AI, Assignment 1, Problem Statement 1**. The project studies how post-training quantization affects model quality, memory use, latency, throughput, and deployment trade-offs.

## Repository contents

| File | Description |
| --- | --- |
| [`AIMLZG521_Assignment1_Quantization_FINAL.ipynb`](AIMLZG521_Assignment1_Quantization_FINAL.ipynb) | Executable Jupyter notebook containing the benchmark setup, implementation, outputs, analysis, visualizations, qualitative comparisons, conclusions, and references. |
| [`AIMLZG521_Assignment1_Final_Report_Updated_Final.pdf`](AIMLZG521_Assignment1_Final_Report_Updated_Final.pdf) | Final report in PDF format. |
| [`AIMLZG521_Assignment1_Quantization_FINAL.html`](AIMLZG521_Assignment1_Quantization_FINAL.html) | Rendered HTML version of the executed notebook for viewing in a browser. |
| [`S1_26_AIMLZG521_Assignment1_PS1_AK.docx`](S1_26_AIMLZG521_Assignment1_PS1_AK.docx) | Original assignment problem statement and submission requirements. |

## Experiment overview

- **Models evaluated:** `Qwen/Qwen2-1.5B-Instruct` and `HuggingFaceTB/SmolLM2-1.7B-Instruct`
- **Task:** Multi-document summarization
- **Dataset:** CNN/DailyMail 3.0.0, using 300 evaluation samples
- **Configurations:** FP16 baseline, 8-bit `LLM.int8()` quantization, and 4-bit NF4 quantization
- **Quality metrics:** ROUGE-1, ROUGE-2, ROUGE-L, and BERTScore F1
- **Operational metrics:** Peak GPU memory, parameter storage size, average and P95 latency, and generation throughput

The notebook also includes Pareto-style trade-off plots, a quantitative comparison matrix, qualitative comparison of 10 generated summaries, deployment recommendations, limitations, and possible improvements.

## Reproducing the notebook

The notebook is designed for a GPU environment such as Google Colab or Kaggle. Open `AIMLZG521_Assignment1_Quantization_FINAL.ipynb` and run it from top to bottom.

The setup uses PyTorch, Hugging Face Transformers and Accelerate, BitsAndBytes, Datasets, BERTScore, ROUGE Score, pandas, NumPy, Matplotlib, and Seaborn. An NVIDIA A40-class GPU and CUDA-enabled PyTorch environment are expected for the recorded results.