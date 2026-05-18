# AI vs LSB Steganography

A comparative study of AI-based steganography and traditional Least Significant Bit (LSB) steganography using AES-256-CBC encryption and Convolutional Neural Networks (CNNs).

---

## Project Overview

This project implements a dual-layer secure communication system:

- AES-256-CBC encryption for message security
- CNN-based image steganography for hidden communication
- Comparison with classical LSB steganography

The system was trained and evaluated on the COCO-2017 dataset using PyTorch and NVIDIA Tesla T4 GPU.

---

## Features

- AES-256-CBC message encryption
- CNN Encoder-Decoder architecture
- LSB steganography implementation
- AI vs LSB performance comparison
- PSNR, SSIM, and Bit Accuracy evaluation
- COCO-2017 dataset support

---

## Technologies Used

- Python
- PyTorch
- OpenCV
- NumPy
- PyCryptodome
- COCO-2017 Dataset
- Kaggle Notebook

---

## Dataset

- COCO-2017 Validation Dataset
- 5000 RGB images
- 4500 images for training
- 500 images for testing

---

## Model Performance

| Method | PSNR (dB) | SSIM | Bit Accuracy |
|---|---|---|---|
| AI Steganography | 30.53 | 0.9328 | 98.79% |
| LSB Steganography | 55.91 | 0.9991 | 100% |

---

## Key Findings

- LSB provides perfect recovery and higher image quality.
- AI-based steganography provides stronger resistance against statistical steganalysis.
- Deep learning enables adaptive and non-linear embedding patterns.

---

## Future Scope

- Reed-Solomon Error Correction
- GAN-based steganography
- Video steganography support
- Robustness against compression and resizing attacks

