# CUHK-Shenzhen DDA5001 Machine Learning Handbook

[中文](./README.md) · English

[![Read the handbook PDF](https://img.shields.io/badge/PDF-Read%20the%20handbook-5B4BA3)](./dda5001-machine-learning-handbook-2026-fall.pdf)

This is a [course handbook](./dda5001-machine-learning-handbook-2026-fall.pdf) (126 pages) for **DDA5001 Machine Learning** at The Chinese University of Hong Kong, Shenzhen (Fall 2026), putting together the main ideas covered across the semester.

Written primarily in Chinese, it keeps the English terminology used in the slides so you can easily cross-reference original course materials. It walks through core concepts, step-by-step mathematical derivations, and worked examples as a structured knowledge reference.

## Contents

Following the progression of the course, the handbook is organized into eight chapters spanning classical machine learning to modern LLM training:

1. **Learning & Linear Models**: Problem formulation, math prerequisites, linear classification, Perceptron, least squares & projection, maximum likelihood, and noise models
2. **Train, Test & Generalization**: i.i.d. sampling, Hoeffding's inequality, train/population/test errors, finite-class uniform bounds, growth function & VC dimension, and generalization curves
3. **Logistic Regression & Gradient Optimization**: Binary and multi-class classification (Softmax + Cross-Entropy), convexity, gradient descent, Momentum / Nesterov, and convergence rates
4. **Overfitting, Validation & Regularization**: Diagnosing overfitting, holdout & cross-validation, Ridge & Lasso, and choosing regularization strength
5. **PCA & Clustering**: Dimensionality reduction, projection & residuals, eigendecomposition & SVD, low-rank factorization & LoRA, Eigenfaces, and K-Means (Lloyd's algorithm)
6. **Neural Networks, Backprop & Optimizers**: Learned features, training objectives, backpropagation, SGD, AdaGrad / Adam / AdamW, Muon, CNNs, and autoencoders
7. **Attention & Transformers**: Scaled dot-product attention, multi-head attention, padding & causal masks, cost/memory & FlashAttention, RoPE, layer norms, and MoE
8. **Language Modeling & LLM Training**: Tokenization & LM head, next-token loss, decoding & sampling, KV cache, scaling laws, SFT & DPO, mixed-precision memory & LoRA, RLVR/GRPO, and on-policy distillation

## Course & Sources

The course is taught by Professor [Xiao Li](https://www.xiao-li.org/) at CUHK-Shenzhen. This handbook is compiled from the lecture slides (including in-class annotations), classroom discussions, and coursework—big thanks to Prof. Li for the clear lectures and well-crafted slides.

## Note & Thanks

This handbook was compiled and verified primarily by **OpenAI Codex** and **Google Gemini**. Big thanks to OpenAI and Google—shoutout to the token-burning silicon workhorses 🫡

Since the workflow was mostly AI-driven, occasional errors are inevitable—please treat it as a study reference only. If you spot anything off, feel free to open an Issue or Pull Request.

## License

The compiled handbook content is shared under [CC BY-NC-SA 4.0](./LICENSE): you are free to read, share, and adapt it with attribution, **for non-commercial purposes only**. Copyright of the original lecture slides, problem sets, and course materials remains with the instructor and respective rights holders.

## Optional Support

If you found this handbook helpful, you’re welcome to buy the author a coffee using the QR code below (completely optional):

<img src="./assets/wechat-tip.png" alt="WeChat QR code for optional tips" width="220" />
