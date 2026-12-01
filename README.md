# DAL-PCQA++

# DAL-PCQA++

### A Multi-Task Benchmark for Distortion-Level and Language-Driven Point Cloud Quality Assessment

DAL-PCQA++ extends the original DAL-PCQA dataset with a larger distortion-aware, language-annotated dataset and a multi-task question-answering benchmark for interpretable point cloud quality assessment (PCQA).

## Dataset

DAL-PCQA++ contains **3,542 annotated point clouds** from four established PCQA datasets:

- SJTU-PCQA
- WPC
- LS-PCQA
- BASICS

The dataset provides annotations covering **11 photometric and geometric distortion categories**, including:

- Distortion presence and five-level severity annotations
- Overall perceptual quality labels
- Structured natural-language quality descriptions

## Question-Answering Benchmark

The benchmark contains **45,630 question-answer pairs** across five tasks:

1. **Distortion Presence Detection:** Identify whether a specific distortion is present.
2. **Distortion Severity Estimation:** Estimate the severity of individual distortions.
3. **Dominant Distortion Identification:** Identify the most significant distortion affecting quality.
4. **Overall Quality Classification:** Classify overall perceptual quality.
5. **Quality Description:** Generate natural-language descriptions of perceptual degradations.

The benchmark includes predefined training, validation, and test splits and supports zero-shot and fine-tuned evaluation of multimodal models.

## Repository Contents

This repository provides:

- Dataset annotations
- Question-answer pairs


## Original Point Cloud Data

The original point cloud files are not redistributed in this repository. Please obtain them from the respective source datasets: SJTU-PCQA, WPC, LS-PCQA, and BASICS.

