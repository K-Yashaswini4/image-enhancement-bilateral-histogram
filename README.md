# ✨ Image Enhancement: Bilateral Filtering & Histogram Equalization

MATLAB implementations of two classic enhancement techniques: an **edge-preserving bilateral filter written from scratch** and a comparison of **global vs. local histogram equalization**.

> Course assignment · CS 663 (Digital Image Processing), IIT Bombay

---

## 1️⃣ Bilateral filter (`mybilateralfilter.m`, `Q7.m`)

- `mybilateralfilter.m`: a from-scratch bilateral filter. Each output pixel is a weighted average of its neighbours, weighted by **spatial distance (σs)** and **intensity difference (σr)**, so edges are preserved while noise is smoothed.
- `Q7.m`: denoises the *Barbara* and *Kodak* test images corrupted with Gaussian noise (σ = 5 and σ = 10), sweeping (σs, σr) ∈ {(2, 2), (0.1, 0.1), (3, 15)} to show how each parameter trades smoothing for edge preservation.

## 2️⃣ Global vs. local histogram equalization (`Q8.m`)

- **Global** equalization (`histeq`) on two low-contrast images.
- **Local / adaptive** equalization (`adapthisteq`) with tile grids of **7×7, 31×31, 51×51 and 71×71**.
- Side-by-side comparison shows how the neighbourhood size controls local detail vs. noise amplification.

## ▶️ Running

Place the test images (`barbara256.png`, `kodak24.png`, `LC1.png`, `LC2.jpg`) in the folder and run `Q7.m` or `Q8.m` in MATLAB (Image Processing Toolbox required).

## 🧰 Tech

`MATLAB` · `Image Processing Toolbox`
