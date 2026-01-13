# Self-RAG Colab Experiment (vLLM)

This repository contains my reproduction and experimentation process for **Self-RAG**
based on the implementation by Akari Asai et al., using **Google Colab** and **vLLM**.

## Contents

- `Untitled6.ipynb`  
  Google Colab notebook for environment setup, dependency resolution,
  and running Self-RAG inference.

- `popqa_longtail.jsonl.txt`  
  Long-tail PopQA-style evaluation dataset (JSONL format, stored as .txt for upload convenience).

## Environment

- Google Colab (Tesla T4 GPU, 16GB VRAM)
- Python 3.12
- Key libraries:
  - transformers
  - huggingface-hub
  - vllm
  - jsonlines

## Notes on Execution

The notebook successfully reproduces the environment setup and execution pipeline
for Self-RAG. However, when running inference with `selfrag_llama2_7b` using vLLM,
the process may fail due to **GPU memory limitations on Colab (Tesla T4)**.

This issue is related to hardware constraints rather than implementation errors.

## Purpose

This repository is intended for:
- Reproducibility study of Self-RAG
- Understanding dependency compatibility between `transformers` and `vllm`
- Demonstrating practical limitations when running large LLMs on Colab

## Reference

- Akari Asai et al., *Self-RAG: Learning to Retrieve, Generate, and Critique*
