# JPEG-Inspired 2D DCT Image Compression Pipeline

An interactive, educational research benchmark notebook investigating Discrete Cosine Transform (DCT) based image compression and quantization. Designed for CS students and researchers interested in digital signal processing, lossy image compression, and human visual system approximations.

## Features Covered
1. **Mathematical Foundations**: 2D DCT-II and Inverse DCT-II derivations.
2. **Energy Compaction Demonstration**: Visualizing why DCT-II outperforms DFT by reducing spectral leakage and centering high-energy components.
3. **JPEG Quantization Table Interpolation**: Implementing dynamic quality scaling and bilinear resizing of standard JPEG luminance tables to accommodate block sizes of 4x4, 8x8, and 16x16.
4. **Interactive Experiments**:
   - **Quality Factor Sweep (Q = 1 to 100)**: Visualizing reconstruction degradation vs difference maps.
   - **Block Size Comparative Analysis (4x4 vs 8x8 vs 16x16)**: Investigating compression ratios and PSNR curves.
   - **Performance Metrics**: Peak Signal-to-Noise Ratio (PSNR) & Structural Similarity Index Measure (SSIM) alongside actual zero-coefficient ratios.

## Setup Instructions

1. **Clone/Create Project Directory**: Make sure you have the files placed in your workspace.
2. **Install Dependencies**:
   Ensure you have a Python environment ready (Python 3.8+ recommended). Install the required packages via:
   ```bash
   pip install numpy opencv-python scikit-image matplotlib scipy jupyter
   ```
3. **Launch the Notebook**:
   ```bash
   jupyter notebook dct_compression.ipynb
   ```
   Or open `dct_compression.ipynb` in VS Code with the Jupyter extension.

## Folder Directory
- `dct_compression.ipynb`: Core notebook containing explanations, mathematical derivations, code implementation, and interactive plots.
- `README.md`: This project summary and guide.

## Summary of Findings

*When you run the notebook, fill in this section with your own experimental notes:*
* **Compression vs. Visual Distortion**: Observe how details decay as Quality factor $Q$ falls. Ringing artifacts (Gibbs phenomenon) appear first around high-contrast edges, whereas blocky boundaries dominate at low $Q$.
* **Optimal Block Size**: Note how larger blocks (e.g., 16x16) achieve higher energy compaction (more zeros) at the cost of severe blocking artifacts, while smaller blocks (4x4) preserve edge structures better but yield worse overall compression ratios.
