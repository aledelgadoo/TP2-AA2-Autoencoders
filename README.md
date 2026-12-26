**Idioma:** **Español** · [English](README.en.md)

# 🧠 Autoencoders: eliminación de ruido y superresolución

Autoencoders en PyTorch sobre MNIST para dos tareas: limpiar imágenes con ruido y reconstruirlas a 28×28 desde una versión reducida.

**Alejandro Delgado Valera** · Práctica 2 · ULPGC

## Notebooks

| Notebook | Contenido |
|---|---|
| [AA2-Autoencoder.ipynb](AA2-Autoencoder.ipynb) | Introducción: autoencoder lineal y convolucional |
| [eliminacion-ruido.ipynb](eliminacion-ruido.ipynb) | Cuatro redes entrenadas con distintos niveles de ruido |
| [superresolucion.ipynb](superresolucion.ipynb) | De 14×14 y 7×7 a 28×28 |

## Resultados (error cuadrático medio, menor es mejor)

**Eliminación de ruido**

| Entrenada con | Ruido 0,3 | Ruido 0,6 | Ruido 0,9 |
|---|---|---|---|
| Ruido bajo (0,1) | 0,0147 | 0,0922 | 0,1888 |
| Ruido moderado (0,3) | **0,0101** | 0,0235 | 0,0568 |
| Ruido alto (0,7) | 0,0153 | 0,0185 | **0,0283** |
| Ruido combinado (0,1–0,9) | 0,0120 | **0,0178** | 0,0315 |

**Superresolución**

| Entrada | Autoencoder | Interpolación bilineal |
|---|---|---|
| 14×14 | **0,0112** | 0,0585 |
| 7×7 | **0,0362** | 0,1604 |

## Cómo ejecutarlo

```bash
pip install torch torchvision matplotlib jupyter
jupyter notebook
```

MNIST se descarga automáticamente la primera vez.

<p align="center">
  <img width="50%" alt="ULPGC" src="https://github.com/user-attachments/assets/b4c47d04-6ee6-4bc7-af93-7d05c473e2d6" />
</p>
