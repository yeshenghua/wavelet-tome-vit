# Wavelet-ToMe ViT

Wavelet-enhanced token merging for Vision Transformers (ViT).  
We extend ToMe-style token merging by computing token similarity in the wavelet domain (LL/LH/HL/HH sub-bands) instead of raw feature space.

## Project Structure

- `models/` – ViT backbone, ToMe baseline, and Wavelet-ToMe implementations.
- `wavelet/` – 2D DWT/IDWT utilities and wavelet-domain similarity functions.
- `train/` – Training scripts for CIFAR-10/100 and Tiny-ImageNet.
- `eval/` – Evaluation scripts for accuracy, FLOPs, and latency.
- `viz/` – Visualization of token merging trajectories and similarity maps.
- `configs/` – YAML configs for experiments.
- `scripts/` – Shell scripts to reproduce key experiments.

## Environment Setup

### Conda (recommended)

```bash
conda env create -f environment.yml
conda activate wavelet-tome-vit
