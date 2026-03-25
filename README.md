# VidTxLab

VidTxLab is a modular research lab for studying video transmission under controlled network and wireless impairments.

This project is developed as a long-term side project to deepen understanding of video coding, communication systems, and research-oriented software engineering.

# 🎯 Objectives
- Build an end-to-end pipeline:
  - video encoding
  - transmission under impairment
  - decoding
  - evaluation and visualization
- Support controlled experiments with:
  - packet loss
  - delay and jitter
  - bandwidth constraints
- Enable reproducible research:
  - PSNR / SSIM evaluation
  - experiment logging
  - automated plotting
- Extend toward:
  - digital wireless transmission (SNR, fading)
  - Video Coding for Machines (VCM)
  - learned compression and JSCC
 
# 🧩 System Overview

Input Video → Encoding → Transmission + Impairment → Decoding → Evaluation → Plots

# 🛠️ Tech Stack (Version 1)
- Python (orchestration)
- FFmpeg (encoding/decoding)
- tc/netem (network impairment)
- matplotlib (visualization)

# 📌 Philosophy

This is not a consumer application.

VidTxLab is a research-oriented system designed for:

- learning
- experimentation
- reproducibility
- system-level understanding
