# Deep Learning Labs

Mohamed Ait Ezzaouite - Master SITBD, FST Tanger

This repo groups my labs for the Deep Learning course. Each lab has its own repo, with its notebooks and report. All of them use PyTorch.

| Lab | Topic | What's inside | Repo |
|---|---|---|---|
| 1 | MLP | Stock price regression (NYSE), machine failure classification, GridSearchCV, regularization | [Lab1_DL](https://github.com/Mohamed-Aite/Lab1_DL) |
| 2 | Computer vision | CNN, Faster R-CNN, VGG16 and AlexNet fine-tuning, Vision Transformer from scratch (MNIST) | [Lab2_DL](https://github.com/Mohamed-Aite/Lab2_DL) |
| 3 | NLP | Scraped Arabic dataset, RNN / Bi-RNN / GRU / LSTM comparison, GPT-2 fine-tuning | [deep-learning-lab3](https://github.com/Mohamed-Aite/deep-learning-lab3) |

## Some results

From Lab 3:

- Scoring Arabic texts by relevance: GRU was the best model, with an RMSE of 1.46 on a 0-10 scale (2.44 for a baseline that predicts the mean).
- Fine-tuning GPT-2 on security articles brought the perplexity from 44.27 down to 31.64.

The details and limitations are in each lab's README.

## Get all the labs

The lab folders are Git submodules, so clone with:

```bash
git clone --recurse-submodules https://github.com/Mohamed-Aite/deep-learning-labs.git
```

If you already cloned the repo without them:

```bash
git submodule update --init
```
