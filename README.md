# Adaptive Neural Compression of 3D Gaussian Splatting Models

A lightweight compression framework for **3D Gaussian Splatting (3DGS)** that significantly reduces storage requirements while preserving rendering quality.

This project combines **quantization**, **importance-aware pruning**, **adaptive spherical harmonics allocation**, and a **nested autoencoder** to compress Gaussian attributes without requiring retraining of the original scene.

---

## Overview

3D Gaussian Splatting represents a scene using thousands (or millions) of anisotropic Gaussians instead of voxels or meshes. Although it produces high-quality novel view synthesis, the generated `.ply` files are extremely large.

This project introduces a hybrid compression pipeline that reduces model size while maintaining visual fidelity.

The proposed pipeline consists of four major stages:

- Geometry Quantization
- Neural Compression of Spherical Harmonics
- Importance-Based Gaussian Pruning
- Adaptive SH Allocation based on Gaussian Anisotropy

The final compressed representation is stored as a compact `.npz` file and can be reconstructed back into a standard Gaussian Splatting model.

---

# Features

- 16-bit geometry quantization
- 12-bit color quantization
- Neural autoencoder for SH coefficient compression
- Nested decoder supporting variable SH orders
- Importance prediction network
- Five-tier adaptive pruning strategy
- Opacity-aware pruning for preserving visible structures
- Adaptive SH allocation based on anisotropy
- Reconstruction back to `.ply`
- Compression statistics and reconstruction error analysis

---

# Pipeline

```
Original Gaussian Scene (.ply)
            │
            ▼
Load Gaussian Attributes
            │
            ▼
Geometry & Color Quantization
            │
            ▼
Neural Compression of SH Features
            │
            ▼
Importance Prediction Network
            │
            ▼
Five-Tier Safe Gaussian Pruning
            │
            ▼
Adaptive SH Allocation
            │
            ▼
Compressed Representation (.npz)
            │
            ▼
Reconstruction
            │
            ▼
Reconstructed Gaussian Scene (.ply)
```

---

# Project Components

## 1. Geometry Quantization

The following Gaussian attributes are quantized:

- Position (x, y, z)
- Scale
- Rotation
- Opacity
- Color

Bit allocation:

| Attribute | Bits |
|-----------|------|
| Position | 16 |
| Geometry | 16 |
| Color | 12 |

Quantization greatly reduces storage while introducing only minimal reconstruction error.

---

## 2. Nested Autoencoder

The spherical harmonic coefficients occupy the largest portion of a Gaussian Splatting model.

Instead of storing raw SH coefficients, they are compressed using a lightweight neural autoencoder.

The network learns a latent representation capable of reconstructing SH coefficients with minimal information loss.

Advantages:

- Lower storage cost
- Fast inference
- High reconstruction quality
- Supports multiple SH orders

---

## 3. Importance Prediction Network

Each Gaussian contributes differently to the final rendered image.

A lightweight MLP predicts an importance score for every Gaussian using its attributes.

The predicted score determines whether the Gaussian should be retained or removed.

---

## 4. Five-Tier Safe Pruning

Instead of removing Gaussians with a single threshold, the model divides them into five importance levels.

```
Tier 1 → Highest Importance
Tier 2
Tier 3
Tier 4
Tier 5 → Lowest Importance
```

Only low-importance Gaussians are considered for pruning.

This preserves scene structure while significantly reducing model size.

---

## 5. Opacity-Aware Pruning

A Gaussian is removed only if it satisfies both conditions:

- Low predicted importance
- Low opacity

This prevents deletion of visually significant Gaussians.

---

## 6. Adaptive SH Allocation

Different Gaussians require different spherical harmonic complexity.

Instead of assigning the same SH order everywhere, this project allocates SH coefficients based on anisotropy.

High anisotropy
→ More SH coefficients

Low anisotropy
→ Fewer SH coefficients

Benefits:

- Smaller model size
- Better quality-to-storage ratio
- Efficient allocation of representation capacity

---

# Compression Workflow

```
PLY Scene
    │
    ▼
Read Gaussian Attributes
    │
    ▼
Quantize Geometry
    │
    ▼
Compress SH using Autoencoder
    │
    ▼
Predict Gaussian Importance
    │
    ▼
Prune Low Importance Gaussians
    │
    ▼
Allocate SH Order Adaptively
    │
    ▼
Store Compressed NPZ
```

---

# Reconstruction Workflow

```
Compressed NPZ
      │
      ▼
Decode SH Features
      │
      ▼
Restore Quantized Geometry
      │
      ▼
Rebuild Gaussian Attributes
      │
      ▼
Export Reconstructed PLY
```

---

# Repository Structure

```
.
├── Final_2.ipynb          # Complete implementation
├── compressed.npz         # Compressed Gaussian model
├── recon.ply              # Reconstructed scene
├── README.md
└── assets/
```

---

# Requirements

- Python 3.10+
- PyTorch
- NumPy
- plyfile
- HuggingFace Hub

Install dependencies

```bash
pip install numpy torch plyfile huggingface_hub
```

---

# Dataset

The notebook downloads an example Gaussian Splatting scene from the Voxel51 Gaussian Splatting dataset.

You may also replace the input with your own `.ply` Gaussian Splatting model.

---

# Evaluation Metrics

The notebook reports:

- Original model size
- Compressed model size
- Compression ratio
- Geometry reconstruction error
- Rotation consistency
- Quantization error

---

# Advantages

- High compression ratio
- Lightweight implementation
- Preserves important scene details
- Compatible with existing Gaussian Splatting pipelines
- No modification to the rendering pipeline
- Fast reconstruction
- Modular design

---

# Future Improvements

- Entropy coding
- Learned vector quantization
- Adaptive latent dimensions
- Progressive streaming
- Multi-resolution Gaussian compression
- Real-time GPU decoder
- End-to-end differentiable optimization

---

# Results

The proposed compression framework combines:

- Geometry Quantization
- Neural SH Compression
- Importance Prediction
- Safe Five-Tier Pruning
- Adaptive SH Allocation

to substantially reduce storage while maintaining high reconstruction quality.

---

# Citation

If you use this project, please cite:

```
Adaptive Neural Compression of 3D Gaussian Splatting Models
GitHub Repository
```

---

# License

This project is intended for educational and research purposes.
