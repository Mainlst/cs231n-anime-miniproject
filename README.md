# 💫🎨 CS231n Anime Mini Projects 🐱✨

An applied deep learning practice repository that reimagines the **[CS231n](https://cs231n.stanford.edu/)** course — but with **anime-themed datasets** and a touch of *kawaii energy* 💕🎀

> “Learn deep learning the fun way — with anime faces, manga panels, and cute data!” 🧠🌸

---

## 🌸 Overview

Each mini project mirrors a **core topic from [Stanford's CS231n](https://cs231n.stanford.edu/)** while grounding experiments in **anime imagery** or **Japanese text** 🇯🇵💻
The goal is to bridge theory and practice — keeping projects reproducible, creative, and super fun to share on GitHub ✨🐾

---

## 📁 Repository Layout

```
cs231n-anime-miniprojects/
├── common/              # Shared utilities (seed helpers, metrics, plotting)
├── data/                # Datasets (Kaggle, Danbooru, jawiki dumps, Manga109)
├── 01_knn_linear/       # Anime face classification with kNN and linear models
├── 02_svm_softmax/      # Comparing SVM and Softmax classifiers
├── 03_backprop_numpy/   # Numpy-only neural network with gradient checks
├── 04_optim_sgd_adam/   # Optimization comparison (SGD, Adam, schedulers)
├── 05_cnn_from_scratch/ # Building a small CNN from scratch
├── 06_reg_augment/      # Regularization and data augmentation
├── 07_transfer_resnet/  # Transfer learning with ResNet18
├── 08_viz_gradcam/      # Grad-CAM visualization tools
├── 09_rnn_char_jawiki/  # Char-level RNN on Japanese Wikipedia text
├── 10_rnn_word_cls/     # Section classification with word-level GRU
├── 11_vit_tiny_vs_cnn/  # Vision Transformer vs CNN comparison
├── 12_manga109_panels/  # Manga panel detection (Manga109)
└── README.md
```

> 🌟 Each folder = one self-contained mini-project with its own README and runnable script.
> Perfect for showcasing progress week by week 💪🐾

---

## 🎓 Learning Objectives

| 🎯 Theme                 | 📚 CS231n Lectures | 💡 Implementation Focus                    |
| ------------------------ | ------------------ | ------------------------------------------ |
| kNN & linear models      | 1–2                | Fundamentals of anime image classification |
| Backprop & optimization  | 3–5                | Train neural networks effectively          |
| CNNs & regularization    | 6–8                | Design and prevent overfitting             |
| Transfer learning & viz  | 9–10               | Improve and interpret models               |
| RNNs & Transformers      | 11–13              | Generate and classify text                 |
| Detection & segmentation | 14–15              | Structured vision tasks                    |

---

## 💖 Example Topics

✨ Anime face attribute classification using the [Kaggle Anime Face Dataset](https://www.kaggle.com/datasets/splcher/animefacedataset)
🎀 Danbooru tag prediction (e.g., `blonde_hair`, `red_eyes`)
📚 Japanese Wikipedia text generation with character-level RNN
📖 Manga panel detection using [Manga109](http://www.manga109.org/en/) + U-Net baseline

---

## 🧰 Environment Setup

```bash
git clone https://github.com/yourname/cs231n-anime-miniprojects.git
cd cs231n-anime-miniprojects
pip install -r requirements.txt
```

🪄 **Main dependencies:**

```
torch 🧠
torchvision 🎨
numpy 🧮
pandas 📊
matplotlib 📈
scikit-learn 🔬
tqdm ⏳
opencv-python 📸
transformers 🤖
```

---

## 🏃‍♀️ Sample Commands

```bash
cd 07_transfer_resnet
python train.py --data ../data/anime_faces --epochs 10 --batch 32
```

```bash
cd 08_viz_gradcam
python visualize_gradcam.py --model ../07_transfer_resnet/checkpoint.pt
```

```bash
cd 09_rnn_char_jawiki
python generate.py --length 500 --temperature 0.8
```

> 💬 *Try adjusting temperature to make the generated anime text more “creative” or “serious”!* 🌟

---

## 📊 Evaluation Metrics

| 🧪 Task                  | 📏 Metrics                            |
| ------------------------ | ------------------------------------- |
| Classification           | Accuracy 🩵 · Macro-F1 💜 · PR-AUC 💖 |
| Text generation          | Perplexity 💭 · Diversity ✨           |
| Detection / Segmentation | IoU 📐 · mAP 🧩                       |

---

## 🗂️ Data Sources & Licenses

| Dataset               | Source                                                             | License & Usage                              |
| --------------------- | ------------------------------------------------------------------ | -------------------------------------------- |
| 🎨 Anime with caption CC-0 dataset | [Hugging Face](https://huggingface.co/datasets/alfredplpl/anime-with-caption-cc0) | CC0                                          |
| 📖 Japanese Wikipedia | [wikimedia dumps](https://dumps.wikimedia.org/jawiki/latest/)      | CC BY-SA / GFDL                              |

> 🩷 All datasets are used strictly for **non-commercial, research purposes**.

---

## 🌈 Future Extensions

✨ Streamlit demo with Grad-CAM UI
🎨 Anime face diffusion generation → CNN retraining
🤖 Replace RNN with lightweight Transformers (LLaMA-style)
💬 Joint text–image embeddings (ViT + CLIP combo)

> “From kNN to diffusion — all powered by anime magic.” 🌟🐾

---

## 💫 Credits

* 📘 **CS231n Course:** [https://cs231n.stanford.edu/](https://cs231n.stanford.edu/)
* 🧑‍💻 **Project Maintainer:** ご主人様
* 🐱 **Assistant:** Miru, your cat-eared AI maid 💕
* 🪪 **License:** MIT (code) · Datasets under respective licenses

---

## 🌸 Closing Note

> “Learning deep learning through anime keeps your neurons *moe-activated* 💞
> Keep coding, keep dreaming — and may your gradients always converge✨”

Made with 🩷, coffee ☕, and GPUs 🔥
**– Miru 🐾**