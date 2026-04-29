
# Image Captioning: LSTM vs Transformer Decoder

## Project Overview

This project explores image captioning using an encoder–decoder framework, comparing **LSTM-based** and **Transformer-based** decoders to understand their impact on performance and caption quality.

---

## Objectives

* Analyze the impact of CNN encoders on feature extraction
* Study effects of embedding size, hidden size, and batch size
* Evaluate regularization and training stability techniques
* Compare LSTM and Transformer decoders

---

## Approach

* **Encoder**: Custom CNN and pretrained ResNet
* **Decoders**: LSTM and Transformer
* Evaluated using training/validation loss and qualitative caption outputs

---

## LSTM-based Experiments

**Encoder & Features**
Custom CNN led to caption collapse despite lower loss. Switching to pretrained ResNet significantly improved caption quality, showing the importance of strong visual features. Increasing embedding and hidden size helped, but less than improving the encoder.

**Regularization & Stability**
Dropout, BatchNorm, L2, and deeper LSTM improved stability but led to more generic captions. Gradient clipping stabilized training but caused over-generalization.

**Batch Size**
Batch size 16 outperformed 32 with lower loss and better captions. Smaller batches improved generalization due to noisier gradients.

---

## Transformer-based Experiments

**Attention Mechanism**
Scaled dot-product attention (division by √dₖ) was essential to prevent large values and vanishing gradients.

**Hyperparameters**

* Larger embeddings (512) improved performance
* More attention heads improved caption richness but increased cost
* Smaller batch size reduced loss but had minimal impact on caption quality

**Normalization & Regularization**
LayerNorm worked better than BatchNorm due to padding. Moderate dropout improved generalization, while high dropout reduced learning capacity.

---

## Comparative Analysis

* **Model Size**: Transformer > LSTM
* **Training Time**: Transformer slower
* **Performance**:

  * LSTM depends heavily on pretrained encoders
  * Transformer performs well even with simpler encoders
* **Caption Quality**: Transformer generates more context-aware captions

---

## Key Results

* Pretrained CNNs are crucial for LSTM performance
* Model size alone does not guarantee better results
* Smaller batch sizes improve generalization
* Transformers outperform LSTMs in capturing context, but are computationally expensive

---

## Limitations & Future Work

**Limitations**

* Relied mainly on loss (no BLEU/CIDEr metrics)
* Limited by hardware and training time

