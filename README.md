# Storyboard-guided Alignment for Fine-grained Video Action Recognition

This repository contains the project page and implementation resources for our paper:

**Storyboard-guided Alignment for Fine-grained Video Action Recognition**

[[Paper]](https://arxiv.org/abs/2410.14238)

## Overview

Fine-grained video action recognition requires recognizing subtle action differences from videos with similar visual appearances and non-uniform temporal structures. Existing CLIP-based video action recognition methods often rely on global video-level text prompts, which can be insufficient for distinguishing ambiguous actions or identifying momentary atomic actions.

We propose **SFAR** (**S**toryboard-guided **F**ine-grained **A**ction **R**ecognition), a multi-granularity framework that transfers CLIP from image-text pre-training to fine-grained video action recognition. Inspired by storyboarding, SFAR decomposes each global action class into fine-grained atomic action descriptions and uses them to guide video-frame aggregation.

## Method

SFAR consists of three main components:

1. **Sub-text Generation**  
   We use large language models to decompose each global action label into multiple atomic action descriptions, called sub-texts. These sub-texts provide fine-grained semantic knowledge for action recognition.

2. **Coarse Video Embedding**  
   We augment global text prompts with generated sub-texts and use the augmented global semantics to identify salient frames, improving recognition for ambiguous actions.

3. **Fine-grained Video Embedding**  
   We use sub-text embeddings to find frames corresponding to atomic actions, improving recognition for non-uniform actions where important motion cues appear only in part of the video.

The coarse and fine-grained video embeddings are fused to form the final video representation for action classification.

## Highlights

- A multi-granularity CLIP-based framework for fine-grained video action recognition.
- Automatic decomposition of global action labels into atomic action descriptions using LLMs.
- A Text Prompt Perplexity (TPP) metric for selecting useful and diverse sub-texts.
- Coarse and fine-grained video embedding modules for ambiguous and non-uniform actions.
- Strong performance under supervised, few-shot, and zero-shot action recognition settings.

## Results

### Supervised Action Recognition on Kinetics-400

| Method | Backbone | Frames | Views | Top-1 | Top-5 |
|---|---|---:|---:|---:|---:|
| BIKE | ViT-B/16 | 8 | 1×1 | 83.2 | - |
| M²-CLIP | ViT-B/16 | 8 | 4×3 | 83.4 | 96.3 |
| ALT | ViT-B/16 | 8 | 3×1 | 83.6 | 95.9 |
| **SFAR (Ours)** | **ViT-B/16** | **8** | **1×1** | **84.5** | **96.7** |

### Zero-shot Action Recognition

| Method | UCF-101 | HMDB-51 |
|---|---:|---:|
| Vita-CLIP | 75.0 | 48.6 |
| BIKE | 78.4 | 55.6 |
| M²-CLIP | 78.7 | 47.1 |
| **SFAR (Ours)** | **79.0** | **56.6** |

### Multi-label Action Recognition on Charades

| Method | mAP |
|---|---:|
| ActionCLIP | 44.3 |
| BIKE | 50.4 |
| **SFAR (Ours)** | **51.1** |

### Few-shot Action Recognition

SFAR achieves strong few-shot performance on HMDB-51, UCF-101, and Kinetics-400. Across 2-shot, 4-shot, 8-shot, and 16-shot settings, SFAR reaches an average Top-1 accuracy of **78.7%**, outperforming previous CLIP-based methods.

## Repository Status

This repository is currently under construction.

The following resources will be released or organized soon:

- Training code
- Evaluation code
- Generated sub-text descriptions
- Configuration files
- Pretrained checkpoints
- Detailed reproduction instructions

## Installation

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_REPOSITORY_NAME>

conda create -n sfar python=3.10
conda activate sfar

pip install -r requirements.txt
```

## Dataset Preparation

We evaluate SFAR on the following datasets:

- Kinetics-400
- Charades
- UCF-101
- HMDB-51

Please download each dataset from its official source and organize the data following the expected format:

```text
data/
├── kinetics400/
├── charades/
├── ucf101/
└── hmdb51/
```

Detailed preprocessing scripts and annotation formats will be released soon.

## Training

```bash
python train.py \
    --config configs/sfar_kinetics400_vitb16.yaml
```

## Evaluation

```bash
python test.py \
    --config configs/sfar_kinetics400_vitb16.yaml \
    --checkpoint path/to/checkpoint.pth
```

## Citation

If you find this work useful, please consider citing our paper:

```bibtex
@article{liu2026storyboard,
  title={Storyboard-guided Alignment for Fine-grained Video Action Recognition},
  author={Liu, Enqi and Pan, Liyuan and Yang, Yan and Zhong, Yiran and Wu, Zhijing and Wu, Xinxiao and Liu, Liu},
  journal={Advances in Neural Information Processing Systems},
  volume={38},
  pages={57070--57096},
  year={2026}
}
```

## Acknowledgements

This work was supported by the National Natural Science Foundation of China under grant No. 62302045, and the Beijing Institute of Technology Special-Zone.

## Contact

For questions about this project, please contact:

- Enqi Liu: enqi.liu@bit.edu
