
# GenAI Foundations - Inference Lab

## Overview

This repository contains a simple inference lab for running **Mistral 7B** (text generation) and **Whisper Tiny** (automatic speech recognition) models using Hugging Face Transformers on Kaggle with GPU.

The notebook `inference_test.ipynb` demonstrates:

- Generating text with Mistral 7B  
- Transcribing audio with Whisper Tiny  

All models are loaded using Hugging Face access token stored in Kaggle Secrets (`Yusuf_kaggle_access`).

---

## VRAM Requirements

### Mistral 7B

- **Parameters:** 7 billion  
- **FP16 Memory Usage:** ~14 GB VRAM  
- **4-bit quantized:** ~4–6 GB VRAM (not used in this notebook)  
- **GPU Used:** Tesla T4 (16 GB VRAM) on Kaggle  

> Running Mistral 7B requires a GPU. CPU inference would be extremely slow.

### Whisper Tiny

- **Parameters:** ~39 million  
- **VRAM Usage:** ~1 GB  
- **GPU Used:** Tesla T4 (16 GB VRAM)  
- Lightweight and fast for real-time transcription.

---

## How to Run

1. Open the notebook `inference_test.ipynb` in Kaggle.  
2. Make sure **GPU is enabled** in Notebook Settings (T4 recommended).  
3. Add your Hugging Face token as a Kaggle Secret:
   - Name: `Yusuf_kaggle_access`
   - Value: your Hugging Face token starting with `hf_...`
4. Run all cells.  
5. Enjoy text generation and audio transcription.

---

## Notes

- All log warnings related to CUDA/cuDNN can be ignored; they do not affect inference.  
- Files are cached after first run; subsequent runs are faster.  
- This setup uses Hugging Face Transformers and Accelerate for GPU optimization.
