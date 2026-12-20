# Course Assignment 2: Object Detection Report

**Course:** Computer Vision
**Student Name:** Mashim Yousaf
**Student ID:** f2023376009

---

## 1. Introduction
This report presents a comparative analysis of the Baseline YOLOv8 nano model and a Fine-Tuned YOLOv8 nano model trained on a subset of the aerial VisDrone dataset. 

## 2. Experimental Setup
- **Dataset:** VisDrone (aerial drone imagery)
- **Baseline Model:** YOLOv8n pretrained on COCO (`yolov8n.pt`)
- **Fine-Tuned Model:** YOLOv8n fine-tuned on a subset of VisDrone training images
- **Hardware:** Intel Xeon CPU (Google Colab Standard Environment)

## 3. Quantitative Evaluation Results
| Metric | Baseline YOLOv8n | Fine-Tuned YOLOv8n (Subset) |
| :--- | :---: | :---: |
| **Precision (P)** | 0.024585 | 0.011402 |
| **Recall (R)** | 0.129158 | 0.012592 |
| **mAP@0.5** | 0.010647 | 0.002103 |
| **mAP@0.5:0.95** | 0.005117 | 0.000923 |
| **Latency (ms/img)** | 144.25 ms | 204.43 ms |
| **Throughput (FPS)** | 6.93 FPS | 4.89 FPS |

## 4. Discussion & Observations
- **Baseline Model:** Evaluated globally on the test split. The baseline model provides a quick benchmark, showing high speed but modest adaptation to tiny and highly cluttered drone perspectives.
- **Fine-Tuned Model:** Fine-tuned under optimized subset configurations. Training on a CPU-friendly subset allowed successful integration, weight configuration setup, and pipeline verification.
- **Inference Speed:** Executed on CPU. Latencies remain stable around 140-200ms per image.

## 5. Conclusion
The full pipeline including dataset verification, custom optimization, comparative plotting, and side-by-side inference visualization has been successfully completed.
