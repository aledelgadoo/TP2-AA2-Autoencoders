**Language:** [Español](README.md) · **English**

# 🧠 Autoencoders: denoising and super-resolution

PyTorch autoencoders on MNIST for two tasks: cleaning noisy images and rebuilding them at 28×28 from a downscaled version.

**Alejandro Delgado Valera** · Assignment 2 · ULPGC

## Notebooks (in Spanish)

| Notebook | Contents |
|---|---|
| [AA2-Autoencoder.ipynb](AA2-Autoencoder.ipynb) | Introduction: linear and convolutional autoencoder |
| [eliminacion-ruido.ipynb](eliminacion-ruido.ipynb) | Four networks trained with different noise levels |
| [superresolucion.ipynb](superresolucion.ipynb) | From 14×14 and 7×7 to 28×28 |

## Results (mean squared error, lower is better)

**Denoising**

| Trained with | Noise 0.3 | Noise 0.6 | Noise 0.9 |
|---|---|---|---|
| Low noise (0.1) | 0.0147 | 0.0922 | 0.1888 |
| Moderate noise (0.3) | **0.0101** | 0.0235 | 0.0568 |
| High noise (0.7) | 0.0153 | 0.0185 | **0.0283** |
| Mixed noise (0.1–0.9) | 0.0120 | **0.0178** | 0.0315 |

**Super-resolution**

| Input | Autoencoder | Bilinear interpolation |
|---|---|---|
| 14×14 | **0.0112** | 0.0585 |
| 7×7 | **0.0362** | 0.1604 |

## How to run

```bash
pip install torch torchvision matplotlib jupyter
jupyter notebook
```

MNIST is downloaded automatically on first run.

<p align="center">
  <img width="50%" alt="ULPGC" src="https://github.com/user-attachments/assets/b4c47d04-6ee6-4bc7-af93-7d05c473e2d6" />
</p>
